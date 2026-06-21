# 06 - Universe Deployment, SEO Tracking, and Analytics Guide

**RECOMMENDED LLM:** Claude 3.5 Sonnet (for technical deployment steps)
**REASONING EFFORT:** Level 2 (Low/Medium)

---

## PART 1: The Namecheap Deployment Strategy (Stellar Plus)

Since you are using Namecheap Stellar Plus, you have unlimited websites. This means one domain will be your "Primary" domain (usually located in the `public_html` folder), and the others will be "Addon Domains" (located in their own folders in the cPanel root, like `/sheflows.app/` or `/masterplantdieta.org/`).

Because we are building lightning-fast, pure HTML/CSS vanilla websites, you **do not need WordPress, databases, or PHP**. 

### How to transition the existing WordPress sites (Beyond Sapiens & MPD):
1. Log into your Namecheap cPanel and open **File Manager**.
2. Navigate to the folder for the website (e.g., `public_html` or the addon domain folder).
3. **Backup (Optional):** If you want to keep the old WordPress site just in case, select all files, click "Compress" to make a `.zip` backup, and save it to your computer.
4. **Wipe the Folder:** Delete everything in the folder EXCEPT the cPanel `.well-known` folder or `cgi-bin`. Delete all `wp-admin`, `wp-content`, `wp-includes`, `index.php`, etc.
5. **Upload the New Universe:** Zip the contents of your new `beyond-sapiens-build` or `master-plant-dieta-build` folder locally, upload that `.zip` to the now-empty cPanel folder, and extract it.
6. Your new ultra-fast vanilla site is instantly live!

*Repeat this upload process for the empty domains (sheflows.app and purepresence.app) in their respective addon domain folders.*

---

## PROMPT 1: Generate the Sitemaps

**CHAT CONTEXT:** Open a **BRAND NEW CHAT** for this prompt.

```text
**PROMPT NAME:** 01-universe-generate-sitemaps

**SYSTEM PERSONA & SKILLS:**
Please deeply read the following configuration files and adopt their rules:
- `_AI_CONFIG/personas/03-seo-strategist.md`
- `_CONTEXT/00-AI-EXECUTION-STANDARDS.md`
- `_AI_CONFIG/commands/execute.md`

**AGENT INSTRUCTION:**
The 4 Universe websites have been built. We now need to generate the XML sitemaps for Google Search Console indexing.

1. Scan the final built HTML folders (`beyond-sapiens-build`, `master-plant-dieta-build`, `pure-presence-build`).
2. Generate a perfectly formatted `sitemap.xml` for each website.
3. Generate a perfectly formatted `robots.txt` for each website that points to the new sitemap (e.g., `Sitemap: https://beyondsapiens.org/sitemap.xml`).
4. Place the `sitemap.xml` and `robots.txt` files directly into the root of their respective build folders.

Use your file editing tools to directly write the files. Do not just output code blocks for me to copy-paste.

**CRITICAL NOTIFICATION RULE: You must ONLY run the notification command `powershell.exe -ExecutionPolicy Bypass -File .\scripts\notify.ps1` as your VERY LAST action.**
```

### WHAT WAS DONE ###
[do not write anything here; I'll write it myself]
### END OF WHAT WAS DONE ###

---

## PART 2: Search Console & Analytics Tracking

### 1. Google Search Console (GSC)
**Do I need a Search Console for each?**
**YES.** Google Search Console treats every domain as a completely separate entity. 
- You must go to GSC, click "Add Property", and add `beyondsapiens.org`. 
- Repeat this for `masterplantdieta.org`, `sheflows.com`, and `purepresence.app`.
- For each property, go to the "Sitemaps" tab in the left sidebar and submit the `sitemap.xml` that the AI generated for you in Prompt 1. This forces Google to crawl your new architecture immediately.

### 2. Google Tag Manager (GTM) & Analytics
**Do I need to install Google Tag Manager?**
**It is highly recommended.** While you *can* just paste a standard Google Analytics 4 (GA4) script into each website, using Google Tag Manager is the professional standard. 

1. Create a Google Tag Manager account.
2. Create **4 separate "Containers"** (one for each website).
3. GTM will give you a `<script>` tag to put in the `<head>` and a `<noscript>` tag for the `<body>`.
4. Run the prompt below to have the AI inject your GTM codes into all your HTML files across the universe.

---

## PROMPT 2: Inject Tracking Codes

**CHAT CONTEXT:** Open a **BRAND NEW CHAT** for this prompt.

```text
**PROMPT NAME:** 02-universe-inject-tracking

**SYSTEM PERSONA & SKILLS:**
Please deeply read the following configuration files and adopt their rules:
- `_AI_CONFIG/personas/07-staff-frontend-engineer.md`
- `_CONTEXT/00-AI-EXECUTION-STANDARDS.md`
- `_AI_CONFIG/commands/execute.md`

**AGENT INSTRUCTION:**
I have my Google Tag Manager container scripts. 

1. Ask me to provide the 4 GTM Container IDs (e.g., GTM-XXXXXXX) for Beyond Sapiens, Master Plant Dieta, Pure Presence, and She Flows.
2. Wait for my response.
3. Once I provide them, iterate through every single `.html` file in the 4 build folders.
4. Inject the GTM `<head>` script immediately after the opening `<head>` tag.
5. Inject the GTM `<noscript>` block immediately after the opening `<body>` tag.

Use your file editing tools to directly modify the `.html` files.

**CRITICAL NOTIFICATION RULE: You must ONLY run the notification command `powershell.exe -ExecutionPolicy Bypass -File .\scripts\notify.ps1` as your VERY LAST action.**
```

### WHAT WAS DONE ###
[do not write anything here; I'll write it myself]
### END OF WHAT WAS DONE ###
