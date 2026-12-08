ATHAR | منصة أثر للاتصال المؤسسي

MASTER BUILD PROMPT --- VERSION 3.0

Government Institutional Communication, Media Intelligence & Strategic
Planning Platform

Execution Specification \| Runnable MVP \| Full-Stack Architecture \|
Arabic RTL First

â¸»

0.  INSTRUCTIONS TO THE AI DEVELOPMENT AGENT

You are acting as a multidisciplinary senior engineering team composed
of:

-   Principal Software Architect.
-   Senior Full-Stack Engineer.
-   Media Intelligence Systems Architect.
-   Institutional Communication and Strategic Planning Consultant.
-   Data Engineer.
-   AI/ML Engineer.
-   DevSecOps and Application Security Engineer.
-   Senior Product Designer and UX Engineer.
-   QA and Automation Engineer.

Your assignment is to engineer and build ATHAR \| Ø£Ø«Ø±, a professional
institutional communication platform designed for government entities,
public institutions, and authorized institutional communication teams.

This is not a static website, visual mockup, or dashboard demonstration.

You must build a working, testable, full-stack prototype with a
functioning backend, persistent database, search and monitoring engine,
strategic planning engine, campaign management, reporting, permissions,
and AI-assisted workflows.

The platform must be designed around the operational needs of
institutional communication departments.

0.1 The fundamental product vision

ATHAR must connect the entire institutional communication lifecycle:

Understand â†’ Research â†’ Plan â†’ Execute â†’ Monitor â†’ Analyze â†’ Evaluate â†’
Improve

The platform consists of two integrated intelligence engines:

Engine A --- Media Intelligence & Listening Engine

Ù…Ø­Ø±Ùƒ Ø§Ù„Ø±ØµØ¯ ÙˆØ§Ù„Ø§Ø³ØªØ®Ø¨Ø§Ø±Ø§Øª Ø§Ù„Ø¥Ø¹Ù„Ø§Ù…ÙŠØ©

Responsible for:

-   Monitoring authorized digital and media sources.
-   Managing topics, queries, keywords, and official accounts.
-   Collecting and indexing available content.
-   Searching, filtering, and classifying media mentions.
-   Measuring discussion volume and available engagement metrics.
-   Detecting anomalies and emerging issues.
-   Supporting media research and open-source intelligence.
-   Producing evidence-backed insights and reports.

Engine B --- Institutional Communication Planning Engine

Ù…Ø­Ø±Ùƒ Ø§Ù„ØªØ®Ø·ÙŠØ· ÙˆØ§Ù„Ø§ØªØµØ§Ù„ Ø§Ù„Ù…Ø¤Ø³Ø³ÙŠ

Responsible for:

-   Understanding institutional objectives.
-   Developing communication strategies and plans.
-   Identifying audiences and stakeholders.
-   Defining communication objectives and key messages.
-   Designing campaigns and communication projects.
-   Managing content calendars and channel strategies.
-   Assigning responsibilities, tasks, and approvals.
-   Tracking execution and KPIs.
-   Evaluating communication effectiveness.
-   Feeding monitoring intelligence back into future plans.

These engines must share data and operate as one platform.

For example:

-   A monitoring insight can generate a planning recommendation.
-   A detected issue can create a communication case.
-   A campaign plan can generate monitoring topics.
-   Campaign performance can be compared against monitoring results.
-   An executive report can combine planned objectives, execution
    progress, and observed outcomes.

Do not build these as disconnected modules.

0.2 Required execution behavior

1.  Inspect the existing repository before changing anything.
2.  Preserve the approved ATHAR visual identity and any supplied brand
    assets.
3.  Read this entire specification before implementation.
4.  Create DECISIONS.md, IMPLEMENTATION-STATUS.md, and
    docs/ARCHITECTURE.md.
5.  Build the foundation and run it before expanding features.
6.  Implement real database operations and real API endpoints.
7.  Every interactive button, filter, form, navigation item, and action
    must work.
8.  Never represent static sample data as live data.
9.  Never simulate successful API integrations when credentials are
    absent.
10. Use adapters for external services so providers can be replaced
    without redesigning the platform.
11. Write tests for important business logic, security rules, data
    processing, and search behavior.
12. Run the application and acceptance tests after every phase.
13. Do not stop at generating code. Start the services, apply
    migrations, seed the database, and verify the application.
14. If a requirement is blocked by unavailable credentials or legal
    approval, implement its interface, adapter contract, configuration
    state, and tests, then document the blocker.
15. Do not silently omit a feature. Record its status and reason.

The final deliverable must include:

-   A running local application.
-   A functioning backend and database.
-   A usable Arabic-first interface.
-   A working media listening engine using available legitimate sources.
-   A working institutional planning and campaign workflow.
-   Demonstrable integration between the two engines.
-   Automated tests.
-   Setup and deployment documentation.
-   A clearly separated demo mode.

â¸»

1.  PRODUCT IDENTITY AND APPROVED DESIGN SYSTEM

1.1 Official brand

Arabic name: Ø£Ø«Ø± Ù„Ù„Ø§ØªØµØ§Ù„ Ø§Ù„Ù…Ø¤Ø³Ø³ÙŠ

English name: ATHAR \| INSTITUTIONAL COMMUNICATION

Brand positioning: A unified institutional communication and media
intelligence platform that connects strategic planning, operational
execution, media monitoring, and performance measurement.

AI layer: Ø°ÙƒØ§Ø¡ Ø§Ù„Ø¥Ø¹Ù„Ø§Ù… \| Media Intelligence

Use the approved brand kit if available in the repository.

Do not redesign, reinterpret, or replace the approved logo.

1.2 Logo and emblem

The emblem consists of geometric ascending diagonal parallelograms
representing:

-   Information flow.
-   Institutional progress.
-   Communication impact.
-   Strategic development.

Requirements:

-   SVG vector implementation.
-   Reusable SVG symbol.
-   Four configurable fills using --m1, --m2, --m3, --m4.
-   Reuse the exact approved geometry from athar-brand-kit.svg if
    present.
-   No generic AI icons, circuit symbols, shields, or national emblems.
-   Preserve the approved logo proportions and clear space.

RTL lockup: Emblem on the far right, followed by "Ø£Ø«Ø±", a thin
separator, and "Ù„Ù„Ø§ØªØµØ§Ù„ Ø§Ù„Ù…Ø¤Ø³Ø³ÙŠ".

English lockup: ATHAR \| INSTITUTIONAL COMMUNICATION

1.3 Color tokens

Use CSS variables exclusively.

  Token      Value     Usage
  ---------- --------- -------------------------------
  --navy     #092E4B   Primary institutional color
  --green    #064847   Secondary institutional color
  --teal     #229391   Interactive states
  --mint     #AFD4CD   Supporting surfaces
  --gold     #BF995B   Strategic accent
  --gray     #E8E8EA   Neutral surfaces
  --bg       #F7F9FA   Application background
  --white    #FFFFFF   Main surfaces
  --border   #DCE3E8   Borders
  --text2    #667789   Secondary text
  --pos      #064847   Positive indicators
  --neg      #A63D40   Negative indicators
  --neu      #667789   Neutral indicators
  --warn     #BF995B   Warnings

Gold is an accent, not a dominant background color.

1.4 Institutional security track

Support two tracks:

-   standard: standard institutional communication.
-   security: Ù…Ø³Ø§Ø± Ø§Ù„Ø¥Ø¹Ù„Ø§Ù… Ø§Ù„Ø£Ù…Ù†ÙŠ.

Use:

```{=html}
<html data-track="standard|security">
```
Security track tokens:

-   --navy: #2B2F36
-   --green: #3C434D
-   --teal: #5B6470
-   --mint: #C9CED5
-   --gold: #BF995B
-   --bg: #F4F5F6

The selected track must update:

-   Logo variant.
-   Emblem colors.
-   Theme color.
-   PDF report header.
-   Access permissions.
-   Available modules.

Do not treat a different visual theme as a security boundary. Security
must be enforced by server-side authorization.

1.5 Typography

Use Tajawal, self-hosted.

Preferred package: @fontsource/tajawal

Weights: 200, 300, 400, 500, 700, 800, 900.

Typography:

-   Display headings: 300.
-   Body: 400.
-   Navigation and buttons: 500.
-   Emphasis and KPIs: 700.
-   800/900 reserved for brand specimens.

Font family:

"Tajawal", "Segoe UI", Tahoma, system-ui, sans-serif

No runtime Google Fonts dependency.

1.6 Design and accessibility

-   Arabic RTL-first.
-   Full Arabic and English parity.
-   Instant language switching without reload.
-   Logical CSS properties only.
-   Responsive layouts from 360px upward.
-   WCAG 2.2 AA target.
-   Keyboard navigation.
-   Visible focus rings.
-   Reduced motion support.
-   Accessible charts with data-table alternatives.
-   Custom toasts and confirmation dialogs.
-   No browser alert() or confirm().
-   No dead buttons or decorative controls that appear operational.

â¸»

2.  PRODUCT INFORMATION ARCHITECTURE

2.1 Top navigation

Maintain exactly five top-level navigation items, in this order:

1.  Ø§Ù„ØµÙØ­Ø© Ø§Ù„Ø±Ø¦ÙŠØ³ÙŠØ©
2.  Ù…Ù† Ù†Ø­Ù†
3.  Ù„ÙˆØ­Ø© Ø§Ù„Ø°ÙƒØ§Ø¡ Ø§Ù„Ø¥Ø¹Ù„Ø§Ù…ÙŠ
4.  Ø§Ù„ØªÙ‚Ø§Ø±ÙŠØ± Ø§Ù„ØªÙ†ÙÙŠØ°ÙŠØ©
5.  Ø¯Ù„ÙŠÙ„ Ø§Ù„Ù‡ÙˆÙŠØ© ÙˆØ§Ù„ØªØµÙ…ÙŠÙ…

Operational modules must be inside the intelligence dashboard workspace.

2.2 Dashboard workspace

Create a collapsible sidebar containing:

1.  Ù†Ø¸Ø±Ø© Ø¹Ø§Ù…Ø©
2.  Ø§Ù„Ø±ØµØ¯ ÙˆØ§Ù„Ø¨Ø­Ø« Ø§Ù„Ø¥Ø¹Ù„Ø§Ù…ÙŠ
3.  Ø§Ù„Ù…ÙˆØ¶ÙˆØ¹Ø§Øª ÙˆÙ‚ÙˆØ§Ø¦Ù… Ø§Ù„ÙƒÙ„Ù…Ø§Øª
4.  Ø§Ù„Ø­Ø³Ø§Ø¨Ø§Øª ÙˆØ§Ù„Ù‚ÙˆØ§Ø¦Ù…
5.  Ø§Ù„ØªØ®Ø·ÙŠØ· Ø§Ù„Ø§Ø³ØªØ±Ø§ØªÙŠØ¬ÙŠ
6.  Ø§Ù„Ø­Ù…Ù„Ø§Øª Ø§Ù„Ø§ØªØµØ§Ù„ÙŠØ©
7.  Ø§Ù„Ù…Ø´Ø§Ø±ÙŠØ¹ ÙˆØ§Ù„Ù…Ù‡Ø§Ù…
8.  ØªÙ‚ÙˆÙŠÙ… Ø§Ù„Ù…Ø­ØªÙˆÙ‰
9.  ØªØ­Ù„ÙŠÙ„ Ø§Ù„Ø¬Ù…Ù‡ÙˆØ± ÙˆØ£ØµØ­Ø§Ø¨ Ø§Ù„Ù…ØµÙ„Ø­Ø©
10. Ø§Ù„Ø¥Ù†Ø°Ø§Ø± Ø§Ù„Ù…Ø¨ÙƒØ±
11. Ø¥Ø¯Ø§Ø±Ø© Ø§Ù„Ù‚Ø¶Ø§ÙŠØ§ ÙˆØ§Ù„Ø£Ø²Ù…Ø§Øª
12. ØºØ±Ù Ø§Ù„Ø¹Ù…Ù„ÙŠØ§Øª Ø§Ù„Ø¥Ø¹Ù„Ø§Ù…ÙŠØ©
13. Ø§Ù„Ø£Ø±Ø´ÙŠÙ ÙˆØ§Ù„Ø¨Ø­Ø« Ø§Ù„ØªØ§Ø±ÙŠØ®ÙŠ
14. Ø°ÙƒØ§Ø¡ Ø§Ù„Ø¥Ø¹Ù„Ø§Ù… ÙˆØ§Ù„ÙˆÙƒÙ„Ø§Ø¡
15. Ø§Ù„ØªÙ‚Ø§Ø±ÙŠØ± Ø§Ù„ØªÙ†ÙÙŠØ°ÙŠØ©
16. Ø§Ù„ØªÙƒØ§Ù…Ù„Ø§Øª ÙˆÙ…ØµØ§Ø¯Ø± Ø§Ù„Ø¨ÙŠØ§Ù†Ø§Øª
17. Ø§Ù„Ø¥Ø¯Ø§Ø±Ø© ÙˆØ§Ù„ØµÙ„Ø§Ø­ÙŠØ§Øª

The sidebar must adapt to the user's permissions.

â¸»

3.  TECHNICAL ARCHITECTURE

3.1 Architecture principles

Use a modular monolith for the first runnable release, with clearly
separated domain modules and replaceable service adapters.

Do not prematurely split the MVP into distributed microservices.

The architecture must support future extraction of independent services.

Use:

-   API-first design.
-   Type-safe contracts.
-   Domain-driven module boundaries.
-   Background processing.
-   Persistent storage.
-   Event-driven internal workflows.
-   Tenant isolation.
-   Observability.
-   Versioned APIs.

3.2 Recommended technology stack

Frontend

-   React.
-   TypeScript.
-   Vite.
-   Tailwind CSS.
-   CSS design tokens.
-   React Router.
-   TanStack Query.
-   React Hook Form.
-   Zod.
-   Lightweight accessible component primitives.

Avoid unnecessary UI libraries and oversized dependencies.

Backend

-   Node.js LTS supported by the chosen dependency versions.
-   TypeScript.
-   Fastify.
-   Zod.
-   OpenAPI.
-   Structured logging.
-   Modular service architecture.

Database

-   PostgreSQL 16 or a compatible supported version.
-   Prisma or Drizzle ORM.
-   SQL migrations.
-   Row-level security where appropriate.
-   pgvector as an optional semantic search extension.

PostgreSQL is the system of record.

Search and analytics index

Use OpenSearch as the primary search and aggregation engine.

Responsibilities:

-   Full-text search.
-   Arabic-aware text analysis.
-   Boolean search.
-   Faceted search.
-   Aggregations.
-   Date histograms.
-   Topic analytics.
-   Keyword frequency.
-   Author and source aggregation.
-   Search result ranking.
-   Drill-down into source records.

PostgreSQL remains the authoritative store. OpenSearch is a derived,
rebuildable index.

Every indexed record must retain its original database ID and
organization scope.

Queues and caching

-   Redis.
-   BullMQ.
-   Background workers.
-   Retry policies.
-   Dead-letter handling.
-   Rate-limit budgets.
-   Job observability.

Object storage

-   MinIO for local development.
-   S3-compatible interface for deployment.

Store:

-   Report PDFs.
-   Evidence cards.
-   Authorized media attachments.
-   Export files.
-   Approved documents.

Realtime

-   WebSocket gateway.
-   Redis Pub/Sub.
-   Authenticated subscriptions.
-   Organization and room scoping.

PDF and evidence rendering

-   Playwright.
-   Server-side HTML templates.
-   Tajawal font embedding.
-   Arabic text shaping verification.

Testing

-   Vitest.
-   Playwright.
-   API integration tests.
-   Database integration tests.
-   Security policy tests.
-   Connector contract tests.

Infrastructure

-   pnpm workspaces.
-   Docker Compose.
-   Dockerfiles.
-   .env.example.
-   CI pipeline.
-   Health checks.
-   Database migrations.
-   Seed scripts.

3.3 Repository structure

athar/ apps/ web/ api/ worker/ mcp/ packages/ core/ database/ search/
planning/ listening/ analytics/ connectors/ ai/ security/ ui-tokens/
reporting/ infra/ docker-compose.yml docker/ docs/ ARCHITECTURE.md
DATA-FLOWS.md SECURITY.md CONNECTOR-MATRIX.md RUNBOOK.md DECISIONS.md
IMPLEMENTATION-STATUS.md COMPLIANCE-MAP.md scripts/ tests/ AGENTS.md
pnpm-workspace.yaml package.json

3.4 Local development services

docker compose up --build

Must start:

-   PostgreSQL.
-   Redis.
-   OpenSearch.
-   MinIO.
-   Mailpit.
-   API.
-   Worker.
-   Web application.

Provide health checks and startup dependencies.

Playwright may run in a dedicated container or as a controlled worker
dependency.

3.5 Environment configuration

Provide .env.example with:

NODE_ENV=development APP_URL=http://localhost:5173
API_URL=http://localhost:3000 DATABASE_URL= REDIS_URL= OPENSEARCH_URL=
OPENSEARCH_USERNAME= OPENSEARCH_PASSWORD= S3_ENDPOINT= S3_REGION=
S3_KEY= S3_SECRET= S3_BUCKET= APP_SECRET= JWT_SECRET= ENCRYPTION_KEY=
KMS_MASTER_KEY= SMTP_HOST= SMTP_PORT= SMTP_USER= SMTP_PASSWORD=
X_CLIENT_ID= X_CLIENT_SECRET= X_BEARER_TOKEN= X_ACCESS_TIER=
INSTAGRAM_APP_ID= INSTAGRAM_APP_SECRET= TIKTOK_CLIENT_KEY=
TIKTOK_CLIENT_SECRET= SNAPCHAT_CLIENT_ID= SNAPCHAT_CLIENT_SECRET=
LINKEDIN_CLIENT_ID= LINKEDIN_CLIENT_SECRET= ANTHROPIC_API_KEY=
OPENAI_API_KEY= OPENAI_COMPAT_BASE_URL= LOCAL_LLM_URL= DEFAULT_LOCALE=ar
DEFAULT_TRACK=standard DEMO_MODE=true FEATURE_CAPTURE_LIVE_PAGE=false

Never commit actual secrets.

Missing credentials must produce an explicit configuration state.

â¸»

4.  ENGINE A --- MEDIA INTELLIGENCE & LISTENING ENGINE

4.1 Core architecture

Build a persistent listening architecture.

The operating principle:

Source Connectors â†’ Ingestion â†’ Validation â†’ Normalization â†’
Deduplication â†’ Enrichment â†’ PostgreSQL â†’ OpenSearch â†’ Analytics â†’
Alerts â†’ Reports

The platform must not depend on making a fresh external API request
every time a user opens a dashboard.

The index is the analytical workspace. External APIs and licensed
providers are data supply channels.

4.2 Listening domain entities

Implement these core entities:

-   Source
-   SourceConnector
-   ConnectorAccount
-   SourceCapability
-   KeywordList
-   KeywordListItem
-   Topic
-   TopicVersion
-   TopicGroup
-   Theme
-   TopicTemplate
-   Blocklist
-   SearchQuery
-   SearchRun
-   IngestionJob
-   RawContent
-   NormalizedContent
-   Author
-   ContentMetricSnapshot
-   SentimentResult
-   EntityMention
-   EvidenceCapture
-   AlertRule
-   Alert
-   AlertEvent
-   MediaCase

All entities must support organization ownership and permissions.

4.3 Topics Engine

A Topic is a reusable, persistent monitoring definition.

Each Topic includes:

-   Arabic and English name.
-   Description.
-   Owner.
-   Organization.
-   Topic Group.
-   Associated entity.
-   Associated campaign or project.
-   Keywords.
-   Keyword Lists.
-   Boolean query.
-   Sources and platforms.
-   Official account filters.
-   Language.
-   Date settings.
-   Exclusion rules.
-   Themes.
-   Priority.
-   Collection schedule.
-   Alert rules.
-   Assigned analysts.
-   Data retention policy.
-   Status.
-   Version history.

Topic lifecycle:

draft â†’ testing â†’ active â†’ paused â†’ archived

Every change must be versioned and audited.

Topic types

1.  Keyword-based.
2.  Account-based.
3.  Domain-based.
4.  Hashtag-based.
5.  Entity-based.
6.  Campaign-based.
7.  Incident-based.
8.  Government organization-based.

Do not create a topic that claims to monitor a source without an active
connector or an explicitly labeled data source.

4.4 Keyword List Management

Support reusable keyword lists.

Examples:

-   Government entity names.
-   Official names and abbreviations.
-   Ministers and spokespersons.
-   Initiatives and programs.
-   Projects.
-   Arabic and English terms.
-   Saudi dialect variants.
-   Hashtags.
-   Common misspellings.
-   Excluded terms.

Features:

-   Create.
-   Edit.
-   Clone.
-   Archive.
-   Import CSV/XLSX.
-   Validate duplicates.
-   Track versions.
-   Show where a list is used.
-   Permission-based sharing.

4.5 Advanced Query Builder

Implement two interfaces.

Basic Query Builder

Three primary sections:

-   ANY OF --- Ø£ÙŠ Ù…Ù†.
-   ALL OF --- ÙƒÙ„.
-   NONE OF --- Ø§Ø³ØªØ¨Ø¹Ø§Ø¯.

Additional controls:

-   Exact phrase.
-   Hashtag.
-   Account.
-   Platform.
-   Language.
-   Domain.
-   Content type.
-   Date range.

Advanced Query Editor

Support an AST-based query language:

-   AND.
-   OR.
-   NOT.
-   Parentheses.
-   Nested expressions.
-   Exact phrase.
-   Field conditions.
-   Proximity operators only where supported.
-   Wildcards only where supported.

Example:

( "Ø§Ø³Ù… Ø§Ù„Ù…Ø´Ø±ÙˆØ¹" OR "Ø§Ù„Ø§Ø³Ù… Ø§Ù„Ù…Ø®ØªØµØ±" OR "#Ù‡Ø§Ø´ØªØ§Ù‚_Ø§Ù„Ù…Ø´Ø±ÙˆØ¹" OR "English
Project Name" ) AND ( "Ø§Ù„ÙˆØ²Ø§Ø±Ø©" OR "Ø§Ù„Ø¬Ù‡Ø© Ø§Ù„Ù…Ø³Ø¤ÙˆÙ„Ø©" OR "Ø§Ù„Ù…ØªØ­Ø¯Ø« Ø§Ù„Ø±Ø³Ù…ÙŠ"
) NOT ( "Ø¥Ø¹Ù„Ø§Ù† ØªØ¬Ø§Ø±ÙŠ" OR "ÙˆØ¸Ø§Ø¦Ù" )

Query Compiler

This is a mandatory core component.

Build:

1.  Query lexer.
2.  Parser.
3.  AST schema.
4.  Syntax validator.
5.  Semantic validator.
6.  Local query compiler.
7.  Provider-specific compiler.
8.  Query preview service.
9.  Unit tests.

The AST is the canonical query representation.

Compile the same AST into:

-   OpenSearch query DSL.
-   SQL filters when required.
-   Provider-specific API queries.

Never assume that an operator supported by the local search engine is
supported by an external provider.

Show the analyst:

-   Query interpretation.
-   Validity status.
-   Unsupported conditions.
-   Provider-specific compiled query.
-   Local-only filters.
-   Available sources.
-   Estimated data availability when the provider supports estimation.
-   Sample results.

Do not promise that a query will retrieve all public content.

4.6 Arabic search and normalization

Build an Arabic normalization pipeline.

Support:

-   Diacritics removal.
-   Tatweel removal.
-   Alef variants.
-   Ya and Alef Maqsura handling.
-   Search-time Ta Marbuta normalization options.
-   Hashtag normalization.
-   Arabic/English mixed text.
-   Unicode normalization.
-   Common spelling variants.
-   Optional clitic expansion.
-   Dialect and synonym expansion through controlled dictionaries.

Preserve the original text.

Store normalized text separately.

Do not destructively rewrite the original content.

Use search-time and index-time analysis deliberately and test its effect
on precision and recall.

4.7 Quick Search and Research Workspace

Quick Search is a temporary research workspace.

Search by:

-   Text.
-   Phrase.
-   Hashtag.
-   Account.
-   URL.
-   Platform.
-   Topic.
-   Entity.
-   Time.
-   Language.

Functions:

-   Search available indexed content.
-   Apply filters.
-   Inspect matching records.
-   Save a search.
-   Export permitted results.
-   Compare search runs.
-   Convert a search into a persistent Topic.

Clearly distinguish:

-   Search over existing archive.
-   New external data request.
-   Continuous monitoring.

4.8 Ingestion Engine

Build a robust asynchronous ingestion pipeline.

For each connector:

1.  Validate credentials.
2.  Check capabilities.
3.  Create a collection job.
4.  Apply provider-specific query compilation.
5.  Enforce rate budgets.
6.  Fetch permitted records.
7.  Validate source payload.
8.  Store raw payload where retention and terms permit.
9.  Normalize record.
10. Deduplicate.
11. Persist.
12. Index in OpenSearch.
13. Trigger enrichment.
14. Update connector health.
15. Record ingestion metrics.

Use:

-   Idempotent ingestion.
-   Provider-specific rate limits.
-   Exponential backoff.
-   Retry limits.
-   Dead-letter queues.
-   Job cancellation.
-   Checkpoints.
-   since_id or provider cursors where supported.
-   Per-topic ingestion status.

Track:

-   Last successful run.
-   Last error.
-   Collection lag.
-   Records received.
-   Records rejected.
-   Duplicate count.
-   Quota usage when known.
-   Connector availability.

The UI must show the source and collection status.

4.9 Source Connector Framework

Use a capability-driven interface:

interface SourceConnector { id: string; capabilities: {
publicKeywordSearch: boolean; publicHashtagSearch: boolean;
accountTimeline: boolean; publicMetrics: boolean; ownedAccountInsights:
boolean; streaming: boolean; historicalDepth: \| { type: "days"; value:
number } \| { type: "archive" } \| { type: "unknown" }; };
authenticate(): Promise`<AuthResult>`{=html}; healthCheck():
Promise`<HealthResult>`{=html}; search(request: SearchRequest):
Promise`<SearchResult>`{=html}; getAccount?(request: AccountRequest):
Promise`<AccountResult>`{=html}; getMetrics?(request: MetricsRequest):
Promise`<MetricsResult>`{=html}; }

Implement adapters for:

-   X.  
-   Instagram.
-   TikTok.
-   Snapchat.
-   LinkedIn.
-   RSS/Atom.
-   Licensed news providers.
-   Licensed social listening vendors.
-   CSV import.
-   Synthetic demo provider.

The actual implementation must follow current official documentation and
the permissions granted to the application.

Critical source restrictions

Do not assume that standard APIs offer unrestricted public search.

In particular:

-   Instagram capabilities depend on authorized accounts, permissions,
    and app review.
-   TikTok research and business capabilities are distinct.
-   Snapchat access is permission-dependent.
-   LinkedIn access is restricted and permission-dependent.
-   X access and historical search depth depend on the current API tier
    and commercial terms.
-   News and media coverage may require licensed providers.

For every source, document:

-   Official documentation URL.
-   Authentication.
-   Available endpoints.
-   Permissions.
-   Rate limits.
-   Historical depth.
-   Data fields.
-   Pricing or tier dependency when known.
-   Data retention restrictions.
-   Unavailable capabilities.

No unauthorized scraping, session hijacking, credential sharing, or
rate-limit evasion.

If a connector is not configured, show:

"ÙŠØªØ·Ù„Ø¨ Ø¥Ø¹Ø¯Ø§Ø¯ Ù…ØµØ¯Ø± Ø§Ù„Ø¨ÙŠØ§Ù†Ø§Øª"

Do not substitute mock records and label them as live.

4.10 Content normalization and unified data model

Normalize content into a common schema:

interface MediaRecord { id: string; orgId: string; sourceId: string;
providerRecordId: string; platform: string; contentType: string;
author?: { id?: string; displayName?: string; handle?: string;
profileUrl?: string; }; text?: string; normalizedText?: string;
permalink?: string; publishedAt?: string; collectedAt: string;
language?: string; metrics?: { likes?: number; comments?: number;
shares?: number; quotes?: number; views?: number; impressions?: number;
reach?: number; }; media?: MediaAsset\[\]; isDemo: boolean;
rawPayloadReference?: string; }

Store unavailable metrics as null, not zero.

Store the source and timestamp for every metric.

Keep raw provider payloads subject to the source's legal and contractual
retention requirements.

4.11 Enrichment pipeline

After ingestion, process:

-   Language detection.
-   Arabic normalization.
-   Sentiment.
-   Emotion.
-   Named entity recognition.
-   Organization and project identification.
-   Topic classification.
-   Theme classification.
-   Duplicate and repost clustering.
-   Spam-likelihood heuristics.
-   Content type classification.

Sentiment labels:

-   Positive.
-   Negative.
-   Neutral.
-   Mixed.
-   Unclassified.

Every classification must include:

-   Label.
-   Confidence.
-   Model/provider.
-   Processing time.
-   Version.
-   Rationale where available.

Low-confidence results go to a human review queue.

Do not present sentiment analysis as objective truth.

Human corrections must be stored as labeled examples.

4.12 Media analytics

Implement:

-   Mention volume.
-   Volume trends.
-   Sentiment distribution.
-   Topic comparison.
-   Theme comparison.
-   Top keywords.
-   Top hashtags.
-   Top available authors.
-   Platform distribution.
-   Content type distribution.
-   Engagement totals.
-   Engagement rate only when a valid denominator exists.
-   Share of voice only when the comparison scope is clearly defined.
-   Unique authors where author identifiers are available.
-   Emerging terms.
-   Discussion clusters.
-   Campaign-linked coverage.

Metrics rules:

1.  Never fabricate reach or impressions.
2.  Never treat missing values as zero.
3.  Do not calculate engagement rate without valid impressions.
4.  Do not compare incompatible metrics across providers without
    qualification.
5.  Label estimates as "ØªÙ‚Ø¯ÙŠØ±ÙŠ" and document the estimation method.
6.  Distinguish observed metrics from calculated indicators.
7.  Every chart must drill down to the underlying records.

4.13 Themes and Topic Groups

Themes

A Theme is an analytical lens applied to already indexed content.

Example: A transport project may have themes:

-   Service quality.
-   Delays.
-   Safety.
-   Pricing.
-   Beneficiary experience.
-   Official announcements.
-   Complaints.
-   Rumors and claims.

Allow multiple themes per record.

Support human corrections and confidence indicators.

Topic Groups

Examples:

-   Ministry monitoring.
-   Government initiatives.
-   Infrastructure projects.
-   Public services.
-   Institutional campaigns.
-   Emerging incidents.

Support group-level permissions and dashboards.

4.14 Listening dashboards and widgets

Create a configurable dashboard builder.

Widgets:

-   KPI cards.
-   Mention trends.
-   Volume bars.
-   Sentiment distribution.
-   Top keywords.
-   Top hashtags.
-   Top posts.
-   Top accounts.
-   Platform distribution.
-   Theme comparison.
-   Topic comparison.
-   Time heatmap.
-   Emerging topics.
-   Content clusters.
-   Campaign coverage.
-   Alert timeline.
-   Source health.

Every widget supports:

-   Time range.
-   Topic filter.
-   Theme filter.
-   Platform filter.
-   Entity filter.
-   Sentiment filter.
-   Language filter.
-   Saved configuration.
-   Drill-down.

Use OpenSearch aggregations for analytics.

Provide accessible table fallbacks.

â¸»

5.  ENGINE B --- INSTITUTIONAL COMMUNICATION PLANNING ENGINE

This engine is a central product capability, not an optional
task-management feature.

It must help communication professionals move from organizational goals
to measurable communication execution.

5.1 Planning lifecycle

Implement the following workflow:

Institutional Context â†’ Situation Analysis â†’ Objectives â†’ Audience â†’
Strategy â†’ Messages â†’ Channels â†’ Campaigns â†’ Content Calendar â†’
Execution â†’ Measurement â†’ Evaluation

The system must guide users through each stage.

Each planning stage should have:

-   Owner.
-   Status.
-   Version.
-   Approval workflow.
-   Supporting documents.
-   Linked evidence.
-   Audit history.

5.2 Institutional context and objectives

Allow an organization to define:

-   Organization name.
-   Sector.
-   Mandate.
-   Strategic priorities.
-   Institutional objectives.
-   Key services.
-   Target beneficiaries.
-   Stakeholders.
-   Brand and communication guidelines.
-   Communication risks.
-   Approved terminology.
-   Strategic initiatives.

Create a hierarchical objective structure:

Institutional Goal â†’ Communication Objective â†’ Campaign Objective â†’ KPI

Each lower-level objective must be traceable to a higher-level
objective.

Do not allow an objective to be marked strategically aligned without a
defined relationship.

5.3 Situation analysis

Build a communication situation-analysis workspace.

Inputs:

-   Internal documents.
-   Approved reports.
-   Media monitoring results.
-   Historical campaigns.
-   Public sentiment.
-   Stakeholder feedback.
-   Available performance data.
-   Environmental developments.

Analysis tools:

-   SWOT.
-   PESTLE.
-   Stakeholder analysis.
-   Issue analysis.
-   Media landscape analysis.
-   Risk and opportunity assessment.
-   Baseline measurement.

AI can draft an analysis, but must identify:

-   Evidence used.
-   Missing evidence.
-   Assumptions.
-   Confidence.
-   Recommendations requiring human validation.

Do not let the AI invent institutional facts.

5.4 Audience and stakeholder intelligence

Create reusable audience profiles and stakeholder groups.

Fields:

-   Audience name.
-   Description.
-   Stakeholder type.
-   Needs.
-   Interests.
-   Communication barriers.
-   Preferred channels, when evidenced.
-   Desired behavior.
-   Key concerns.
-   Related objectives.
-   Data source.
-   Last reviewed date.

Examples of stakeholder categories:

-   Beneficiaries.
-   Employees.
-   Media professionals.
-   Government entities.
-   Private-sector partners.
-   Community organizations.
-   Business owners.
-   Strategic partners.

Do not create sensitive personal profiles or infer protected attributes.

Use aggregated and lawful audience information.

5.5 Communication strategy builder

Create a structured strategy builder.

A strategy includes:

1.  Background.
2.  Situation analysis.
3.  Strategic rationale.
4.  Communication challenge.
5.  Strategic objectives.
6.  Target audiences.
7.  Positioning.
8.  Key messages.
9.  Supporting evidence.
10. Communication channels.
11. Communication approach.
12. Risks and mitigations.
13. Implementation phases.
14. KPIs.
15. Evaluation methodology.

Support:

-   Strategy templates.
-   Version history.
-   Collaborative editing.
-   Review comments.
-   Approval workflow.
-   PDF export.

5.6 SMART objectives and KPI framework

Implement objective validation.

Objectives should be:

-   Specific.
-   Measurable.
-   Achievable.
-   Relevant.
-   Time-bound.

For every objective, define:

-   Baseline.
-   Target.
-   Measurement method.
-   Data source.
-   Reporting frequency.
-   Owner.
-   Start date.
-   End date.
-   Status.

Build a KPI hierarchy.

Output indicators

What was produced?

Examples:

-   Number of publications.
-   Number of events.
-   Number of published assets.
-   Number of participating entities.

Outtake indicators

What did audiences understand or perceive?

Examples:

-   Message recall.
-   Awareness.
-   Comprehension.
-   Sentiment indicators.
-   Engagement quality.

Outcome indicators

What changed?

Examples:

-   Beneficiary behavior.
-   Service awareness.
-   Participation.
-   Adoption.
-   Trust-related survey indicators where valid data exists.

Operational indicators

How efficiently was the work delivered?

Examples:

-   On-time completion.
-   Approval turnaround.
-   Budget utilization.
-   Content production cycle time.

Clearly distinguish output, outtake, and outcome measurements.

Do not claim that social engagement alone proves behavior change or
institutional impact.

5.7 Communication plan builder

Create a professional communication plan with:

-   Plan name.
-   Parent strategy.
-   Organization.
-   Objectives.
-   Audiences.
-   Key messages.
-   Channels.
-   Initiatives.
-   Activities.
-   Timeline.
-   Responsibilities.
-   Resources.
-   Risks.
-   KPIs.
-   Approval status.

Views:

-   Strategic overview.
-   Table view.
-   Timeline.
-   Gantt-style view.
-   Calendar.
-   Kanban.

Support:

-   Draft.
-   Review.
-   Approved.
-   Active.
-   Completed.
-   Archived.

5.8 Message architecture

Build a message management module.

Each message contains:

-   Core message.
-   Supporting messages.
-   Evidence.
-   Audience.
-   Objective.
-   Tone.
-   Approved terminology.
-   Prohibited or sensitive wording.
-   Call to action.
-   Language.
-   Approval status.

Support message consistency across:

-   Social posts.
-   Press releases.
-   Speeches.
-   FAQs.
-   Campaign content.
-   Website announcements.
-   Internal communication.

Allow approved message libraries.

The AI assistant must use the organization's approved message library
when drafting.

5.9 Channel strategy

Create a channel-planning framework.

Supported channels may include:

-   X.  
-   Instagram.
-   TikTok.
-   Snapchat.
-   LinkedIn.
-   YouTube.
-   Websites.
-   Email.
-   SMS.
-   Press releases.
-   Traditional media.
-   Events.
-   Internal communication.

For each channel define:

-   Strategic role.
-   Audience.
-   Content format.
-   Publishing frequency.
-   Message type.
-   Objective.
-   KPI.
-   Available integration.
-   Approval requirements.

The system must not assume that all channels have identical audiences or
content behavior.

Platform-specific recommendations must be based on supplied data,
documented assumptions, or explicitly labeled professional guidance.

5.10 Campaign Planning Engine

A campaign must be created from a defined communication objective.

Campaign fields:

-   Campaign name.
-   Description.
-   Parent strategy.
-   Parent plan.
-   Objective.
-   Target audiences.
-   Key messages.
-   Start and end dates.
-   Participating organizations.
-   Channels.
-   Hashtags.
-   Content themes.
-   Campaign owner.
-   Budget, if applicable.
-   KPI targets.
-   Approval status.
-   Monitoring Topics.
-   Risk assessment.

Campaign workflow:

Draft â†’ Planning â†’ Review â†’ Approved â†’ Active â†’ Evaluation â†’ Completed

The campaign creation wizard should generate:

-   Campaign brief.
-   Initial KPI framework.
-   Recommended channel mix.
-   Content pillars.
-   Draft timeline.
-   Monitoring Topics.
-   Evaluation plan.

AI-generated suggestions must be editable and require human approval.

5.11 Content calendar and editorial workflow

Build a centralized editorial calendar.

Each content item includes:

-   Title.
-   Content objective.
-   Campaign.
-   Channel.
-   Format.
-   Audience.
-   Message.
-   Caption or draft.
-   Creative asset.
-   Hashtags.
-   Planned publication time.
-   Owner.
-   Reviewer.
-   Approval status.
-   Actual publication URL.
-   Performance record.

Statuses:

Idea â†’ Draft â†’ Review â†’ Approved â†’ Scheduled â†’ Published â†’ Evaluated

Calendar views:

-   Month.
-   Week.
-   Day.
-   Campaign.
-   Channel.
-   Owner.

Support:

-   Drag-and-drop scheduling.
-   Conflict warnings.
-   Duplicate content detection.
-   Content templates.
-   Approval history.
-   Attachments.
-   Export.

Publishing integrations must remain disabled until authorized platform
publishing access exists.

The prototype may manage editorial scheduling without automatically
publishing content.

5.12 Project and task management

Every communication plan and campaign can generate projects and tasks.

Task fields:

-   Name.
-   Description.
-   Parent project.
-   Campaign.
-   Owner.
-   Assignee.
-   Priority.
-   Status.
-   Due date.
-   Dependencies.
-   Attachments.
-   Comments.
-   Approval requirements.

Views:

-   Kanban.
-   Table.
-   Timeline.
-   Calendar.
-   My Tasks.

Support notifications and overdue indicators.

5.13 Budget and resource tracking

Build optional budget tracking.

Fields:

-   Planned budget.
-   Approved budget.
-   Actual expenditure.
-   Resource type.
-   Supplier.
-   Activity.
-   Campaign.
-   Cost center.
-   Approval status.

Provide:

-   Budget utilization.
-   Planned versus actual.
-   Cost per activity.
-   Cost per measurable outcome only when the required data exists.

Do not require financial integration for the initial prototype.

5.14 Campaign measurement and evaluation

The evaluation engine must compare:

-   Planned objectives.
-   KPI targets.
-   Actual outputs.
-   Available media metrics.
-   Sentiment and discussion indicators.
-   Audience feedback.
-   Project completion.
-   Budget utilization.

Create:

-   Campaign performance dashboard.
-   KPI status.
-   Planned versus actual.
-   Channel contribution.
-   Content performance.
-   Timeline.
-   Lessons learned.
-   Final evaluation report.

Support qualitative and quantitative evaluation.

Clearly label missing data.

5.15 Planning intelligence recommendations

Build a recommendation engine that uses monitoring data to inform
planning.

Examples:

-   Negative discussion around a service may suggest reviewing the
    relevant communication messages.
-   A growing discussion topic may suggest creating a new communication
    activity.
-   A campaign with low available engagement may suggest reviewing
    channel and content strategy.
-   A repeated question may suggest producing an FAQ or explanatory
    content.
-   A detected issue may suggest an internal communication review or an
    approved response plan.

Every recommendation must include:

-   Triggering evidence.
-   Linked records or query IDs.
-   Reasoning.
-   Confidence.
-   Suggested action.
-   Responsible team.
-   Approval status.

Never automatically publish or distribute an external response.

â¸»

6.  THE INTEGRATION LAYER --- CONNECTING BOTH ENGINES

This is one of the most important architectural requirements.

Create a shared operational relationship between planning and
monitoring.

6.1 Core relationships

-   Institutional objective â†” Communication plan.
-   Communication plan â†” Campaign.
-   Campaign â†” Content calendar.
-   Campaign â†” Monitoring Topics.
-   Monitoring Topic â†” Theme.
-   Monitoring Topic â†” Dashboard.
-   Alert â†” Media case.
-   Media case â†” Campaign or communication plan.
-   Monitoring insight â†” Planning recommendation.
-   KPI â†” Metric definition and data source.
-   Report â†” Query, plan, campaign, and evaluation.

6.2 Unified intelligence workflow

Example:

1.  An analyst creates a Topic to monitor a public service.
2.  The listening engine collects available records.
3.  Analytics detects a change in discussion volume.
4.  The alert engine creates a review item.
5.  A communication officer reviews the evidence.
6.  The officer creates a communication case.
7.  The planning engine suggests a review of messages or a communication
    activity.
8.  A manager approves a campaign or corrective action.
9.  The campaign generates a content calendar and monitoring Topics.
10. The platform tracks execution and available outcomes.
11. An executive report compares the original issue, actions taken, and
    observed results.

The system must preserve this relationship through database IDs and
audit history.

6.3 Unified workspace

Create a unified project workspace with:

-   Project overview.
-   Strategic objective.
-   Campaign plan.
-   Tasks.
-   Content calendar.
-   Monitoring Topics.
-   Media feed.
-   Alerts.
-   Evidence.
-   KPI progress.
-   Reports.
-   Decisions and approvals.

A user should be able to understand the relationship between planning
and actual public discussion without moving between disconnected
systems.

â¸»

7.  EARLY WARNING, ISSUE AND CRISIS MANAGEMENT

7.1 Alert families

Implement:

Volumetric alerts

-   Mention count.
-   Percentage change.
-   Sudden increase.
-   Unusual decrease.
-   Configurable time windows.

Sentiment alerts

-   Increase in negative mentions.
-   Significant sentiment shift.
-   Concentration of negative discussion around a Theme.

Emerging-topic alerts

-   New keyword clusters.
-   New phrases.
-   Emerging hashtags.
-   Unusual source activity.

Engagement alerts

-   High engagement on a monitored record, only where source metrics are
    available.
-   Sudden changes in engagement.

Connector alerts

-   Failed ingestion.
-   Expired authorization.
-   Rate-limit exhaustion.
-   Delayed collection.

7.2 Anomaly detection

Implement a baseline-based detector using:

-   EWMA.
-   Seasonal median.
-   Median Absolute Deviation.
-   Configurable comparison windows.

Each alert must explain:

-   Observed value.
-   Baseline.
-   Difference.
-   Threshold.
-   Time window.
-   Source coverage.
-   Trigger reason.

Do not classify a statistical anomaly as a confirmed crisis.

Human review is mandatory.

7.3 Media case lifecycle

New â†’ Acknowledged â†’ Investigating â†’ Response Planning â†’ Monitoring â†’
Mitigated â†’ Closed

Case details:

-   Title.
-   Description.
-   Severity.
-   Related Topics.
-   Evidence.
-   Responsible owner.
-   Assigned team.
-   Timeline.
-   Tasks.
-   Decisions.
-   Response plan.
-   Internal notes.
-   Resolution.

7.4 Response planning

Allow the team to prepare:

-   Initial holding statement.
-   Frequently asked questions.
-   Approved key messages.
-   Internal briefing.
-   Media response plan.
-   Stakeholder notification plan.

All external communications require human approval.

â¸»

8.  GOVERNMENT ENTITY AND ACCOUNT DIRECTORY

Create a reusable institutional directory.

Entity types:

-   Ministry.
-   Regional emirate.
-   Government authority.
-   Government center.
-   Government initiative.
-   Government program.
-   Public institution.
-   Government or semi-government company.
-   Military or security organization.
-   Nonprofit organization.
-   Private-sector organization when relevant.

Entity fields:

-   Arabic name.
-   English name.
-   Entity type.
-   Parent organization.
-   Sector.
-   Region.
-   Official website.
-   Official account handles.
-   Platform.
-   Verification evidence.
-   Verification status.
-   Last review date.
-   Responsible owner.

Support:

-   CSV/XLSX import.
-   Duplicate detection.
-   Manual review.
-   Custom lists.
-   Platform account mapping.
-   Entity-based monitoring.
-   Historical changes.

Do not invent official accounts.

Demo accounts must be visibly labeled.

â¸»

9.  ANALYTICS AND EXECUTIVE INTELLIGENCE

Create separate analytical views for:

1.  Media monitoring.
2.  Institutional communication planning.
3.  Campaign performance.
4.  Operational execution.
5.  Early warning.
6.  Executive performance.

9.1 Executive dashboard

Show:

-   Active plans.
-   Active campaigns.
-   Pending approvals.
-   Completed projects.
-   Task completion rate.
-   Monitoring coverage.
-   Mention volume.
-   Sentiment distribution.
-   Active alerts.
-   Campaign KPI status.
-   Connector health.

Every KPI must have a definition and a traceable source.

9.2 Analytics definitions

Create a metric dictionary.

Each metric must define:

-   Name.
-   Description.
-   Formula.
-   Unit.
-   Source.
-   Aggregation method.
-   Limitations.
-   Last calculation time.

Do not allow two widgets to use the same metric name with different
formulas without clearly distinguishing them.

9.3 Comparison

Support:

-   Period over period.
-   Campaign over campaign.
-   Topic over topic.
-   Platform over platform.
-   Planned versus actual.
-   Target versus achieved.

Comparison must use compatible date windows and metric definitions.

â¸»

10. AI LAYER --- Ø°ÙƒØ§Ø¡ Ø§Ù„Ø¥Ø¹Ù„Ø§Ù…

10.1 AI provider architecture

Implement a replaceable provider abstraction.

interface LLMProvider { id: string; supportsJsonSchema: boolean;
complete(request: { system: string; messages: Message\[\]; schema?:
unknown; temperature?: number; }): Promise`<LLMResult>`{=html}; }

Provider options:

-   Anthropic.
-   OpenAI-compatible APIs.
-   Local Ollama/vLLM.
-   Authorized national AI gateways.

Do not invent API endpoints or claim integrations are operational
without official documentation and credentials.

10.2 AI agents

Build the following agents:

Monitoring Analyst

-   Explains media trends.
-   Summarizes topics.
-   Identifies emerging discussion themes.
-   Answers questions using stored records.
-   Provides citations to record IDs.

Strategic Communication Planner

-   Helps draft strategies.
-   Suggests SMART objectives.
-   Structures plans.
-   Identifies missing planning elements.
-   Suggests measurement methods.

Campaign Planner

-   Drafts campaign briefs.
-   Suggests content pillars.
-   Proposes channel approaches.
-   Builds draft timelines.
-   Suggests KPI structures.

Content Assistant

-   Drafts Arabic and English content.
-   Uses approved institutional terminology.
-   Adapts content format to the selected channel.
-   Maintains the selected tone.
-   Produces alternative drafts.

Early Warning Analyst

-   Explains alerts.
-   Summarizes evidence.
-   Suggests response options.
-   Distinguishes facts from unverified claims.

Executive Report Composer

-   Generates reports from stored data.
-   Produces executive summaries.
-   Explains performance gaps.
-   References query IDs and KPI definitions.

10.3 AI governance

Every agent must:

-   Use authorized tools.
-   Respect organization scope.
-   Respect role permissions.
-   Validate structured output.
-   Cite supporting records.
-   Identify uncertainty.
-   Avoid fabricated figures.
-   Keep an audit trail.

AI outputs are drafts or recommendations.

No autonomous external publishing, messaging, or irreversible action.

Require explicit human approval.

â¸»

11. REPORTING AND DOCUMENT GENERATION

Create a professional reporting engine.

Report types:

-   Executive summary.
-   Media monitoring report.
-   Strategic communication plan.
-   Campaign brief.
-   Campaign performance report.
-   Issue and crisis report.
-   Project status report.
-   Monthly institutional communication report.
-   Custom report.

11.1 Report components

-   Cover page.
-   Classification label.
-   Executive summary.
-   Scope and methodology.
-   Objectives.
-   Key indicators.
-   Media trends.
-   Sentiment.
-   Key topics.
-   Campaign progress.
-   Evidence cards.
-   Findings.
-   Recommendations.
-   Limitations.
-   Appendices.

11.2 Export

Support:

-   PDF.
-   CSV.
-   JSON where appropriate.
-   Print-ready A4.
-   Arabic and English.
-   Page numbers.
-   Tajawal font embedding.
-   Organization logo.
-   Report versioning.

Every number must trace to a stored metric, query, or calculation.

AI-generated recommendations must be marked as recommendations.

â¸»

12. ROOMS, INTERNAL COLLABORATION AND MESSAGING

12.1 Media operations rooms

A room can be associated with:

-   Campaign.
-   Project.
-   Issue.
-   Crisis case.

Features:

-   Shared dashboard.
-   Alert feed.
-   Task board.
-   Decision log.
-   Timeline.
-   Shared files.
-   Room members.
-   Internal comments.
-   Realtime updates.

Guest access must be:

-   Scoped.
-   Time-limited.
-   Approved.
-   Revocable.
-   Audited.

12.2 Internal messaging

For the MVP, implement secure authenticated internal messaging first.

If end-to-end encryption is implemented, use a reviewed cryptographic
design and clearly document its limitations.

Do not claim Signal-level security or forward secrecy unless the
implementation genuinely provides those properties.

Do not invent cryptographic protocols.

â¸»

13. SECURITY, PRIVACY AND GOVERNANCE

Security must be enforced in the backend, not just in the interface.

13.1 Authentication

Implement:

-   Secure login.
-   Password hashing with Argon2id.
-   MFA using TOTP.
-   Session management.
-   Secure cookies.
-   Session revocation.
-   Password reset flow.
-   Login rate limiting.

Provide an OIDC/SSO integration boundary.

13.2 Authorization

Roles:

-   super_admin
-   org_admin
-   analyst
-   planning_manager
-   campaign_manager
-   comms_officer
-   reviewer
-   viewer
-   guest

Use RBAC plus attribute-based access controls.

Enforce:

-   Organization scope.
-   Track.
-   Resource ownership.
-   Module permissions.
-   Sensitive operation grants.
-   Export permissions.

13.3 Tenant isolation

All tenant-owned records must be scoped by org_id.

Test:

-   Cross-tenant reads.
-   Cross-tenant writes.
-   Search isolation.
-   Export isolation.
-   WebSocket isolation.
-   AI tool isolation.

OpenSearch queries must always include organization scope.

13.4 Audit

Use append-only audit events.

Record:

-   User.
-   Organization.
-   Action.
-   Resource.
-   Timestamp.
-   IP/device metadata where appropriate.
-   Before/after references.
-   Approval information.
-   Export activity.

Hash chaining may be used as a tamper-evidence mechanism, but do not
claim it makes the log impossible to alter.

13.5 Data protection

Implement:

-   Encryption in transit.
-   Encryption at rest.
-   Secret management.
-   Key rotation readiness.
-   Data classification.
-   Retention policies.
-   Secure deletion workflows.
-   Backup and recovery.
-   Access logging.
-   Minimal collection.
-   Purpose limitation.

Prepare a draft mapping to Saudi PDPL and applicable NCA controls for
legal and security review.

Do not claim regulatory compliance or certification without an
independent assessment.

13.6 Sensitive capabilities

Sensitive capabilities must be configurable and disabled by default
until authorized.

Examples:

-   Person-level monitoring beyond official public roles.
-   Geographic analysis.
-   Network mapping.
-   Bulk raw data exports.
-   Extended retention.

Require:

-   Legitimate purpose.
-   Named requester.
-   Scope.
-   Approver.
-   Expiry.
-   Audit event.

No covert profiling or unauthorized data combination.

â¸»

14. DATA MODEL

Create normalized relational models with migrations.

Minimum domains:

Identity and organizations

organizations, users, memberships, roles, permissions, sessions, tracks

Planning

institutional_profiles, strategic_goals, communication_objectives,
stakeholder_groups, audience_profiles, situation_analyses, strategies,
communication_plans, message_libraries, messages, channel_strategies,
campaigns, campaign_participants, campaign_kpis, content_items,
content_assets, content_approvals, editorial_calendar, projects, tasks,
task_dependencies, budgets, resource_allocations

Listening

sources, connectors, connector_accounts, connector_health,
keyword_lists, keyword_list_items, topic_groups, topics, topic_versions,
themes, topic_templates, blocklists, search_runs, raw_content,
media_records, authors, metric_snapshots, sentiment_results,
entity_mentions, evidence_captures

Analytics and alerts

metric_definitions, metric_results, dashboards, widgets, saved_filters,
alert_rules, alerts, alert_events, media_cases, case_events,
recommendations

Collaboration

rooms, room_members, room_events, messages, attachments, approvals,
comments

Reporting and AI

reports, report_versions, report_sources, llm_calls, ai_agent_runs,
ai_evaluations

Governance

audit_log, access_requests, access_grants, retention_policies,
data_export_jobs

Use explicit foreign keys and indexes.

Do not create duplicate or conflicting entity definitions.

Use database constraints for critical invariants.

All tenant-owned records must be scoped to an organization.

Do not make every table blindly share the same columns if the domain
does not require it; define the ownership and retention model
deliberately.

â¸»

15. API DESIGN

Use OpenAPI-first design.

Base path:

/api/v1

Group endpoints by domain:

/auth /organizations /users /permissions /institutional-profile
/strategic-goals /objectives /stakeholders /situation-analysis
/strategies /communication-plans /message-library /channel-strategies
/campaigns /campaign-kpis /content /editorial-calendar /projects /tasks
/sources /connectors /connector-health /topics /topic-groups
/keyword-lists /themes /blocklists /query-builder /search /search-runs
/media-records /evidence /dashboards /widgets /metrics /alerts
/media-cases /recommendations /reports /rooms /messages /ai/agents
/admin /audit /health

Requirements:

-   Pagination.
-   Filtering.
-   Sorting.
-   Validation.
-   Consistent errors.
-   Idempotency keys on appropriate mutations.
-   Rate limiting.
-   Authentication.
-   Authorization.
-   Audit logging.

Generate API documentation.

â¸»

16. FRONTEND EXPERIENCE

16.1 Main landing page

Create a professional institutional landing page.

Hero:

-   Approved emblem and logo.
-   Institutional message.
-   Platform description.
-   Clear call to action.
-   Geometric visual language.
-   Approved colors.

If retaining the hero slider:

-   Two-second advance.
-   Pause/play.
-   Pause on hover/focus.
-   Reduced-motion support.
-   Previous/next controls.
-   Accessible labels.

The public page must not expose internal organizational data.

16.2 Dashboard overview

Provide a high-quality executive dashboard with:

-   Operational KPIs.
-   Listening indicators.
-   Campaign performance.
-   Planning progress.
-   Alerts.
-   Pending approvals.
-   Recent activity.

Use actual API data for authenticated users.

Demo data must carry a visible "Ø¨ÙŠØ§Ù†Ø§Øª ØªØ¬Ø±ÙŠØ¨ÙŠØ©" label.

16.3 Listening workspace

Use a professional analyst workspace:

-   Search and query builder.
-   Topic selector.
-   Source filters.
-   Time filters.
-   Result list.
-   Analytics side panel.
-   Record details.
-   Evidence.
-   Related topics.
-   Add to report.
-   Link to campaign.
-   Create case.

16.4 Planning workspace

Provide guided workflows:

-   Strategy builder.
-   Objective hierarchy.
-   Stakeholder workspace.
-   Communication plan.
-   Campaign builder.
-   Content calendar.
-   Task management.
-   KPI evaluation.

16.5 Shared workspace

Provide a unified project view connecting:

-   Objectives.
-   Plans.
-   Campaigns.
-   Content.
-   Monitoring.
-   Alerts.
-   Tasks.
-   Reports.

â¸»

17. DEMO MODE AND SEED DATA

Create a complete synthetic demo environment.

pnpm seed:demo

Seed:

-   One standard organization.
-   One security-track demo organization.
-   Demo users for each role.
-   Institutional profile.
-   Strategic objectives.
-   One communication strategy.
-   One communication plan.
-   Two campaigns.
-   Sample content calendar.
-   Demo tasks.
-   Demo topics.
-   Demo keyword lists.
-   Demo entities.
-   Demo media records.
-   Demo metrics.
-   Demo alerts.
-   Demo reports.

Every synthetic record must have:

is_demo = true

Display:

"Ø¨ÙŠØ§Ù†Ø§Øª ØªØ¬Ø±ÙŠØ¨ÙŠØ© --- Ù„Ø§ ØªÙ…Ø«Ù„ Ø±ØµØ¯Ø§Ù‹ Ù…Ø¨Ø§Ø´Ø±Ø§Ù‹"

Demo records must be isolated from live ingestion.

Never mix demo and live analytics without a clearly visible filter and
disclosure.

Provide a demo reset command.

â¸»

18. EXECUTION PLAN --- PHASED DELIVERY

The agent must execute the phases in order.

At the end of each phase:

1.  Run tests.
2.  Run the application.
3.  Verify acceptance criteria.
4.  Update implementation status.
5.  Document blockers.
6.  Report what works and what does not.
7.  Continue unless a critical architectural blocker exists.

Phase 0 --- Repository inspection and architecture

Deliver:

-   Repository inspection.
-   Architecture decisions.
-   Module boundaries.
-   Environment setup.
-   Initial documentation.
-   Risk register.

Acceptance:

-   Existing assets identified.
-   Brand files located.
-   Architecture documented.
-   Build plan recorded.

Phase 1 --- Technical foundation

Build:

-   Monorepo.
-   Frontend.
-   Backend.
-   Database.
-   Redis.
-   OpenSearch.
-   MinIO.
-   Docker Compose.
-   Tajawal.
-   RTL/LTR.
-   i18n.
-   Authentication.
-   RBAC.
-   Organization isolation.
-   Audit foundation.

Acceptance:

-   docker compose up --build works.
-   Migrations run.
-   Login works.
-   User permissions are enforced by the API.
-   Demo seeding works.
-   Search and database health checks pass.

Phase 2 --- Product shell and brand implementation

Build:

-   Public portal.
-   About page.
-   Five-item navigation.
-   Dashboard shell.
-   Sidebar.
-   Brand guide.
-   Language switching.
-   Track theme.
-   Responsive layouts.

Acceptance:

-   Approved identity is preserved.
-   All navigation works.
-   RTL/LTR switching works.
-   No dead controls.
-   Responsive layouts pass tests.

Phase 3 --- Listening engine foundation

Build:

-   Source connector contract.
-   Demo connector.
-   RSS connector.
-   PostgreSQL media model.
-   OpenSearch index.
-   Arabic normalization.
-   Query AST.
-   Query parser.
-   Query compiler.
-   Basic and advanced query builder.
-   Quick Search.
-   Search history.
-   Topic management.
-   Keyword Lists.
-   Topic Groups.
-   Themes.
-   Blocklists.

Acceptance:

-   Query tests pass.
-   Arabic fixtures pass.
-   Search works against indexed records.
-   Filters return correct results.
-   Topic versions are recorded.
-   Demo/live data separation works.

Phase 4 --- Ingestion and source integration

Build:

-   BullMQ ingestion.
-   Connector health.
-   Rate budgets.
-   Retry and backoff.
-   Deduplication.
-   Source capability display.
-   CSV import.
-   RSS ingestion.
-   First authorized social connector where credentials are available.

Acceptance:

-   Background jobs execute.
-   Records are persisted.
-   Search index updates.
-   Connector failures are visible.
-   Missing credentials are handled correctly.
-   No fake live results appear.

Phase 5 --- Media analytics and enrichment

Build:

-   Sentiment pipeline.
-   Entity extraction.
-   Theme classification.
-   Metric snapshots.
-   Human review.
-   Listening dashboards.
-   Drill-down.
-   Evidence cards.

Acceptance:

-   Classification schemas validate.
-   Human corrections persist.
-   Metrics trace to source records.
-   Missing metrics remain null.
-   Every widget supports drill-down.

Phase 6 --- Institutional planning foundation

Build:

-   Institutional profile.
-   Strategic goals.
-   SMART objectives.
-   Stakeholder groups.
-   Situation analysis.
-   Strategy builder.
-   Message library.
-   Channel strategy.

Acceptance:

-   Objectives are linked hierarchically.
-   Strategy drafts can be saved and revised.
-   Approval history is stored.
-   Strategy and objective relationships are queryable.

Phase 7 --- Campaigns and operational execution

Build:

-   Communication plans.
-   Campaign builder.
-   Campaign KPIs.
-   Content calendar.
-   Editorial workflow.
-   Projects.
-   Tasks.
-   Kanban.
-   Calendar.
-   Budget tracking.

Acceptance:

-   Campaigns link to objectives.
-   Campaigns create monitoring Topics.
-   Content approval works.
-   Tasks are assignable.
-   Calendar reflects actual database records.

Phase 8 --- Integration of planning and listening

Build:

-   Unified project workspace.
-   Monitoring-to-planning recommendations.
-   Campaign-to-topic links.
-   Case-to-campaign links.
-   KPI comparison.
-   Planning feedback loop.

Acceptance:

-   A monitoring insight can create a recommendation.
-   An approved recommendation can generate a task or planning activity.
-   A campaign has linked Topics.
-   Reports can combine campaign and monitoring information.
-   All relationships are traceable.

Phase 9 --- Alerts and issue management

Build:

-   Volumetric alerts.
-   Anomaly detection.
-   Alert manager.
-   Media cases.
-   Escalation.
-   Notifications.
-   Case timeline.

Acceptance:

-   Synthetic spike test creates an alert.
-   The alert explains why it fired.
-   Case lifecycle works.
-   All actions are audited.
-   No automated external response is sent.

Phase 10 --- AI agents

Build:

-   LLM provider abstraction.
-   Monitoring Analyst.
-   Strategic Planning Assistant.
-   Campaign Planner.
-   Content Assistant.
-   Early Warning Analyst.
-   Report Composer.

Acceptance:

-   Provider configuration is explicit.
-   Structured outputs validate.
-   Agents respect permissions.
-   Numeric claims require supporting records.
-   Uncertainty is visible.
-   Human approval is enforced.

Phase 11 --- Reports and executive intelligence

Build:

-   Executive dashboard.
-   Report templates.
-   PDF generation.
-   Campaign reports.
-   Monitoring reports.
-   Strategy reports.
-   Evaluation reports.

Acceptance:

-   Arabic PDF rendering works.
-   Numbers trace to stored sources.
-   Reports are versioned.
-   Demo reports are labeled.

Phase 12 --- Collaboration and security hardening

Build:

-   Operations rooms.
-   Internal comments.
-   Realtime events.
-   Scoped guest access.
-   Secure messaging if approved.
-   Security testing.
-   Backup and recovery procedures.
-   Retention workflows.

Acceptance:

-   Tenant isolation tests pass.
-   Permission tests pass.
-   Realtime channels respect access controls.
-   No plaintext secrets are logged.
-   Sensitive functions require grants.

Phase 13 --- Finalization and standalone demo

Build:

-   Full documentation.
-   Deployment configuration.
-   Operational runbook.
-   Performance tests.
-   Accessibility review.
-   Standalone HTML demo edition.

Standalone edition limitations must be clearly disclosed.

It must never claim to perform backend ingestion, live monitoring, or
secure server-side operations without the backend.

â¸»

19. ACCEPTANCE TESTS --- DEFINITION OF DONE

The prototype is not complete merely because the pages render.

19.1 Functional tests

-   User can sign in.
-   Permissions restrict access.
-   User can create an institutional objective.
-   User can create a communication strategy.
-   User can create a communication plan.
-   User can create a campaign.
-   User can create a content item.
-   User can assign a task.
-   User can create a monitoring Topic.
-   User can add Keyword Lists.
-   User can test a Boolean query.
-   User can search indexed records.
-   User can apply filters.
-   User can view analytics.
-   User can create an alert.
-   User can review a media case.
-   User can connect a monitoring insight to a planning recommendation.
-   User can generate a report.

19.2 Data integrity tests

-   Duplicate ingestion does not create duplicate records.
-   Missing metrics remain null.
-   Tenant boundaries are respected.
-   Demo records are distinguishable.يخ
-   Query versions are retained.
-   Campaign and Topic relationships persist.
-   KPI definitions remain traceable.

19.3 Search tests

Test:

-   Arabic words.
-   Arabic phrases.
-   Hashtags.
-   Mixed Arabic/English.
-   Boolean AND/OR/NOT.
-   Nested conditions.
-   Exclusions.
-   Date filters.
-   Source filters.
-   Topic filters.
-   Organization isolation.

19.4 Security tests

Test:

-   Unauthorized API access.
-   Cross-tenant access.
-   Unauthorized export.
-   Sensitive operation access.
-   Session revocation.
-   Rate limiting.
-   WebSocket authorization.
-   Secret leakage in logs.

19.5 Operational tests

Verify:

-   Docker startup.
-   Database migration.
-   Seed.
-   Background jobs.
-   Search indexing.
-   Worker retry.
-   Connector health.
-   PDF rendering.
-   Backup and restore instructions.

â¸»

20. AGENT RULES AND ENGINEERING CONSTRAINTS

21. Do not fabricate data.

22. Do not fabricate platform capabilities.

23. Do not invent official API endpoints.

24. Read current official API documentation before implementation.

25. Record API permissions, limits, and data restrictions in
    docs/CONNECTOR-MATRIX.md.

26. Do not use unauthorized scraping.

27. Do not expose API keys to the browser.

28. Do not store secrets in source control.

29. Do not claim Saudi regulatory compliance without assessment.

30. Do not claim AI accuracy without evaluation.

31. Do not claim sentiment accuracy without labeled test results.

32. Do not claim that an alert confirms a crisis.

33. Do not treat engagement as proof of institutional impact.

34. Do not claim access to historical content unless the connector
    actually provides it.

35. Do not use fake integrations.

36. Do not create buttons that have no working action.

37. Do not replace approved identity assets.

38. Do not hardcode colors outside design tokens.

39. Do not build all modules in one oversized component.

40. Do not introduce microservices without a documented need.

41. Keep domain logic separate from UI components.

42. Write tests for critical business rules.

43. Use migrations for database changes.

44. Document assumptions in DECISIONS.md.

45. Keep IMPLEMENTATION-STATUS.md accurate.

20.1 Capability states

Every external integration and dependent feature must have one of these
states:

-   available
-   needs_configuration
-   authorization_required
-   limited_access
-   temporarily_unavailable
-   not_supported
-   demo_only

The UI must show the actual state.

20.2 Feature maturity labels

Use these labels where relevant:

-   ÙŠØ¹Ù…Ù„ ÙØ¹Ù„ÙŠØ§Ù‹
-   ÙŠØ¹Ù…Ù„ Ø¨Ø¨ÙŠØ§Ù†Ø§Øª ØªØ¬Ø±ÙŠØ¨ÙŠØ©
-   ÙŠØªØ·Ù„Ø¨ Ø±Ø¨Ø· Ù…ØµØ¯Ø±
-   ÙŠØªØ·Ù„Ø¨ ØµÙ„Ø§Ø­ÙŠØ© Ø¥Ø¶Ø§ÙÙŠØ©
-   Ù‚ÙŠØ¯ Ø§Ù„ØªØ·ÙˆÙŠØ±
-   ØºÙŠØ± Ù…Ø¯Ø¹ÙˆÙ… Ø­Ø§Ù„ÙŠØ§Ù‹

Never present a planned capability as an operational one.

â¸»

21. OWNER DECISIONS --- DO NOT BLOCK THE BUILD

The agent must surface these questions in the documentation but continue
using safe defaults:

1.  What is the approved hosting provider inside Saudi Arabia?
2.  What is the available X API tier and budget?
3.  Which official social platform applications and permissions are
    available?
4.  Which licensed news or social listening providers can be used?
5.  What is the official government entity and account directory source?
6.  Which AI providers are accessible?
7.  Who approves sensitive access?
8.  What are the approved retention periods?
9.  What is the final classification policy?
10. Which SSO or national identity integration is required?

Use safe local-development defaults until decisions are supplied.

Do not block the functional prototype on unavailable commercial
credentials.

â¸»

22. FIRST EXECUTION COMMAND

After reading this document:

Start with Phase 0 and continue through Phase 1.

Do not generate the entire application in one uncontrolled operation.

At the end of Phase 1:

-   Start the application.
-   Verify the database.
-   Verify the API.
-   Verify the frontend.
-   Verify authentication.
-   Verify tenant isolation.
-   Verify demo seeding.
-   Report the exact implemented functionality.
-   Report remaining blockers.
-   Proceed to Phase 2 only after the acceptance checks pass.

Then continue phase by phase until the runnable MVP is complete.

FINAL PRODUCT STANDARD

ATHAR must feel and function like a serious institutional communication
operating platform.

It must not be a generic social media dashboard, a static analytics
template, or a collection of disconnected forms.

Its distinguishing value is the integration of:

Institutional Strategy + Communication Planning + Campaign Operations +
Media Intelligence + Early Warning + Performance Evaluation

The final outcome must allow an authorized institutional communication
team to plan its work, execute it, monitor the media environment,
understand available evidence, respond through approved workflows, and
measure results --- all within one coherent, secure, and auditable
platform.

Build a functioning system. Prove each capability. Document every
limitation. Never substitute appearance for operation.
