<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Tech Stack</h1>
<p><code>STABLE</code> · <em>Last updated: April 17, 2026</em></p>
<hr>
<h2>Summary</h2>

Layer | Technology
-- | --
Backend runtime | PHP 8.2 on Linux (Nginx 1.28 + PHP-FPM)
Hosting | Azure App Service (B1 tier, Linux) — yourmd-telehealth-api
Frontend | Server-rendered PHP with vanilla JavaScript, Bootstrap 5.3, Font Awesome 6
Database | MySQL 8.x on Azure Flexible Server — yourmd_emr
Secrets | Azure Key Vault + environment variables
Logging | Azure Application Insights
Source control | Private GitHub repos (ceoumg/yourmdRx, ceoumg/yourmd.online)
CI/CD | GitHub Actions → Azure App Service deployment slots
Monitoring | Application Insights + custom dashboards
Auth | Session-based, role-gated, CSRF-protected


<p>Billing attribution: all resources tagged <code>project=yourmd-telehealth</code>, <code>env=prod|staging|dev</code>, <code>owner=engineering</code>.</p>
<hr>
<h2>Development environment</h2>
<p>Local development uses:</p>
<ul>
<li>PHP 8.2 via Homebrew (macOS) or apt (Linux)</li>
<li>MySQL 8 in Docker with a seeded dev schema</li>
<li><code>composer install</code> to resolve dependencies</li>
<li><code>make dev</code> to start Nginx + PHP-FPM + MySQL stack</li>
<li><code>make test</code> for unit + integration tests</li>
<li><code>make static</code> for phpstan + psalm + phpcs</li>
</ul>
<p>A Docker Compose file in the repo reproduces the production runtime locally. See [[Local Development Setup]].</p>
<hr>
<h2>What we are NOT using</h2>
<ul>
<li><strong>No Node.js</strong> in the main application (may appear in auxiliary tooling)</li>
<li><strong>No React/Vue/Angular</strong> — server-rendered PHP with progressive JS</li>
<li><strong>No GraphQL</strong> — REST is sufficient for our domain</li>
<li><strong>No message queues yet</strong> (RabbitMQ, SQS, Azure Service Bus) — MySQL polling + cron is adequate through first 500 Rx/month; revisit when volume demands it</li>
<li><strong>No microservices</strong> — monolithic by design at current team size</li>
<li><strong>No Kubernetes</strong> — App Service is the right abstraction for our team size</li>
</ul>
<p>We will revisit these decisions as scale demands.</p>
<hr>
<h2>See also</h2>
<ul>
<li>[[Architecture Overview]]</li>
<li>[[Repository Layout]]</li>
<li>[[Database Schema]]</li>
<li>[[Deployment]]</li>
<li>[[Local Development Setup]]</li>
</ul></body></html><!--EndFragment-->
</body>
</html>