# Sprint 02: LinkedIn Profile Repositioning

**Model Choice:** Claude Opus 4.8
**Reasoning Effort:** Level 3 (High)

## Phase 1: Context Absorption & Founder Questions

**CHAT CONTEXT:** Open a **BRAND NEW CHAT** for this prompt.

```text
**PROMPT NAME:** 02-linkedin-positioning-phase-1 (Internal session tracking only, please ignore)

**SYSTEM PERSONA & SKILLS:**
You are an elite Executive Branding Strategist and Career Architect. You specialize in positioning polymath founders who bridge deep technical expertise with profound mission-driven ventures. You do not use corporate buzzwords or AI slop.
Please deeply read the following configuration files and adopt their rules:
- `_CONTEXT/00-AI-EXECUTION-STANDARDS.md`
- `_AI_CONFIG/commands/execute.md`

**PROMPT:**
Read my current LinkedIn profile export:
`C:\coding\beyond-sapiens\beyond-sapiens\_CONTEXT\linkedin profile june 2026.pdf`
And the Beyond Sapiens strategy:
`C:\coding\beyond-sapiens\beyond-sapiens\_STRATEGY\beyond-sapiens-website-copy-2026.md`

My goal is to update my LinkedIn profile to seamlessly serve these key objectives:
1. **Income Generation (AI):** Clearly state my expertise as an AI Training Expert and Fractional Consultant, which is how I make my living.
2. **Corporate Workshops (Pure Presence):** Open the doors for B2B corporate wellness workshops leveraging my app, Pure Presence.
3. **Redefining Beyond Sapiens:** Make my network understand that Beyond Sapiens has evolved from a purely "spiritual outlet" (where I only posted spiritual videos) into a serious technology publisher. I already have one published app (Pure Presence) and one in the making (She Flows). I am acting as "The Translator" between the 5D and the 3D.

I want an overarching positioning similar to: "Training AI & Building Human Technologies of Consciousness".

Before you create any strategy or copy, you must extract the necessary depth from me. Ask me a comprehensive series of hyper-targeted, world-class "Founder Questions" to nail down exactly how I want to balance my corporate AI image with my spiritual/consciousness builder image. Do not arbitrarily limit the number of questions—ask exactly as many as you need to extract the deepest possible context, but ensure every single question is purposeful. Ask questions that force me to clarify the boundaries and how I want corporate clients to perceive me. Do not generate any positioning reports or copy yet.

**AGENT INSTRUCTION:** Output these questions directly into a new file at `C:\coding\beyond-sapiens\beyond-sapiens\_STRATEGY\100-linkedin-founder-questions.md`. Format it cleanly so I can write my answers directly below each question.

**CRITICAL NOTIFICATION RULE: You must ONLY run the notification command `powershell.exe -ExecutionPolicy Bypass -File .\scripts\notify.ps1` as your VERY LAST action. You must run it AFTER you have finished outputting all of your text, reasoning, and summaries. Do not run it while you are still generating text.**
```

### WHAT WAS DONE ###
• I've read both config files, your LinkedIn export (all 5 pages), and the Beyond Sapiens strategy, then wrote a     
  complete founder-questions intake. No positioning or copy was generated yet, as instructed.                        
                                                                                                                     
  File created: _STRATEGY/100-linkedin-founder-questions.md
                                                                                                                     
  What's inside — 30 hyper-targeted questions across 6 purpose-built sections, each with a > ANSWER: block to write  
  under:                                                                                                             
                                                                                                                     
  - Section 1 (The Core Tension): forces you to define how the AI-professional and consciousness-founder identities  
    coexist, the worst possible misread, and your 0-100 "how out" dial today vs in 12 months.                        
                                                                                                                     
  - Section 2 (Income Engine): pins down which AI label you want to own, who the buyer is, NDA boundaries around     

  - Section 5 (Voice & Boundaries): baned words, tone references, first-person vs credential-forward.
  - Section 6 (Strategic Constraints): magnet vs proof-page, primary CTA, keyword discipline, geography, and scope of
    the rewrite.

  Why this shape: The hardest problem here is the corporate-vs-consciousness tension, so I front-loaded it. Questions
  1.2, 4.3, and 4.4 specifically force you to draw the boundaries for how corporate clients should perceive you,     
  which is exactly the balance you flagged.

  Next step: Answer inline, then open a brand-new chat to run Phase 2 (synthesize answers into a positioning
  blueprint before any copy).

  One note: the prompt referenced _CONTEXT/00-AI-EXECUTION-STANDARDS.md and _AI_CONFIG/commands/execute.md as the    
  persona/config files. The standards themselves point to a _AI_CONFIG/personas/ persona and _CONTEXT/doctrine-      
  framework.md as the canonical anchors; I worked from the files you named, but if you want strict adherence to the  
  modular system, point me to the intended persona file for Phase 2.
### END OF WHAT WAS DONE ###

---

## Phase 2: The Architectural Blueprint

**CHAT CONTEXT:** Run this in the **SAME CHAT** as Prompt 1.

```text
**PROMPT NAME:** 02-linkedin-positioning-phase-2 (Internal session tracking only, please ignore)

**SYSTEM PERSONA & SKILLS:**
Adopt the exact same Persona and Execution Standards from Phase 1.

**PROMPT:**
Thank you. I have answered your questions directly in the file you generated. Please read the following file to ingest my answers:
`C:\coding\beyond-sapiens\beyond-sapiens\_STRATEGY\100-linkedin-founder-questions.md`

Now, synthesize my answers and provide an in-depth strategic analysis and architecture report for my profile. 

Output a comprehensive markdown file at `C:\coding\beyond-sapiens\beyond-sapiens\_STRATEGY\102-linkedin-architecture-blueprint.md`.
This document must deeply answer this architectural question: Should "Beyond Sapiens" be listed as my main Experience, with "She Flows" and "Pure Presence" listed as Projects *under* it? Or should they all be separate experiences? 
It must contain a brief, razor-sharp strategic rationale, the exact proposed structure for the Headline and About Section, and the overarching framework to bridge the AI and 5D worlds gracefully based on my answers. Do not write the final profile copy yet.

**AGENT INSTRUCTION:** Use your file editing tools to directly modify the files and apply these changes. Output the blueprint directly to `C:\coding\beyond-sapiens\beyond-sapiens\_STRATEGY\102-linkedin-architecture-blueprint.md`.

**CRITICAL NOTIFICATION RULE: You must ONLY run the notification command `powershell.exe -ExecutionPolicy Bypass -File .\scripts\notify.ps1` as your VERY LAST action. You must run it AFTER you have finished outputting all of your text, reasoning, and summaries. Do not run it while you are still generating text.**
```

### WHAT WAS DONE ###
• Blueprint written to _STRATEGY/102-linkedin-architecture-blueprint.md. Here's the strategic core of what I landed  
  on.                                                                                                                
                                                                                                                     
  The Verdict (your architectural question)                                                                          
  Group Pure Presence and She Flows as full Experience positions nested under one Beyond Sapiens company page        
  (LinkedIn's multi-role format), not as buried "Projects." I rejected the Projects approach because that field has  
  no logo, no surfaced dates, and rarely gets expanded, which would demote two shipped apps to hobby status and fed  
  your exact "unfocused generalist" fear. I also rejected three disconnected Experiences because they fragment you.  
  The grouped publisher structure gives coherence, visibility, and makes the "Beyond Sapiens publishes these apps"   
  story literal without explaining it.                                                                               
                                                                                                                     
  The Bridge Framework: "One Instrument, Two Hands"                                                                  

  - Headline: a 4-segment formula leading with the AI keyword (the rent), then builder identity, then the workshop   
    door, then prof. Directional skeleton included; 3 final variants come in Phase 3.

  - About: a 7-beat structure, 70% magnet / 30% proof, first person, CTAs to book a workshop and download Pure       
    Presence, NDA-safe AI block naming micro1/Mercor without details.

  Built to evolve
  A Section 6 "12-month switch" so you can rotate from 50/50 to consciousness-led after She Flows grows with a 20-   
  minute reorder, not a rebuild.

  I left 3 open items at the end to confirm before copy: whether Pure Presence already has its own LinkedIn Company  
  Page (decides grouped vs fallback structure), comfort with the literal "consciousness" headline phrasing, and the  
  real workshop booking link for the CTA.

  No final profile copy written yet, as instructed.
### END OF WHAT WAS DONE ###

---

## Phase 3: LinkedIn Copy Generation

**CHAT CONTEXT:** Run this in the **SAME CHAT** as Prompt 2.

```text
**PROMPT NAME:** 02-linkedin-positioning-phase-3 (Internal session tracking only, please ignore)

**SYSTEM PERSONA & SKILLS:**
Adopt the exact same Persona and Execution Standards from Phase 1.

**PROMPT:**
I approve of the architectural blueprint. Using the deep structure you just generated in `102-linkedin-architecture-blueprint.md`, generate the exact, final copy for my LinkedIn profile.

Requirements:
1. **Headline:** Punchy, combining AI Training and building consciousness tech.
2. **About Section:** A compelling narrative that bridges the gap between training advanced AI models and acting as "The Translator" who builds sovereign, privacy-first technologies for human expansion.
3. **Experience Section:** Write the exact bullet points for my "AI Training Expert" role and my "Beyond Sapiens" role (structuring She Flows and Pure Presence based on the blueprint).
4. CRITICAL: No AI slop. Never use em dashes. Never use the phrasing "it's not X, it's Y". Be concise, precise, and authoritative.

**AGENT INSTRUCTION:** Use your file editing tools to directly modify the files and apply these changes. Do not just output code blocks for me to copy-paste. Output the final LinkedIn copy directly to `C:\coding\beyond-sapiens\beyond-sapiens\_STRATEGY\linkedin-copy-2026.md`.

**CRITICAL NOTIFICATION RULE: You must ONLY run the notification command `powershell.exe -ExecutionPolicy Bypass -File .\scripts\notify.ps1` as your VERY LAST action. You must run it AFTER you have finished outputting all of your text, reasoning, and summaries. Do not run it while you are still generating text.**
```

### WHAT WAS DONE ###
Both "grind" hits are the proper noun "Startup Grind" (the actual event brand you spoke at), not the banned word,  
  so they stay. The copy is clean: zero em-dashes, zero banned words, no "not X but Y" structures.                   
                                                                                                                     
  File written: _STRATEGY/linkedin-copy-2026.md                                                                      
                                                                                                                     
  What's inside, ready to paste:                                                                                     
                                                                                                                     
  - Headline: a primary version plus two alternates, each leading with the AI keyword for recruiter search, then the 
    consciousness-builder identity.                                                                                  
                                                                                                                     
  - About: the full 7-beat narrative from the blueprint, first person, 70% magnet, NDA-safe AI block naming micro1   
    and Mercor, the Pure Presence and She Flows prof, the workshop offer with your real talk history, and a dual CTA 
    (book a workshop, download Pure Presence).                                                                       
                                                                                                                     
  - Experience: exact bullets for AI Training Expert (micro1) plus the AI Evaluation Specialist (Mercor) role, and   
    the Beyond Sapiens publisher entries for Pure Presence and She Flows.                                            
                                                                                                                     
  - Suporting sections: reframed old Beyond Sapiens (B2B) precursor entry, Skills ordering, Featured, and the Open-  
    to-work banner guidance.                                                                                         
                                                                                                                     
  Structural decision applied: Since the Beyond Sapiens company page was deleted and Pure Presence has its own page, 
  I wrote to the fallback structure. Each app entry opens with "A Beyond Sapiens publication" so the publisher       
  narative lives in the language. I added a short note at the top of the file on how to recreate the Beyond Sapiens  
  page later and re-group the roles for the cleaner nested format.                                                   
                                                                                                                     
  Two practical flags:                                                                                               
                                                                                                                     
  - The workshop CTA currently points to purepresence.app. Once you build the dedicated page, swap it to             
    purepresence.app/workshop. I left the link as a clearly marked placeholder.                                      
                                                                                                                     
  - She Flows is written in stealth language, naming the zero-knowledge build as a credibility signal without        
    revealing details.                                                                                               
                                                                                                                     
  Want me to draft the Featured one-pager copy for the workshop next, or refine any headline variant?        
### END OF WHAT WAS DONE ###
