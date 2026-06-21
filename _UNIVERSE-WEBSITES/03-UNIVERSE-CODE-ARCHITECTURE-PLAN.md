# 03 - Beyond Sapiens Universe Code Architecture

**RECOMMENDED LLM:** Opus 4.8
**REASONING EFFORT:** Level 3 (Medium)

---

## PROMPT 1: The Vanilla Web Framework Scaffold

**CHAT CONTEXT:** Open a **BRAND NEW CHAT** for this prompt.

```text
**PROMPT NAME:** 01-universe-code-architecture-scaffold

**SYSTEM PERSONA & SKILLS:**
Please deeply read the following configuration files and adopt their rules:
- `_AI_CONFIG/personas/07-staff-frontend-engineer.md`
- `_CONTEXT/00-AI-EXECUTION-STANDARDS.md`
- `_AI_CONFIG/commands/execute.md`

**AGENT INSTRUCTION:**
We need to generate the baseline HTML scaffolding and directory structure for the Beyond Sapiens Universe. The benchmark is She Flows (vanilla HTML/CSS/JS, no heavy frameworks, maximum performance).

1. Generate a standardized folder structure script in a new file `_UNIVERSE-WEBSITES/scaffold.js` that we can run to initialize new Universe websites. 
2. The script should use Node's `fs` to generate:
   - `index.html` (with Semantic HTML5 tags, `[data-brand]` attributes injected onto `<body>`)
   - `assets/css/` (containing imports for global tokens and components)
   - `assets/js/` 
   - `assets/img/`
3. Generate the core layout template `_UNIVERSE-WEBSITES/universe-layout-template.html`. This file must include:
   - Optimized `<head>` with preload directives for fonts and CSS.
   - Core layout containers (`<header>`, `<main class="flow">`, `<footer>`).
   - The exact semantic `<figure>` and `<picture>` structures required for our `.asset` plates.

Use your file editing tools to directly modify the files and apply these changes. Do not just output code blocks for me to copy-paste.

Do not explain your changes, just silently execute the edits to save tokens.

**CRITICAL NOTIFICATION RULE: You must ONLY run the notification command `powershell.exe -ExecutionPolicy Bypass -File .\scripts\notify.ps1` as your VERY LAST action. You must run it AFTER you have finished outputting all of your text, reasoning, and summaries. Do not run it while you are still generating text.**
```

### WHAT WAS DONE ###
[do not write anything here; I'll write it myself]
### END OF WHAT WAS DONE ###
