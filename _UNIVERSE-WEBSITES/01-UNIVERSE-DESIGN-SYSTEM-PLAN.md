# 01 - Beyond Sapiens Universe Design System

**RECOMMENDED LLM:** Opus 4.8
**REASONING EFFORT:** Level 3 (Medium)

---

## PROMPT 1: Global CSS Token Generation & Theming

**CHAT CONTEXT:** Open a **BRAND NEW CHAT** for this prompt.

```text
**PROMPT NAME:** 01-universe-design-system-tokens

**SYSTEM PERSONA & SKILLS:**
Please deeply read the following configuration files and adopt their rules:
- `_AI_CONFIG/personas/07-staff-frontend-engineer.md`
- `_CONTEXT/00-AI-EXECUTION-STANDARDS.md`
- `_AI_CONFIG/commands/execute.md`

**AGENT INSTRUCTION:**
We are implementing the visual strategy for the Beyond Sapiens Universe. The architecture dictates a "warm paper holding lamplight" aesthetic that completely avoids "tech product" tropes (no hard white `#FFFFFF`, no pure black `#000000`, no hard border boxes).

1. Review the reference CSS from She Flows (`../shakti-shiva/_WEBSITE/site/assets/css/tokens.css` and `base.css`) to understand the vanilla CSS variable structure for dual-mode survival (light mode / dark mode).
2. Create a global `_UNIVERSE-WEBSITES/assets/css/universe-tokens.css` that establishes the core properties shared by ALL websites (typography scales, fluid spacing, shadow elevations, micro-animations, media queries).
3. Underneath the global tokens, create brand-specific theme overrides in the same file. You must fine-tune the specific colors and typography for each to make them absolutely stellar:
   - `[data-brand="beyond-sapiens"]`: Primary color scheme for the Hub website. Establish an elegant, grounded color palette distinct from She Flows.
   - `[data-brand="master-plant-dieta"]`: Primary color scheme for the Dieta branch. Incorporate deep jungle greens and earthy tones as the user requested "different colors and fonts". 
   - `[data-brand="pure-presence"]`: Primary color scheme for the Pure Presence site. Create an incredibly clean, minimalist, expansive aesthetic.
   - For all data-brands, ensure custom font stack definitions are uniquely tailored but incredibly high-quality (Google Fonts like Inter, Outfit, etc.).

Use your file editing tools to directly modify the `.css` files and apply these changes. Do not just output code blocks for me to copy-paste. Provide the exact, fully rewritten code for the affected functions.

**CRITICAL NOTIFICATION RULE: You must ONLY run the notification command `powershell.exe -ExecutionPolicy Bypass -File .\scripts\notify.ps1` as your VERY LAST action. You must run it AFTER you have finished outputting all of your text, reasoning, and summaries. Do not run it while you are still generating text.**
```

### WHAT WAS DONE ###
[do not write anything here; I'll write it myself]
### END OF WHAT WAS DONE ###

---

## PROMPT 2: The UI Component Library (Assets & Mockups)

**CHAT CONTEXT:** Open a **BRAND NEW CHAT** for this prompt.

```text
**PROMPT NAME:** 02-universe-design-system-components

**SYSTEM PERSONA & SKILLS:**
Please deeply read the following configuration files and adopt their rules:
- `_AI_CONFIG/personas/07-staff-frontend-engineer.md`
- `_CONTEXT/00-AI-EXECUTION-STANDARDS.md`
- `_AI_CONFIG/commands/execute.md`

**AGENT INSTRUCTION:**
Now we will generate the global component library that ensures cohesiveness across the Universe.

1. Review the `.asset` and `.mockup` patterns from She Flows (`../shakti-shiva/_WEBSITE/site/assets/css/components.css`). Notice the use of borderless plates, soft slate shadows, feathered `.hero__backdrop`, and full-bleed `.section__bg`.
2. Create `_UNIVERSE-WEBSITES/assets/css/universe-components.css`. 
3. Implement the Universe-standard component classes based on the She Flows benchmark:
   - The warm media system: borderless `.asset` containers grounded by soft shadows that hook into our global CSS tokens.
   - The UI display system: a global `.mockup` device frame (no hard borders, gentle corners, mode-aware interior) for honest shipped-screen renders.
   - Typography components: Global `.h1`, `.lead`, and `.body` utility patterns that inherit from the `[data-brand]` token overrides.

Use your file editing tools to directly modify the `.css` files and apply these changes. Do not just output code blocks for me to copy-paste. Provide the exact, fully rewritten code for the affected functions.

**CRITICAL NOTIFICATION RULE: You must ONLY run the notification command `powershell.exe -ExecutionPolicy Bypass -File .\scripts\notify.ps1` as your VERY LAST action. You must run it AFTER you have finished outputting all of your text, reasoning, and summaries. Do not run it while you are still generating text.**
```

### WHAT WAS DONE ###
[do not write anything here; I'll write it myself]
### END OF WHAT WAS DONE ###
