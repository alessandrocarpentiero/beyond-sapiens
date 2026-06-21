# Linear Execution Workflow for Beyond Sapiens

This document serves as the canonical guide for translating our extensive markdown-based planning architecture into hyper-focused execution using Linear.

## Core Hierarchy Mapping

Our repository acts as the **"Source of Truth"** for deep context, philosophy, and long-term planning. Linear acts as the **"Engine of Execution"** for momentum, accountability, and velocity.

| Linear Concept | Beyond Sapiens Context | Example |
| :--- | :--- | :--- |
| **Workspace** | The Parent Company | `Beyond Sapiens` |
| **Team** | A Major Product or Division | `She Flows` (Identifier: `SHF`) |
| **Project** | A specific numbered execution plan | `Website Signup Flow` (from `128-website-signup-flow-execution-plan.md`) |
| **Issue** | An atomic task or checklist item | `Implement Fibonacci spacing cadence on hero section` |
| **Sub-issue** | A nested sub-task within an issue | `Create SVG icon for step 1 of spacing cadence` |
| **Milestone** | Major phases within a large Project | `Phase 1: Frontend`, `Phase 2: Content Integration` |
| **Cycle** | Timeboxed momentum constraint | `Cycle 1` (1-2 week sprint) |
| **Backlog** | Future-depth notes & untriaged ideas | Deep lore, premium audio scripts, v2.0 ideas |

---

## The Workflow Loop

### 1. Project Initialization (Planning -> Linear)
When a new `.md` execution plan is finalized in the `_PLANNING` directory:
1. Create a **Project** in Linear under the appropriate Team (e.g., `She Flows`).
2. **Crucial:** In the Linear Project Description, paste a direct link to the canonical markdown file. (e.g., `Reference: _PLANNING/128-website-signup-flow-execution-plan.md`).
3. Set a target milestone or target date for the project.

### 2. Issue Generation & Sub-tasks (Checklists -> Issues)
Break down the checklist items within the `.md` execution plan into atomic Linear Issues.
* **Sub-issues:** If an issue has smaller sub-components (like nested bullet points in your markdown checklists), create them as **Sub-issues** inside the parent Issue. This keeps the Project view clean while allowing granular tracking.
* **Milestones:** If a Project is massive (e.g., "i18n Foundation"), group your issues into **Project Milestones** to represent distinct phases of execution.
* **Atomic Scope:** An issue (or sub-issue) must be completable within 1-2 days. If it's larger, break it down.
* **Labels:** Use custom labels for clarity:
  * `Frontend`, `Backend`, `Copywriting`
  * `AI-Task` (Tasks specifically designed to be passed to Codex/Opus/Gemini)
  * `Founder-Review` (Tasks requiring executive approval before merging)

### 3. The Execution Cycle (Momentum)
To avoid the "vague spiritual app" failure mode, we enforce strict operational sharpness using Cycles.
* **Enable Cycles** in the Team settings.
* Only pull issues into the active Cycle that you *commit* to finishing.
* Everything else lives in the Backlog or the Project view.

### 4. Code & Git Integration (The AI Synergy)
Since we utilize an ultra-high engineering stack with multiple AI agents running concurrently:
* **Connect GitHub to Linear.**
* When starting work, branch off using the Linear issue ID: `git checkout -b SHF-42-fibonacci-spacing`
* When an AI agent or a human commits code, prefix the commit message: `git commit -m "SHF-42: implement spacing system"`
* This automatically updates Linear, moves the issue to "In Progress," and eventually "Done" when the PR merges, requiring zero manual status updates.

---

## Handling "Future Depth" (Triage & Backlog)
The `_PLANNING` directory contains profound, long-term visions (e.g., `sacred-intimacy-fertility-and-light-child-notes.md`). 
* **Do not clutter the active Cycle with these.**
* Create high-level placeholder issues for these visions and send them straight to the **Backlog**.
* Use Linear's **Triage** view to quickly log ideas that occur during execution, then review them weekly to decide if they become active Projects or remain in the Backlog.

## Summary Checklist for Daily Ops
- [ ] Ensure the AI agents have read `_CONTEXT` and the specific `_PLANNING` file.
- [ ] Pick up the top priority Issue from the current Linear Cycle.
- [ ] Prefix all Git branches and commits with the Linear Issue ID (e.g., `SHF-XXX`).
- [ ] Merge to `main`, letting Linear auto-resolve the issue.
