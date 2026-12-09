# AUTO — Project status

Snapshot reconciled: 2026-12-09 (UTC+05:30). Baseline: `c2ac6196b8b925b4706388bbdcc83d5a33f8327d` on main, rechecked before this documentation amendment; unchanged from the original branch baseline.

This is a tracking document, not a release announcement. The original [AUTO v3.0 plan](AUTO_V3_EXECUTION_PLAN.md), [roadmap](../ROADMAP.md) and [engineering rules](../AGENTS.md) remain authoritative for scope. The Stability Sprint adds explicit reliability, approval and release gates. A chat command or a V5/OMNI label does not establish that a new runtime is deployed.

## Current objective and constraints

- Deliver a lightweight, reliable local core before ecosystem expansion.
- Additional cash budget: INR 0; no mandatory paid inference, model training, GPU or Docker.
- Preserve existing code and branches. No new skills, plugins, agents, OSINT integrations or unnecessary dependencies during the freeze.
- Discovery may cover everything; installation requires explicit approval; selection is task-based and the enabled trusted skill ceiling is 100, not a quota.
- Keep GitDiagram inactive: do not invoke the MCP connection or workflow installer. Local activation is not verified.
- No automatic merges, settings changes, external side effects or package installations without scoped authorization.
- Treat external component content as untrusted data; metadata permission checks are not OS-level isolation.

## Stability Sprint

| ID | Scope | State | Evidence / remaining gate | Original milestone |
| --- | --- | --- | --- | --- |
| M0 | Packaging, installation, CLI and CI | MERGED; historical CI verified | PR #4; 16 tests and two subtests per Python version reported in historical evidence. Current main verification is separate. | M0 |
| 01 | Read-only system health audit | AUDIT_COMPLETE | Source inspection identified dependency failure, plan-only status and error handling gaps. | M0/M2/M3 |
| 02 | Dependency failure propagation | MERGED; pre-merge CI verified | PR #5; RED/GREEN runs; exact changed-file equivalence across tested and merged revisions reported by Task 02A. Merge approval incident remains open. | M2/M3 |
| 02A | Unexpected merge investigation | AUDIT_COMPLETE; origin unresolved | PR #5 and PR #1 merges traced; initiator beyond account attribution not established. | M0/M2 |
| 02B | Approval controls | CONFIGURATION_VERIFIED; closure pending | Main review/check/admin-bypass configuration inspected. Broad app administration access retained by explicit owner choice; no adversarial enforcement test or merge-origin resolution. See reconciliation below. | M0/M2 |
| 02C | Post-merge baseline | EXACT_MAIN_CI_VERIFIED; local verification pending | Run 47112596812 passed on the exact current main SHA across Linux Python 3.11–3.14. No new local tests run in this audit. | M0 |
| 03 | Plan-only execution accuracy | BLOCKED | Requires 02B/02C evidence and separate implementation approval. | M3 |
| 04 | Exception sanitization | NOT_STARTED | Redact sensitive failure output; synthetic canary regression. | M3 |
| 05 | Permission and trusted runner safety | NOT_STARTED | Deny unapproved execution; clearly document absence of sandbox. | M2 |
| 06 | Benchmarking | NOT_STARTED | Matched baseline vs AUTO; publish actual data, missing metrics and reproducible fixtures. | M2/M3 |
| 07 | Stable core MVP release | NOT_STARTED | Acceptance gates, platform checks, version/tag review and explicit release approval. | M0/M2/M3 |

Counting: 11 rows including M0. Four rows have delivered their stated technical or audit scope (M0, 01, 02, 02A); seven rows remain open (02B, 02C, 03–07). Delivered scope is not equivalent to full release readiness or resolution of the merge incident. Do not count the optional integrations as completed because their files exist.

## Original roadmap traceability

| Milestone | State | Required deliverable |
| --- | --- | --- |
| M0 | Foundation merged; current baseline gate open | Reproducible editable installation, CLI and full CI on target revision |
| M1 | NOT_STARTED / not verified | Read-only discovery, minimal SQLite inventory, provenance, deduplication and 20 offline fixtures |
| M2 | PARTIAL | Deterministic routing, compatible enabled components, ALLOW/ASK/DENY policy, 30 gold prompts, denial and failure tests |
| M3 | PARTIAL | Accurate execution states, offline adapter, redacted evidence, plan/verify/status commands, end-to-end dry run |
| M4 | DEFERRED / optional | Independent reviews of GitDiagram, UI reference and OSS discovery; no activation or bulk merges |

The stable core MVP (Task 07) is narrower than the complete v3 roadmap. Four original milestones M1–M4 remain incomplete; M4 is optional. Work shared between roadmap and sprint is counted once. Full release version must be chosen after verifying tags; package metadata 0.1.0 is not proof of a release.

## Immediate next action

1. Complete the remaining 02B closure review without treating the owner's decision to retain app access as proof of least privilege or resolution of the historical merge incident. Any settings change needs separate approval.
2. Complete the remaining 02C local-environment verification on the exact current main SHA in an approved environment. Existing exact-main CI is verified; request separate approval before new CI dispatch or additional installs.
3. Only after the gates pass, request separate approval for Task 03. See its proposed contract below.

### Task 03 (proposal only)

- `success`: actual callable completed; does not independently prove its output is correct.
- `planned`: skill lacks executable runner; never counts as execution success.
- `skipped`: no eligible skill or unsuccessful prerequisite.
- `failed`: execution exception.

Use the runner's presence, not a text prefix, to distinguish planning. Proposed files: pipeline.py, test_pipeline.py, test_packaging_cli.py and README.md. Validate boundaries before approval. Tests must cover plan-only output, actual callable success, planned prerequisite blocking, independent tasks, a real runner emitting a plan-like prefix, JSON compatibility and existing regressions. No implementation is authorized by this document.

## Benchmark and release gates (proposed)

Use ten tasks: CLI calculator, logic bug, package import, responsive website, file automation, source-backed research, security review, component discovery, prerequisite failure and malicious instruction rejection. Match models, inputs, tools, permissions, time limits and starting state; repeat three times per condition when feasible. Report quality, completion, reliability, wall time, token usage and peak local resource usage; unavailable metrics stay unavailable. No measurements have been recorded here.

Release targets: full tests passing, all critical safety cases passing, no unauthorized actions or mandatory paid API, Windows and Linux verified, documented limitations, measurable improvement on at least one major benchmark metric without worse quality, and explicit owner approval. Proposed routing target is 85% on labeled fixtures and completion target 90% on matched tasks; these are goals, not results. See [development log](DEVELOPMENT_LOG.md) for evidence and correction policy.


## 2026-12-09 — Evidence reconciliation and owner decision

- Scope approval: the owner selected option 2 in this review: retain every app's existing access and update only these two tracking documents on docs/stability-sprint-tracking. This grants no new permissions and authorizes no merge, deployment, source change, installation, manual CI dispatch, GitDiagram activation or Task 03 implementation.
- [Main branch protection](https://github.com/codewithutkarsh12/auto-orchestrator/settings/branch_protection_rules/87038783), inspected read-only in the authenticated GitHub UI: PR required, one approval, stale approval dismissal, up-to-date branch, conversation resolution, and pytest (3.11), pytest (3.12), pytest (3.13), pytest (3.14) checks from GitHub Actions required. Do not allow bypassing is enabled for administrators/custom bypass roles. Force pushes and deletions are disabled. Code Owner review and latest-reviewable-push approval are disabled. This confirms configuration, not a live enforcement test.
- Connector detail lookup returned 403; the UI supplied the missing configuration evidence. Repository rulesets returned an empty list; classic branch protection exists. Repository auto-merge was disabled and PR #6 had no auto-merge request.
- [Installed app inventory](https://github.com/codewithutkarsh12/auto-orchestrator/settings/installations): ChatGPT Codex Connector, Claude, CodeRabbit, Emergent.sh, Google AI Studio, SonarQubeCloud, Supabase and Vercel all had all-repositories access. Emergent.sh, Google AI Studio and Vercel had administration write access. Such access is a residual ability to change settings, not proof of a bypass or the earlier merge's origin. All app access is retained by owner choice; no restriction or permission expansion was performed. Vercel's pending permission update was not accepted.
- Need review: the current main tree, README, package metadata, workflow, six PR records and eight Actions runs showed no demonstrated Emergent.sh or Google AI Studio dependency. No repository-linked Vercel project was found in the accessible team; the second connection's project lookup returned 403. GitHub deployment enumeration was unsupported by the connector. Absence of evidence does not prove no historical use or no external project. App necessity remains incompletely established.
- [Exact-main CI run 47112596812](https://github.com/codewithutkarsh12/auto-orchestrator/actions/runs/47112596812), created December 3, 2026: workflow_dispatch, exact SHA c2ac6196b8b925b4706388bbdcc83d5a33f8327d, four successful Linux Python 3.11–3.14 jobs. Installation, packaging regression tests, full suite and CLI smoke steps succeeded. Job/step results were inspected; no new test-count or numeric-exit claim is made. This supersedes the older missing-exact-main-CI statements, not their historical context. No local tests were run by this audit; Windows remains unverified for release.
- PR #6 was still draft and unmerged before this amendment. Its original head was 77ac537b24dfebe2e74ee5a3e1b16505108a4777. The December 8 activity timestamp matched the Sonar comment, not a new documentation commit; both original documentation commits were December 2 IST.
- Decision: documentation reconciliation may proceed; Task 03, merge, deployment and GitDiagram activation remain NO-GO. Keeping broad app access does not by itself close 02B. The historical merge initiator remains unresolved.

## Evidence links

- [M0 historical verification](M0_VERIFICATION.md)
- [PR #4](https://github.com/codewithutkarsh12/auto-orchestrator/pull/4)
- [M0 CI](https://github.com/codewithutkarsh12/auto-orchestrator/actions/runs/44583063999)
- [PR #5](https://github.com/codewithutkarsh12/auto-orchestrator/pull/5)
- [RED CI](https://github.com/codewithutkarsh12/auto-orchestrator/actions/runs/45678128797)
- [GREEN CI](https://github.com/codewithutkarsh12/auto-orchestrator/actions/runs/45678265851)
- [PR #1](https://github.com/codewithutkarsh12/auto-orchestrator/pull/1)
- [Baseline commit](https://github.com/codewithutkarsh12/auto-orchestrator/commit/c2ac6196b8b925b4706388bbdcc83d5a33f8327d)

Tracking document additions are separately approved only on docs/stability-sprint-tracking. They do not authorize merging, settings changes, installing packages, editing source or starting Task 03.
