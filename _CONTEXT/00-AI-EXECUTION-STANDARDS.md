# AI Execution Standards

This document defines the absolute "World-Class" standard for writing AI execution prompts within the Beyond Sapiens codebase. 

Whenever you ask an AI assistant to "generate execution prompts" or "create an execution plan", the assistant MUST follow these structural pillars to ensure maximum reasoning capability, zero cross-contamination, token efficiency, and an automated quality-of-life workflow.

## 0. The Anatomy of an Execution Plan File
Every execution plan must follow a strict structural hierarchy so the human operator does not accidentally copy metadata (like the Chat Context or Model Choice) into the LLM prompt.

**Correct Structure:**
```markdown
# [Execution Plan Title]

**RECOMMENDED LLM:** [Model]
**REASONING EFFORT:** [Level]

---

## PROMPT [X]: [Task Name]

**CHAT CONTEXT:** Open a **BRAND NEW CHAT** for this prompt.

` ` `text
**PROMPT NAME:** [Filename Without Extension] (Internal session tracking only, please ignore)

**SYSTEM PERSONA & SKILLS:**
Please deeply read the following configuration files and adopt their rules:
... [Rest of the prompt goes here]
` ` `

### WHAT WAS DONE ###
[do not write anything here; I'll write it myself]
### END OF WHAT WAS DONE ###
```
*(Note: Remove the spaces between the backticks in the text block when actually writing prompts.)*

## 1. The Modular Persona & Configuration System (Zero Hardcoding)
Never hardcode full system personas, negative constraints, or notification hooks directly into your generated prompt text. The project uses a modular AI configuration system located in the `_AI_CONFIG\` directory. Every single execution prompt must start by instructing the AI to read its anchor files from disk.

When generating a prompt, you must provide a list of configuration files for the executing LLM to adopt:
- **The Persona:** A highly specific role file (e.g., `_AI_CONFIG/personas/01-brand-architect.md` or `02-spiritual-technologist.md`).
  - *Auto-Generation Rule:* If your execution plan requires a highly specialized role that does not yet exist in the `_AI_CONFIG/personas/` directory, you must generate the `.md` file for that new persona first, save it to the directory, and then reference it in your prompt. Never fall back to hardcoding personas in the prompt.
- **The Constraints:** The global execution standards: `_CONTEXT/00-AI-EXECUTION-STANDARDS.md`.
- **The Execution Hook:** The finalization logic: `_AI_CONFIG/commands/execute.md`.

**Required Prompt Prefix Example:**
```text
**PROMPT NAME:** [Filename Without Extension] (Internal session tracking only, please ignore)

**SYSTEM PERSONA & SKILLS:**
Please deeply read the following configuration files and adopt their rules:
- `_AI_CONFIG/personas/[Specific-Persona].md`
- `_CONTEXT/00-AI-EXECUTION-STANDARDS.md`
- `_AI_CONFIG/commands/execute.md`
```

## 2. Specify the Chat Context & The Waterfall Protocol
When executing a sequence of prompts, the AI must explicitly define the chat boundaries at the top of every prompt block. To prevent catastrophic context bloat and token waste, you must **NEVER** instruct the user to use the "Same Chat" for moving sequentially to different tasks.
- **Every Prompt:** `**CHAT CONTEXT:** Open a **BRAND NEW CHAT** for this prompt.`
- *Note:* If the prompt relies on work from a previous step, instruct the LLM to read the saved `.md` file off the disk (e.g., "Read `_STRATEGY/101-website-positioning-blueprint.md`") instead of relying on chat history.

**Exceptions & Clarifications:**
- **The Revision Exception:** The *only* time you should instruct the user to use the `**SAME CHAT**` is if a subsequent prompt is an explicit, active revision of the exact same piece of work just generated (e.g., "Tweak the 3rd paragraph, it's too aggressive").
- **Ultra Red Team Audits:** Even for deep "Nuclear Red Teaming" or clinical audits, enforce `**BRAND NEW CHAT**` for each distinct feature or threat model being audited. This prevents the LLM from bleeding hallucinated vulnerabilities from one system into another.

## 3. Specify the Model and Reasoning Effort
Every execution plan must declare the recommended LLM and the Reasoning Effort required for the task at the top of the file to balance cost, speed, and capability.

**Model Choice:**
- **Gemini 3.1 Pro (via Antigravity):** Use for prompt engineering, workflow planning, generation of specs, and overall architectural QA / review.
- **GPT-5.5 / Opus 4.8:** Use for ultra red-teaming (clinical boundaries, ZK cryptography) and executing highly complex state-machine logic.
- **Claude Sonnet 4.6:** Use for executing UI cohesiveness, copy updates, and straightforward component refactors.

**CLI Reasoning Effort (Levels 1-4):**
- **(Extra High):** Security, ZK architecture, clinical biology algorithms. Do not optimize for tokens; optimize for absolute perfection.
- **(High):** Performance loops, Zustand state, async memory leaks.
- **Medium:** UI Refactoring, component recipes. 
- **Low:** Minor copy updates or simple typo fixes.

## 4. Token Efficiency & Direct Editing
Never allow the AI to output massive code blocks for manual copy-pasting, as this wastes tokens and introduces human error. Every prompt must include:
> **AGENT INSTRUCTION:** Use your file editing tools to directly modify the files and apply these changes. Do not just output code blocks for me to copy-paste. Provide the exact, fully rewritten code for the affected functions.

*Token Efficiency Rule:* If the task is Level 2 (Medium) or Level 1 (Low) reasoning, you MUST append this instruction to save tokens: *"Do not explain your changes, just silently execute the edits to save tokens."* Do not use this for Level 3 or 4 tasks, as the model needs its "scratchpad" output to reason through complex logic.

## 5. The Auto-Notification Hook
Because Kiro-CLI (and other autonomous agents) can take minutes or hours to execute complex tasks, the user must not be forced to stare at the terminal. Every single prompt MUST end with the following exact instruction to trigger the custom Windows chime and Toast notification:

> **CRITICAL NOTIFICATION RULE: You must ONLY run the notification command `powershell.exe -ExecutionPolicy Bypass -File .\scripts\notify.ps1` as your VERY LAST action. You must run it AFTER you have finished outputting all of your text, reasoning, and summaries. Do not run it while you are still generating text.**

By strictly enforcing these 7 pillars, the codebase maintains 99.9th percentile AI reasoning capabilities while keeping the human workflow frictionless and token-efficient.

## 6. What Was Done
When you create a prompt, below each prompt position the following:
```text
### WHAT WAS DONE ###
[do not write anything here; I'll write it myself]
### END OF WHAT WAS DONE ###
```
The idea is that I will be the one copying and pasting the CLI output into the MD so we can save credits.

## 7. The Waterfall Approach (Context Compounding)
When designing complex content generation pipelines (such as Specs -> Strategy -> Copy), never generate final content without foundational context. 
Structure your execution plans in chronological phases:
- **Phase 1 (Foundation):** Generate the core technical/biological/architectural Specs.
- **Phase 2 (Strategy):** Analyze the industry "Gold Standard" to establish a structural blueprint.
- **Phase 3 (Output):** Use the Specs + the Strategic Blueprint to generate the final copy, assets, or code.

This guarantees the model has compounding, deep context at every step, avoiding superficial or hallucinated outputs.

## 8. The Ironclad Legal Constraint (Trademark & Copyright)
Every single prompt that generates user-facing copy, rituals, or strategy MUST include a hard constraint against intellectual property infringement.
When synthesizing books, notes, or doctrines, you must enforce the following rule in your prompts:
> **CRITICAL LEGAL CONSTRAINT:** You must synthesize the underlying *concepts* from the research notes without directly using any specific terminology, coined phrases, or exact frameworks used by the original authors. You must translate the depth entirely into the Beyond Sapiens Ecosystem (The Translator archetype, bridging 5D to 3D). We cannot violate copyright or trademarks under any circumstances.

## 9. Structural Copy & Formatting Strict Constraints
When generating user-facing copy for the app or website:
- **No Em-Dashes:** Never use an em-dash (`—`) or en-dash (`–`) as a stylistic pause or separator in the copy. Use standard punctuation.
- **No Contrast Cliches:** Never use the "Not X, but Y", "It is not X, it is Y", or "It is X, not Y" rhetorical structure. It is an overused cliché. Express the true value or concept directly without setting up a negative contrast.
