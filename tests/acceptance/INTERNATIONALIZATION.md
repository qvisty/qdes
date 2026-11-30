# Internationalization acceptance journal

Last reviewed: 2026-11-30. Non-normative pilot evidence and proposed changes only. Do not treat this journal as a change to the standard or as authorization. No automatic upgrades. Pilot project names, private links and customer data are intentionally omitted.

## Baselines
- Danish public baseline: 5ead70fd1fd7812cd687e7a534a72cb182406d4a; earlier adopted Danish revision e2cd760877b0f3cc7be58ce3b42cc585fa08a5f4.
- English pilot candidate: 7c1076f24c65bf3de73f57a26f1dc797a2c9dacd (2.0.0 candidate).
- Two pilots only: A, mature mobile project with direct pinned English adoption; B, early desktop project with Danish standard authoritative and English candidate as parallel reference. No new pilots until owner agrees.
- Personal profile remains Danish and retains its approved pinned baseline. Starter 1.12.0 has been merged; practical validation remains pending.

## Acceptance matrix
| ID | Scenario | State | Evidence still needed |
|---|---|---|---|
| T01 | Danish user without repository | Deferred | Real bootstrap, language and permission handling |
| T02 | Danish user with existing project | Adoption reported complete | Practical follow-up; verify post-merge CI and no regressions |
| T03 | Personal profile compatibility | In progress in B | Demonstrate preferences, starter and fallback without weakening rules |
| T04 | Danish decision cards | Partially observed | Separate optional comment, Other, comment-only and conditional response; no assumed approval |
| T05 | Danish step-by-step cards | Pending practical test in B | One action per card, real labels, progress, final verification, safe fallback |
| T06 | Continue existing Living Brain | In progress | Fresh session without chat history, stale-status detection, correct mandate and next task |
| T07 | Cross-agent handoff | Pending | Actual independent handoff between agents; distinguish concurrency from handoff |

No acceptance test is declared fully passed yet. Reported evidence is not an independently rerun test. Release requires completed acceptance checks and resolution of critical findings.

## Observations
- O01 (A, reported): lightweight adoption reused existing requirements, decisions, status, quality gates and collaboration rules; avoided parallel templates; 7 documentation files, 66 added lines, no deletions or product changes. Separate PR reportedly merged after green PR CI; main CI was pending at report time. No test distribution for docs-only change.
- O02 (A, reported): evidence review corrected three overclaims: an unmerged change was described as covered, consent enforcement was not actually tested, and user-visible failure was not actually tested. Status corrected to partial/not tested. No demonstrated product defect reduction yet.
- O03 (A, reported): 36-line separate project memory; references replace duplicate evaluation text. Old draft marked superseded; existing feature freeze, permissions and other agents' work preserved.
- O04 (A, reported): natural Danish decision cards, recommendations and alternatives, separate adoption approval, explicit owner decision before changing feature freeze; green CI not treated as permission. Comment-only and conditional response behavior still needs practical validation.
- O05 (A, reported): concurrent agents previously lacked awareness of each other's work. Agent checked actual repository status rather than trusting dated project memory. No evidence that memory alone prevents concurrent edits.
- O06 (B, reported in PR; not independently rerun): invariant moved audio end-boundary check into domain code; test written first and observed failing. Three deliberate mutations initially detected 2/3; exact two-frame boundary case added, then 3/3 detected. Linux contract tests 10/10; device probe built, actual Windows execution pending. Positive evidence of design/test influence, not proof of universal correctness.
- O07 (B, reported): sentence-by-sentence comparison of modal verbs in central files found no weakened requirements or approvals; terminology ambiguity remains. English source-language rule is new. Not an independent exhaustive translation audit.
- O08 (B, reported): approximately four documents updated per code change; appropriate for current spikes but friction needs measurement. Fresh-session and step-card observations pending.
- O09 (B, reported): personal profile adopted; English candidate used in parallel, Danish adopted revision wins conflicts. A real Windows device test is the planned natural opportunity for Danish step cards.

## Proposed changes backlog (not approved or implemented)
| ID | Priority | Proposal | Acceptance |
|---|---|---|---|
| F01 | High | Distinguish mandate (permitted scope), authoritative source (reliable source for relevant facts), authorization (explicit permission for an action). Review authority/authoritative wording throughout English docs, especially INV-013, section 4, Gateway, adapters, templates, prompts. | No source or memory implicitly grants permissions; preserve all prohibitions and approval boundaries; semantic review against Danish baseline. |
| F02 | High | Release English as 2.1.0 rather than sharing 2.0.0 with Danish baseline; update version references/changelog consistently, document migration and rollback. | Existing pinned projects and personal profile unaffected; revision and version unambiguous. |
| F03 | High | Clarify risk per feature/change, not blanket project classification. Test distribution is not automatically risk-free; production approval and risk-based review before distribution, including privacy/data loss/security. Do not require human approval of every merge merely because project handles sensitive data. | Explicit risk/authorization for internal, closed and production release; no weakening of R3/R4 human review requirement; exceptions scoped, time-limited, owner-approved with compensating controls. |
| F04 | Medium | Clarify project memory as a reference map, not duplicated status. Dated observations of branches, agents, PRs and CI must be checked against current authoritative systems before action. | Fresh session detects stale data; no duplicate source of truth; proportional structure (separate file or integrated equivalent where appropriate). |
| F05 | Medium | Improve concurrent-agent coordination: explicit task ownership/scope, check active branches and PRs, avoid overlapping work, coordinate handoffs; consider task-specific notes. | Two agents can identify ownership/conflicts without overwriting each other's work; memory is not a lock. |
| F06 | Medium | Reduce documentation friction: update only authoritative sources materially affected; update Living Brain only when relevant context changes; use links and IDs, reuse existing structure. | Track actual document updates/time; preserve traceability; no mechanical per-commit update. |
| F07 | Medium | Localize collaboration vocabulary naturally (Danish: projekthukommelse/Living Brain, invarianter, valgkort, trinkort, Andet, Kommentar eller afklaring (valgfrit)); retain stable file paths and identifiers. | Danish user experience natural, optional independent comments and fallback preserved. |
| F08 | Medium | Distinguish configured enforcement from policy intent: check branch protection and required checks; propose separately, never modify during unrelated work without authority. | No unsupported claim of enforced gates; no interference with active tasks. |
| F09 | Medium | Strengthen lightweight adoption guidance: reuse existing artifacts, assess all 14 invariants for applicability, document justified exclusions, prioritize a few critical rules with tests, archive superseded drafts. | No parallel document system, no automatic product changes or permission expansion. |
| F10 | Medium | Complete English website separately after validation; retain Danish landing page and Danish prompt; update public links only to released documentation. | Both languages accessible; no broken links; verify deployment and browser presentation. |

## Release gate and change control
- Keep the two current pilot baselines immutable. Do not change their adopted revision automatically.
- Record new observations with date, scenario, revision, reported/independently verified distinction, limitations and proposed action.
- Do not silently publish private pilot details. Keep public journal generic.
- Review backlog and obtain owner approval before modifying normative text. Make changes on separate commits/PR, compare requirements, modal verbs, invariant IDs, routes, links and approval boundaries against original; rerun affected pilot checks.
- Verify all seven acceptance scenarios before merging English candidate, no unresolved critical issues. If a check cannot be run, mark pending, not passed.
- Maintain Danish fallback at pinned revision; QDEP and existing projects remain on approved versions until separately approved upgrade.
- Merge only after actual checks; verify public documentation and website separately. Revert via Git if necessary.

## Next action
Continue natural development in the two pilots. Collect A's practical evaluation and post-merge status; B's actual Windows test and step-card feedback, then fresh-session and handoff evidence. Do not start further pilots or implement backlog items without agreed next steps.
