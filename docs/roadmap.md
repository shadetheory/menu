# Ordered project backlog

Updated: 2026-11-07. Priority is the current engineering sequence based on Jordan's requests, not a promise of dates. P0 resolves acceptance/continuity gaps; P1 improves the core flow; P2 expands capabilities; P3 waits for demonstrated need. Follow prerequisites even when an item has a high priority. Independent items may run separately. Log why a priority or dependency changes.

Every future task belongs here or in a linked issue with an owning row. Acceptance evidence, not code existence, determines completion. Local issue files are drafts, not published GitHub issues.

## Current first acceptance case — R18

2026-11-08: Jordan prioritizes ordinary app launching ahead of further recall/planner work. P0. Installed and checked on Thor the same day: `fire` shows Firestorm Viewer (os) first, with its icon and desktop comment, and one Enter starts the installed viewer. The toggle default remains `--no-exec`; Alt+Space passes `--safe-apps`. Physical Alt+Space was not pressed. See the 2026-11-08 changelog entry. Depends on desktop discovery and restricted app admission; does not depend on model retrieval.

| Order / ID | Priority / status | Work and reason | Depends on | Done when |
|---|---|---|---|---|
| 1 / R00 | P0 / documented | Shared repo brain, upkeep instructions, decision log, and ordered backlog; preserve context between workers. | None | Docs linked and reviewed; subsequent changes follow [AGENTS.md](../AGENTS.md). Ongoing maintenance has no final completion date. Optional HTML-diagram fit repair remains; the GitHub Mermaid view is available. |
| 2 / R01 | P0 / partial; verification open | Finish native installed-menu acceptance. Direct toggle works; synthetic Alt+Space does not. | Existing installed candidate | Check physical key delivery and binding execution, resolve any launcher fault, and record open → recall → preview → back → close on the installed build. Preserve rollback. [Current evidence](work-recall-validation.md). |
| 3 / R02 | P0 / partial | Close recall acceptance and review retrieval usefulness on the real corpus. Source, retrieval, and GUI code exist; remaining end-to-end evidence must be explicit. | R01 for native signoff; CLI checks independent | Fix/retest wrapped-preview scrolling and verify selection/config recovery; record native Music/Automation/Gate flows, controlled source update/removal, embedding outage fallback, rapid-query behavior, and expected top results. Reconcile [source](issues/work-recall-source.md), [retrieval](issues/work-recall-retrieval.md), and [menu](issues/work-recall-menu.md) drafts with evidence. |
| 4 / R03 | P0 / code checkpoint published | Commit and push the implementation/context so orbs can work from a reproducible branch; Jordan explicitly requested this. | Reviewed diff and portable checks | Implementation `4395ee1` committed, fresh-checkout release build passed, and feature branch pushed. Native acceptance remains R03A; subsequent documentation is in branch history. |
| 4a / R15 | P0 / planned; setup unverified | Configure two Amp orbs and verify their environment using the [orb plan](orb-plan.md). | R03 | Actual fresh orb build/test succeeds; setup/resume hooks proven before being called operational. |
| 4b / R03A | P0 / open | Accept the core baseline before adding runtime capabilities. | R01, R02, R03 | Native and portable acceptance evidence reviewed; known blocking UX failures resolved. |
| 4c / R16 | P1 / opt-in prototype; evaluation open | Local model controls fetching through a typed bounded plan; begin with the existing local recall provider. | R03A for implementation; contract research independent | Validated provider plan, measured local generation model, cancellation, provenance, and lexical fallback pass acceptance. See [planner design](local-fetch-planner.md). |
| 5 / R04 | P1 / pending | Typed Open original / Open project actions make a found artifact actionable. | R03A | Revalidated source/project target, explicit action, correct launch-mode behavior, and tested back navigation; no commands derived from source text. |
| 6 / R05 | P1 / pending | Make topic picks and aliases editable without recompilation. | R03A | Configured picks work with existing search; migration/default behavior and malformed config are documented and checked. This is currently a plan, not an existing feature. |
| 7 / R06 | P2 / pending discovery | Select web/news, X, and profile providers for floating research. | None; can be investigated independently | Document supported access, authentication, freshness, attribution, limits/cost, and failure behavior using current evidence. Select a feasible first flow; unavailable X access stays explicit. |
| 8 / R07 | P2 / backlog | Build person/topic floating research, starting with Jordan's Elon Musk example. | R03A, R04, R06, R16 | Sourced profile/news/X sections where available, timestamps, partial-provider failure, query cancellation, detail/back, original-site escape hatch, and a measured keyboard workflow. [Issue](issues/floating-web-research.md). |
| 9 / R08 | P2 / discovery pending | Opt-in agent-session and decision sources preserve working context. | R03A | Discover a real existing house interface first; document provenance, freshness, permissions, and source failure. Connect and test one source before expanding. No fabricated live status. |
| 10 / R09 | P2 / backlog | Bounded task dispatch from recalled work. | R04, R08 | Typed task contract, deliberate authorization, delivery/result evidence, and visible failure; no retrieved-text execution. |
| 11 / R10 | P2 / backlog | Music controls via an existing music CLI. | R04; independent of R07–R09 | Verify the actual CLI contract, display truthful playback state, and test deliberate controls with launch permissions intact. Searching Music is already a separate capability. |
| 12 / R11 | P3 / conditional | Filesystem listener or existing bus transport for source changes. | R02; demonstrated need for updates between searches | Idempotent replay, removal, missed-event reconciliation, and actual hook wiring verified. No broker solely for an eight-file corpus. |
| 13 / R12 | P3 / conditional | Chunk retrieval or a shared Qdrant adapter. | R02; measured relevance/scale need | Compare retrieval quality and latency to the current baseline; preserve source identity, model invalidation, and offline fallback. Choose the smallest change supported by evidence. |
| 14 / R13 | P2 / open discovery | Evidence-backed personal product principles and relationship to shadetheory.dev, including the earlier request for ten core values. | None; independent research | Cite relevant work/preferences, separate inference from direct statements, and obtain Jordan's review before labeling personal values as confirmed. |
| 15 / R14 | P3 / deferred | Wider plugin surface, inbox/groceries/contacts, other floating apps, and marketplace ideas. | A successful narrow provider flow, then a concrete use case | Create a bounded issue with a supported interface, dependencies, and acceptance before implementation. [Earlier plugin note](plugin-future.md) is speculative; these features are not connected. |

| 4d / R17 | P0 / verified on 83ebb3c | CI for every branch push and pull request. | Reviewed source checkpoint | GitHub run passes formatting, tests, Clippy, release, installer and mock toggle checks. See [CI](ci.md). |

## Priority changes

- 2026-11-08: R18 app launching is the installed acceptance case. Recall signoff (R01, R02, R03A) stays open and is no longer the first thing in the way of opening an installed app.
- 2026-11-07: Jordan said continue after prioritizing one local-model fetch loop. Implemented an opt-in R16 prototype while retaining R03A as the release gate. No installed configuration is enabled by this source change.

- 2026-11-07: Jordan requested pushing all project work for orb continuation. Split R03 (share a reproducible branch now) from R03A (core acceptance); publication no longer waits on native signoff. Added R15 for actual orb readiness.
- 2026-11-07: Jordan clarified that the local model controls fetching. Added R16 ahead of floating research, with a local-only first provider; R06/R16 research can run independently of R02 hardening. See the [continuation diagram](continuation.md).

- 2026-11-07: Established this sequence after Jordan requested dependency-ordered future work. Native shortcut/recall acceptance and a reproducible code checkpoint come before expansion. Provider discovery and personal-product research are independent; the floating research UI waits for the core and supported providers. No deadlines are assigned.

## Adding or closing work

Add a stable ID, priority, status, reason, dependencies, and observable completion criteria. Split a task when its dependencies or verification differ. On completion link its changelog entry and evidence; keep the row as history or move it to a clearly labeled completed section. If cancelled or superseded, record why and the replacement ID. Never silently remove a blocker.
