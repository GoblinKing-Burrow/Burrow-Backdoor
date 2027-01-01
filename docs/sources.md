# Sources and development

## Full reconciliation — 27 December 2026

The 28 December Backdoor guides were reviewed against the [Public 2026.12.28 Backdoor source](https://github.com/GoblinKing-Burrow/Burrow-Backdoor/tree/v2026.12.28), [published Burrow manifest](https://github.com/GoblinKing-Burrow/Burrow/blob/v2026.12.28/PUBLIC_RELEASE.json), and the corresponding current owner source. The 36 registered tools remain 27 diagnostics, eight durable management tools, and one full Core API tool. Rechecked the [access-settings UI](https://github.com/GoblinKing-Burrow/Burrow-Backdoor/blob/v2026.12.28/ui/settings.js), [Core authority validation](https://github.com/GoblinKing-Burrow/Burrow/blob/v2026.12.28/backend/src/mod-authority.mjs), [shared API dispatcher](https://github.com/GoblinKing-Burrow/Burrow/blob/v2026.12.28/backend/src/core-api-dispatch.mjs), [diagnostic projections](https://github.com/GoblinKing-Burrow/Burrow/blob/v2026.12.28/backend/src/mod-diagnostics.mjs), and [native peer directory](https://github.com/GoblinKing-Burrow/Burrow/blob/v2026.12.28/backend/src/agent-directory-tool.mjs). Public 2026.12.16 includes validation of complete access-list replacements. No new Backdoor tool, capability, or external authentication change was found. Public release at that checkpoint was 2026.12.28 (Sunday documentation pins were promoted on 2026.12.27); this is not a claim that a Development build has been promoted or that the installed tool group has refreshed. This was static implementation/documentation reconciliation, not live requests or application tests.

**30 December delta:** [Public Backdoor 2026.12.30](https://github.com/GoblinKing-Burrow/Burrow-Backdoor/tree/v2026.12.30) uses shared Settings actions on compatible Core; the three access scopes remain independent. Tagged `ui/settings.js` matches the manifest-pinned owner code. All 36 tool registrations and runtime sources are unchanged. Yesterday’s source-guide correction shipped; no live calls were made.

**31 December delta:** [Public Backdoor 2026.12.31](https://github.com/GoblinKing-Burrow/Burrow-Backdoor/tree/v2026.12.31) includes the prior access/source guide edits. All 36 registrations and arguments remain unchanged; the matching Public Core validates exact Execute routes and records caller-versus-worker history attribution. No live tool calls were made.

## Ordinary maintenance — 18 November 2026

Compared Backdoor `8e79fe2109369423ad42e62e2668c69224702693` with the prior nightly baseline. The new `burrow_get_provider_requests` schema adds one diagnostic tool: 36 total, including 27 diagnostics. The tool reference, diagnostic workflow and privacy guidance now distinguish metadata listing from saved redacted request-body inspection. Tool registration and checked-in contract test definitions were inspected; application tests and live provider calls were not run. Compatible Core history support is required, and public packages may lag source.

## Ordinary maintenance — 4 November 2026

Compared Backdoor `939a5969c01242eb5bdb5f953213a67cc682abac` and Core `b62c57ef5e831bacebf2214a31c04147471c1267` with the previous ordinary baseline. The 35 registered tool names and input schemas are unchanged. Settings and Core authority now separate `modManagementAgentIds` from `coreApiAgentIds`, in addition to `diagnosticAgentIds`. Guides reflect the complete-replacement API, one-time legacy migration, independent selection, shared draft protection and responsive Admin Access groups. No runtime tests, access changes or release operations were performed; unchanged guidance retains its dated full review.

## Full reconciliation — 1 November 2026

All eleven Backdoor guides were checked against mod `b03239d3cae16a5b6f7cfd5174cf7bb88cdff01a` and Core `8b5889115680bcdbf698f1b93126254e1cf4d2e6`: all 35 registered tool schemas, native peer discovery/A2A separation, access settings, scoped diagnostics, durable management receipts and full API request/response boundaries. The response-size error guidance now names the implemented default allocation ceiling. This is static implementation reconciliation, not live application or provider execution. Public packages may lag these source pins.

## Historical implementation delta — 30 October 2026

This ordinary review follows Backdoor `a8c40cd0210be6c5db734a0b5af9c0d39700d182` (package **2026.10.29**) and Core `bea2171508d1821440ed5c554a688768848699c9`. The full Core API tool, separate capability grant, current settings, response formats, cancellation behavior and diagnostic delegation markers were compared with implementation and test declarations. These are source checks, not application tests or live-provider certification. The previous full reconciliation was 25 October; unchanged contracts retain that evidence. Public packages can lag the development source, so verify installed Core and Backdoor capabilities.

These guides describe Backdoor’s tool and settings contracts, with build-specific notes for Core behavior. Tool schemas are derived from the implementation; Core remains responsible for authorization, diagnostic sanitization, shared API dispatch, distribution, and operation persistence. Full API results are returned without Backdoor sanitization or truncation; these are not diagnostic projections.

| Contract | Public source |
| --- | --- |
| Tool registration and argument schemas | [src/mod.mjs](https://github.com/GoblinKing-Burrow/Burrow-Backdoor/blob/main/src/mod.mjs) |
| System capability and settings contribution | [burrow.mod.json](https://github.com/GoblinKing-Burrow/Burrow-Backdoor/blob/main/burrow.mod.json) |
| Operator settings and access replacement | [ui/settings.js](https://github.com/GoblinKing-Burrow/Burrow-Backdoor/blob/main/ui/settings.js) |
| Boundary and integration checks | [test directory](https://github.com/GoblinKing-Burrow/Burrow-Backdoor/tree/main/test) |
| Core behavior | [Burrow Backend](https://github.com/GoblinKing-Burrow/Burrow/tree/main/backend) |

## Versions

The no-auth settings behavior documented here requires a Core build containing the mod-access authentication fix. The public 2026.10.19 runtime predates that fix; see [settings troubleshooting](troubleshooting.md#settings-say-access-is-unavailable).

The full API tool requires a Core build supporting `core-api-v1` and the `context.coreApi.request` host contract. A compatible Core exposes it only for an effective grant, and still checks the admin caller and current authority on admission. Existing mod-management approval alone does not enable it.

Public release versions use UTC `YYYY.MM.DD`. Release CI assigns versions automatically; do not manually bump package or manifest versions for this change. Use compatible Core and Backdoor releases. Tool schemas also accept valid calendar revisions and semantic version strings as an explicit version guard, but Core requires a match to the source’s currently inspected latest version.

## Local checks

Use Node.js 24.x. From a Backdoor checkout:

```sh
npm ci --ignore-scripts --no-audit --no-fund
BURROW_CORE_ROOT=/absolute/path/to/Burrow-Backend npm run check
```

Install the compatible Core checkout’s dependencies first. `BURROW_CORE_ROOT` selects the integration target explicitly; a missing explicit checkout or a missing Core checkout in CI is a failure. Only optional automatic local discovery may skip integration tests, so check the reported skip count.

The focused `core-api.test.mjs` and `request-boundaries.test.mjs` checks use mock Core facades. `mod-integration.test.mjs` loads the actual selected Core host and uses mock diagnostic/management/API services to test schemas, capability exposure, caller authority and revocation. These checks do **not** establish that every live tool or API route was exercised. Report the actual command, target, pass/fail and skips instead of claiming complete live coverage.

Documentation checks for the original Backdoor repository’s standalone MkDocs site:

```sh
python -m pip install -r requirements-docs.txt
python -m mkdocs build --strict
python scripts/docs/check_site.py site
```

That standalone site uses MkDocs Material. This shared site uses Docusaurus; see [Build this documentation](https://docs.goblin-kingdom.com/burrow/development/documentation/) for setup and deployment. Documentation CI builds and checks links before deployment. The source and [license](https://github.com/GoblinKing-Burrow/Burrow-Backdoor/blob/main/LICENSE) are available in the public repository.

## Historical review checkpoint: 21 October 2026

Before the full-API addition, these pages were reconciled from the [2026.10.19 runtime baseline](https://github.com/GoblinKing-Burrow/Burrow-Backdoor/tree/02aef71e99bd54b4ee635251ab4496720cd4f5fa) through [public source `381b6f5`](https://github.com/GoblinKing-Burrow/Burrow-Backdoor/tree/381b6f50e545063e2a4434c1f56658f8b7d6d7f0). The public runtime implementation is unchanged across that interval; documentation changes do not imply a new runtime release. Core-dependent and forthcoming managed-skill behavior is identified separately in the relevant guides.

The original guides named the release line but did not pin every page to a commit. This review uses the published release snapshot and repository history as the baseline, rather than assuming an undocumented per-page source revision.

### Historical public-snapshot test limitation

The 2026.10.19 public snapshot includes `test/development-release-workflow.test.mjs` but excludes the development release workflow it reads. The aggregate `npm run check` therefore fails with a missing workflow file even when the mod's focused tests pass. Report that separately from runtime behavior. Core integration additionally requires the compatible Core checkout and dependencies described above; skipped integration cases do not establish compatibility.


## 7 November 2026 Settings delta

Static review at `ca08786012520ee58380c501999d7c75a4dbdc92` confirms separate Global Access, Admin Access and Core API Access forms, each with its own Save. The Settings implementation and test definitions preserve the other scopes on refresh-before-save. Tool names and access boundaries are unchanged. No application tests or access changes were performed.

## 8 November 2026 full documentation reconciliation

All eleven guides were statically compared with the 35 registered tool schemas, three access forms, current Core authority/diagnostic/management/API contracts and checked-in boundary tests. No tool or capability changes were needed. Reviewed source `30b183a9e8b38b9cea4cef9c308fa39fe759e941` against Core assembly `1f77c9d0277585bfe1963ce3ab3d2cdf35f16b9a`. No application tests, live chat/provider calls, paid generation, runtime edits or skill scripts were run. Documentation checks are separate from application acceptance.
