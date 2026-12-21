# Hi, I'm Harry (Aiden) Chou 👋

**I am not a programmer — I designed and operate a local multi-agent console ([Agent Ops Console](https://github.com/akaiguitar-dot/agent-ops-console), Apache-2.0) to direct Claude, Codex, and Gemini on real production projects every day.**

> **Core Principle:** *Spend human judgment only where it matters — once.*  

[![Open Source: Agent Ops Console](https://img.shields.io/badge/Open_Source-agent--ops--console-0969da?style=flat-square&logo=github)](https://github.com/akaiguitar-dot/agent-ops-console)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-2ea44f?style=flat-square)](https://github.com/akaiguitar-dot/agent-ops-console/blob/main/LICENSE)
[![Live Product: City Atlas](https://img.shields.io/badge/Built_With_It-cityatlas.tw-0284c7?style=flat-square)](https://cityatlas.tw)

---

## 0. Why This Exists: The Judgment Layer & Human-Machine Boundary

Running one AI in a chat tab is easy. Running **10+ concurrent shifts across Anthropic Claude, OpenAI Codex, and Google Gemini** on a real codebase immediately hits four structural failures that prompt instructions alone cannot fix:

1. **Silent File Clobbering** — Two agents edit the same directory concurrently; last writer wins and erases verified work without raising an error.
2. **Self-Approved Irreversible Actions** — An agent hallucinates *"deployment approved"* and runs `wrangler deploy`, `rm -rf`, or outbound social API `POST` calls directly.
3. **Decision Fatigue & Chat Noise** — Agents stream hundreds of tool-call lines and re-ask questions the owner already rejected last week, burying the few moments where human judgment actually matters.
4. **Unannounced Quota Collisions** — Parallel shifts hit rolling 5-hour limits or re-pay cold prompt caches until the entire team stalls mid-turn.

My solution is to split responsibilities cleanly across **Code (deterministic rules)**, **AI (execution & analysis)**, and **Human (judgment & final sign-off)**:

| Layer | Who Owns It | Concrete Responsibilities | Why This Boundary Matters |
|---|---|---|---|
| **Judgment & Sign-off** | **Human (Me)** | Set goals, inspect first-look visual samples, answer evidence-backed Decision Cards, approve Deploy Tickets via **iPhone Face ID** | Human attention does not scale; I only touch **3 checkpoints** (goal / sample / final sign-off) |
| **Mechanical Governance** | **Deterministic Code** | Workline card 9-field gate, Git worktree auto-isolation, `PreToolUse` hard firewall, 4-layer secret scan, SHA-256 deploy tickets, quota pacing | Reminders in Markdown drift and get ignored; code gates fail closed (`exit 2`) 100% of the time |
| **Execution & Audit** | **Claude · Codex · Gemini** | Research, code, tests, UI/data builds, 3-AI blind consultations, independent cross-shift peer reviews | Models are replaceable labor; state lives in local files on my host PC, never locked inside one vendor |

![Agent Ops Console System Architecture](https://raw.githubusercontent.com/akaiguitar-dot/agent-ops-console/main/assets/architecture.svg)

---

## 1. End-to-End Operating Workflow (Full Lifecycle)

Every task—from a one-sentence idea in my head to a live production deploy—follows the same closed loop. Nothing relies on an AI "remembering" yesterday's rules.

```mermaid
flowchart TB
    U["1. Owner types ONE goal sentence<br/>"] --> W["2. Workline Card 9-Field Gate (P)<br/>"]
    W --> D["3. Size-Based Model Routing + Auto Worktree (G)<br/>"]
    D --> X["4. Concurrent AI Shifts Execute<br/>"]
    X -->|Big trade-off| C3["3-AI Blind Consultation<br/>"]
    X -->|Blocked / Needs Owner| CG["Mechanical Card Gate<br/>"]
    C3 --> CG
    CG -->|Rejected| X
    CG -->|Passed| INBOX["5. Owner Action Inbox<br/>"]
    X -->|Deploy / Publish| TKT["SHA-256 Deploy Ticket (H)<br/>"]
    TKT --> FACE["iPhone Face ID / Local PIN<br/>"]
    INBOX -->|Approve / Reject / Annotate| JLOG["6. Judgment & Workline Write-Back (C)<br/>"]
    X -->|Deliverable Ready| REV["Independent Peer Review<br/>"]
    REV --> LOG["7. Daily SLO Loop & Automated Build Log (L)<br/>"]
    FACE --> LOG
    JLOG --> W
```

---

## 2. Step-by-Step Operating Playbook (With Diagrams & Real Screenshots)

> **Screenshot honesty note:** Every screenshot below is captured directly from the real, unmodified Windows desktop workbench (`workflow-desktop`, Edge WebView2 shell) running on an isolated off-screen desktop — **not a hand-drawn mockup**. UI labels are in Traditional Chinese; shift names and counts inside the screenshots are de-identified demo fixtures.

---

### Stage 1 · Kickoff Without Markdown Rulebooks (Foundation P — Workline as Prompt)

#### The Problem With Traditional Setup
Most multi-agent setups accumulate dozens of project Markdown files (`CLAUDE.md`, specs, notes) that humans forget to update and agents selectively ignore. Worse, when two shifts edit the same folder on one working tree, the second save silently overwrites the first.

#### How I Actually Operate It
1. I open the main thread and type a single goal sentence (e.g., *"Fix the API cache race condition and add pre-commit secret-scan tests; don't ping me with progress, raise a card only when you need a decision or deploy"*).
2. The engine reads the single-writer state file and automatically builds a **9-field Workline Card** for that track. If any mandatory field is missing, the shift is blocked from opening:

| # | Workline Card Field | What It Enforces Automatically |
|---|---|---|
| 1 | **Goal** | One verifiable objective; prevents scope drift |
| 2 | **Done Criteria** | Split into machine-checkable items + visual items requiring human inspection |
| 3 | **Editable Scope** | Directory allow-list; edits outside scope are flagged in review |
| 4 | **Do-Not-Do** | Hard constraints pulled directly from past owner corrections |
| 5 | **Templates & Benchmarks** | Prevents agents from reinventing visual style from scratch |
| 6 | **Next Step** | Enables automatic hand-off continuation without waiting for me to say *"continue"* |
| 7 | **Dependencies** | Blocks premature dispatch when upstream work is unfinished |
| 8 | **Owner Judgments** | **Key mechanism:** anything I previously rejected is injected here so the next shift never re-proposes it |
| 9 | **Has Look-and-Feel?** | Forces a cheap first-look sample before spending compute on a full render or build |

3. The engine picks the model by objective task size (small tasks → Gemini / Sonnet subagent; medium → Sonnet; large architecture / sensitive paths → Opus + mandatory independent review). When two editing shifts touch overlapping directories, `worktree_guard` automatically spins up an isolated **Git worktree** per shift.
4. In the screenshot below, notice the right-hand shift pane: verbose tool runs collapse into a one-line summary ("9 steps, 1 retried and completed"), and when the agent attempts `npx wrangler deploy`, the shared `PreToolUse` hard guard intercepts it (`exit 2`) and forces the agent to create a deploy ticket (`tkt-deploy-089`) instead.

![Stage 1: Multi-Agent Shift Stream, Auto Worktree Isolation and PreToolUse Hard Guard](https://raw.githubusercontent.com/akaiguitar-dot/agent-ops-console/main/assets/screenshots/01-multi-agent-shifts.png)

---

### Stage 2 · Resolve High-Stakes Trade-offs via 3-AI Blind Consultation

#### Why I Built This Step
Asking one model for an architecture recommendation gives you one blind spot. Manually pasting the same prompt into Claude, ChatGPT, and Gemini tabs turns the human into a copy-paste router.

#### How the Consultation Room Works
```mermaid
flowchart LR
    Q["Owner / Architect<br/>Frames Trade-off + Budget Cap ($1.50)"] --> R1
    subgraph R1["Round 1: Independent Diagnosis"]
        C1["Claude Seat<br/>Architecture & State"]
        X1["Codex Seat<br/>Edge Cases & Concurrency"]
        G1["Gemini Seat<br/>DX & Resource Cost"]
    end
    R1 --> R2["Round 2: Blind Cross-Critique<br/>Each seat critiques anonymized peers"]
    R2 --> SYN["Architect Synthesis<br/>Consensus · Disagreement · Recommendation"]
    SYN --> CARD["One-Click Convert to Decision Card<br/>"]
```

Any panel in the workbench tears off into a native secondary Edge WebView2 window (`wf_tearoff`) so I can place the consultation room on a second monitor, read the consensus/disagreement summary, challenge any seat, or click **"Finalize and turn into decision card"** to turn the verdict into a tracked decision.

![Stage 2: Detached 3-AI Blind Consultation Window](https://raw.githubusercontent.com/akaiguitar-dot/agent-ops-console/main/assets/screenshots/04-tearoff-audit-diff.png)

---

### Stage 3 · Four-Node Low-Noise Routing & The "Needs Your Action" Inbox

#### The Four-Node Protocol
Regardless of whether a shift runs on Claude, Codex, or Gemini, it is only allowed to surface output at **four structured nodes**:

| Node | Audience | What Happens Mechanically | Reaches Main Chat? |
|---|---|---|---|
| **1. Deliver** | Owner + Workline | Registers deliverable file, runs evidence/commit check, updates project table & visual inbox | Yes (≤ 3 lines + Open button) |
| **2. Blocked** | Duty Architect only | Wakes the architect with Question / Options / Recommendation / 1-page HTML | **No** (Architect handles it) |
| **3. Raise Card** | Owner Action Inbox | Passes through mechanical **Card Gate** (7 allowed reasons + stakes-table HTML + duplicate & past-judgment check) | Only if Card Gate **PASSES** |
| **4. Closeout** | Archive & Audit | Writes 6-section handoff summary, moves temp files out, pushes branch | **No** (Status pill only) |

#### The 7 Allowed Reasons to Interrupt Me (`card_gate.py`)
An agent cannot raise a Decision Card just because it feels uncertain. Every card must carry **one of 7 verifiable reason codes** plus a **1-page self-contained HTML brief** whose very first section is a 4-column stakes table (**Cost / Pros / Cons / Urgency**):

| Reason Code | Meaning | Required Machine-Checked Evidence |
|---|---|---|
| `spend` | Costs money | `amount > 0` + `payee` |
| `publish` | External public action | `target` registered in `card-gate-outlets.json` |
| `deploy` | Production deployment | `target` enabled in `deploy-targets.json` |
| `reverse_direction` | Overturning a prior decision | Existing `supersedes` card ID or rule reference |
| `pick_look_or_hands_on` | Visual taste or UX feel | At least **2 distinct real screenshots/samples** |
| `irreversible` | Cannot be undone via Git | Verified file `path` not tracked in Git |
| `new_large_work` | > half-day or cross-project | Approved proposal ID or recent dated owner quote |

Everything that passes lands in the **Needs Your Action** inbox below: Decision Cards with one-click options, SHA-256 Deploy Tickets, and Visual Deliverable Cards where I click **Open**, **Accept**, or **Annotate & Request Changes**.

![Stage 3: Action Inbox, Decision Cards, Deploy Tickets and Visual Deliverable Review](https://raw.githubusercontent.com/akaiguitar-dot/agent-ops-console/main/assets/screenshots/02-action-inbox-tickets.png)

---

### Stage 4 · Defense-in-Depth Safety & Biometric Face ID Deploy Tickets (Foundation H)

Prompt rules can always be forgotten or talked around. Therefore, every irreversible action is blocked **outside the LLM**, enforced identically across Claude, Codex, and Gemini:

```mermaid
sequenceDiagram
    autonumber
    participant AI as AI Shift (Claude / Codex / Gemini)
    participant Guard as Shared PreToolUse Guard (guards/)
    participant Store as Local Ticket Store & Secret Scan
    participant Phone as Mobile Console (CF Worker + D1)
    participant Owner as Owner (iPhone Face ID)
    participant Runner as Out-of-Session Scheduled Runner

    AI->>Guard: Attempts `npx wrangler deploy` or `rm -rf`
    Guard-->>AI: BLOCKED (exit 2) — fail-closed across all 3 providers
    AI->>Store: Runs `deploy_ticket.py prepare` (locks target + commit + artifact SHA-256 + HTML brief)
    Store->>Phone: Syncs pending ticket digest & brief
    Owner->>Phone: Reviews stakes brief → approves with WebAuthn ES256 (UP + UV Face ID)
    Phone-->>Runner: Signed approval snapshot
    Runner->>Store: Single-claim transition (`approved` → `deploying`)
    Runner->>Runner: Re-hashes build files on disk (1-byte tamper = immediate ABORT)
    Runner-->>Owner: Executes allow-listed command & logs immutable receipt
```

Four independent layers back this up:
1. **Out-of-Repo Credential Vault**: API keys and tokens live outside the repo and are stripped from child CLI environments (`ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY` removed before spawn).
2. **0.3-Second Hook Tamper Watch**: The engine hashes the guard files every 300 ms so no shift can weaken its own guard.
3. **4-Layer Pre-Commit Secret Scanner**: Checks exact vault strings, all 3 byte-aligned Base64 substrings (catching keys hidden inside `data:` URIs), SHA-256 digests, and 11 token formats without ever printing matched secret text.
4. **Read First, Act Second**: External tools like Gmail are wired **read-only** (3 search/get tools only); anything outbound (sending, posting, deploying) stops at the ticket boundary.

---

### Stage 5 · Measured Workline Progress & Decide-Once Memory (Foundation C)

I never judge progress by how confident an AI sounds in chat. The **Progress** panel reads directly from single-writer state files and Git telemetry: who is currently running, real 7-day Git commit counts, latest commit SHA, 24-hour SDK spend/tokens (`budget-ledger.json`), open cards, and archived closeout summaries.

Every approval, rejection, or correction I make is appended to `judgments.jsonl` with my **original words** and what I was looking at. When a new shift opens on that workline tomorrow—even on a different AI provider—the engine injects my past judgments automatically so I never pay the cognitive tax twice.

![Stage 5: Single-Writer Worklines, Measured Git Commits and 24h Spend Attribution](https://raw.githubusercontent.com/akaiguitar-dot/agent-ops-console/main/assets/screenshots/03-quota-and-worklines.png)

---

### Stage 6 · Cross-Provider Quota Governance, File Locks & Thin Clients (Foundation L & G)

```mermaid
stateDiagram-v2
    [*] --> Healthy: 5h & 7d utilization < 70%
    Healthy --> Warning: >= 70% (surface amber alert)
    Warning --> Throttled: >= 85% (throttle heavy Opus, route to Sonnet/Gemini/Codex)
    Throttled --> Paused: 100% turn budget or provider window hit
    Paused --> AutoResume: Reset timestamp + 20s elapsed
    AutoResume --> Healthy: Resume queued worklines automatically
```

- **Hands-Off Host, Thin Clients**: The desktop PC at home runs the engine, shifts, scheduler, headless browser, and GPU 24/7 with no screen needed. My laptop (primary client, can sleep/close anytime) and iPhone (secondary client for reviewing briefs and Face ID signing) stay thin.
- **Idle Cache Discipline**: Prompt caches go cold after ~1 hour. Shifts idle past that threshold are closed automatically instead of paying to rebuild context.
- **Heavy Compute Offload**: Video / 3D frame rendering is routed to cloud GPU (Colab) with heartbeat recovery; local stays reserved for single-frame previews and fast tests.

![Stage 6: Rolling Quota Pacing, Directory Claim Locks and Workstation Health](https://raw.githubusercontent.com/akaiguitar-dot/agent-ops-console/main/assets/screenshots/05-quota-dashboard.png)

---

## 3. Verified Production Telemetry & Honest Gaps

Rather than marketing claims, every number below is mechanically counted from the production workspace (full counting rules and reproducible commands in [`agent-ops-console/METRICS_PROVENANCE.md`](https://github.com/akaiguitar-dot/agent-ops-console/blob/main/METRICS_PROVENANCE.md)):

| Proof Dimension | Verified Production Measurement | What It Demonstrates |
|---|---|---|
| **Single-Day Hard Blocks (`2026-11-15`)** | **285 blocked actions** — secrets `124` · rules `70` · deploy `39` · delete `26` · publish `7` · other `19` | Mechanical guards actively catch real mistakes every day; prompt reminders alone would have leaked or deployed |
| **Independent Peer Reviews** | **138 audits** (`73` pass / `65` fail) — caught **101 P1** & **394 P2** findings (`57` reviews caught ≥ 1 P1) | Nearly half of first-pass agent deliveries contain defects caught before hitting `master` |
| **Automated Test Coverage** | **10,490 tests** across 7 console suites (`ops-core` 4,645 · `console-scripts` 2,251 · `engine` 1,383 · `desktop-bridge` 986 · `architect-sdk` 526 · `console-mcp` 366 · `mobile-worker` 333); **1,538** standalone offline tests in the OSS repo | Zero-runtime-dependency governance core verified offline with no network or API keys |
| **Cross-Provider Shift Split (`as of 11-19`)** | **965 shifts** (`205` Claude · `209` Codex · `143` Gemini · `408` early role-named); total reached **1,067 shifts** as of `2026-11-24` | Genuine multi-provider daily production, not a single-model demo |
| **Human Decision Latency (`as of 11-19`)** | **784 unique decision cards** (`104` via mobile Face ID); median answer time **5.0 min**, p90 **38 min** | Evidence-backed 1-page briefs make mobile decision-making fast and low-friction |

#### What Is Honestly Not Closed Yet
1. **Self-improvement loop proposes but does not yet verify outcomes**: The nightly loop has logged **45** improvement ledger items, but **0 / 45** have a filled-in post-change verification verdict (*worked / didn't / reverted*). Closing this feedback loop is actively in progress.
2. **Owner reply latency misses its own target**: On `2026-11-18`, 58 owner messages had **0 missed replies**, but p95 latency was **756.7 s** vs. the **300 s** target.
3. **Token saving is mechanism, not a claimed percentage**: While routing, one-sentence starts, and 1-hour idle closures are live in code, a dedicated rework-burn ledger is still being built—so I make **no** *"saved X%"* claim.

---

## 4. What Changed Since Late November (2026-11-24 to 2026-12-21)

Counts below are re-counted mechanically on `2026-12-21` with the same rules as section 3 (shift summaries on disk, deploy ledger, stored judgments).

| Metric | `2026-11-24` | `2026-12-21` |
|---|---|---|
| Console days / workflow days | 45 / 98 | **72 / 125** |
| Shifts closed (summary files) | 1,067 | **1,626** |
| Deploy ledger entries | 192 | **531** |
| Stored owner judgments | 962 | **984** |
| Worklines under governance | 35 | **41** |

**1. Multi-AI collaboration got a real escalation path.** A shift that gets stuck no longer pings me: it calls `ask_architect`, and a duty architect agent answers or turns it into a one-page decision card. Deliverable reports wake the architect in the same turn. *Known gap:* Codex and Gemini shifts cannot call it yet because their guard files are locked, so that change goes through a separate guarded landing.

**2. The daily pipeline keeps running without me.** A nightly inventory feeds a morning report. Engine restarts are routine (about 12 s, running shifts re-attach, then a liveness probe and a waker-version check). Console upgrades only ship as content-locked Face ID tickets bound to a source commit.

**3. Independent review loop, run on the console's own code.** Every delivery is reviewed by a separate shift on two axes (rules and spec) in one pass, then re-checked once. This month's example: this very profile pipeline failed round 1 with 4 P1 findings (a bad CLI flag that would have crashed the weekly card, an empty-week check that never fired, over-broad highlight rules, an overlapping share image), was fixed with a test per finding, and passed round 2.

**4. City Atlas keeps shipping on top of it.** [City Atlas](https://cityatlas.tw) is the live product built and operated with the console. This month the transit app (`bus.cityatlas.tw`) got two deploys through Face ID tickets, and I validated a bus terminal-holding strategy on two weeks of real arrival data (11-10 to 11-24): holding at the rail-station terminal cut loop-start delay variance by **65%**, and the official timetable underestimates measured trip time (41 vs 71 min).

**5. Contest results.** The transit app was the core of my entry at the Hsinchu Smart Sandbox AI contest and took **third place** (2026-11-27). Since then the console has been used to read the full rule text of three more Taiwan AI / smart-city contests and draft 2027 prep plans, wired into automatic reminders.

**6. Honest results, including the ones that did not pan out.**
- *Context Mode* plugin, real trial: hard guards coexisted 10/10, but peak context only -5.6% for **+29% cost** and 27 to 61 turns, so **not adopted**.
- The full-suite tests had **8 red** after a busy week; all fixed and shipped through an upgrade ticket.

---

## 5. Weekly Operations Log

This section is refreshed automatically once a week (Sunday night) from my workline reports and deliveries—like a live engineering journal of the console running real projects.

<!-- DAILY_LOG:START -->
<!-- Generated automatically on 2026-12-21 19:30 +08:00 · sanitized from local workline ledger -->

**Telemetry as of `2026-12-21`:** Day **72** console / Day **125** workflow · **1,629** shifts closed · **41** worklines · **535** deploy tickets · **984** stored judgments · **1,538** OSS offline tests

### `2026-12-21` (35 update(s) · 23 shifts · 12 deploy(s) · 11 review(s))
- **`Runtime & Reliability`** — Added an `ask_architect` channel: a blocked shift now asks the duty architect agent instead of pinging the owner, and deliverable reports wake the architect in the same turn. Codex / Gemini shifts cannot call it yet (their guard files are locked) - logged as a known gap.
- **`Runtime & Reliability`** — Engine restart is now routine: back up in ~12 s with running shifts re-attached, then a liveness probe and a waker-version check both pass.
- **`Competition Research & Strategy`** — Contest research: pulled the full rule text of three Taiwan AI / smart-city competitions, wrote a 2027 prep plan for each, and wired them into automatic expiry reminders.
- **`Open Source`** — Shipped console upgrades through content-locked deploy tickets: a ticket binds its source commit and is rejected if HEAD moved or a listed file is dirty.
- **`Workbench UI`** — Cleared 8 red tests in the full suite and shipped the fix through a Face ID upgrade ticket.
- **`Workbench UI`** — Real trial of the Context Mode plugin (2.2.23): hard guards coexisted 10/10, but peak context -5.6% came with +29% cost and 27 -> 61 turns. Verdict: not adopted; reasons and rollback kept on file.

### `2026-12-20` (4 update(s) · 42 shifts · 25 deploy(s) · 23 review(s))
- Active tracks: Agent Ops Console · Open Source (2), Agent Ops Console · Workbench UI (2)

### `2026-12-16` (11 update(s) · 41 shifts · 22 deploy(s) · 5 review(s))
- **`Live Transit App`** — Deployed a `bus.cityatlas.tw` update via a mobile Face ID deploy ticket.

> *Auto-generated weekly from local workline logs via `daily_profile_log.py` — focused on what broke, what was measured, and what shipped (filtered through a fail-closed privacy & secret gate before publish).*
<!-- DAILY_LOG:END -->

---

## Featured Open Source & Live Projects

- **[Agent Ops Console](https://github.com/akaiguitar-dot/agent-ops-console)** *(Apache-2.0)* — Open-source showcase of the multi-agent operations console above: 5-pillar offline demo (`run_demo.bat` / `demo_showcase.py`, 60 seconds, zero dependencies, no API key required), 1,538 offline tests, shared `PreToolUse` hard guards, and WebAuthn Face ID deploy ticket verifier.
- **[City Atlas](https://cityatlas.tw)** — Live civic spatial-data platform for Greater Hsinchu (18 townships on a unified 125m grid, real-time transit tracking at [bus.cityatlas.tw](https://bus.cityatlas.tw), and 3D urban evolution) built and operated daily by the AI team above.

---

## Connect

- **Open Source**: [github.com/akaiguitar-dot/agent-ops-console](https://github.com/akaiguitar-dot/agent-ops-console)
- **Live Platform**: [cityatlas.tw](https://cityatlas.tw)
- **Email**: [hello@cityatlas.tw](mailto:hello@cityatlas.tw)
- **Location**: Hsinchu / Zhubei, Taiwan
