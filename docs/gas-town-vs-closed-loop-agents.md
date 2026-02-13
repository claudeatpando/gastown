# Gas Town vs. Closed-Loop Agents: A Comparative Analysis

**Date:** 2026-02-13

---

## 1. System Summaries

### Gas Town (Steve Yegge, Jan 2026)

Gas Town is a **multi-agent coding orchestrator** designed for experienced developers (Stage 7-8) who already run 10+ Claude Code instances daily. It coordinates 20-30 parallel AI coding agents through a hierarchy of specialized worker roles (Mayor, Deacon, Witness, Refinery, Polecats, Dogs, Crew), all backed by a Git-based data plane called Beads.

The core abstraction is the **MEOW stack** (Molecular Expression of Work): work is expressed as Beads (atomic issues), composed into Epics (hierarchies), Molecules (sequenced workflows), Protomolecules (templates), and Formulas (TOML workflow definitions). Agents maintain persistent identities across ephemeral Claude Code sessions through Git-backed state. The system's propulsion mechanism (GUPP) ensures work continues even when sessions crash or context windows fill up.

Gas Town optimizes for **throughput over perfection** -- it's an industrial coding factory where some work gets lost, some gets duplicated, and the focus is on creation and correction at the speed of thought. The human is the Overseer: a product manager feeding an "Idea Compiler" with designs and plans.

**Tech:** Go binary (`gt`), tmux UI, Git+Beads data plane, Claude Code (Opus 4.5). Cost: multiple Claude Code Max subscriptions (~$200+/month each).

### Closed-Loop Agents (Vox, Feb 2026)

The Closed-Loop Agent system is a **multi-agent business operations platform** designed for solo developers and small teams who want AI agents running a company's daily operations -- social media, content creation, research, and analysis. It coordinates 3-6 agents with distinct personas (Boss, Analyst, Hustler, Writer, Wildcard) through a centralized proposal-based work loop.

The core abstraction is the **closed loop**: Triggers fire -> Proposals are submitted -> Missions are approved -> Steps are executed by workers -> Events are emitted -> Reactions create new proposals -> cycle repeats. All state lives in a relational database (SQLite/Supabase). A heartbeat (every 5 minutes) drives the system forward, evaluating trigger rules, processing reaction queues, recovering stale tasks, and promoting insights.

The system has rich social simulation: agents hold structured conversations (standups, debates, watercooler chats), build memories from experience, maintain evolving relationships with pairwise affinity drift, and develop evolving voice/personality traits over time.

**Tech:** Node.js/TypeScript, PostgreSQL (Supabase) or SQLite, Vercel serverless, VPS workers. Cost: ~$8/month fixed + $10-20/month LLM API usage.

---

## 2. Comparison Matrix

| Dimension | Gas Town | Closed-Loop Agents |
|-----------|----------|-------------------|
| **Primary Domain** | Software development (coding, merging, testing, releasing) | Business operations (social media, content, research, analysis) |
| **Target User** | Expert developers (Stage 7-8) already running 10+ agents | Solo devs / beginners who can talk to an AI coding assistant |
| **Agent Count** | 20-30 concurrent agents | 3-6 agents |
| **Agent Model** | All agents are Claude Code instances with role prompts | Agents are personas backed by LLM API calls (not full coding agents) |
| **Orchestration Style** | Hierarchical with supervisory layers (Mayor > Witness > Polecats) | Flat hub-and-spoke (heartbeat + proposal service at center) |
| **Work Unit** | Bead (Git-backed JSON issue) | Mission Step (DB row with kind + status) |
| **Workflow Abstraction** | Molecules: Turing-complete, composable, loopable, gate-able | Missions with linear step sequences; reaction chains for multi-step |
| **Data Plane** | Git (JSONL + SQLite via Beads) | Relational DB (SQLite or PostgreSQL/Supabase) |
| **Persistence Model** | Git commits = permanent ledger; Wisps for ephemeral work | DB rows with status columns; heartbeat audit trail |
| **Propulsion / Scheduling** | GUPP: "If there is work on your hook, YOU MUST RUN IT" + Deacon daemon heartbeat + nudges | Heartbeat cron (every 5 min) + trigger rules + reaction matrix |
| **Work Assignment** | `gt sling` to workers' hooks; Convoys for tracking | Proposal -> auto-approve -> mission -> queued steps -> worker poll |
| **Merge/Conflict Handling** | Dedicated Refinery agent manages merge queue (MQ) | N/A (agents don't write code to shared repos) |
| **Agent Identity** | Persistent identity in Git via Agent Beads; survives session crashes | Persistent identity in DB; static agent definitions |
| **Agent Memory** | Implicit via Git history + Bead state; agents read hooks/mail on startup | Explicit 5-type memory system (insight, pattern, strategy, preference, lesson) with confidence scores |
| **Agent Relationships** | Not a core feature; agents have roles, not social dynamics | Dynamic affinity system (0.10-0.95) with drift per conversation |
| **Agent Conversations** | Not structured; agents communicate via Beads mail/messaging | 16 conversation formats (standup, debate, watercooler, etc.) with turn-taking and voice modifiers |
| **Agent Personality** | Role-defined via prompts; no evolution | Rule-driven voice evolution derived from accumulated memory |
| **Human Interface** | tmux (session switching, status bars, activity feeds) | Web dashboard (pixel-art office, mission playback, signal feed) |
| **Safety / Guardrails** | "Fish fall out of the barrel" -- accepts chaos, optimizes for throughput | Cap gates at proposal entry, daily quotas, circuit breakers, probability-gated memory |
| **Error Recovery** | NDI (Nondeterministic Idempotence): just throw more agents at it | Heartbeat recovers stale steps (30+ min); circuit breaker after 3 failures |
| **Cost Model** | Multiple Claude Code Max subscriptions ($200+/mo each); "don't use if you care about money" | $8/mo VPS + ~$10-20/mo LLM API; designed for frugality |
| **Maturity Stance** | "17 days old, 75k lines, 2000 commits, 100% vibe coded" | Tutorial-grade: production patterns with beginner-friendly explanations |
| **UI** | tmux (terminal) | React SPA with pixel-art visualization |
| **Plugin System** | Formula-based plugins run by Dogs/Deacon in patrol loops | Policy-table driven; everything configurable via JSON key-value |
| **Scaling Strategy** | Add more Polecats; federation to cloud workers (planned) | Add more workers per step kind; OpenClaw as secondary autonomous layer |

---

## 3. Architectural Insights

### 3.1 The Heartbeat Problem: Two Different Solutions

Both systems face the same fundamental challenge: **how do you keep autonomous agents moving forward?**

Gas Town solves it with **GUPP** -- a principle baked into every agent's prompt ("if there is work on your hook, YOU MUST RUN IT") combined with a hierarchical heartbeat cascade (daemon -> Boot the Dog -> Deacon -> other workers). When prompting alone fails (Claude Code's "miserable politeness"), Gas Town falls back to `gt nudge`, literally typing into tmux sessions to kick agents awake. It's a brute-force solution that accepts the unreliability of LLMs and compensates with redundant pinging.

Closed-Loop Agents solves it with a **centralized heartbeat cron** that fires every 5 minutes and runs 6-7 deterministic jobs. The heartbeat doesn't persuade agents to work -- it evaluates conditions, creates proposals, and queues work. Workers are simple poll loops that atomically claim steps. There's no "convincing" involved because the agents don't have persistent sessions that can get stuck.

**Insight:** Gas Town's approach is more ambitious but more fragile -- it must overcome the impedance mismatch between prompt instructions and actual agent behavior. Closed-Loop Agents sidesteps this entirely by keeping the scheduling layer deterministic and only using LLMs for content generation.

### 3.2 Identity and Persistence: Git vs. Database

Gas Town stores everything in Git via Beads. Agent identities, hooks, mail, molecules, wisps -- all are Beads backed by JSONL files committed to Git. This gives a permanent, auditable, tamper-evident history, and means agents can survive across sessions because their entire state is in the repo.

Closed-Loop Agents uses a relational database. Agent identities are config-defined, and all runtime state (proposals, missions, steps, events, memory, relationships) lives in SQLite/PostgreSQL rows.

**Insight:** Git-as-data-plane is a novel choice that provides durability and auditability for free, but introduces complexity (merge conflicts in data files, repository bloat, the need for Wisps to avoid committing orchestration noise). The relational approach is simpler and more queryable but lacks the content-addressable history that Git provides. Gas Town's choice is driven by necessity -- when your agents are 20+ coding agents all writing to the same repos, Git is already the coordination substrate, so using it for orchestration state is natural. Closed-Loop Agents' choice is driven by its domain -- business operations that don't touch Git repos.

### 3.3 Throughput vs. Precision

The two systems embody fundamentally different philosophies about autonomous agent work:

**Gas Town: Throughput-first.** Accept that some work will be lost, duplicated, or botched. The Refinery exists because merge conflicts are expected and constant. The Witness exists because workers get stuck. "Fish fall out of the barrel." The bet is that raw volume compensates for error rate, and the human's job is to keep the factory fed, not to inspect every widget.

**Closed-Loop Agents: Precision-first.** Every proposal goes through cap gates and quota checks. Workers atomically claim steps (no duplicates). Memories require minimum confidence (0.55) to be saved. Relationship drift is clamped to +/-0.03 per conversation. The system is designed to never run away, never waste resources, and always be auditable.

**Insight:** This isn't just a philosophical difference -- it reflects the domains. Software development tolerates rework (you can always revert a commit), but social media operations don't (you can't un-tweet). Gas Town can afford to be sloppy because Git provides a safety net. Closed-Loop Agents must be precise because its output is public-facing.

### 3.4 Social Simulation: Missing vs. Central

Gas Town has no concept of agent relationships, personality evolution, or structured conversations. Agents communicate via Beads mail, which is transactional ("here's your work, do it"). The closest thing to a conversation is `gt seance`, where a worker asks its predecessor for context -- but that's a pragmatic workaround, not a social feature.

Closed-Loop Agents makes social dynamics a first-class feature. The conversation system (16 formats, weighted speaker selection, affinity-based turn-taking), the relationship system (pairwise drift logs, interaction type modulation), and the voice evolution system (rule-driven personality derived from memory) together create agents that feel like a team rather than a workforce.

**Insight:** Gas Town's agents are **workers** -- they have roles, not personalities. Closed-Loop Agents' agents are **characters** -- they have voices, relationships, and evolving perspectives. Gas Town's approach is appropriate for coding work where personality would be a distraction. Closed-Loop Agents' approach is appropriate for content and communication work where personality is the product.

### 3.5 The Workflow Spectrum

Gas Town's MEOW stack offers arguably the most sophisticated workflow abstraction in the current agent ecosystem. Molecules are Turing-complete, composable, loopable, and gate-able. You can define Formulas in TOML, cook them into Protomolecules, instantiate them into Molecules, and compose them with other Molecules. The Rule of Five formula demonstrates this power -- wrapping any workflow with 4 additional review passes.

Closed-Loop Agents' workflow model is deliberately simple: a Mission has Steps, Steps are executed sequentially, and the reaction matrix creates chains between missions. There's no workflow composition, no loops, no gates. The complexity lives in the trigger/reaction rules, not in the workflow structure.

**Insight:** Gas Town's sophistication comes from necessity -- when you're running 20-disc Tower of Hanoi as a proof of concept, you need Turing-complete workflows. But for "draft a tweet, then post it", a simple step chain plus reactions is sufficient and far more accessible. The right abstraction level depends on the complexity of the work being orchestrated.

### 3.6 Human Role: Overseer vs. Observer

In Gas Town, the human is an **active participant** -- an Overseer who designs features, files plans, slings work to agents, monitors convoys, kicks stuck workers, and manages the tmux sessions. Gas Town is "hands-on-the-wheel" and requires significant elbow grease.

In Closed-Loop Agents, the human is a **passive observer** once the system is configured -- watching the pixel-art office, reviewing the signal feed, occasionally tweaking policy values. The system runs autonomously with 6 agents holding 10+ meetings a day without babysitting.

**Insight:** Gas Town amplifies an expert's capacity; Closed-Loop Agents automates a process. Gas Town is a power tool; Closed-Loop Agents is an appliance. This maps directly to their complexity profiles: Gas Town demands deep expertise but offers unbounded leverage; Closed-Loop Agents demands minimal expertise but has bounded output.

---

## 4. Synthesis: What Each System Gets Right

### Gas Town's Key Innovations
- **Git as universal data plane** -- eliminating the need for a separate state store by leveraging what coding agents already use
- **GUPP + NDI** -- a practical (if imperfect) solution to the "agent sessions die" problem that plagues all long-running agent systems
- **Molecule composability** -- workflows that can be templated, composed, and instantiated, enabling reusable orchestration patterns
- **Graceful degradation** -- the system works with any subset of its components running

### Closed-Loop Agents' Key Innovations
- **Single proposal entry point** -- all work flows through one pipeline with consistent gates, eliminating the "bypass safety" footgun
- **Memory with confidence scoring** -- structured knowledge extraction from experience, not just chat history
- **Dynamic affinity system** -- agent relationships that evolve from interactions, creating emergent social dynamics
- **Progressive complexity** -- you can start with 3 agents and 4 tables and incrementally add each chapter's features

### What a Hybrid System Might Look Like

The strongest version of a multi-agent system would combine:
- Gas Town's **workflow composability** (MEOW stack) with Closed-Loop Agents' **proposal gatekeeping** (cap gates, quotas)
- Gas Town's **persistent agent identity across sessions** with Closed-Loop Agents' **structured memory and learning**
- Gas Town's **hierarchical supervision** (Witness, Deacon) with Closed-Loop Agents' **reaction matrix** for agent-to-agent interaction
- Gas Town's **Git-backed durability** for coding work with Closed-Loop Agents' **relational queryability** for operational analytics

The fundamental lesson from both systems is the same: **autonomous agents need external structure.** Neither system trusts agents to self-organize. Both impose rigid external loops -- GUPP hooks and Deacon patrols in Gas Town, heartbeat crons and proposal pipelines in Closed-Loop Agents -- that keep the system moving independent of any individual agent's behavior. The difference is in grain size: Gas Town orchestrates at the workflow-step level with AI supervisors, while Closed-Loop Agents orchestrates at the task level with deterministic code.

---

## 5. Ratings (1-5 Scale)

| Dimension | Gas Town | Closed-Loop Agents |
|-----------|:--------:|:------------------:|
| **Codebase Simplicity** | 2 | 4 |
| **System Resilience** | 3 | 4 |
| **Extensibility** | 4 | 3 |
| **Autonomous Agent Achievement** | 3 | 4 |

### Codebase Simplicity

**Gas Town: 2/5** -- 189k lines of Go, 100% vibe coded, never read by its creator. Seven agent roles, the full MEOW stack (Beads, Epics, Molecules, Protomolecules, Formulas), tmux orchestration, Git-as-data-plane. The learning curve is steep -- Yegge himself needed 25+ pages just to explain "the barest basics."

**Closed-Loop Agents: 4/5** -- 4 core tables, one proposal entry point, workers are simple poll loops. The article is literally a build tutorial a beginner can follow. Each chapter adds one feature independently. The mental model (trigger -> proposal -> mission -> step -> event -> reaction -> loop) fits in one sentence.

### System Resilience

**Gas Town: 3/5** -- NDI (Nondeterministic Idempotence) is clever: if it crashes, throw another session at it. But GUPP doesn't always work ("Claude Code is so miserably polite"), requiring nudge hacks and Boot the Dog just to keep the Deacon alive. The system tolerates failure by design, but it also *produces* a lot of failure that it then has to tolerate.

**Closed-Loop Agents: 4/5** -- Heartbeat jobs are try-catch isolated. Workers have circuit breakers (3 failures = auto-disable). Stale steps are recovered. Atomic claiming prevents duplicate work. Cap gates prevent runaway behavior. The weak point is the single heartbeat cron -- if that dies, the whole system flatlines.

### Extensibility

**Gas Town: 4/5** -- Formulas in TOML can define arbitrary workflows. The Mol Mall concept (a marketplace for workflow templates) shows the path to an ecosystem. Plugins run as molecule steps in patrol loops. The composability of the MEOW stack means you can wrap any workflow with additional steps (e.g., Rule of Five). The limitation is that everything must live in the Gas Town/Beads universe.

**Closed-Loop Agents: 3/5** -- Adding a new agent is a config entry. Adding a new step kind is a new worker file. Trigger rules and reaction patterns are JSON in the policy table. But workflows are flat (mission -> steps), so complex orchestration patterns require chaining through the reaction matrix, which gets indirect fast. No workflow composition or templating.

### Autonomous Agent Achievement

**Gas Town: 3/5** -- It achieves impressive *scale* of autonomy (20-30 agents running overnight), but requires heavy human involvement -- the Overseer must design features, file plans, sling work, kick stuck workers, and manage tmux. The agents don't decide *what* to work on; they execute what the human feeds them. It's autonomy of execution, not autonomy of intent.

**Closed-Loop Agents: 4/5** -- Agents propose their own work (initiative system), react to each other's output (reaction matrix), learn from outcomes (memory), evolve their personalities (voice evolution), and maintain relationships (affinity drift). The system genuinely runs without babysitting. The trade-off is narrower scope -- it's autonomous within a bounded domain (content/social), not open-ended.

### Bottom Line

Gas Town is a **power tool for experts** -- high ceiling, high floor, high cost. Closed-Loop Agents is a **well-designed appliance** -- lower ceiling, but accessible, resilient, and genuinely autonomous within its domain.
