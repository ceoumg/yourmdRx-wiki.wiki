<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Routing Engine</h1>
<p><code>STABLE</code> · <em>Last updated: April 17, 2026</em></p>
<hr>
<h2>Purpose</h2>
<p>The routing engine decides which pharmacy should fill each prescription. It runs automatically for every Rx — providers do not pick pharmacies manually. The engine optimizes for:</p>
<ol>
<li><strong>Legal compliance</strong> (state licensing)</li>
<li><strong>Availability</strong> (does this pharmacy actually stock this product?)</li>
<li><strong>Cost</strong> (lowest landed cost wins)</li>
<li><strong>Reliability</strong> (circuit-broken pharmacies are skipped)</li>
<li><strong>Shipping consolidation</strong> (multi-item orders prefer a single pharmacy)</li>
</ol>
<p>The engine is deterministic and auditable. Given the same inputs and routing table, it produces the same output every time. Every decision is logged with the full candidate set, the winner, and the reason.</p>
<hr>
<h2>The three gates</h2>
<p>Every routing decision runs through three gates in order. A pharmacy must pass all three to be a candidate.</p>
<pre><code>Provider selects a product
         │
         ▼
┌────────────────────────────────┐
│  GATE 1: State Licensing       │
│                                │
│  - Prescriber licensed in      │
│    patient's state?            │
│  - Pharmacy licensed to ship   │
│    to patient's state?         │
│                                │
│  If either fails → skip        │
└──────────────┬─────────────────┘
               │ both pass
               ▼
┌────────────────────────────────┐
│  GATE 2: Product Availability  │
│                                │
│  - Pharmacy carries the        │
│    product?                    │
│  - Product is active at the    │
│    pharmacy today?             │
│  - Circuit breaker CLOSED?     │
│                                │
│  If any fails → skip           │
└──────────────┬─────────────────┘
               │ all pass
               ▼
┌────────────────────────────────┐
│  GATE 3: Cost Ranking          │
│                                │
│  landed_cost = drug_cost       │
│              + shipping_cost   │
│                                │
│  Sort candidates by            │
│  landed_cost ascending         │
│                                │
│  Winner = cheapest             │
└──────────────┬─────────────────┘
               │
               ▼
     Route to winning pharmacy
</code></pre>
<p>If no pharmacy passes all three gates, the Rx is placed in the [[Manual Review Queue]] with the reason recorded.</p>
<hr>
<h2>Gate 1 — State licensing (two checks)</h2>
<p><strong>Prescriber check:</strong> the prescriber writing the Rx must hold an active, non-expired license in the patient's state. This is checked against the <code>yourmd_prescriber_states</code> table. The <code>licenseState</code> field on the canonical Rx object tells us which state the Rx is being issued under; it must match the patient's state and the prescriber must be licensed there.</p>
<p><strong>Pharmacy check:</strong> the candidate pharmacy must hold an active license to ship prescriptions to the patient's state. This is checked against <code>yourmd_pharmacy_states</code>.</p>
<p>Both checks must pass. A prescriber licensed in NV cannot write an Rx for a WA patient — even if the pharmacy ships to WA. A Rx for a WA patient cannot be routed to a pharmacy unlicensed in WA, even if the prescriber is licensed in WA.</p>
<pre><code class="language-php">class StateLicenseGate
{
    public function passes(
        CanonicalRxOrder $order,
        string $pharmacyId
    ): GateResult {
        $patientState = $order-&gt;patient-&gt;address-&gt;state;

        // Check prescriber licensing
        if (!$this-&gt;prescriberLicensed(
            npi: $order-&gt;prescriber-&gt;npi,
            state: $patientState
        )) {
            return GateResult::failed(
                reason: 'prescriber_not_licensed',
                detail: "Prescriber {$order-&gt;prescriber-&gt;npi} not licensed in {$patientState}"
            );
        }

        // Check pharmacy licensing
        if (!$this-&gt;pharmacyLicensed(
            pharmacyId: $pharmacyId,
            state: $patientState
        )) {
            return GateResult::failed(
                reason: 'pharmacy_not_licensed',
                detail: "Pharmacy {$pharmacyId} not licensed in {$patientState}"
            );
        }

        return GateResult::passed();
    }
}
</code></pre>
<p>Both checks use the patient's residential state as the authoritative jurisdiction. If the shipping address is different from the residential address, we still use the residential state for licensing — shipping address is for fulfillment, not jurisdiction.</p>
<hr>
<h2>Gate 2 — Product availability and pharmacy health</h2>
<p>The pharmacy must have an active route for the product in <code>yourmd_rx_routes</code>:</p>
<pre><code class="language-sql">SELECT unit_cost, is_active
FROM yourmd_rx_routes
WHERE product_id = :product_id
  AND pharmacy_id = :pharmacy_id
  AND is_active = 1
  AND unit_cost IS NOT NULL;
</code></pre>
<p>If no row matches, or <code>unit_cost IS NULL</code>, the pharmacy cannot fill this product and is skipped.</p>
<p>The pharmacy's circuit breaker must be <code>CLOSED</code> (healthy) or <code>HALF_OPEN</code> (probe in progress). If the breaker is <code>OPEN</code>, the pharmacy is skipped regardless of everything else. See [[Circuit Breakers]].</p>
<pre><code class="language-php">class ProductAvailabilityGate
{
    public function passes(
        CanonicalRxOrder $order,
        string $pharmacyId,
        array $lineItems
    ): GateResult {
        // Check circuit breaker
        $breakerState = $this-&gt;breakerRepo-&gt;getState($pharmacyId);
        if ($breakerState === BreakerState::Open) {
            return GateResult::failed(
                reason: 'circuit_broken',
                detail: "Pharmacy {$pharmacyId} circuit breaker is OPEN"
            );
        }

        // Check every line item has a route at this pharmacy
        foreach ($lineItems as $item) {
            $route = $this-&gt;routeRepo-&gt;find(
                productId: $item-&gt;productId,
                pharmacyId: $pharmacyId
            );
            if ($route === null || !$route-&gt;isActive || $route-&gt;unitCost === null) {
                return GateResult::failed(
                    reason: 'product_not_carried',
                    detail: "Product {$item-&gt;productId} not available at {$pharmacyId}"
                );
            }
        }

        return GateResult::passed();
    }
}
</code></pre>
<hr>
<h2>Gate 3 — Cost ranking</h2>
<p>Among the candidates that pass gates 1 and 2, pick the one with the lowest <strong>landed cost</strong>. Landed cost is:</p>
<pre><code>landed_cost = sum(unit_cost × quantity for each line item)
            + shipping_cost (charged once per pharmacy, not per item)
</code></pre>
<p>Shipping cost depends on the shipping method for the order:</p>
<ul>
<li>If any line item requires cold chain → cold-chain shipping rate</li>
<li>Otherwise → standard shipping rate</li>
<li>Patient-requested overnight → overnight shipping rate (rare)</li>
</ul>
<pre><code class="language-php">class CostRankingGate
{
    public function rankCandidates(
        CanonicalRxOrder $order,
        array $candidatePharmacyIds
    ): array {
        $ranked = [];

        foreach ($candidatePharmacyIds as $pharmacyId) {
            $drugCost = 0.0;
            foreach ($order-&gt;lineItems as $item) {
                $route = $this-&gt;routeRepo-&gt;find($item-&gt;productId, $pharmacyId);
                $drugCost += $route-&gt;unitCost * $item-&gt;quantity;
            }

            $shippingCost = $this-&gt;shippingRepo-&gt;lookup(
                pharmacyId: $pharmacyId,
                method: $order-&gt;shippingMethod
            );

            $ranked[] = [
                'pharmacy_id' =&gt; $pharmacyId,
                'drug_cost' =&gt; $drugCost,
                'shipping_cost' =&gt; $shippingCost,
                'landed_cost' =&gt; $drugCost + $shippingCost,
            ];
        }

        usort($ranked, fn($a, $b) =&gt; $a['landed_cost'] &lt;=&gt; $b['landed_cost']);
        return $ranked;
    }
}
</code></pre>
<p>Ties are broken by pharmacy priority (a tie-breaker column in <code>yourmd_rx_routes.priority</code>). If still tied, the pharmacy with the oldest <code>last_price_update</code> wins — an implicit preference for pharmacies we have stable relationships with.</p>
<hr>
<h2>Shipping consolidation</h2>
<p>When an order has multiple line items, naïve routing would send each item to its own cheapest pharmacy — but every additional pharmacy adds a full shipping cost. Shipping consolidation prefers a single-pharmacy order when it reduces total landed cost.</p>
<p><strong>Algorithm:</strong></p>
<ol>
<li>Run gates 1-3 for every line item independently → produces a candidate pharmacy per item</li>
<li>Group items by their winning pharmacy</li>
<li>If all items route to the same pharmacy, done</li>
<li>If items split across pharmacies, check: <strong>could we consolidate by moving items to a dominant pharmacy?</strong></li>
<li>"Dominant" = pharmacy with the largest drug cost (holds the cold-chain shipment)</li>
<li>For each non-dominant item, calculate: <code>(unit_cost_at_dominant - unit_cost_at_current) × qty</code></li>
<li>If that delta is less than the extra shipping charge, move the item to the dominant pharmacy</li>
<li>Repeat until no beneficial moves remain</li>
</ol>
<p>The consolidation optimizer runs after the three gates. It never routes to a pharmacy that failed a gate; it only moves items among already-eligible pharmacies.</p>
<pre><code class="language-php">class ShippingConsolidator
{
    public function consolidate(
        CanonicalRxOrder $order,
        array $initialRouting  // [line_item_uuid =&gt; pharmacy_id]
    ): array {
        // Group line items by their current pharmacy
        $groups = $this-&gt;groupByPharmacy($initialRouting);

        if (count($groups) === 1) {
            return $initialRouting;  // Already consolidated
        }

        // Identify dominant pharmacy (highest total drug cost)
        $dominantPharmacy = $this-&gt;pickDominantPharmacy($order, $groups);
        $dominantShipping = $this-&gt;shippingRepo-&gt;lookup(
            pharmacyId: $dominantPharmacy,
            method: $order-&gt;shippingMethod
        );

        // For each non-dominant pharmacy, try moving its items to dominant
        foreach ($groups as $pharmacyId =&gt; $items) {
            if ($pharmacyId === $dominantPharmacy) continue;

            $secondaryShipping = $this-&gt;shippingRepo-&gt;lookup(
                pharmacyId: $pharmacyId,
                method: $order-&gt;shippingMethod
            );

            $drugCostDelta = 0.0;
            $moveable = true;

            foreach ($items as $item) {
                $atDominant = $this-&gt;routeRepo-&gt;find($item-&gt;productId, $dominantPharmacy);
                if ($atDominant === null || $atDominant-&gt;unitCost === null) {
                    $moveable = false;
                    break;
                }
                $atCurrent = $this-&gt;routeRepo-&gt;find($item-&gt;productId, $pharmacyId);
                $drugCostDelta += ($atDominant-&gt;unitCost - $atCurrent-&gt;unitCost) * $item-&gt;quantity;
            }

            if ($moveable &amp;&amp; $drugCostDelta &lt; $secondaryShipping) {
                // Moving saves money: move all items in this group to dominant
                foreach ($items as $item) {
                    $initialRouting[$item-&gt;rxUuid] = $dominantPharmacy;
                }
            }
        }

        return $initialRouting;
    }
}
</code></pre>
<hr>
<h2>Routing decision object</h2>
<p>The engine produces a <code>RoutingDecision</code> value object:</p>
<pre><code class="language-php">final class RoutingDecision
{
    public function __construct(
        public readonly string $orderId,
        public readonly \DateTimeImmutable $computedAt,
        public readonly \DateTimeImmutable $expiresAt,    // computedAt + 15 minutes
        /** @var LineItemRouting[] */
        public readonly array $lineItemRoutings,
        public readonly float $totalDrugCost,
        public readonly float $totalShippingCost,
        public readonly float $totalLandedCost,
        public readonly int $numShipments,                // Distinct pharmacies involved
        public readonly string $primaryPharmacy,          // The dominant one
        /** @var RejectedCandidate[] */
        public readonly array $rejectedCandidates,        // For audit
    ) {}

    public function isStale(\DateTimeImmutable $now): bool
    {
        return $now &gt; $this-&gt;expiresAt;
    }
}
</code></pre>
<p>The 15-minute TTL matters: if an Rx is previewed but not sent quickly, the pricing or availability could change. Before dispatch, the router re-runs routing if the decision is stale.</p>
<hr>
<h2>Preview vs dispatch</h2>
<p>Every Rx goes through routing <strong>twice</strong> — once at preview, once at dispatch.</p>
<p><strong>Preview mode</strong> runs the full engine but never hits a pharmacy API. It returns the RoutingDecision to the UI so the provider can see which pharmacy, what cost, what shipping. This is essential for provider trust and for spotting routing anomalies before they ship.</p>
<p><strong>Dispatch mode</strong> reruns the engine, compares against the preview decision, and dispatches via the adapter. If the decision changed since preview (new pricing, pharmacy went offline, etc.), the dispatcher uses the fresh decision and logs the difference for audit.</p>
<pre><code class="language-php">class PharmacyRouter
{
    public function preview(CanonicalRxOrder $order): RoutingDecision
    {
        return $this-&gt;engine-&gt;decide($order);
    }

    public function dispatch(
        CanonicalRxOrder $order,
        ?RoutingDecision $previewDecision = null
    ): AdapterResult {
        $currentDecision = $this-&gt;engine-&gt;decide($order);

        if ($previewDecision !== null &amp;&amp; $previewDecision-&gt;primaryPharmacy !== $currentDecision-&gt;primaryPharmacy) {
            $this-&gt;logger-&gt;info('routing_changed_between_preview_and_dispatch', [
                'order_id' =&gt; $order-&gt;orderId,
                'preview_pharmacy' =&gt; $previewDecision-&gt;primaryPharmacy,
                'dispatch_pharmacy' =&gt; $currentDecision-&gt;primaryPharmacy,
            ]);
        }

        $adapter = $this-&gt;adapterFactory-&gt;make($currentDecision-&gt;primaryPharmacy);
        $result = $adapter-&gt;sendOrderWithRetry($order);

        $this-&gt;audit-&gt;logRouting($currentDecision, $result);

        return $result;
    }
}
</code></pre>
<hr>
<h2>Manual overrides</h2>
<p>Providers can override routing in exceptional cases. An override requires:</p>
<ol>
<li>A documented reason (free text, required)</li>
<li>The provider's session ID for audit</li>
<li>Supervisor approval if the override routes to a more expensive pharmacy (by a threshold)</li>
</ol>
<p>Overrides are logged in <code>yourmd_routing_log</code> with <code>routing_reason = 'manual_override'</code> and the override reason captured verbatim.</p>
<p>Overrides still go through gates 1 and 2 — a provider cannot override to a pharmacy not licensed in the patient's state or that doesn't carry the product.</p>
<hr>
<h2>Failure modes</h2>

Failure | What happens
-- | --
No pharmacy passes gate 1 | Order → manual_review, reason state_restriction
No pharmacy passes gate 2 | Order → manual_review, reason product_not_carried
All pharmacies circuit-broken | Order → manual_review, reason all_pharmacies_down, on-call paged
Routing decision stale at dispatch | Re-compute, log the change, proceed
Adapter send fails after all retries | Order → manual_review, reason pharmacy_rejection, breaker incremented


<p>Nothing silently errors. Every failure lands in a queue a human can act on.</p>
<hr>
<h2>Audit trail</h2>
<p>Every routing decision is logged to <code>yourmd_routing_log</code> with:</p>
<ul>
<li>Full candidate set (which pharmacies were considered)</li>
<li>Why each non-winner was rejected (gate failure reason)</li>
<li>Winning pharmacy and landed cost</li>
<li>Runner-up pharmacy and landed cost (cost delta = savings from picking winner)</li>
<li>Routing reason (<code>lowest_cost</code>, <code>only_available</code>, <code>manual_override</code>, <code>consolidation</code>)</li>
<li>Override reason (if applicable)</li>
<li>Timestamp</li>
</ul>
<p>This audit trail is tamper-evident (see [[Audit and Event Log]]). If a pharmacy later disputes a price, we have a timestamped record of what price we saw at routing time.</p>
<hr>
<h2>See also</h2>
<ul>
<li>[[Canonical Rx Object]]</li>
<li>[[Pharmacy Adapter Pattern]]</li>
<li>[[Circuit Breakers]]</li>
<li>[[State Licensing Rules]]</li>
<li>[[Audit and Event Log]]</li>
</ul></body></html><!--EndFragment-->
</body>
</html>