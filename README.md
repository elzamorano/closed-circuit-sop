# Closed-Circuit SOP: 4-File Epistemic Architecture for AI Collaboration

**Author:** Emilio Zamorano  
**Version:** 3.0  
**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

---

## Overview

The **Closed-Circuit SOP** is a lightweight, zero-code documentation framework designed to prevent context drift, silent overwrites, and hallucinated connections during complex, multi-session AI projects.

Standard chat sessions degrade once a project spans multiple conversations or exceeds a single context window: the AI forgets earlier constraints, blends speculation into established facts, or rewrites working sections when asked for minor edits. This framework solves that by externalizing project memory into four plain-text Markdown files that work across any LLM interface (Claude, ChatGPT, Gemini, or local models).

---

## Why Use This Framework?

* **Platform-Agnostic & Zero-Setup:** Requires no IDE plugins, APIs, or coding environment—just plain Markdown files attached or pasted into standard web chats.
* **Strict Epistemic Tiers:** Separates **Tier 1** (verified facts/requirements), **Tier 2** (structurally required deductions), and **Tier 3** (open exploratory questions) so speculative ideas never contaminate your core baseline.
* **Deliberate Boundaries:** Enforces an explicit scope cut-off point, preventing the AI from inventing resolutions or wandering outside your project parameters.
* **Safe Version Control:** Uses targeted `OLD` → `NEW` patch tickets instead of full-document rewrites, protecting your baseline from accidental deletions.

---

## Repository Structure

| File | Role | Audience | Purpose |
| :--- | :--- | :--- | :--- |
| `01_Master_Architecture_and_Handoff_v[X].md` | System Prompt & Linter | AI Only | Establishes rules of engagement, epistemic tiers, wording constraints, and active engagement protocols. |
| `02_[Project]_Closed_Circuit_v[X].md` | State File / Logic Spine | Shared (Human & AI) | Holds the current verified baseline, core mechanics, and active Tier 3 open questions. |
| `03_[Project]_Walkthrough_Comprehensive_v[X].md` | Reader Deliverable | Human Readers | Translates the dense logic of the Closed Circuit into clear, accessible prose. |
| `04_Consolidated_Patch_v[X]_to_v[X+1].md` | Change Request Ticket | Shared (Human & AI) | Executes exact `OLD` → `NEW` replacements mid-session without regenerating full documents. |

---

## Optional Advanced: Multi-Model Circuit Protocol

For users who want additional epistemic pressure through multi-model collaboration, the toolkit includes an optional protocol for coordinating multiple AI systems.

It establishes a **Compiler/Non-Compiler** distinction, structured handoffs, independent challenge rounds, and explicit user approval of baseline changes. It is optional; the four-file architecture works independently.

**[Read the full Multi-Model Circuit Protocol](AI_Collaboration_SOP_Toolkit-v3.md#optional-advanced-multi-model-circuit-protocol)**

---

## Quick Start

### 1. Day 1: Automated Setup (Bootstrap Prompt)
Open a fresh chat, attach or paste the blank **Master** and **Closed Circuit** templates, and send the following prompt:

```markdown
I want to build a new project using the 4-File Architecture SOP. Do not generate the full documents yet. Instead, act as my Lead Systems Architect and interview me in 3 short rounds to populate **File 1 (Master Architecture & Handoff)** and **File 2 (Closed Circuit)**:

1. **Round 1 (Scope & Boundaries):** Ask me for the core objective, what constitutes Tier 1 verified facts/requirements, and where the Deliberate Boundary stops.
2. **Round 2 (Structure & Rules):** Ask me for the system layers, core rules, and specific terminology constraints (what to keep strictly separate).
3. **Round 3 (Open Edges):** Ask me for the top 3 Open Questions (Tier 3) we need to solve first.

Ask Round 1 now and wait for my answers.
```

### 2. Multi-Session Maintenance (Context Window Hygiene)
* **The 15–20 Turn Rule:** When a thread becomes long or sluggish, declare an end-of-session patch.
* **Clean Handoffs:** Lock approved `OLD` → `NEW` changes into a **Consolidated Patch** (`File 4`), generate updated `v[Next]` baselines for Files 1 and 2, and close the chat.
* **Fresh Starts:** Start a new chat and attach **only** the newest `v[Next]` Master and Closed Circuit files. Leave old chat logs and superseded versions behind.

---

## Citation & License

This work is licensed under the **Creative Commons Attribution 4.0 International License (CC BY 4.0)**. You are free to use, adapt, and share these templates for any purpose, provided appropriate credit is given to the author.

**Suggested Citation:**
> Zamorano, E. (2026). *Closed-Circuit SOP: 4-File Epistemic Architecture for AI Collaboration* (v3.0).

---

## Published Methodology — Version 3.0

Emilio Zamorano (2026). *Closed-Circuit SOP: 4-File Epistemic Architecture for AI Collaboration.*

[https://doi.org/10.5281/zenodo.25144891](https://doi.org/10.5281/zenodo.25144891)

The formal methodology is archived on Zenodo. This repository provides the accompanying materials for practical implementation.
