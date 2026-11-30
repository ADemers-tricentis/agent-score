**AgentScore Roadmap - Stimulation Testing, Quality Gate and Self-Serve Onboarding**

Date: 11-30-2026. Status: draft.

| Now | Next | Later |
|---|---|---|
| Stimulation testing | Workflow management | Trace data protection |
| Quality gate | App usability | AIWS integration |
| Self-serve onboarding | JEV / decision model | Quantitative cost function |
| Internal Tricentis agents | Session grouping | Tenant-wide agent reporting |
|  | Platform integrations |  |

**Target persona:** a semi-technical user who can create agents but does not know how to configure traces, instrumentation, or agent updates. This user creates or evaluates agents and makes the final call before an agent ships.

**North star:** get as many users, including internal users, as possible using AgentScore regularly. The product must prove its value: users must actually use it and benefit from it. Onboarding should be so straightforward that the next action is never in question, and the user reaches a score they can act on as quickly as possible. As of 11-30 the three bets that serve this are stimulation testing (the top priority, so users can test an agent before it has traces), a quality gate that is simple and can stop a release in CI, and self-serve onboarding that no longer waits on a person.

## Target user flow

Steps 1 to 3 and step 5 (self-serve onboarding), steps 8 to 11 (stimulation testing), step 16 (quality gate) and step 17 (CI block) are Now. Step 4 (workflow view) is Next. Steps 14 and 15 are Later. Steps 8 to 11 repeat until the score meets the ship bar, and the three stimulation stages (task-based grading, benchmark datasets, stimulation runs) can overlap. Internal coverage of Tricentis agents is Now and is not a numbered step. App usability, the JEV / decision model and session grouping are Next and are not numbered steps. Steps 12 and 13, the previous self-improvement loop, are done and not on this diagram. Step 5 is new on 11-30. Step 1 is now Tricentis One sign-in (Trident in earlier entries, see Open questions). Steps 9 to 11 and 17 are reworded for the three stimulation stages and the CI block.

```mermaid
flowchart TD
    S5["5. New user signs up on their own<br/>no manual approval of the Labs signup"]
    S1["1. User signs in with Tricentis One"]
    S2["2. First login goes to the MCP connection step<br/>every screen shows one next action"]
    S3["3. User reads the first score and advice"]
    S4["4. A multi-agent flow is shown as one workflow"]
    S16["16. User sets gate conditions in a simple form<br/>and reads open, closed or not enough data"]

    S8["8. Agent runs profiling prompt<br/>agent type, success criteria, failure modes"]
    S9["9. AgentScore generates a benchmark dataset<br/>of tasks and expected outcomes for the agent"]
    S10["10. User's coding agent pulls the benchmark through the MCP,<br/>runs it against the agent, sends traces back"]
    S11["11. Runs are graded task by task<br/>and improvements are generated"]
    S17["17. CI check fails the build<br/>when the gate is closed or stimulation results fail"]
    S14["14. User sees measurable improvements<br/>by category with a cost function"]
    S15["15. Report is generated for the organization<br/>and all of their agents"]

    S5 --> S1 --> S2 --> S3
    S3 --> S4
    S3 --> S16
    S3 --> S8 --> S9 --> S10 --> S11
    S11 -->|score below the ship bar| S8
    S11 --> S17
    S16 --> S17
    S11 --> S14 --> S15

    classDef now fill:#d9f2e3,stroke:#2e7d52,color:#12331f
    classDef next fill:#dbe8fb,stroke:#2f5fa8,color:#10264a
    classDef later fill:#eceff3,stroke:#6b7280,color:#1f2933
    class S5,S1,S2,S3,S8,S9,S10,S11,S16,S17 now
    class S4 next
    class S14,S15 later
```

Green is Now. Blue is Next. Grey is Later.

# Now

## Stimulation testing

**What it is:** AgentScore tests an agent by stimulating it, so a user does not have to wait for organic traces. It is built in three stages that can overlap: task-based grading (did the agent complete the task), benchmark dataset generation (tasks and expected outcomes made for the agent), and stimulation runs (the benchmark is run against the agent, with synthetic tasks and, later, a mock environment of tools and APIs). Flow steps 8 to 11. The 11-11 sync settled how tests run: AgentScore generates the suite from the agent's traces and evals, exposes it through the MCP, and the user's coding agent pulls it, runs it, and sends the traces back. Tests and results are stored per agent and linked, so the user re-runs them like unit tests. **Moved from Next to Now on 11-30: it is the number one priority.**

**Why it matters:** scenario bank and stimulation testing is the top High ask in the Customer Feedback Log, raised by Meta (x2), L'Oreal, Tritusa, Eaton, PG&E and Accenture, and it is the pivotal gap for the Meta POC. Eaton's High ask for a golden dataset uploaded up front (backend only today) is the benchmark dataset stage. Tritusa's 11-10 call showed golden sets are curated from real traces only, with no synthetic generation. Accenture's Low ask for controlled replay on fixed cases supports repeatable runs. Internally, ATA read 88% ready to ship while completing the task correctly about 40% of the time (Internal Feedback Log), which is the case for task-based grading. The 11-04 session also agreed benchmarking a metric change on 30 or more labeled traces with known expected scores (Medium), which a benchmark dataset serves. Organic traces cannot show an agent will never leak PII, so the agent has to be prompted with test inputs. The sync named the differentiator as the knowledge base (common failure modes by agent type, what to test, why, how to read results), not the mechanics. **Dispute risk:** the mock environment (mock tools and APIs) is much larger than synthetic tasks. It is staged last inside this theme, so Now means task grading, datasets and synthetic-task runs first. Moving it all to Now is a bet on engineering capacity that this entry does not confirm.

**What we hope to accomplish:** an agent is profiled, given a generated benchmark of tasks, run by the user's own coding agent, graded task by task, and improved from the results, with a pass / fail a pipeline can read.

**North star tie:** it gives users a way to test before ship, which is the unmet ask that decides whether a prospect sees AgentScore as a complete testing step, and it gives a new user a score before any production traffic exists.

### Features and epics

- **Task-based grading** (step 11), stage 1. Grade an agent on whether it completed the task it was given, against an expected outcome, and not only on trace-level signals. Rolls task results into the agent's score and verdict. *(New on 11-30.)*
- **Benchmark dataset generation** (step 9), stage 2. AgentScore generates a benchmark of tasks and expected outcomes for an agent from its profile, traces and evals, and also accepts a user-uploaded golden set (Eaton). Datasets are versioned per agent and reusable across revisions. *(New on 11-30. Absorbs the earlier "category-based stimulation test selection" for the task content, and the Eaton golden dataset upload ask.)*
- **Stimulation runs** (step 10), stage 3. The benchmark is run against the agent, first as synthetic tasks pulled through the MCP by the user's coding agent, then in a mock environment with mock tools and APIs so the agent can be stimulated without live systems. Tests and results are stored per agent and linked. *(The MCP route replaces "tests run automatically": the 11-11 sync decided the coding agent runs them. The mock environment is new on 11-30.)*
- **Agent profiling prompt** (step 8). The user's agent runs a prompt that tells AgentScore its type, success criteria and common failure modes, which drives what the benchmark covers.
- **Category-based test coverage** (step 9). Benchmarks cover the categories that fit the agent: compliance, security and PII, safety and harm, functional, usability, bias, robustness, multi-agent, MCP, and cost and efficiency.
- **Stimulation scoring and improvement generation** (step 11). Results are scored and improvements are generated.
- **Safety gate on stimulation results** (steps 9, 11). A stimulation run carries its own pass / fail on the safety findings it produced. Separate from the quality gate, which reads scored production traces. Feeds the Tritusa safety-findings request.

## Quality gate

**What it is:** each agent gets one quality gate (open, closed, or not enough data) computed from conditions the customer chooses over their scored traces, with flags on traces that fail a per-trace condition. Flow step 16. The 11-30 changes: make it simple to use, and let it block shipping, first as a CI pass / fail check (step 17). **Moved the CI check from "excluded for v1" to Now on 11-30.**

**Why it matters:** the verdict is a weighted average, so one trace that leaks personal data barely moves it, and an agent can read "ship" while failing the one check the customer cares about most. The CI/CD quality gate row (High, Eaton, Accenture, LGT Financial) asks to block a release unless the agent clears a threshold, with version-aware comparison. Accenture's priority 1 rule, and its Medium row on failure overrides that block a serious violation even when the average passes, is what the gate conditions answer. Georgie Zaguirre asked for a security gate (Internal Feedback Log, High). Tritusa asked for safety findings and company guardrails on 11-10. The first release shipped a lot of surface (three condition kinds, templates, tenant-level conditions, overrides, history), and the 26-screen mockup shows it. Simplifying it is the 11-30 ask: a user should get to a working gate in a few steps. **Dispute risk:** the approved v1 brief ruled out a key-authenticated CI API and native CI integrations, so this change reopens that decision. Georgie's "cannot be marked ready to ship" is a different link (gate to verdict) and is not part of this entry. Blocking at deploy time or at runtime, as opposed to in CI, is not on this roadmap (see Open questions).

**What we hope to accomplish:** a user can say "this must never fail" about a check that matters, set it up in a few steps, and have their pipeline stop when the gate is closed.

**North star tie:** it turns a score into a ship decision the user acts on, and gives pipelines and integrations a plain pass / fail to read.

### Features and epics

- **Simpler gate setup** (step 16). A shorter path to a working gate: a few ready-made starting points, plain-language conditions, and fewer concepts shown on first use. The condition kinds stay, but the first screen asks for one choice. *(New on 11-30. Draws on the 26-screen mockup and the existing gate brief.)*
- **Gate conditions and gate state** (step 16). Three condition kinds: share of flagged traces (with "any single trace" as a preset), a floor on one eval, dimension or the overall score, and a drop from the previous revision. Each condition has a population and a minimum evidence level. The gate reads closed, not enough data (with a reason), open, or no gate configured. *(Merges the internal Security gate ask.)*
- **Flags on traces, with acknowledge and override.** A flagged trace shows the condition, the eval score and the judge's reason. A person can acknowledge one flag as a false alarm, or override a closed gate, with a required reason.
- **Tenant-level conditions and ready-made templates.** Back office sets mandatory tenant-level conditions. Tricentis ships privacy, security and safety templates built on existing evals. Conditions are authored in a form or drafted by the chat assistant behind the approval card.
- **Gate history and read surfaces.** Every state change, condition change, acknowledgement and override is recorded with the evidence. The gate is shown in the customer app and back office, and readable through the customer app API, MCP, and the AI Workspace internal read API.
- **CI check that blocks the release** (step 17). A pass / fail check a pipeline runs, which exits non-zero when the quality gate is closed or when stimulation results fail. Supports a version-aware comparison (for example, v2 must clear 90 when v1 shipped at 95), as Eaton and Accenture asked. The CLI wraps the MCP and is the optional happy path. *(Moved up from Next, where it reported stimulation results only. Now also reads the quality gate state.)*

## Self-serve onboarding

**What it is:** a new user gets from first interest to a first score without waiting for a person. It covers three things: Tricentis One sign-in (the prerequisite), self-serve signup with no manual approval of Labs signups, and the guided first session that ends on a score and advice. Flow steps 5, 1, 2 and 3. Combines the earlier Improved onboarding and Tricentis identity themes. **Moved Tricentis One sign-in from Next to Now on 11-30, because self-serve cannot start without it.**

**Why it matters:** the top of the funnel is bottlenecked on people. The Labs inbox has 167 notifications from 2026-08-19 to 2026-11-10 (External Interest), and Labs graduation criterion 1 is real active use, which only Tritusa currently shows. Self-service onboarding is a High recurring ask from Wolters Kluwer, L'Oreal and Accenture (the RBAC and self-service row), and L'Oreal could not ingest into AgentScore without the Workspace admin team configuring it first. The target persona can create agents and does not know how to configure traces or instrumentation, so a screen with several ways forward loses them before the first score. **Dispute risk:** the Tricentis identity work was estimated at probably not ready until Q1 2027. Putting it on Now means starting it now and sequencing the rest behind it. If it is not ready, self-serve signup slips with it and the guided first session ships on the existing sign-in. Removing manual approval also needs a decision on abuse and cost controls (scoring has a real cost), recorded under Open questions.

**What we hope to accomplish:** a user signs up, signs in with their Tricentis account, connects an agent, and reaches one score and one verdict, with one obvious next action on every screen and no person in the loop.

**North star tie:** the direct path to the north star. More users reaching a first score is the funnel the Labs Ignite to Activate bar measures.

### Features and epics

- **Tricentis One sign-in** (step 1). Tricentis identity replaces Tosca Cloud sign-in. *(Carried from the Tricentis identity theme, previously Next, where it was called Trident. Replaces the shipped Tosca Cloud sign-in feature.)*
- **Self-serve signup, no manual approval** (step 5). A new user creates their own account and tenant from the Labs signup, and the manual step of approving or inviting each signup is removed. Needs Tricentis One sign-in. *(New on 11-30. Absorbs the self-service onboarding half of the RBAC and self-service customer ask.)*
- **Guided first session** (steps 2, 3). From the moment after sign-in, each screen offers one next action until the user reads a score, a verdict and advice. First login with no data opens the MCP connection step, a waiting screen holds until MCP auth completes, then an in-progress state and a "we're scoring, now you can ask the agent" step follow in the coding agent. The user is not asked to configure traces, pick a profile, or write an eval on this path.

## Internal Tricentis agents

**What it is:** every internal Tricentis agent is scored in AgentScore. This is an adoption outcome. It should not require AgentScore product work.

**Why it matters:** the north star is regular use, including by internal users. A full internal footprint is the proof that AgentScore is the place Tricentis scores its own agents. It is on Now because it matters now and it does not wait on a product change.

**What we hope to accomplish:** internal Tricentis agents are connected and scoring, without a new AgentScore feature to get there.

**North star tie:** the internal half of the north star, measured as agents actually scored.

### Features and epics

- **Score every internal Tricentis agent.** Rollout and adoption. No AgentScore product work is expected.

# Next

## Workflow management

**What it is:** a multi-agent flow is shown as one workflow. Flow step 4. **Moved from Now to Next on 11-30** to make room for the three new Now bets.

**Why it matters:** evaluating a group or hierarchy of agents is a High ask from Meta, Wolters Kluwer, Aptiv, Eaton and Accenture. Aptiv asked to store and score a multi-agent workflow as a whole. Accenture marked multi-agent workflow testing as priority 1 (handoffs, shared state, approvals, and the final business action). **Dispute risk:** this has the broadest customer demand of anything moved down, five accounts. The demotion is a capacity call, not a demand call. Stimulation runs with a mock environment (Now) are a prerequisite for testing a workflow end to end, so Next is the natural next step. Session grouping stays a separate cut.

**What we hope to accomplish:** a user who runs several agents together sees that flow as one workflow.

**North star tie:** accounts that will not adopt a per-agent list get a view that matches how their agents run, which makes a second session likely.

### Features and epics

- **Workflow-level grouping** (step 4). Multi-agent flows are grouped and shown as one workflow.

## App usability

**What it is:** product polish that makes AgentScore legible while a user waits and when they read results.

**Why it matters:** long-running actions with no feedback, and technical dimension and eval names, make results hard to trust. Plain-language explanations of traces, evals and failures are a High internal ask (Georgie Zaguirre and the 2026-11-04 session). Tritusa's 11-10 call made the same point: the improvement advice on a 63.4 score was not readable enough to act on. **Dispute risk:** the plain-language failure summary is rated High internally, and the guided first session ends on "score and advice". If the advice has to be readable for step 3, the failure summary belongs on Now, inside Self-serve onboarding.

**What we hope to accomplish:** users always see that an action is progressing, understand every dimension and eval in plain language, and can read in one line why a trace or eval failed.

**North star tie:** supports return use once someone has a score.

### Features and epics

- **Progress bars for all actions.** Every long-running action shows progress.
- **Plain-language descriptions of dimensions and evals.** Every dimension and eval gets a non-technical explanation.
- **Plain-language failure summary.** A short, plain-language summary of why a trace or eval failed and the root cause, shown in the UI.

## JEV / decision model

**What it is:** a hybrid scorer. JEV runs where it applies. The fuller judge runs where it does not. The point is less scoring time and less scoring cost.

**Why it matters:** scoring cost and latency cap how often a user can run. Stimulation testing (Now) multiplies the number of scored runs, which raises the value of a cheaper scorer, and self-serve signup raises the cost exposure. Galileo's decision-model metrics (2026-10-27) are the competitive version of this bet. **Dispute risk:** the expansion of JEV is unconfirmed, and with stimulation runs and self-serve both on Now, cost may force this up. See Open questions.

**What we hope to accomplish:** each eval uses the cheaper model when it is fit for the check, and the judge when it is not, with no drop in the verdict a user would act on.

**North star tie:** cheaper, faster scoring is what makes regular use affordable once more than a handful of agents are connected.

### Features and epics

- **Hybrid JEV and judge.** Use JEV where it applies, and the current judge where it does not, to save scoring time and cost.

## Session grouping

**What it is:** related traces from one agent are grouped into a task or conversation, and the score covers that whole session.

**Why it matters:** a score on one trace misses a multi-step task. The August 24 working session called session-based scoring one of the two highest-priority product gaps. **Dispute risk:** task-based grading (Now) covers the benchmark case, not organic traces, so session grouping is still needed for production traffic. It stays Next, unchanged from before.

**What we hope to accomplish:** a user can score a whole task or conversation, not only a single trace.

**North star tie:** the score matches the unit of work the user cares about, which makes the verdict worth acting on.

### Features and epics

- **Session grouping.** Related traces are grouped into a task or conversation, and the score covers that whole session.

## Platform integrations

**What it is:** connect agents that live on other platforms to AgentScore without the user building trace export themselves. The first platform is Microsoft Copilot (Copilot Studio agents). Others follow once the pattern works. **New on 11-30.**

**Why it matters:** Tritusa asked for native connectors for agents hosted on third-party platforms, Microsoft Copilot and SAP Joule (Medium, 11-10), and Andrew offered a custom connector for whichever platform mattered most to them. Copilot Studio is stated by two of the 11 accounts we have spoken to, Aptiv and Tritusa (External Interest, Agent Stacks), and Tritusa demoed a Copilot Studio agent. Aptiv's Medium row, agents with no exportable traces, is the hard version of the same problem. Workday's Agentforce row (Medium) and Eaton's Azure AI Foundry compatibility row (Medium) are related. Placement: Next, behind the three Now bets. Self-serve onboarding makes a connector more valuable, because a new user on Copilot Studio has no easy way to send traces. **Dispute risk:** this is a single-account Medium ask today. Whether Copilot Studio exposes enough telemetry for scoring is not confirmed, and could make this a spike first.

**What we hope to accomplish:** a Copilot Studio user connects their agent in a few steps and gets a score without writing instrumentation.

**North star tie:** widens the set of users who can reach a first score, since many target users build on platforms where they cannot configure traces.

### Features and epics

- **Microsoft Copilot connector.** Connect Copilot Studio agents so their conversations reach AgentScore as traces, and show up in the first-session flow as a connection option. Starts with a spike on what telemetry Copilot Studio exposes. *(New on 11-30. Answers the Copilot half of the Tritusa connector ask.)*
- **Further platform connectors.** Other platforms once the Copilot pattern is proven. Candidates from the feedback logs: SAP Joule (Tritusa), Salesforce Agentforce (Workday), Azure AI Foundry and Palantir Foundry (Eaton), and platform-managed agents with no exportable traces (Aptiv). Not committed, and not sequenced. *(New on 11-30.)*

# Later

## Trace data protection

**What it is:** keeping sensitive information out of stored traces.

**Why it matters:** Tritusa raised compliance and PII flagging on traces as a High blocker for regulated (bank and pharma) clients. Wolters Kluwer raised data handling concerns, and Eaton asked for a written answer on data handling (High). None was a blocker for the first beta cohort. **Dispute risk:** with self-serve signup on Now, unvetted users send traces without a person checking their data. If that raises exposure, this moves up.

**What we hope to accomplish:** regulated users can send traces without exposing PII or other sensitive data.

**North star tie:** widens the set of users who can adopt AgentScore.

### Features and epics

- **PII and sensitive-data redaction from traces.** Sensitive information is redacted from traces. Treated as separate from AIWS integration.

## AIWS integration

**What it is:** show AgentScore results on agents inside AI Workspace, so a user sees how an agent scores without leaving AIWS. The score and ship decision come from `/v1/tenants/{slug}/agents/{name}/score`.

**Why it matters:** L'Oreal already has AI Workspace and 1M+ agent credits but could not ingest into AgentScore without the Workspace admin team configuring it first. The quality gate adds gate state to the AI Workspace internal read API, which this theme could show next to the score.

**What we hope to accomplish:** once an AIWS agent is scored, its score and ship decision appear next to it, the user is told when new evidence makes a rescore worthwhile, and later can see scoring status and score movement.

**North star tie:** a built-in route to users who already have AI Workspace. It stays in Later because it is marked optional for beta and the owner of the AI Workspace UI has not been engaged.

### Features and epics

- **Score and ship decision next to the AIWS agent.** Once an AIWS agent is scored, show its score and `ship_decision`.
- **"New evidence available. Rescore?" prompt.** A link or button that appears when new traces have arrived since the last score. Open question: a minimum number of new traces before it shows.
- **Later: scoring status.** Show whether a score is running. Open question: can this be done when all AgentScore endpoints are GETs?
- **Later: score change indicator.** An arrow showing how the score moved since the last run.
- **Other AIWS items from the 11-11 entry** (ingest EUS3 production traces, AgentScore as a built-in AIWS agent type, choose agents and workflows to score from AIWS, improve onboarding for AIWS agents). Still undecided: keep, defer or drop.

## Quantitative cost function

**What it is:** the user sees measurable improvements by category, each with a cost impact, backed by a quantitative model that puts a measured dollar or risk value on each improvement. Flow step 14.

**Why it matters:** showing impact such as "saves $X in token spend" proves the value of each improvement. The cost and token report per agent is a High ask from L'Oreal, Tritusa and Meta.

**What we hope to accomplish:** every improvement carries a calculated cost or risk value the user can trust and compare.

**North star tie:** shows beta users the benefit of AgentScore in numbers, the proof-of-value half of the north star.

### Features and epics

- **Measurable improvements by category** (step 14). The user sees improvements by category, each with a cost impact.
- **Quantitative cost function for improvements.** Each generated improvement is valued with a quantitative cost model, for example token spend saved or risk exposure avoided.

## Tenant-wide agent reporting

**What it is:** generate a report for the organization covering all agents in a tenant. Flow step 15.

**Why it matters:** the person who decides what ships needs one view across every agent. Wolters Kluwer asked for bulk and fleet-level scoring (High).

**What we hope to accomplish:** a user generates a single report for all agents in their tenant.

**North star tie:** gives decision makers a reason to keep using AgentScore after the first agent is scored.

### Features and epics

- **Report generation for all agents in a tenant** (step 15). One report covering every agent in the tenant.

# Changes since last roadmap

Since the 11-11 version (`2026-11-11-agentscore-beta-roadmap.md`):

- **Added:**
  - Under Stimulation testing: Task-based grading, Benchmark dataset generation (including the Eaton golden dataset upload), and the mock environment inside Stimulation runs.
  - Under Quality gate: Simpler gate setup.
  - Under Self-serve onboarding: Self-serve signup with no manual approval.
  - New Next theme, Platform integrations: Microsoft Copilot connector first, further connectors after.
- **Moved up, Next to Now:**
  - Stimulation testing, now the number one priority.
  - Tricentis identity, now Tricentis One sign-in, inside Self-serve onboarding.
  - CI check, from Stimulation testing to Quality gate, widened to also read the quality gate state and to fail the build.
- **Moved down, Now to Next:**
  - Workflow management. Five accounts asked for it, so see its dispute note.
- **Merged:**
  - Improved onboarding and Tricentis identity into Self-serve onboarding.
  - The CLI go / no-go feature into the Quality gate CI check.
- **Reworded:** every use of "simulation" in the 11-11 entry is now "stimulation".
- **Stayed:** Quality gate and Internal Tricentis agents on Now. App usability, JEV / decision model and Session grouping on Next, with Platform integrations added beside them. All four Later themes.
- **Dropped:** none.

# Open questions

- **Tricentis One and Trident:** earlier entries say Trident. Is Tricentis One the same sign-in, or a different one? This entry treats them as the same. The Q1 2027 readiness estimate was for the earlier name and needs a refresh.
- **Blocking beyond CI:** this entry covers a CI pass / fail check only. Blocking at deploy time or at runtime (stopping a live agent) is not planned. Confirm that is acceptable, since Aptiv framed alerting as a substitute for auto-shutoff and AgentScore does not control the live agent.
- **Gate to verdict:** Georgie's ask is that a failed security gate stops an agent being marked ready to ship. The gate stays separate from the verdict. Is a link a follow-up?
- **CI and the v1 brief:** the approved quality gate brief ruled out a key-authenticated CI API and native CI integrations. The CI check reopens that. Does the CLI use the existing customer app API and its keys, or does it need a new CI-specific API?
- **Mock environment scope:** which tools and APIs are mocked, who writes the mocks (AgentScore or the user), and how this relates to an agent that runs in a customer's own network (LGT Financial)?
- **Removing manual approval:** what controls replace the approval step (rate limits, scoring credits, abuse checks)? Scoring has a real cost, and free signups raise it.
- **Staging inside stimulation testing:** the three stages can overlap, but which ships first as a usable slice? This entry assumes task-based grading, then synthetic-task runs on a generated dataset, then the mock environment.
- **JEV:** what does JEV expand to? This draft treats it as a cheaper decision model used beside the current judge. Does cost force it up now?
- **Workflow management:** does workflow-level grouping include scoring or testing the workflow as a whole (Aptiv, Accenture), or only showing the group?
- **Plain-language failure summary:** should it, and the progress bars, move into Now under Self-serve onboarding?
- **Safety gate:** the "safety gate" from the 11-11 sync is read here as a pass / fail on stimulation results, separate from the quality gate. Confirm.
- **Which Copilot:** this entry reads Copilot as Microsoft Copilot Studio, the stack Aptiv and Tritusa use. Does it also mean Microsoft 365 Copilot, or GitHub Copilot (scoring those already works through any trace source, per the Resolved row)? Does the first connector start with a spike on available telemetry?
- **Platform integrations placement:** Next is a judgment call from one Medium ask (Tritusa) plus related rows. Should it move to Now, or sit behind the self-serve work?
- **Count of themes:** this entry carries 13 themes, above the usual 4 to 7, because nothing from the 11-11 entry was dropped. Merging Later themes is an option if you want a shorter roadmap.
- **Not on this roadmap, carried from the 11-11 sync and the 11-10 Tritusa call:** on-prem readiness, the ad hoc task idea, the MCP app panel, a UI-first onboarding variant, client-facing report export, compliance packs, and SAP Joule as a committed feature (it is listed as a candidate under Platform integrations).
