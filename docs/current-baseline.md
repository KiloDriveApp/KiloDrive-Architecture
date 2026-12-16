# Current documentation baseline and evidence

[Documentation guide](README.md) · [API Guide](api/README.md) · [Capability status](architecture/capability-status.md)

Read the [build 306 changes](architecture/release-1.0.0-306.md) for the
customer experience or use the [provider runbook](runbooks/provider-onboarding.md)
to troubleshoot a saved application, correction or listing.

## Reviewed source

| Item | Inspected value | Meaning |
| --- | --- | --- |
| Review date | 2026-12-16 | Source comparison and retained release-record review |
| Product source revision | `64184fc5cea06ed619156a811767717b2a2147a5` | Committed version/contract authorities; unrelated working-tree edits are excluded |
| Consumer source | `1.0.0+306` | Read from the consumer pubspec; not a store-availability assertion |
| System Admin source | `0.1.0+67` | Companion pubspec in the consumer checkout only |
| Schema contract | `2026.11.19.3` | Companion server source in the consumer checkout only |
| Private v1 OpenAPI hash | `fe0ffb66889b9760f44357c513969e3611927af6919019d0d1072c2b83fa6bf6` | Captured source file hash, not regeneration of the curated public export |
| Public API coverage | 528 operations, 659 models, 5,012 properties | Historical curated export from product revision `1cd27c58f0fd9df6d974fab3718c3cb0b485f251`; it has **not** been regenerated against the current product checkout |

The consumer release and the production service use separate source sets.
The production server source reviewed for this update targets .NET 10 and
schema contract `2026.12.15.1`. Use the intended server artifact and its
reviewed schema authority for deployment. The companion files in the table
above cannot determine the installed server or System Admin version.

The historical public API export's own source metadata is consumer
`1.0.0+172`, System Admin `0.1.0+16` and schema contract `2026.10.03.1`.
Those values are retained to describe that export, not the current app or
database. Its 528 operations, 659 models and 5,012 properties must not be
read as current private API counts.

The [native source snapshot](architecture/native-source-snapshot.json) records
the inspected versions and hash; its local checker can compare them to a
product checkout. The [generated public API manifest](api/openapi/manifest.json)
is the machine-readable provenance record **for its older curated export**, not
for the current product source. The [reference coverage report](api/reference/coverage.md)
separates operation-specific explanations from route-derived summaries and
lists unresolved schema and field-description gaps. Counts describe coverage,
not quality scores or certification percentages.

## Build 306 verification

The release record dated 16 December 2026 identifies the signed Android
package and the signed iOS upload. The iOS source differs from the reviewed
consumer revision only in the build trigger. Store approval and actual
availability require separate confirmation from each store.

| Observation | What it establishes | What requires its own check |
| --- | --- | --- |
| Signed Android package on a Galaxy S10e with a demo account | Entry choices, sign-in, courier route and both pins, rental list, image and map views, sign-out | Completed signup, a new approval, public dispatch, booking and payment |
| iOS build, simulator checks, signing and upload | A build reached the distribution pipeline | Actual installation, StoreKit purchase and restore, camera, push and location on a physical iPhone |
| Provider workflow source and focused fixtures | Expected transitions for pausing, resuming, corrections, courier readiness and private rental drafts | A complete signed-device application through approval and first job with isolated records |
| Notification workflow | The application determines the current task when a recipient opens a reminder | Actual email or push receipt and correct navigation on the intended device |

Use the [provider runbook](runbooks/provider-onboarding.md#verify-and-follow-up)
for reproducible checks. Preserve the original build and test environment
on each observation. Keep personal data and raw delivery evidence in the
restricted record.

Runtime diagnostics use console and rolling files. Changes to paid logging
or tracing integrations require cost review and owner approval.

## What changed in the documented architecture

| Area | Current source responsibility | What still needs independent evidence |
| --- | --- | --- |
| Two mobile clients | Consumer owns rider, driver and rental tasks; the restricted System Admin app owns operational administration | Exact signed-client access boundaries, distribution and device journeys |
| Consumer navigation and data | Customers can review routes and quotes, compare rentals and reopen existing work. Account settings own privacy and deletion. | Signed-device navigation, account deletion and country policy |
| Courier and bearer | Separate goods-only job lifecycle, progressive enrollment, custody, capacity and delivery proof | Approval, live dispatch, handoff, payment and provider evidence for each country |
| Contacts and referral rewards | Controlled QR/contact-card sharing and favorite people support discovery; loyalty awards and conversion remain server-led | Referral qualification, actual award, conversion quote and wallet ledger agreement |
| People and readiness | Admin dossiers connect people, documents, membership, security and activity; the API calculates readiness | Current permission denials, document-preview/decision/replacement and final-approval journeys |
| Membership management | Catalog editing and plan creation, benefit/term-price management, member drill-down and individual membership actions have dedicated source surfaces | Store mappings, country pricing, effective entitlement propagation and real purchase/renewal outcomes |
| Transportation Provider workspaces | One account can choose customer use or separate ride, courier and rental service setup; current country/service grants and readiness govern work | Fresh signup, restart, revocation, cross-service denial and signed-device flow for each country |
| Service Provider membership | One Free/Silver/Gold catalog supplies published service-specific benefits to a named individual or organization; six paid product IDs map to weekly/monthly/quarterly terms | Live Apple/Google storefront availability, effective price, interruption, renewal, cancellation and exact-beneficiary entitlement proof |
| Provider Team & Access | Recipient-bound invitations and current service-scoped grants preserve each person's own login and customer account | Delivery, acceptance, capacity races, owner handoff, current MySQL state and physical-client checks |
| Rental Risk Exchange | Private incident, independent review, limited derivative disclosure, screening, rights and wallet-access source contracts are separate from ordinary membership | Approved country/legal policy, real channel prices and terms, wallet sale activation, subject-rights operations and provider/device evidence |
| Marketplace intelligence | Consented interaction attempts and committed domain outcomes have different authority; metrics carry quality/provenance; forecasts are advisory | Organic population proof, privacy attacks, data completeness, real-world calibration and sustained capacity measurement |
| Approval policy | Independent second approval is configurable per reviewed domain; source defaults allow one authorized reviewer | Deployed effective policy, policy changes and both enabled/disabled workflow tests |
| Account security | Central identity owns credentials, sessions and recovery; clients carry appropriately scoped sessions | Current credentials, attestation, revocation and cold-restart behavior on signed apps |
| Device identity | Installation credentials and verified app identity establish admission; model/IP metadata alone does not | Reinstall, restored storage, device restriction and cross-app binding observations |
| Notifications | Durable side effects and provider adapters separate account preferences, installation bindings, delivery attempts and admin alerts | Provisioned destinations and observed email/SMS/WhatsApp/push delivery |
| Financial recovery | Stable operation identity, retained payload/revision and authoritative outcome reads govern uncertain results | Provider, ledger and client agreement after real interrupted operations |
| Native adapters | Typed platform observations are separated from server decisions; late callbacks are scoped and fenced | Real StoreKit/Play, secure storage, camera, push, RTC and location behavior |
| Active navigation | Native guidance and camera state remain separate from authoritative trip lifecycle; account/trip-scoped mute survives view handoff and stale estimates clear on reroute | Moving-road accuracy, audible guidance, weak-connectivity driving and native iPhone execution |
| API documentation | Public export preserves allowed wire contracts without copying the complete private API | Deeper semantic review where the coverage report flags a gap |

## Evidence ownership

| Question | Evidence to consult | What it cannot establish alone |
| --- | --- | --- |
| What fields and routes exist? | Canonical OpenAPI, DTO/controller source and public manifest | All runtime validation or lifecycle behavior |
| What business behavior is implemented? | Handler, validator, persistence and focused tests | Live provider behavior |
| What can an operator do? | Capability registry, API permission checks, rendered UI and operation ledger | Signed-device certification of every form |
| What is actually deployed? | Restricted deployment record, artifact hash and schema verification | Store availability or business readiness |
| What is active in a country? | Effective country, feature, rate, provider and product state | That every enabled action has been exercised |
| What passed on a device? | Exact signed artifact, OS/device, environment, scenario and observed result | Untested platforms, accounts or lifecycle variants |
| What does this repository verify? | Documentation CI and source-comparison results | Production health or application test results |

The public dependency baseline was regenerated from the historical API-export
source and covers both apps, .NET projects and explicit package overrides at
that checkpoint. Its
[117-coordinate inventory](third-party/direct-packages.md) is still not the
complete release SBOM. See [SBOM scope](third-party/sbom.md).

## How a change stays traceable

1. Identify the authoritative code, contract, configuration example or policy.
2. State whether the observation is implemented source, configurable behavior,
   an operational procedure, a future direction or an observed deployment.
3. Update the owning topic and its navigation, rather than appending a competing
   description elsewhere.
4. Regenerate derived API artifacts; independently compare published wire
   shapes with the approved source and run the public checks.
5. Preserve old exercise dates and bind new test/deployment observations to
   their actual artifacts.
6. Record unresolved dependencies with a clear verification step. Never fill
   missing response schemas, provider results or document content with guesses.

See the [documentation correction record](quality/documentation-audit-2026-10-03.md)
for the defects corrected in this revision and the limits still visible.
