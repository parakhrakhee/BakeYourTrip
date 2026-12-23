1. Repository layout

core/: Java 21 / Spring Boot backend containing REST, SOAP, scheduled jobs, authentication, and business modules.

booking, traveller, trip, notify: REST-facing booking and traveller logic.
refund, farerule, cancel, reissue, payment: SOAP/refund business logic.
supplier: Airline hub HTTP client and signed event receiver.
webhook: subscription management, event storage, and outbound delivery.
askbyt: FAQ bot plus external “Desk” forwarding.
jobs, reporting: scheduled background work.
security, common: Keycloak validation, role scoping, errors, tracing, and clocks.

web/: React 18/Vite frontend, built with nginx in production.
Entry points: main.tsx, App.tsx, routes.tsx.
Runtime Keycloak configuration: config.ts, 40-runtime-config.sh.

db/:
init/01-init.sh: creates database, application role, and reporting role.
migrations/V1–V7: Flyway schemas and migrations.
dev-seed/dev-seed.sql: repeatable development data.

keycloak/: development realm import for users, roles, and clients.

stubs/airline-hub/: WireMock airline-hub development stub.

openapi/openapi.yaml: generated REST contract.

docs/: architecture and operations documentation.

compose.yml, Makefile: local stack orchestration and common commands.

2. Runtime & entry points
Backend
Main entry: BakeYourTripApplication.main() in BakeYourTripApplication.java.
Docker entry: java -jar /app/app.jar in core/Dockerfile.
Spring server port: 8080, configured in application.yml.

Surfaces:
REST: /api/v2/**; JWT protected by SecurityConfig.
Ask-BYT: /api/v1/askbyt, implemented by AskBytController.
SOAP: /ws/*, using WsConfig, UserTokenInterceptor, and five WSDL-backed services.
Airline event webhook: POST /internal/airline-events, implemented by AirlineEventController.
Health: /actuator/health, /actuator/health/liveness, /actuator/health/readiness.

Workers and jobs:
SOAP pool: SoapWorkerPool; 4 threads / 50 queue entries by default.
Refund posting: every 10 minutes through RefundPostingJob.scheduled().
Flight-status polling: every 10 minutes through FlightStatusPollJob.scheduled().
Reporting refresh: default every 5 minutes through ReportingRefreshJob.scheduled() and once on startup.
Webhook delivery: 4 daemon workers, retry poll every second through WebhookDispatcher.
Scheduled jobs can be disabled with BYT_JOBS_ENABLED=false.

Frontend
Development: npm run dev / Vite.
Production: nginx on port 80 in web/Dockerfile.
Nginx proxies /api/ to byt-core:8080 in nginx.conf.

Key configuration:
Database: BYT_DB_URL, BYT_DB_USER, BYT_DB_PASSWORD.
Identity: KC_ISSUER, KC_PUBLIC_ISSUER, BYT_INTEGRATION_SECRET.
SOAP: WS_INTG01_PASSWORD, SOAP_POOL_SIZE, SOAP_QUEUE_CAPACITY.
Airline hub: AIRLINE_HUB_URL, AIRLINE_HUB_KEY, AIRLINE_EVENT_SECRET.
Webhooks: WEBHOOK_WORKERS, BYT_WEBHOOK_TIMEOUT_MS.
Reporting/jobs: RPT_REFRESH_CRON, BYT_JOBS_ENABLED, BYT_CLOCK_DATE.
Web runtime: KEYCLOAK_URL, KEYCLOAK_REALM, KEYCLOAK_CLIENT_ID.
Tracing/logging: OTEL_EXPORTER_OTLP_ENDPOINT, LOG_LEVEL.
The full development template is .env.example.

3. Data stores & state

PostgreSQL 16, database byt.
Connection: Spring.datasource / Hikari in application.yml.

Flyway migrations: db/migrations/; default schema core.

Core tables include:
Reference data: AIRLINE_MST, ARPT_MST, CORP_ACCT, ORG_XREF.
Customers/bookings: PAX_MST, BKG_HDR, BKG_SEG.
Fares/refunds/payments: FARE_RL, RFND_REQ, RFND_LDGR, PYMT_TXN.
Flight status: FLT_STAT.
Webhooks/notifications: WEBHOOK_SUB, WEBHOOK_EVT, WEBHOOK_DLVRY, NOTIF_OUTBOX.
SOAP/config/FAQ: WS_USER, APP_PARAM, FAQ_KB.

Reporting schema rpt contains materialized copies of core business tables and RPT_REFRESH_LOG; definitions are in V7__reporting.sql.

Role ops_readonly is read-only, has a 10-second statement timeout, and is created by 01-init.sh.

No Redis/cache, vector store, object store, or external database is defined in the visible repository. Notification delivery is not implemented beyond NOTIF_OUTBOX (UNVERIFIED: whether another service consumes it).

4. External integrations

Keycloak 26
REST identity: JWT resource server in SecurityConfig.jwtDecoder().
Internal issuer, public issuer, and JWK endpoint; audience byt-api.
Web auth: PKCE/S256 via keycloak-js in client.ts.
Realm and clients: realm-byt.json.

Airline hub
Outbound REST client: HttpAirlineHubClient.
Authentication: X-Hub-Key.
Endpoints: /hub/v1/flights/**, /hub/v1/cancellations, /hub/v1/refunds, /hub/v1/reissues.
Default timeout: 15 seconds, configurable through BYT_HUB_TIMEOUT_MS.
HTTP 503/timeout/connection failures become HubUnavailableException; 4xx becomes HubRejectedException.
No client retry loop is implemented; flight polling stops after three consecutive failures.

Airline hub event push
Endpoint: /internal/airline-events.
Authentication: raw-body HMAC-SHA256 via X-Hub-Signature, checked by AirlineEventController.
Secret: AIRLINE_EVENT_SECRET.
Duplicate events are handled as idempotent updates.

Ask-BYT Desk
Forwarded by DeskClient.ask() to POST <desk-url>/ask.
Auth: caller’s Authorization: Bearer <token>.
Configuration: database parameters ASK_BYT_MODE, ASK_BYT_DESK_URL, ASK_BYT_DESK_TIMEOUT_MS; default timeout 8000 ms.
Modes: legacy, shadow, or desk.
No retry; failure falls back to the local FAQ answer.

Outbound webhooks
Subscription delivery is implemented by WebhookDispatcher.
Authentication: HMAC-SHA256 header X-BYT-Signature=t=<timestamp>,v1=<signature>.
Timeout: 2 seconds by default.
Retries: 10 seconds, 1 minute, 5 minutes, 30 minutes; after that the delivery is failed.
Select event IDs may be delivered twice 300 ms apart (sentTwice()).
Retry state is stored in WEBHOOK_DLVRY.

OpenTelemetry
Optional OTLP/HTTP traces to OTEL_EXPORTER_OTLP_ENDPOINT; mapping is in OtlpEndpointPostProcessor.java.

Mail/SMS
Only NOTIF_OUTBOX is visible in V5__webhooks_notifications.sql.
UNVERIFIED: no mail or SMS gateway/client or retry worker is present.

5. Mermaid diagram

flowchart LR
    Browser[Browser / React App]
    KC[Keycloak<br/>realm byt]
    Web[Nginx / byt-web<br/>:3000]
    Core[byt-core<br/>Spring Boot :8080]
    Rest[REST /api/v2<br/>Ask-BYT /api/v1]
    Soap[SOAP /ws]
    Events[Airline event intake]
    Jobs[Scheduled jobs]
    Pools[SOAP pool / webhook workers]
    Pg[(PostgreSQL 16<br/>schema core)]
    Rpt[(Reporting schema rpt)]
    Hub[Airline hub<br/>WireMock stub in dev]
    Desk[External Desk API]
    Subs[Webhook subscribers]
    Otlp[OTLP collector]

    Browser -->|OIDC PKCE| KC
    Browser -->|HTTPS/API| Web
    Web -->|Proxy /api| Core
    Core --> Rest
    Core --> Soap
    Core --> Events
    Core --> Jobs
    Core --> Pools
    Rest -->|JDBC| Pg
    Soap -->|JDBC| Pg
    Events -->|JDBC| Pg
    Jobs -->|JDBC| Pg
    Pools -->|JDBC| Pg
    Pg -->|Refresh| Rpt
    Core -->|X-Hub-Key / HTTP| Hub
    Hub -->|HMAC signed event| Events
    Core -->|Bearer + user token| Desk
    Web -->|React SPA| Browser
    Pools -->|HMAC POST| Subs
    Core -->|OTLP traces| Otlp
