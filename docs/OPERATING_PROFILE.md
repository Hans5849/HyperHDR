# Repository operating profile: Hans5849/HyperHDR

Policy revision: `AP-2026.11.22-9` · Profile revision: **`OP-2`** (supersedes `OP-1`; changes the cadence only) · Status: **PROPOSED**. It takes effect for a capability only through the owner adoption record named in "Adoption" below.

This file holds configuration only. Live states, task and run IDs, observations and evidence are kept in the control ledger, PM Control #74, and are linked from here rather than copied. Values that are missing or unavailable are recorded as `Unknown` or `Unsupported`; neither counts as ready.

## 1. Identity and priorities

| Setting | Selection |
|---|---|
| Repository and accountable owner | `https://github.com/Hans5849/HyperHDR` (public fork of awawa-dev/HyperHDR); owner Hans5849 |
| Configuration owner | Hans5849. Agents propose changes as PRs; the owner merges them |
| Canonical profile path | `docs/OPERATING_PROFILE.md` |
| Human profile revision | `OP-2` |
| Governing SOP | *Unified AI Assisted Development SOP*, final edition 1.5, 22 November 2026. Owner-supplied document, SHA-256 `29b10f8b96b20e947e52751c7d65c6eafb30b1840c9c417d669ac49933991f1b`; not committed. Repository rules derived from it: [AGENT_POLICY.md](AGENT_POLICY.md), [AGENT_WORKFLOW.md](AGENT_WORKFLOW.md) |
| Repository control ledger | PM Control #74. Operations log: #75 |
| Objectives and baseline | [PROJECT_PLAN.md](PROJECT_PLAN.md): R1, Orange Pi 5 Plus HDMI → CPU → DDP → WLED. Baseline proposed (D-002) |
| Repository priority | Low (owner, 2026-11-20). Within R1, the hardware-session readiness work in #84 comes first |
| Shared-allocation policy | **Manual.** The owner allocates account usage across repositories. No agent pauses or transfers another repository's work |

## 2. Cadence and triggers

| Setting | Selection |
|---|---|
| Coordinator A | Periodic, **12 hours**, at 00:10 and 12:10. Cron `CRON_TZ=America/New_York 10 0,12 * * *`. Task `trig_0133DXFEMd7FuMAvP5H1ZFze`, changed and read back 2026-11-27 21:15 UTC. The even-day task `trig_017YR3jKxYv9jqmnX9mtMmNw` is disabled |
| Developer B1 | Periodic, 12 hours, 45 minutes after A, at 00:55 and 12:55. Cron `55 0,12 * * *`. Task `trig_01Kjy6sq8YnNeBcMMafxg3Qq`; the even-day task `trig_01N2NwmsrSmagyJc7u2YjuTN` is disabled. After reporting and releasing, B1 may take the next eligible order in the same run, within its limits (SOP §8) |
| Reviewers D and F | **On demand only.** B1 or A dispatches them with `send_message` to their sessions. A's run is the recovery sweep. No scheduled reviewer tasks, to save tokens |
| C, E and G | C is assigned to B1 under an order. E is assigned to A. G is phase-triggered and **not provisioned** until a release candidate exists ([AGENT_WORKFLOW.md](AGENT_WORKFLOW.md) §17) |
| Dependent-role separation | B1 runs at least 45 minutes after A. D and F start only on a dispatch that names an exact head SHA |
| Time zone and clock behavior | America/New_York scheduling and display, in EST (UTC−05:00) for the whole campaign. Gaps are a uniform 12 hours |
| Missed and duplicate triggers | An owner-directed manual run uses its actual UTC start in the cycle key (for example `coord-20261128T0240Z`). Each run has a cycle key (`coord-` or `dev1-` plus the scheduled UTC time). Duplicates exit. A missed run is not replayed and never extends an order |
| Freshness | The ledger is **stale** after a missed 12-hour A refresh. Each order's evidence must be no older than its base SHA |

## 3. Campaign and shutdown

| Setting | Selection |
|---|---|
| Campaign-authorization locator | The latest `SETUP RECEIPT` and `INVENTORY` comments on #74. Sprint 1 `hyperhdr-sprint-20261120`: deadline 2026-12-12 23:59 ET, cutoff 23:14 |
| Requested operating modes | Scheduled coordination; **unattended writing with one writer** (B1); on-demand review; integration by B1; **owner manual merge**; no deployment |
| Completion and shutdown timing | Development complete 2026-12-08 23:59 ET (proposed, D-010(c)). Cutoff 2026-12-12 23:14 ET |
| Independent shutdown control | One-time task `trig_01XGx857aQqBdDtVTcmcw1vF`, session `session_01EsaroCsc36j7qPLVSRPa4N`. It covers every task named `Sprint 1: HyperHDR …` |
| Stop and accounting procedure | Disable each task and read it back; `send_message` any active session to checkpoint; post the final handoff (shutdown prompt) |
| Shutdown recovery bounds | One retry per failed disable, then an owner-action blocker |
| Human fallback | Hans5849; verifies the stopped state at the deadline |

Pausing never extends the campaign. Resuming after a stop or expiry needs new owner authority.

## 4. Roles and capabilities

Every role runs on Claude Code cloud ("claude.ai/code"), as one persistent session per role, created from this repository with the tag `hyperhdr-sprint-20261120`. The model is the session default; tasks set no explicit model. Actual session and task IDs are recorded on #74.

| Role | Configuration | Authority |
|---|---|---|
| A Coordinator | Claude Code session; Standard profile; prompt "Sprint 1: HyperHDR A" (setup receipt) | [AGENT_POLICY.md](AGENT_POLICY.md) §1 |
| B1 Developer | Claude Code session; Standard, or Detailed for RED work; **the only writer** | Activation needs the owner record in "Adoption" |
| D Correctness | Claude Code session, independent of B1 and F; on demand | Read and comment only |
| F Security | Claude Code session, independent of B1 and D; on demand | Read and comment only |
| G Final audit | `claude-fable-5-2` requested. **Unverified**; not provisioned | D-010(a) |
| C Integration | Assigned to B1 under an order | — |
| E Acceptance | Assigned to A | — |
| Reserve reviewers | **None** | — |

**Routing and depth.** Detailed work is reviewed at higher effort where the product exposes it. Running out of capacity holds the work and never downgrades it.

## 5. Work and resources

| Setting | Selection |
|---|---|
| Concurrency and waiting limits | 1 writer, 1 D and 1 F at a time. Waiting cap: 3 distinct candidates. CI: at most 1 full run per head |
| Conditional-state mechanism | Three layers: (1) git's **non-fast-forward rejection** on the writer's own branch, verified on 2026-11-22 by a throwaway-branch probe (a competing push was rejected); (2) a **single persistent B1 session**, whose scheduled turns serialize; (3) CLAIM and RELEASE comments on #75 as the audit trail, not as the lock. **Limitation:** every role shares the owner's GitHub principal, so a force-push isn't technically prevented. Agents are forbidden to force-push (procedural control). Interactive sessions don't write to paths B1 has claimed |
| Lease and admission timing | A claim lasts one B1 run, and B1 always releases it before the run ends. A stale claim older than 12 hours with no RELEASE is reconciled by A, who checks that the B1 session is idle |
| Account allocation | `Unknown`: the plan limits aren't readable by agents. Manual, owner-held |
| Resource ceilings | Per run: A, one turn with no code; B1, one order plus eligible follow-ons, with a CI watch of at most 45 minutes; D and F, one candidate per dispatch and at most 4 dispatches per day each. Token and spend ceilings `Unknown` |
| Lifecycle demand | Each PR gets one D and one F review, plus at most 2 repair rounds. G later |
| Emergency capacity | None |
| Warning and deficit response | Any quota or rate-limit error: hold new orders and escalate on #74 |
| Reallocation | Manual (owner) |

## 6. Security and authority

| Setting | Selection |
|---|---|
| Installation and environment profile | [INSTALLATION_PROFILE.md](INSTALLATION_PROFILE.md) `IP-3` |
| Security profile and response | [SECURITY_PLAN.md](SECURITY_PLAN.md). Response owner Hans5849; restricted route is GitHub private vulnerability reporting (untested, Q7) |
| Repository exposure | Public fork; development only; no binary distribution |
| F applicability | **Every PR** (public fork) |
| Reviewer operating mode | **Shared-connection mode:** all roles act as the owner's GitHub account. Independence is procedural (separate sessions), not technical (D-006 2a) |
| Isolation and provenance | Candidate code runs only in each session's disposable container worktree. Never on the board runner |
| Review reporting and merge | Reviewers post **COMMENT reports only**, never APPROVE or REQUEST_CHANGES, because a review from the owner's account would count as a native approval. Merge is by the owner, manually. Delegation: NONE |
| Protected actions | [AGENT_POLICY.md](AGENT_POLICY.md) §3 and §7. No installation, deployment, board dispatch, tags or publication by agents |
| Exception references | The #74 attention queue |

## 7. Recovery and lifecycle

| Setting | Selection |
|---|---|
| Response targets | A dispatched D or F acknowledges within its next turn. Completion target: before the next A run (12 hours) |
| Monitoring | **None (`Unsupported`).** There's no monitor outside the AI provider. A's 12-hour run detects overdue reviews, so detection can take up to 12 hours (accepted for this low-priority repository) |
| Retry and transport controls | At most 2 dispatch retries per request, at least one A cycle apart. Read the session's events back before retrying |
| Recovery | A recovers; escalation goes to the owner on #74 |
| Failover | None |
| Pause | On the owner's instruction in any session, the setup session disables every role task, reads each back and records the pause on #74 |
| Resume | On the owner's instruction: re-enable, read back, record |
| Paused notifications | The shutdown task stays enabled while paused |

## 8. Verification and records

| Setting | Selection |
|---|---|
| Capability-test applicability | Coordinator and unattended-writer capabilities (SOP §20). The probe evidence is on #74 |
| Test registry | [TEST_PLAN.md](TEST_PLAN.md), [test-registry.json](test-registry.json) |
| Reverification and validity | Recheck after any change to a task, prompt, session, or the mechanism above |
| Health checks | A's run only. No polling |
| Reconciliation and reporting | One cycle report per A run on #74 |
| Retention and access | GitHub comments and PRs; CI artifacts for 7 days |
| Receipts | `SETUP RECEIPT` comments on #74 |

## Adoption

| Scope | Selection |
|---|---|
| Coordination | Scheduled A: enable on adoption |
| Review and development | D and F on demand. Unattended B1: **held** until the owner's adoption record below |
| Merge and release | Owner manual merge. No release |
| Production deployment | Not requested |
| Existing operation | The owner deleted the earlier role tasks on 2026-11-22. The shutdown task is kept |
| Profile approval | An owner comment on #74 beginning `OWNER APPROVAL:` that names `OP-2` and this file's blob SHA. `OP-1` stays approved and governs every unchanged setting until then. The 12-hour schedule is an owner chat direction (2026-11-27), recorded on #74; it is **not yet approved profile content** |
