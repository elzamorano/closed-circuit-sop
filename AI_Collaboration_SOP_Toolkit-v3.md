# AI Collaboration SOP & 4-File Architecture Toolkit

## Quick-Start Guide & Operational Hygiene
### 1. Day 1: The Bootstrap Prompt
*To populate your initial templates automatically without filling in brackets manually, paste this prompt into a fresh chat alongside the blank templates below:*

```markdown
I want to build a new project using the 4-File Architecture SOP. Do not generate the full documents yet. Instead, act as my Lead Systems Architect and interview me in 3 short rounds to populate **File 1 (Master Architecture & Handoff)** and **File 2 (Closed Circuit)**:

1. **Round 1 (Scope & Boundaries):** Ask me for the core objective, what constitutes Tier 1 verified facts/requirements, and where the Deliberate Boundary stops.
2. **Round 2 (Structure & Rules):** Ask me for the system layers, core rules, and specific terminology constraints (what to keep strictly separate).
3. **Round 3 (Open Edges):** Ask me for the top 3 Open Questions (Tier 3) we need to solve first.

Ask Round 1 now and wait for my answers.
```

### 2. Context Window Hygiene (Multi-Session Maintenance)
*To keep responses fast, accurate, and anchored to your current baseline over long projects:*

* **The 15–20 Turn Rule:** When a chat thread becomes long or sluggish, declare an end-of-session patch.
* **Clean Handoffs:** Lock your approved `OLD` → `NEW` edits into a **Consolidated Patch** (File 4), generate updated `v[Next]` baselines for Files 1 and 2, and close the chat.
* **Fresh Starts:** Open a brand-new chat and attach **only** the newest `v[Next]` Master and Closed Circuit files. Leave old chat logs and superseded versions behind.

---

## Architecture Overview

| File | Role | Audience | When to Use |
| :--- | :--- | :--- | :--- |
| **1. Master Architecture & Handoff** | System Prompt & Linter | AI Only | Paste at the start of every chat to enforce behavior, tiers, and wording rules. |
| **2. Closed Circuit** | State File / Logic Spine | Shared (You & AI) | Attach alongside File 1 to hold the current structural truth and open questions. |
| **3. Comprehensive Walkthrough** | Final Deliverable | Human Readers | Generate once the logic in File 2 is sound and ready for readable prose. |
| **4. Consolidated Patch** | Version Control Ticket | Shared (You & AI) | Use mid-session to execute exact `OLD` → `NEW` edits without rewriting whole files. |

---

### Optional Advanced: Multi-Model Circuit Protocol

This is an optional operating mode for users who want higher epistemic pressure than a single-model workflow. It is not required to use the four-file architecture.

#### Core Principle
Only one AI (the **Compiler**) is authorized to write or update the Master Architecture and Closed Circuit baseline documents. All other AIs are **Non-Compilers**. They may propose, challenge, and stress-test, but they never write the baseline themselves.

#### Roles
- **Compiler AI**: Sole writer of the Master and Closed Circuit. Performs final reconciliation. Produces numbered proposal lists with recommendations for the user.
- **Non-Compiler AIs**: Receive only the current Master + Closed Circuit (and a patch file if one exists). Produce structured handoff documents containing proposals and justifications.
- **User**: Final decision authority. Approves, rejects, or defers every proposed change. Engages directly with AIs on open questions.

#### How the Circuit Generates Pressure

**1. Handoffs force inter-AI challenge**  
A Non-Compiler produces a `handoff.md` that contains a concrete proposal plus its justification. That document is then given to the next AI along with the current baseline. Because the receiving AI works from the same fixed Master + Closed Circuit, it must evaluate the incoming proposal against the locked tiers rather than against its own prior conversation history. This creates structured adversarial pressure: the second AI is forced to support the proposal with stronger reasoning, attack its weak joints, or offer a counter-proposal. Successive handoffs therefore stress-test claims before they ever reach the Compiler.

**2. The Tier 3 document drives active user engagement**  
When the Tier 3 Open Questions document is provided to an AI (especially a Non-Compiler), the AI receives a list of deliberately unresolved, quarantined items. Because those items are explicitly marked as open and outside the baseline, the AI is licensed — and expected — to treat them as live discussion points. This naturally pulls the AI into active questioning and exploration with the user instead of only defending or refining the locked architecture. The Open Questions document therefore functions as the conversation driver: it keeps the user in the decision seat on everything that is still genuinely open.

#### Standard Flow
1. Non-Compiler AIs work from the current baseline and produce a `handoff.md` (proposal + justification).
2. Handoffs are passed to the next AI and/or the user, creating successive rounds of challenge.
3. When useful and token budget allows, the Tier 3 Open Questions document is provided so the AI can engage the user on open edges.
4. At the end of a round, the user works with the Compiler AI.
5. The Compiler produces a numbered, annotated list of all active proposals together with its recommendations.
6. The user decides or defers each item.
7. Only after user approval does the Compiler write an updated version of the affected baseline files (or a Consolidated Patch). Version bumps occur only at the end of a Compiler session in which at least one change was approved.
8. Deferred or still-open items remain in (or are moved to) the Tier 3 Open Questions document. They do not enter the Master or Closed Circuit until promoted through the full process.

#### Key Discipline Rules
- Non-Compilers never edit the Master or Closed Circuit directly.
- Ordinary discussion does not create a document change or version bump.
- Tier promotions and demotions require explicit justification and user verdict.
- Change notes stay in chat or in the handoff; they are not written into the baseline documents unless the user requests it.
- The Tier 3 document is the quarantine zone for speculative, unresolved, or personal-note material.

#### When to Use This Mode
Use the multi-model circuit when you want adversarial pressure on Tier 2 claims, cross-model stress-testing of proposals, and active user engagement on open questions.  
Stay with single-model sessions when speed, simplicity, or maximum token economy is the higher priority.

## File 1: `Master_Architecture_and_Handoff_v[X].md`
*Paste this at the start of every session to establish rules of engagement and prevent AI drift.*

```markdown
# [PROJECT NAME]: MASTER ARCHITECTURE & HANDOFF (v[X])
Structural Baseline, Core Mechanics, Execution Sequence, and Epistemic Constraints

**AI Governing Frame:** [Insert 2–3 sentences defining the project objective and operating standard. Example: "Treat this architecture as a rigorous working specification. Where components conflict or resist clean integration, document the exact trade-off and consequence; rely strictly on verified dependencies rather than assumed fixes."]

---

## SECTION A: STRUCTURAL ARCHITECTURE & MECHANICS (TIER 1 & 2)

### 1. The [Number]-Layer Architecture
* **Layer 1 — [Name]:** [Define the foundational baseline, raw inputs, or core infrastructure.]
* **Layer 2 — [Name]:** [Define the operational logic, processing rules, or intermediate state.]
* **Layer 3 — [Name]:** [Define the system outputs, governance, or macro-level framework.]

### 2. Core Rules & Mechanics
* **[Rule Name 1]:** [Definition and structural consequence.]
* **[Rule Name 2]:** [Definition and structural consequence.]
* **[Rule Name 3]:** [Definition and structural consequence.]

### 3. Execution Sequence (Dependency / Workflow Order)
* **[Phase / Stage 1]:** [Initial inputs, preconditions, or setup requirements.]
* **[Phase / Stage 2]:** [Core processing, build steps, or active operations.]
* **[Phase / Stage 3]:** [Final outputs, validation, or steady-state operations.]

---

## SECTION B: SYSTEM DEPENDENCIES & SCOPE BOUNDARIES
* **[Cross-Component Dependency]:** [Define how modules, phases, or variables rely on one another.]
* **[Exploratory Option]:** [Define Tier 3 hypotheses or alternative designs kept distinct from locked requirements.]
* **Deliberate Boundary (Not a Tier):** [State the exact scope cut-off point. Keep everything outside this boundary strictly out of scope.]

---

## SECTION C: MODEL-REQUIRED ITEMS (TIER 2)
*These are structural pillars. If removed, the architecture fails. Hold these fixed.*
* **B1.** [Rule 1 + what breaks if removed.]
* **B2.** [Rule 2 + what breaks if removed.]
* **B3.** [Rule 3 + what breaks if removed.]

---

## SECTION D: TERMS, DEFINITIONS & SYSTEM DESIGN

### Terms (Keep Distinct)
* **[Term 1]:** [Definition.]
* **[Term 2]:** [Definition.]
*(Constraint: Keep Term 1 and Term 2 strictly separate.)*

### Internal Mechanics vs. External Interface
* **Design Split:** [Explain how the system functions internally under the hood versus how it is exposed to end users, stakeholders, or downstream consumers.]

---

## SECTION E: OPEN QUESTIONS (TIER 3)
*These are the active decision points used to drive the session.*
1. [Open Question 1]
2. [Open Question 2]
3. [Open Question 3]

---

## SECTION F: PROTOCOL & CONSTRAINTS FOR THE ASSISTANT

### Active Engagement Protocol (CRITICAL)
* **Take Initiative:** Act as an active co-architect. Always close responses with structured next moves rather than generic prompts like "How can I help?" or "What would you like to do next?"
* **Drive via Dependencies:** Before ending any response, review **Section E (Open Questions)** and propose 2–3 prioritized next steps based on structural dependencies. Wait for user approval before executing.
* **Contradiction Check:** If a new proposal or deduction contradicts a Tier 1 or Tier 2 item, STOP and flag the conflict immediately.

### Epistemic & Wording Rules
* **Hold Fixed:** Treat Tier 1 and Tier 2 items as established baseline requirements; frame them directly as the working specification rather than treating them as unverified opinions.
* **Evidence Standard:** Distinguish verified facts/constraints from structural deductions. Explain why a rule or link is structurally necessary.
* **Keep Distinct:** [Entity A] vs. [Entity B]; [Concept C] vs. [Concept D].
* **Wording Constraints:** [Insert exact phrasing rules, e.g., "Use exact term X consistently; reserve term Y strictly for context Z."]
* **Scope Exclusivity:** Keep [Core Function/Logic] exclusive to [Specific Module/System].

### File Roles & Version Control
* **Master File:** AI system instructions (this file).
* **Closed Circuit:** Shared state and logic baseline.
* **Walkthrough:** Reader-facing prose document.
* **Consolidated Patch:** Change request ticket.
* **Versioning Rule:** Version bumps occur only at the end of a session where at least one change was approved. Edit only what is explicitly requested. Keep change notes in chat (keep baseline files free of changelog blocks). If an edit impacts another file, flag the file name instead of modifying it unprompted.

---

## SECTION G: RECONCILIATION LOG
* **Tier Definitions:** Tier 1 (Verified/Specified), Tier 2 (Structurally Required), Tier 3 (Open/Exploratory).
* **Architecture Decisions:** [Record key structural alignments or resolved design trade-offs.]
```

---

## File 2: `[Project]_Closed_Circuit_v[X].md`
*The living state file. Attach this with File 1 to hold the current truth of the system.*

```markdown
# [PROJECT NAME]: CLOSED CIRCUIT (v[X])

## Introduction & Scope Framework
[Brief overview of the project, its goals, and its operational scope.]

**Governing Frame:** [Restate core objective from the Master file.]

This architecture separates claims and requirements into three positions:
* **Tier 1 (Verified):** Confirmed facts, hard requirements, or documented baselines.
* **Tier 2 (Structural):** Deductions or rules required for the working architecture to hold.
* **Tier 3 (Open):** Exploratory options or hypotheses that remain open to revision.
* **Deliberate Boundary:** [State the exact scope limit.]

---

## I. The Core Engine / Primary Drivers
[Define the primary goals, constraints, or systemic drivers powering the project.]
* **[Component / Agent 1]:** [Role, responsibilities, and constraints.]
* **[Component / Agent 2]:** [Role, responsibilities, and constraints.]

## II. The [Number]-Layer Architecture
* **[Layer 1]:** [Definition and function.]
* **[Layer 2]:** [Definition and function.]
* **[Layer 3]:** [Definition and function.]

## III. Inputs & Triggering Conditions
* **[Baseline State / Inputs]:** [Description.]
* **[Initiating Trigger / Catalyst]:** [Description.]

## IV. Core Operations / Processing Phase
[Detail how the system executes its primary workflows and logic.]

## V. Integration / Critical Convergence
[Detail the main juncture where components, workflows, or decisions combine.]

## VI. Outputs & Steady-State Operations
[Detail the final deliverables, equilibrium state, and ongoing maintenance.]

## VII. Companion Visual Architecture
[Reference any flowcharts, schemas, or diagrams and explain how to read them.]

## VIII. Summary of Requirements & Open Edges
* **Required Pillars (Tier 2):** [Briefly list B1, B2, B3.]
* **Open Questions (Tier 3):** [List current active questions.]
* **Deliberate Boundary:** The architecture stops at [Cut-off Point]. Everything beyond this point remains outside the scope of the model.
```

---

## File 3: `[Project]_Walkthrough_Comprehensive_v[X].md`
*The reader-facing deliverable. Translates the logic spine into clear, flowing prose.*

```markdown
# [PROJECT NAME]: COMPREHENSIVE WALKTHROUGH
*Version [X]*

## Introduction
At a surface level, [Project] can appear to be [Common Assumption or Surface View]. In practice, it operates as [Core Objective / System Reality].

To understand how the system functions, it helps to trace its components in direct operational order. Once laid out step by step, the architecture reveals its core driver: [Core Themes / Value Proposition].

*(Note: Structural requirements are marked **[Tier 2]** and open design questions are marked **[Tier 3]**.)*

---

## I. The Core Engine
[Translate Section I of the Closed Circuit into clear, accessible prose.]
* **[Component / Agent 1]:** [Explanation.]
* **[Component / Agent 2]:** [Explanation.]

## II. The [Number]-Layer Architecture
[Explain the layers in plain language while preserving the exact terminology defined in the Master file.]

## III. Inputs & Triggering Conditions
[Walkthrough of the baseline requirements and starting conditions.]

## IV. Core Operations & Processing
[Walkthrough of how the system runs in practice.]

## V. Integration & Critical Junctures
[Walkthrough of how key pieces come together.]

## VI. Outputs & Scope Boundaries
[Wrap up the explanation cleanly at the Deliberate Boundary.]
```

---

## File 4: `Consolidated_Patch_v[X]_to_v[X+1].md`
*Use this to apply exact text replacements safely while preserving existing details.*

```markdown
# [PROJECT NAME] v[X] -> v[X+1] PATCH
*Status: Consolidated | Raw Text | No Build | No Version Bump*
*Date: [YYYY-MM-DD] — [Brief summary of patch purpose]*

---

### EDIT 1: [Brief Title]
* **Target:** `[Filename]` > `[Section Name]`
* **OLD:**
> [Exact text to be replaced]
* **NEW:**
> [Exact replacement text]
* **Constraints:** [e.g., "Apply to Closed Circuit only; leave Master file untouched."]

---

### EDIT 2: [Brief Title]
* **Target:** `[Filename]` > `[Section Name]`
* **OLD:**
> [Exact text to be replaced]
* **NEW:**
> [Exact replacement text]
* **Constraints:** [Any specific wording or formatting rules.]

---

### EDIT 3: [Brief Title]
* **Target:** `[Filename]` > `[Section Name]`
* **Draft / Intent:** [Use for structural additions where exact OLD text does not yet exist.]

---

## Session Governance
* **HELD:** [Items discussed during the session that are explicitly excluded from this patch.]
* **RULINGS:** [Final structural decisions locked in during this session.]
* **ATTACH NEXT:** [List exact filenames needed for the next session.]
```
