# Portal and corporate website release runbook

- **Owner:** Web release engineering, content operations, and application security
- **Status:** Operational browser-application release procedure
- **Last exercised:** 1 November 2026 for the consolidated manuals and release notes; ownership publication is recorded separately by its verified deployment evidence.
- **Related architecture:** [Portal and website](../architecture/portal-and-website.md), [API architecture](../architecture/api.md), and [application security](../security/application-security.md)

## Purpose and scope

Use this runbook to build, verify, and deploy the KiloDrive authenticated Portal
and public corporate Website. Both are ASP.NET Core applications that consume the
API, but their risk profiles differ:

- the **Portal** holds authenticated role-based administration and customer
  workflows; and
- the **Website** serves public content, tenant branding, legal/support pages,
  and calculators backed by reviewed API contracts.

This runbook covers immutable packaging, API compatibility, role and tenant
boundaries, strict CSP/security headers, CMS content, calculators, traffic
switching, smoke testing, and rollback. It does not authorize API or schema
changes; coordinate those through their own reviewed releases.

## Owners and decision rights

| Role | Responsibility |
| --- | --- |
| Web release lead | Owns change window, artifact identity, rollout, and final evidence |
| Portal owner | Verifies authentication, authorization, antiforgery, admin/user workflows |
| Website/content owner | Verifies public pages, locales, metadata, legal links, and calculators |
| API owner | Confirms routes/contracts, feature flags, and production compatibility |
| Security reviewer | Confirms CSP, headers, cookies, redirects, dependencies, and secret handling |
| Content/legal reviewer | Approves published content, privacy, terms, support, and claims |

## Preconditions

- The reviewed commit and exact release package are identifiable by hash.
- Release build/tests pass from a clean checkout using the pinned .NET SDK.
- The production API binary and OpenAPI contract support the release.
- Portal/Website `appsettings.json` shape matches code; protected values are
  referenced outside the package.
- Previous known-good immutable packages remain available.
- Database-driven content and calculator reference data are reviewed.
- Test accounts cover each supported role/permission without using real users.
- CSP and static assets are testable from the final package/host path.
- Traffic can be drained or switched one application at a time.

## Safety and stop conditions

Stop the release when:

- the package contains secrets, private settings, logs, uploads, fixture
  credentials, or build history;
- Portal role/tenant/country authorization tests fail;
- antiforgery is missing from a state-changing form;
- correlation/security headers disappear on redirects, validation errors, or
  exceptions;
- the CSP must be weakened with broad `unsafe-inline`, wildcard origins, or an
  undocumented exception to make the page render;
- a public content claim presents an aspirational feature as deployed fact;
- legal, privacy, support, or subscription links are broken;
- calculators disagree materially with the mobile source-of-truth contract; or
- the exact API version and target environment cannot be proven.

Never copy a development `appsettings` file over production. Never use a generic
configuration serializer that escapes policy strings into a different effective
value. Never disable CSP globally to make one helper/library work.

## Build and package

Build Portal and Website into separate isolated versioned directories. Do not
combine their output or publish over a live content root.

For each application:

1. restore with the pinned SDK/package graph;
2. run format/analyzer/build and relevant unit/integration/render tests;
3. publish release output to a clean staging directory;
4. exclude source, tests, `bin`/`obj` history, local settings, logs, uploads,
   dumps, keys, and fixture data;
5. inventory static assets and generate package hashes/SBOM/notices;
6. start the package against an isolated or controlled API endpoint with provider
   side effects disabled; and
7. run headers, routes, roles, content, and rendered browser checks.

Promote the tested package. A later rebuild is a different artifact and needs a
new evidence chain.

## Configuration and HTTP hardening gate

Verify configuration as the actual service identity:

- API base URL is HTTPS, expected, and cannot be changed by untrusted request
  input;
- tenant/country headers originate from validated user/domain context;
- authentication cookies are Secure, HttpOnly, appropriately SameSite, bounded,
  and protected by persistent encrypted Data Protection keys;
- forwarded headers are trusted only from approved proxy boundaries;
- correlation ID is validated/generated, echoed on every response, and forwarded
  to API calls;
- HSTS (where appropriate), `nosniff`, frame protection, Referrer Policy, and CSP
  survive success, redirect, validation, 404, and sanitized 500 paths;
- CSP for corporate/portal contains no `unsafe-inline` outside a separately
  documented Swagger scope; and
- logs redact cookies, authorization, tokens, form secrets, contact details,
  document links, and API payloads.

Prefer self-hosted version-pinned script/style assets. If a component tries to
inject inline styles, refactor or configure nonce/hash support narrowly. Do not
copy a CSP violation hash into policy without understanding whether the content
is stable and trusted.

## Portal certification

### Authentication and session

Test login, 2FA/step-up where required, logout revocation, session expiry, refresh
or reauthentication behavior, password/reset boundaries, lockout, and correlation
headers. A failed API session must route to a safe login/session-expired state,
not leave an authenticated-looking shell returning repeated errors.

### Authorization and tenancy

Use seeded non-production fixtures to verify menus and direct URLs for system
administrator, tenant administrator, rider, driver, rental owner, and rental team
permissions. Test cross-user IDOR and cross-tenant/country attempts. Hidden menu
items are not authorization; the API must deny the request.

System administrators must complete required step-up, select an authorized
country workspace, and see only that country's operational records. A global
administrator must not require a fake country `Users` projection.

### Forms and mutations

For every state-changing form:

- GET renders current values without mutation;
- POST action is distinct, authorized, and validates antiforgery;
- validation errors preserve safe input and field-specific messages;
- success uses Post/Redirect/Get where appropriate;
- API errors map to mature user states rather than raw JSON/status text;
- duplicate submissions are idempotent where the domain requires it; and
- audit/correlation evidence exists without form payloads.

At minimum cover system settings, calculator settings, drivers/riders/vehicles,
verification/documents, support tickets, memberships/plans, banks/branches,
wallet/cashout, rental organizations/teams, reports, notifications, and CMS.

### Detail and document views

Tabbed entity pages should load profile, audit, trips, finance, security,
documents, vehicles, membership, and support independently so one optional error
does not blank the page. Enum values render human names. Times use the viewer's
authorized timezone. Money uses row ISO currency and exact minor-unit formatting.

Private documents remain attachment-only, signed, audited, non-public, and
quarantine-aware. A pending/rejected scan should show a clear safe status rather
than exposing a raw `409` client exception.

## Corporate website certification

### Content and tenancy

Verify each public page loads published database content for the intended tenant
and locale. Missing translations follow the documented fallback; an untrusted
`X-Tenant` header must not provide a production security boundary. Confirm drafts
and unpublished content cannot be fetched publicly.

Review headings, grammar, link targets, navigation, footer, contact/support,
privacy, terms/EULA, data security, accessibility, metadata, canonical URL,
OpenGraph, and `hreflang`. Test English plus every published locale.

The reviewed navigation must expose Why KiloDrive, Safety & Trust, Pricing &
Plans, and Resources without hiding the direct Riders, Drivers, Rentals, Parcel,
Features, Membership, Safety, Data Security, calculators, blog, About, and
Support destinations. At 320 pixels, verify the menu opens, announces
“Navigation menu” (localized where published), reports expanded/collapsed state,
keeps every item reachable, closes predictably, and does not cover the primary
action.

Verify `WebsiteApi:PublicBaseUrl` is the approved HTTPS public origin. Then
inspect rendered—not source-only—SEO output:

- one absolute canonical URL for the current route;
- `x-default`, English, Spanish, and French alternates with the correct route;
- route-specific title and description plus Open Graph and Twitter summary
  metadata;
- valid WebSite/Organization data on the shell, Breadcrumb data on content
  pages, and BlogPosting author/date data on posts;
- `sitemap.xml` containing only approved public routes/variants; and
- `robots.txt` pointing to the canonical sitemap without disclosing private
  routes.

These controls improve discoverability; they do not justify analytics pixels,
cross-site tracking, unreviewed scripts, or a CSP exception.

### When an AI assistant cannot read a public page

First open the reported public page in a signed-out browser. Check the
country, language and actual page text. The homepage can redirect according
to the visitor's location. For Jamaica, try the direct [rider](https://kilodrive.com/jm/riders)
or [driver](https://kilodrive.com/jm/drivers) page. For other markets, use
the published country links in the [sitemap](https://kilodrive.com/sitemap.xml).

1. Record the public host and path, tool, time with time zone and exact
   error. Keep request identifiers in the restricted incident record. Omit
   query strings, private links, customer data and chat transcripts.
2. Identify the operation. [Meta's crawler guide](https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers)
   distinguishes `meta-webindexer` for AI search, `meta-externalfetcher` for
   a requested link, `meta-externalagent` for indexing and training, and
   `facebookexternalhit` for link previews. A successful indexer visit
   leaves the outcome of a specific user request open.
3. Compare `GET` and `HEAD` on the affected URL, [robots.txt](https://kilodrive.com/robots.txt),
   [llms.txt](https://kilodrive.com/llms.txt), the [architecture index](https://kilodrive.com/.well-known/kilodrive-architecture.json)
   and the sitemap. Follow each
   redirect. Expect a healthy discovery document to return 200 on both
   methods, plain text for the two text files, JSON for the architecture
   index and XML for the sitemap. Inspect
   the `GET` body for the intended links. `HEAD` should have no body.
   If only `HEAD` returns 404 or 405, check method routing and the deployed version.
   An assistant may never request these files, so verify the page separately.
4. In [Cloudflare Security Analytics](https://developers.cloudflare.com/security/analytics/),
   filter Traffic by time, host and path. Compare the method, edge status,
   origin status when present, cache result and mitigation. Match any block
   or challenge to a security event. Check the crawler identity against
   provider network or verified bot evidence. A test with the same user
   agent can reproduce a response but anyone can supply that header.

| What the request shows | Next step |
| --- | --- |
| 200 with the expected public content and no mitigation | Confirm which crawler fetched it. An assistant can still omit or misread the page. Offer the direct guide and check the answer separately. |
| Redirect to the wrong market or a loop | Compare the explicit country link with the homepage redirect and canonical URL. |
| 403 with [Cloudflare error 1010](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-1xxx-errors/error-1010/) | Cloudflare rejected the client's browser signature. Check which client made the request and review Browser Integrity Check. A script can receive this error while a verified crawler succeeds. |
| 403 or challenge at the edge | Review the matching rule, crawler policy and category in [AI Crawl Control](https://developers.cloudflare.com/ai-crawl-control/features/manage-ai-crawlers/). Preserve protections on private routes. |
| Origin error, missing page or 429 | Check publication, routing and service health. Respect any retry interval. A missing or unpublished path can be intentional. |
| No matching request | Recheck time zones, alternate hosts and sampling. Record the fetch as unconfirmed. |

The [crawler metrics](https://developers.cloudflare.com/ai-crawl-control/features/analyze-ai-traffic/)
combine many paths and status codes. An unsuccessful request count alone
cannot identify a firewall block. Keep normal protections in place and never
grant access on a user agent string alone. If a public route needs a fix,
change only the affected route or policy, then repeat the checks above and
verify that private pages still require authorization. Roll back the change
if it widens access or breaks a working page. Record the page result and
the assistant's result separately, along with any follow-up owner.

### Country entry, pricing, and changelog publication

Check the country-neutral homepage from at least two known visitor countries.
Its temporary redirect must use the trusted edge country signal, preserve the
query, return `Cache-Control: private, no-store`, and vary on that signal. An
unknown code uses the documented fallback. Revisit an explicit country URL to
prove that geolocation does not override the visitor's selection. Check that
country pages load without turning the root redirect into an API round trip.

For every market being promoted, compare the country pricing response with the
active plan catalogue, the country's ISO currency, and the reviewed exchange
rate. An unavailable or stale quote must show an unavailable state, not an
invented price. The pricing response remains uncacheable and non-indexable
until its separate publication evidence is approved. Recheck country, blog,
and global sitemap entries against live 200 responses, robots directives, and
self-canonical URLs; an unpublished legal translation must not be linked as a
public alternate.

Changelog publication is a control-database content release, distinct from a
Website binary or mobile store rollout. Read the current build from the mobile
source version, compare the public release list with the source catalogue, and
identify unpublished notes that belong under that build. Preserve published
history; do not silently turn intermediate source builds into separate public
pages. Back up release and improvement records, apply only the reviewed,
idempotent release block, and verify the current-release API, detail count,
website listing, and canonical detail route. If an improvement ID already
belongs to consolidated history, stop and assign a new ID before completing
the current release. Keep incomplete translations as drafts and verify their
reviewed-source fallback. Publication alone neither changes the mobile
compatibility minimum nor proves a store rollout.

### Contact and public forms

Email is optional where product policy says so. Validate field-specific errors,
Turnstile or approved abuse control, rate limiting, antiforgery where applicable,
correlation, successful clearing, and durable notification dispatch. Contact
emails may include a safe reference and authorized diagnostic browser/IP metadata
under policy; they must not block the HTTP response waiting for email delivery.

### Calculators

The mobile calculator contract is the source of truth unless a newer reviewed API
contract says otherwise. Test input labels, dropdowns, country/currency/unit
rules, period selection, optional/return/stops/diversions, validation, component
arithmetic, grand total, empty/unavailable behavior, and mobile/website parity.

For Jamaica tolls, use known public-landmark fixtures with expected plazas,
vehicle class, historical rate period, re-entry/return behavior, distance cost,
and exact grand-total sum. Zero matched tolls must not be presented as confidently
zero when the route/reference match failed.

## Rendered browser matrix

Use a supported browser automation suite with seeded accounts. Cover:

- narrow phone, tablet, and desktop widths;
- portrait/landscape where relevant;
- 1.0x, 1.3x, and higher supported text zoom;
- light/dark/high-contrast where offered;
- keyboard focus, tab order, visible focus, screen-reader landmarks, and 48 px
  targets for critical controls;
- every route, menu, modal, dropdown, tab, validation, and permission-specific
  menu; and
- screenshots plus console, network, CSP, mixed-content, and unhandled-promise
  assertions.

Screenshots must contain only fixtures and must not capture credentials or tokens.

## Deployment procedure

Deploy Portal and Website independently so a failure has a clear owner.

1. Record baseline package versions, traffic, latency/errors, API health, and CSP
   violation rate.
2. Freeze unrelated web/API/content deployments.
3. Drain one application/site or canary node.
4. stop it cleanly and place the new immutable package in a versioned directory;
5. attach only approved protected configuration/key references with correct ACLs;
6. switch one canary to the new package and prove reported version/content root;
7. test liveness/startup, root/login, security/correlation headers, static assets,
   and API connectivity;
8. run the production-safe Portal or Website smoke set;
9. restore traffic gradually and observe at least two normal windows; then
10. deploy the other application through the same independent sequence.

If an API release is also required, deploy and certify it first through the
[API deployment runbook](api-deployment.md), while preserving backward
compatibility for the currently serving web clients.

## Production-safe smoke set

### Portal

- unauthenticated redirect retains correlation and hardening headers;
- each fixture role logs in and sees only its allowed menu/routes;
- system admin selects an authorized country workspace;
- Settings GET renders current data; invalid POST returns field errors; valid
  POST includes antiforgery and audit;
- one representative entity list/detail/tab and one safe fixture mutation work;
- a quarantined document shows a safe state and an approved fixture document can
  be viewed through signed delivery; and
- logout revokes the session and direct navigation no longer succeeds.

### Website

- home, support/contact, privacy, terms, data security, and calculator pages load;
- tenant and locale content are correct with no draft leak;
- contact validation/success and Turnstile/rate-limit behavior work using a
  dedicated fixture;
- at least one known calculator route matches mobile/API component totals;
- canonical/metadata/`hreflang` and internal/external links are valid; and
- Twitter/Open Graph and structured data match the current content, sitemap and
  robots are canonical, and the narrow responsive menu remains keyboard- and
  screen-reader-operable; and
- no CSP, mixed-content, console, or uncaught browser error appears.

## Diagnosis guide

| Symptom | Likely cause | Safe action |
| --- | --- | --- |
| An AI assistant reports a public page is blocked | Country redirect, missing resource, edge policy or assistant error | [Trace the actual page request](#when-an-ai-assistant-cannot-read-a-public-page) |
| Portal page is blank | API auth/contract error, optional tab failure, JS/CSP exception | inspect correlation/console; keep successful core data visible |
| Inline style blocked | third-party helper or component mutation under strict CSP | refactor/self-host/nonce narrowly; do not add global `unsafe-inline` |
| Entity detail returns empty | route ID, role/country context, DTO mismatch, tab loader collapse | verify API response and independent tab states |
| Login loop after deploy | Data Protection/cookie key loss, callback URL, clock, API session | restore persistent keys/config; do not weaken cookie settings |
| Public page wrong tenant | host/header tenant resolution/cache key issue | contain content; verify trusted domain-to-tenant mapping |
| Calculator differs from mobile | duplicated formula/reference/DTO behavior | stop publishing wrong result; reconcile with source-of-truth contract |
| Static assets 404 | package path/base URL/cache/version mismatch | correct immutable package/reference; avoid editing live files |
| Canonical/structured data uses an internal host | missing or wrong public base URL | restore reviewed HTTPS `PublicBaseUrl`; do not derive authority from an untrusted Host header |
| Mobile navigation is empty or unlabelled | responsive-menu initialization/content fallback defect | verify fallback links, accessible name/expanded state and CSP-safe script execution |
| Security headers absent on errors | response clear/error middleware order | use shared hardening path and test 4xx/5xx |

## Rollback

1. Remove the affected canary/site from traffic.
2. Capture package hash, correlation IDs, sanitized browser/HTTP evidence, and
   first bad time.
3. Point the application to the prior immutable package.
4. Restore the prior compatible configuration contract if separately versioned;
   preserve Data Protection keys and content data.
5. Start one canary and verify package identity, login/public page, API calls,
   headers/CSP, static assets, and representative role/content flow.
6. Restore traffic gradually and observe two windows.

Do not roll back database content by overwriting it from a package. If a CMS edit
was wrong, publish an audited corrected revision. If the API contract is the
cause, coordinate an API rollback without breaking other clients.

## Verification criteria

- Every serving web node reports the intended package/commit.
- API contract/base URL and role/tenant/country boundaries pass.
- Correlation and security headers survive success, redirect, validation, 404,
  and sanitized 500 responses.
- Strict CSP produces no unexplained violation and contains no broad exception.
- Portal role routes/forms/tabs/documents/audit behave with fixtures.
- Website locales/content/legal/support/contact/calculators behave as reviewed.
- Browser matrix has no blockers, credential-bearing artifacts, or console error.
- Error/latency/CSP metrics remain within baseline for two windows.

## Evidence to retain

Retain change ID, roles, commit/package/static-asset hashes, SBOM/notices,
configuration-shape validation, API/OpenAPI compatibility, CSP/header results,
browser suite and sanitized screenshots, content/legal approval, calculator
fixtures, smoke correlation IDs, baseline/recovery metrics, rollout/rollback
timeline, and cleanup.

## Escalation

Escalate cross-role/tenant/country access, private document exposure, session/key
loss, wrong financial/calculator result, unpublished content leak, missing legal
notice, persistent CSP bypass, or inability to prove the package immediately to
security, privacy, financial, and incident owners as appropriate.

## Common pitfalls

- Deploying Portal and Website together and losing fault isolation.
- Copying appsettings through a serializer that rewrites CSP quotes.
- Adding `unsafe-inline` to silence one JavaScript helper.
- Verifying menus without testing direct unauthorized URLs.
- Treating a hidden tab as proof the API protects the data.
- Letting one failed optional tab blank an otherwise useful detail page.
- Publishing aspirational features as complete without code/test proof.
- Maintaining a second calculator formula that drifts from mobile/API behavior.
- Testing with an administrator's browser session rather than seeded role fixtures.
- Capturing credentials or private documents in screenshots.

## Ownership and manual publication

KiloDrive is owned by **KiloDrive Inc.** Original KiloDrive material carries
`Copyright © 2026 KiloDrive Inc. All rights reserved.` Third-party and user
materials keep their respective owners and licence terms.

1. Update the current website/Portal footers, application attribution, PDF
   author metadata, manual copyright pages, and repository notices together.
2. Publish an ownership change as a new legal notice. Keep prior legal text,
   hashes, acceptance records, and effective dates unchanged. A baseline seed
   must not replace a later published legal version.
3. Build the two canonical manuals: **End User Manual** and **Transportation
   Provider Operations Manual**. The provider manual includes driver, courier,
   rental organization, and delegated-team workflows. Use one phone-framed
   screenshot per page and identify evidence captured on older builds.
4. Validate source links, anchors, images, PDF metadata and page layout before
   uploading. Verify the public PDF checksum and the website's served HTML
   after publishing; an upload success alone does not prove publication.
5. Preserve original release cards when consolidating release notes. Show the
   selected language (English fallback), and a single release date rather
   than dates or original-release metadata repeated in every card.
6. Check app-store copyright fields separately. Store-verified seller identity,
   company verification and app transfers are separate platform processes;
   changing a copyright footer does not complete them.

The canonical public entry points are [manuals](https://kilodrive.com/manuals),
[End User Manual](https://kilodrive.com/manuals/end-user),
[Transportation Provider Operations Manual](https://kilodrive.com/manuals/transportation-provider),
and [release notes](https://kilodrive.com/changelog). Build numbers and schema
versions must come from current source metadata, not a copied deployment log.
