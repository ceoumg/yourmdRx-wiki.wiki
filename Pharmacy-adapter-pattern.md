<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Pharmacy Adapter Pattern</h1>
<p><code>STABLE</code> · <em>Last updated: April 17, 2026</em></p>
<hr>
<h2>The pattern in one paragraph</h2>
<p>Every pharmacy partner YourmdRx talks to is represented by an adapter class that implements a single interface. The core engine never knows which pharmacy it is talking to; it calls <code>$adapter-&gt;sendOrder($canonicalRx)</code> and gets back a standard result. When we add a new pharmacy, we write one adapter. When a pharmacy changes their API, we change one adapter. Nothing else in the system is affected.</p>
<p>This is the classical <strong>adapter pattern</strong> applied to external system integration. It is boring, well-understood, and exactly what this problem needs.</p>
<hr>
<h2>The contract — AdapterInterface</h2>
<p>Every adapter implements this interface. It is the only entry point the core engine uses.</p>
<pre><code class="language-php">&lt;?php
declare(strict_types=1);

namespace YourMD\YourmdRx\Pharmacy\Adapter;

use YourMD\YourmdRx\Rx\CanonicalRxOrder;

interface AdapterInterface
{
    /**
     * Send an Rx order to the pharmacy.
     *
     * Must be idempotent: the same canonical order with the same idempotency key,
     * sent twice, must not create two pharmacy orders.
     *
     * @throws PharmacyApiException on permanent, non-retryable failure
     * @throws PharmacyTimeoutException on timeout (retry is allowed)
     * @throws PharmacyValidationException on payload validation failure
     */
    public function sendOrder(CanonicalRxOrder $order): AdapterResult;

    /**
     * Parse an inbound webhook payload into a canonical event.
     * Called AFTER signature verification.
     */
    public function parseWebhook(array $payload): CanonicalWebhookEvent;

    /**
     * Quick health probe. Used by the circuit breaker.
     * Return true if the pharmacy API is reachable and responsive.
     */
    public function healthCheck(): bool;

    /**
     * Fetch the current status of a previously submitted order.
     * Used for reconciliation and debugging; not the primary status source
     * (webhooks are).
     */
    public function fetchOrderStatus(string $pharmacyOrderId): AdapterResult;

    /**
     * Cancel a pharmacy order if the pharmacy supports it and the order
     * has not yet shipped. Returns false if cancellation is not possible.
     */
    public function cancelOrder(string $pharmacyOrderId, string $reason): bool;
}
</code></pre>
<p>All adapters also extend <code>AbstractAdapter</code> which provides shared logic: HTTP client configuration, retry handling, logging, audit hooks, credential decryption, and standardized error wrapping.</p>
<hr>
<h2>AdapterResult</h2>
<pre><code class="language-php">final class AdapterResult
{
    public function __construct(
        public readonly bool $success,
        public readonly ?string $pharmacyOrderId,
        public readonly ?string $pharmacyStatus,
        public readonly string $message,
        public readonly array $rawResponse,          // Full response for audit
        public readonly ?string $idempotencyReplayed = null,
    ) {}
}
</code></pre>
<p>The <code>idempotencyReplayed</code> field is set when the pharmacy returns a 409 Conflict indicating an idempotency-key match on an existing order — we treat this as success and record the original order ID.</p>
<hr>
<h2>CanonicalWebhookEvent</h2>
<pre><code class="language-php">final class CanonicalWebhookEvent
{
    public function __construct(
        public readonly string $pharmacyId,
        public readonly string $pharmacyOrderId,
        public readonly WebhookEventType $eventType,
        public readonly ?string $trackingNumber,
        public readonly ?string $carrier,
        public readonly \DateTimeImmutable $eventTimestamp,
        public readonly array $rawPayload,
        public readonly ?string $rejectionReason = null,
    ) {}
}

enum WebhookEventType: string
{
    case Accepted     = 'rx.accepted';
    case Compounding  = 'rx.compounding';
    case Shipped      = 'rx.shipped';
    case Delivered    = 'rx.delivered';
    case Rejected     = 'rx.rejected';
    case Cancelled    = 'rx.cancelled';
    case DeliveryFailed = 'rx.delivery_failed';
    case StatusChanged = 'rx.status_changed';  // Generic catch-all
}
</code></pre>
<p>Every adapter is responsible for mapping pharmacy-specific status strings to the canonical event type enum. This is where the translation happens — the rest of YourmdRx only ever sees canonical events.</p>
<hr>
<h2>AbstractAdapter — shared logic</h2>
<pre><code class="language-php">abstract class AbstractAdapter implements AdapterInterface
{
    protected \GuzzleHttp\Client $httpClient;

    public function __construct(
        protected readonly PharmacyConfig $config,
        protected readonly CredentialVault $vault,
        protected readonly AuditWriter $audit,
        protected readonly LoggerInterface $logger,
    ) {
        $this-&gt;httpClient = new \GuzzleHttp\Client([
            'base_uri' =&gt; $config-&gt;apiBaseUrl,
            'timeout' =&gt; 30,
            'connect_timeout' =&gt; 5,
            'http_errors' =&gt; false,
        ]);
    }

    protected function httpPost(string $path, array $body, array $headers = []): array
    {
        $start = microtime(true);

        try {
            $response = $this-&gt;httpClient-&gt;post($path, [
                'json' =&gt; $body,
                'headers' =&gt; array_merge($this-&gt;defaultHeaders(), $headers),
            ]);

            $latencyMs = (int) ((microtime(true) - $start) * 1000);
            $this-&gt;logger-&gt;info('pharmacy_api_call', [
                'pharmacy' =&gt; $this-&gt;config-&gt;pharmacyId,
                'path' =&gt; $path,
                'status' =&gt; $response-&gt;getStatusCode(),
                'latency_ms' =&gt; $latencyMs,
            ]);

            return [
                'status_code' =&gt; $response-&gt;getStatusCode(),
                'body' =&gt; json_decode($response-&gt;getBody()-&gt;getContents(), true) ?? [],
                'headers' =&gt; $response-&gt;getHeaders(),
                'latency_ms' =&gt; $latencyMs,
            ];
        } catch (\GuzzleHttp\Exception\ConnectException $e) {
            throw new PharmacyTimeoutException("Timeout calling {$path}: " . $e-&gt;getMessage(), previous: $e);
        } catch (\Throwable $e) {
            throw new PharmacyApiException("API call failed: " . $e-&gt;getMessage(), previous: $e);
        }
    }

    /**
     * Called by the router, not directly by adapters.
     * Wraps sendOrder() with retry + circuit breaker logic.
     */
    public function sendOrderWithRetry(CanonicalRxOrder $order, int $maxRetries = 3): AdapterResult
    {
        $attempt = 0;
        $lastException = null;

        while ($attempt &lt; $maxRetries) {
            $attempt++;
            try {
                return $this-&gt;sendOrder($order);
            } catch (PharmacyTimeoutException $e) {
                // Timeouts are retryable because of the idempotency key
                $lastException = $e;
                $this-&gt;logger-&gt;warning('pharmacy_send_timeout_retry', [
                    'pharmacy' =&gt; $this-&gt;config-&gt;pharmacyId,
                    'order_id' =&gt; $order-&gt;orderId,
                    'attempt' =&gt; $attempt,
                ]);
                if ($attempt &lt; $maxRetries) {
                    usleep((int) (200000 * (2 ** ($attempt - 1))));  // Exponential backoff
                }
            } catch (PharmacyApiException $e) {
                // API errors are not retried (they indicate logical failure)
                throw $e;
            }
        }

        throw new PharmacyTimeoutException(
            "All {$maxRetries} retry attempts failed",
            previous: $lastException
        );
    }

    abstract public function sendOrder(CanonicalRxOrder $order): AdapterResult;
    abstract public function parseWebhook(array $payload): CanonicalWebhookEvent;
    abstract public function healthCheck(): bool;
    abstract public function fetchOrderStatus(string $pharmacyOrderId): AdapterResult;
    abstract public function cancelOrder(string $pharmacyOrderId, string $reason): bool;
}
</code></pre>
<hr>
<h2>How to add a new pharmacy — checklist</h2>
<p>Adding a new pharmacy partner is a structured process. Follow this checklist.</p>
<h3>Prerequisites</h3>
<ul>
<li>[ ] Pharmacy partnership contract signed</li>
<li>[ ] BAA signed</li>
<li>[ ] API documentation reviewed and uploaded to the wiki</li>
<li>[ ] Test credentials obtained (sandbox or dedicated test tenant)</li>
<li>[ ] Webhook secret generated and shared securely</li>
<li>[ ] Pharmacy's egress IPs documented for webhook IP allowlist</li>
<li>[ ] State license list obtained from pharmacy</li>
<li>[ ] Product catalog obtained (for <code>yourmd_pharmacy_product_ids</code> mapping)</li>
<li>[ ] Shipping cost schedule obtained</li>
</ul>
<h3>Implementation</h3>
<ul>
<li>[ ] Create adapter class in <code>/library/yourmdrx/src/Pharmacy/Adapter/&lt;PharmacyName&gt;Adapter.php</code></li>
<li>[ ] Extend <code>AbstractAdapter</code>, implement <code>AdapterInterface</code></li>
<li>[ ] Implement <code>sendOrder()</code> with request mapping and response parsing</li>
<li>[ ] Implement <code>parseWebhook()</code> with status enum mapping</li>
<li>[ ] Implement <code>healthCheck()</code> — usually a GET on a <code>/health</code> or <code>/status</code> endpoint</li>
<li>[ ] Implement <code>fetchOrderStatus()</code> — GET by pharmacy order ID</li>
<li>[ ] Implement <code>cancelOrder()</code> — or return false if pharmacy does not support cancellation</li>
<li>[ ] Add pharmacy-specific exception types if the pharmacy returns domain-specific errors</li>
<li>[ ] Write unit tests covering every mapping function</li>
<li>[ ] Write integration tests against sandbox</li>
<li>[ ] Document any API quirks in <code>/docs/pharmacies/&lt;pharmacy&gt;/NOTES.md</code></li>
</ul>
<h3>Configuration</h3>
<ul>
<li>[ ] Insert pharmacy row into <code>yourmd_pharmacies</code> with encrypted credentials</li>
<li>[ ] Insert state license rows into <code>yourmd_pharmacy_states</code></li>
<li>[ ] Insert shipping rates into <code>yourmd_pharmacy_shipping</code></li>
<li>[ ] Insert product ID mappings into <code>yourmd_pharmacy_product_ids</code></li>
<li>[ ] Insert routing rules into <code>yourmd_rx_routes</code></li>
<li>[ ] Set <code>is_active = false</code> until testing complete</li>
</ul>
<h3>Testing</h3>
<ul>
<li>[ ] Sandbox smoke test: send a test Rx for a test patient, verify it reaches the pharmacy portal</li>
<li>[ ] Webhook test: pharmacy fires a test webhook, verify signature validation passes</li>
<li>[ ] Round-trip test: send Rx, receive accepted webhook, receive shipped webhook</li>
<li>[ ] Failure modes: test rejection, test cancellation, test timeout behavior</li>
<li>[ ] Load test: fire 10 Rxs concurrently, verify no duplicate orders from idempotency</li>
</ul>
<h3>Go-live</h3>
<ul>
<li>[ ] Flip <code>is_active = true</code></li>
<li>[ ] Alert on-call that new pharmacy is live</li>
<li>[ ] First real Rx sent with enhanced monitoring</li>
<li>[ ] Watchpoint: first 24 hours of routing decisions, first 5 webhooks, first shipment</li>
</ul>
<hr>
<h2>Multi-tenant adapters</h2>
<p>Some pharmacy software platforms host multiple pharmacy tenants on the same underlying API. When that is the case, <strong>one adapter class serves all pharmacies using that platform</strong> — we just configure the tenant identifier per pharmacy row in <code>yourmd_pharmacies</code>.</p>
<p>Example: if two different 503A pharmacies both use the same third-party pharmacy management system, they share an adapter class but have different entries in <code>yourmd_pharmacies</code>:</p>
<pre><code>pharmacy_id: 'partner_a'
  adapter_class: 'PharmacyPlatformXAdapter'
  tenant_identifier: 'partner_a_tenant_slug'
  credentials: encrypted

pharmacy_id: 'partner_b'
  adapter_class: 'PharmacyPlatformXAdapter'
  tenant_identifier: 'partner_b_tenant_slug'
  credentials: encrypted
</code></pre>
<p>The <code>PharmacyConfig</code> object injected into the adapter at construction time carries the tenant identifier. The adapter passes it in whatever request field or header the platform uses.</p>
<p>This is a huge simplification when multiple partners share a platform. Keep the pattern strict — do not fork an adapter because "partner_b has slightly different behavior." Instead, add config flags to the adapter and let behavior branch on config.</p>
<hr>
<h2>Error handling and retry policy</h2>

Error class | Retry? | Max retries | Backoff
-- | -- | -- | --
PharmacyTimeoutException | Yes | 3 | Exponential: 200ms, 400ms, 800ms
PharmacyApiException (4xx) | No | 0 | N/A — logical failure, escalate
PharmacyApiException (5xx) | Yes | 2 | Exponential
PharmacyValidationException | No | 0 | N/A — bad data, escalate to manual review
PharmacyAuthException | No | 0 | N/A — credential issue, page on-call
PharmacyRateLimitException | Yes | 5 | Respect Retry-After header


<p>After max retries, the adapter throws and the router places the order in <code>manual_review</code> status.</p>
<p>Retries are safe because of the idempotency key — the pharmacy's API must honor <code>Idempotency-Key</code> headers. If a pharmacy's API does not support idempotency, we do best-effort deduplication on our end (don't retry unless we're certain the first request never landed) and document the limitation in the adapter's NOTES.md.</p>
<hr>
<h2>Testing an adapter</h2>
<p>Every adapter must have the following test coverage:</p>
<ol>
<li><strong>Unit tests</strong> for every mapping function (request build, response parse, webhook parse, enum mapping)</li>
<li><strong>Contract tests</strong> using recorded real responses from the pharmacy's sandbox</li>
<li><strong>Integration tests</strong> against the live sandbox in CI (on a schedule, not per commit, to avoid rate limits)</li>
<li><strong>Property-based tests</strong> for idempotency: same input → same output, regardless of order</li>
</ol>
<p>We do not ship an adapter without passing integration tests against the real pharmacy sandbox. No exceptions.</p>
<hr>
<h2>What adapters must never do</h2>
<ul>
<li>Mutate the canonical Rx object</li>
<li>Access the database directly (routing and audit writes happen at the router level)</li>
<li>Cache credentials longer than the request lifecycle</li>
<li>Log full request/response bodies containing PHI at info level (use debug level, with structured redaction)</li>
<li>Assume any HTTP method, status code, or content type without checking</li>
<li>Throw generic <code>\Exception</code> — always throw a typed exception from our hierarchy</li>
</ul>
<hr>
<h2>See also</h2>
<ul>
<li>[[Canonical Rx Object]]</li>
<li>[[Routing Engine]]</li>
<li>[[Webhook Ingress]]</li>
<li>[[Circuit Breakers]]</li>
<li>[[Idempotency]]</li>
</ul></body></html><!--EndFragment-->
</body>
</html>