# NBA Research Hub | Product requirements

**Status:** proposed development baseline | **Target:** v0.1.0 | **Owner:** user | **Date:** 2026-12-11 (Asia/Manila)

## 1. Purpose and success criteria
A private research library that turns comprehensive NBA reports into readable, navigable views without losing depth, sources or uncertainty. The same application should accommodate every new slate and retain prior analyses. A second core objective is to evaluate and improve the research methodology using evidence, not hindsight.

A successful initial release lets the owner import a structured analysis, open it on mobile, compare its evidence and projections, preserve a subsequent revision, record an outcome, and retrieve the methodology used. Later releases enable validated comparisons of model versions. No guarantee of improved predictions or financial outcomes is made.

## 2. Scope and priorities
| Feature | MVP v0.1 | Follow-up |
|---|---|---|
| Daily slate, search, filters, date navigation | Yes | Multi-season analytics |
| Matchup overview, expandable full analysis, player charts, news and sources | Yes | Additional splits/visualizations |
| Player projections, uncertainty, scenario assumptions, market-line context | Yes, descriptive | Validated statistical distributions |
| Research import/export with schema version and validation | Yes | Authorized direct ChatGPT publishing |
| Historical archive, versioned snapshots and methodology registry | Yes | Advanced comparison |
| Postgame actuals and errors; improvement journal | Yes, manual input | Automated result ingestion |
| Backtesting and calibration | Specification and basic eligible error summaries | Full walk-forward evaluation engine |
| Live data ingestion, scheduled refresh | No | Only after provider and rights review |

Out of scope: automated betting, transactions, bookmaker authentication, prediction guarantees, public multi-user sharing, unattended model promotion. No paid subscriptions or resources by default.

## 3. User experience
Mobile-first, dark theme, responsive desktop sidebar; prioritize readability. Daily slate lists date, tipoff, teams, report status, last updated and injury uncertainty. Open a matchup for overview, player analysis, injuries, scenarios, projection comparison, full research narrative and sources. Each tab retains context; filters by player, metric, sample and date. Charts show actual game logs and explicitly marked comparison lines, with sample counts and units. Missing data and stale injury news have text labels. Show timestamps and methodology version prominently. Archive filters by date, team, player and methodology version; compare report revisions side-by-side. Improvement module displays pending hypotheses, evidence, evaluation results, approved changes and rollback history. Provide keyboard and screen-reader support and avoid color-only cues.

## 4. Architecture
ChatGPT research → structured JSON report → validation/import preview → authenticated persistence in Supabase → web UI on Vercel. Start with local fixtures and manual import. Once account connections, permissions and schema are verified, an authorized database integration may write validated reports directly; never assume project chat contents automatically synchronize. Use a server-side validation/write boundary for app ingestion, owner-scoped policies, and a server-only privileged path if explicitly required and secured. Keep GitHub code separate from private research data. Supabase Auth with one owner initially; verify identity and policies. Do not create cloud resources until the owner approves the target.

## 5. Logical data model (proposed; migrations reviewed before execution)
| Entity | Essential fields / relationships |
|---|---|
| games | provider game ID, teams, tipoff UTC, schedule date, status |
| players | stable provider ID, name, team as-of data |
| methodology_versions | id, version, parent, status, rules/config hash, created/approved timestamps, rationale |
| reports | owner, game, report family ID, revision, schema version, methodology ID, data cutoff, created timestamp, supersedes ID, status, demo flag, full narrative |
| player_projections | report ID, player ID, stat metric, estimate, units, model ID, uncertainty, assumptions, optional comparison line and line timestamp |
| game_logs | player/game IDs, minutes, stat values, observed timestamp, source |
| sources | report ID, URL, title, publisher, published/retrieved timestamps, claim mapping |
| injury_observations | player/game ID, availability, observed time, source, uncertainty |
| actual_results | game/player ID, metric, value, status, source, recorded time, corrections |
| improvement_proposals | hypothesis, category, evidence, sample, evaluation plan, status, reviewer, rationale |
| evaluation_runs | version IDs, frozen dataset/cutoff, metric definitions, split, sample counts, results, limitations |

All tenant-owned rows require owner-scoped authorization; derived data inherits ownership. Use foreign keys, uniqueness constraints for report revision/idempotency keys, typed metrics, timezone-aware timestamps, nullable unknowns, and explicit demo/real separation. Preserve prior snapshots and actual-result revisions; do not silently replace them. Design delete/export and backup policies with owner. Validate the data contract before writing migrations.

## 6. Import/export contract
Define JSON Schema and TypeScript types together. Required envelope: schema_version, report_id, revision, game identity and tipoff, data_cutoff, created_at, methodology_version, report_status, demo flag, narrative, source records, projections (may be empty), injury/context evidence and assumptions. Separate projections from actual results. Probability fields optional; require documented calculation and target if present. Compare line records include metric, direction if relevant, line, source and time. Require stable IDs, finite numeric values, valid ISO timestamps, permitted URL schemes, source traceability and explicit missing-data reasons. Reject invalid objects with field-level errors; preview before commit, transactionally write, handle duplicates idempotently. Export versioned JSON suitable for re-import without losing metadata. Define exact schema in milestone 1; reference HTML format is not the canonical contract.

## 7. Methodology intelligence
Preserve the versioned baseline defined in `METHODOLOGY.md`. Each postgame review records projected vs actual values, residuals, minutes errors, known context and whether a weakness is systematic or still a hypothesis. Provide an improvement journal with proposed → evaluating → approved/rejected → active/retired workflow. Approval must cite evaluation evidence, limitations and owner decision. Keep active version pointer and allow rollback without erasing original reports. No automatic improvement claims. Use chronological train/validation/test splits, as-of inputs, paired same-game comparisons and documented exclusions. Keep measures per metric and sample size; uncertainty and baseline comparison required.

## 8. Acceptance tests
- On a 360px viewport, navigate slate, player and archive without page-wide horizontal scrolling; accessible names and keyboard navigation work.
- Demo records clearly marked; no fictional records in real analytics.
- Valid report imports and round-trips; missing/invalid fields produce actionable errors. Reimport same revision does not duplicate records.
- New revision preserves original cutoff, projection and methodology; late updates do not enter pregame evaluation.
- Unauthenticated or another user's requests cannot read/write private records. No secrets appear in client or logs.
- Actual result DNP/postponed/incomplete remains distinct from zero; eligible error summary matches known test fixtures.
- Methodology proposals cannot become active without approval and evidence reference; rollback preserves version history.
- Lint, typecheck, unit tests and production build pass; deployment is tested before release. Record failures honestly.

## 9. Milestones and release gates
M0: owner reviews PRD, repository, costs and scope. M1: local fixture-backed UI, JSON schema, validation tests, responsive views. M2: dedicated Supabase project, reviewed migrations, authentication/RLS, authorized persistence and import/export. M3: outcome/revision workflow and methodology journal, baseline metrics and end-to-end tests. M4: Vercel preview deployment, owner review, then production authorization. M5: authorized ChatGPT publishing path with idempotency and audit logs; test one real matchup. M6: validated historical backtesting and optional lawful data integration; separate approval for provider fees and automation. Each milestone requires tested acceptance and documented limitations.

## 10. Open decisions
Confirm account ownership/authorization, preferred repository workspace, available budget and usage limits, source/API licensing and coverage, exact report schema, retention and backup policy, historical dataset availability, quantitative baseline validation thresholds and release approval. Initial choices are proposed defaults, not verified deployments.
