# 04 - Universe Content Migration and Structure Plan

**RECOMMENDED LLM:** Claude Sonnet 4.6 (for fast component refactoring and copy updates)
**REASONING EFFORT:** Level 2 (Low/Medium)

---

## PROMPT 1: Beyond Sapiens Copy Integration

**CHAT CONTEXT:** Open a **BRAND NEW CHAT** for this prompt.

```text
**PROMPT NAME:** 01-universe-migration-beyond-sapiens

**SYSTEM PERSONA & SKILLS:**
Please deeply read the following configuration files and adopt their rules:
- `_AI_CONFIG/personas/02-spiritual-technologist.md`
- `_CONTEXT/00-AI-EXECUTION-STANDARDS.md`
- `_AI_CONFIG/commands/execute.md`

**AGENT INSTRUCTION:**
We are migrating the existing Beyond Sapiens copy into the new Universe HTML Architecture.

1. Read the existing copy in `../beyond-sapiens/` and `_STRATEGY/`.
2. Open `_UNIVERSE-WEBSITES/beyond-sapiens-build/index.html` (this will be created by the scaffold).
3. Inject the copy into the semantic HTML flow using the global `.h1`, `.lead`, and `.body` typography tokens.
4. Ensure no prohibited lexicon ("hack", "solution", "users", em-dashes) exists in the copy, according to the doctrine rules.
5. Create placement markers for the visual assets (`<div class="asset">`) where appropriate based on the Universe Design System rules.

Use your file editing tools to directly modify the `.html` file. Do not just output code blocks for me to copy-paste.

Do not explain your changes, just silently execute the edits to save tokens.

**CRITICAL NOTIFICATION RULE: You must ONLY run the notification command `powershell.exe -ExecutionPolicy Bypass -File .\scripts\notify.ps1` as your VERY LAST action. You must run it AFTER you have finished outputting all of your text, reasoning, and summaries. Do not run it while you are still generating text.**
```

### WHAT WAS DONE ###
[do not write anything here; I'll write it myself]
### END OF WHAT WAS DONE ###

---

## PROMPT 2: Master Plant Dieta Content Migration

**CHAT CONTEXT:** Open a **BRAND NEW CHAT** for this prompt.

```text
**PROMPT NAME:** 02-universe-migration-master-plant-dieta

**SYSTEM PERSONA & SKILLS:**
Please deeply read the following configuration files and adopt their rules:
- `_AI_CONFIG/personas/02-spiritual-technologist.md`
- `_CONTEXT/00-AI-EXECUTION-STANDARDS.md`
- `_AI_CONFIG/commands/execute.md`

**AGENT INSTRUCTION:**
We need to migrate the Master Plant Dieta content into the new architecture. 

1. Read the exact live copy from the `.md` files inside `_UNIVERSE-WEBSITES/RAW-CONTENT/master-plant-dieta/`. There are multiple pages (index, about, preparation, etc.).
2. Open `_UNIVERSE-WEBSITES/master-plant-dieta-build/index.html` (created by the scaffold).
3. **CRITICAL CONSTRAINT:** You must NOT change, edit, or improve ANY of the copy. Your only job is to convert the raw text into the new semantic HTML layout using the `.h1`, `.lead`, `.body`, `.asset`, and `.mockup` token structures.
4. Setup the Plant Library Hub grid using the `.mockup` or `.asset` component structures.

Use your file editing tools to directly modify the `.html` file. Do not just output code blocks for me to copy-paste.

Do not explain your changes, just silently execute the edits to save tokens.

**CRITICAL NOTIFICATION RULE: You must ONLY run the notification command `powershell.exe -ExecutionPolicy Bypass -File .\scripts\notify.ps1` as your VERY LAST action. You must run it AFTER you have finished outputting all of your text, reasoning, and summaries. Do not run it while you are still generating text.**
```

### WHAT WAS DONE ###
[do not write anything here; I'll write it myself]
### END OF WHAT WAS DONE ###

---

## PROMPT 3: Pure Presence Content Migration

**CHAT CONTEXT:** Open a **BRAND NEW CHAT** for this prompt.

```text
**PROMPT NAME:** 03-universe-migration-pure-presence

**SYSTEM PERSONA & SKILLS:**
Please deeply read the following configuration files and adopt their rules:
- `_AI_CONFIG/personas/02-spiritual-technologist.md`
- `_CONTEXT/00-AI-EXECUTION-STANDARDS.md`
- `_AI_CONFIG/commands/execute.md`

**AGENT INSTRUCTION:**
We need to migrate the Pure Presence content into the new architecture. 

1. Read the exact live copy from the `.md` files inside `_UNIVERSE-WEBSITES/RAW-CONTENT/pure-presence/`. There are multiple pages (index, science, support).
2. Open `_UNIVERSE-WEBSITES/pure-presence-build/index.html` (created by the scaffold).
3. **CRITICAL CONSTRAINT:** You must NOT change, edit, or improve ANY of the copy. Your only job is to convert the raw text into the new semantic HTML layout using the `.h1`, `.lead`, `.body`, `.asset`, and `.mockup` token structures.
4. Extract the relative pages logically into semantic hubs based on the raw content, using the global components.

Use your file editing tools to directly modify the `.html` file. Do not just output code blocks for me to copy-paste.

Do not explain your changes, just silently execute the edits to save tokens.

**CRITICAL NOTIFICATION RULE: You must ONLY run the notification command `powershell.exe -ExecutionPolicy Bypass -File .\scripts\notify.ps1` as your VERY LAST action. You must run it AFTER you have finished outputting all of your text, reasoning, and summaries. Do not run it while you are still generating text.**
```

### WHAT WAS DONE ###
[do not write anything here; I'll write it myself]
### END OF WHAT WAS DONE ###
