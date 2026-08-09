# CLAUDE.md

Official Docusaurus site for the **External Integration Module for D365FO** — a free, open-source X++ framework. Framework code lives in [TrudAX/XppTools](https://github.com/TrudAX/XppTools) (`DEVTutorial/DEVExternalIntegration`); this repo is the website only.

## Commands

- `npm start` — dev server (search disabled in dev)
- `npm run build` — production build; `onBrokenLinks: throw` validates all internal links
- `npm run serve` — serve `./build` (use this to test search)

## Structure

- `src/pages/index.tsx` + `index.module.css` — landing page (hero with retouched D365FO workspace screenshot, proof cards, 4-step "How it works", comparison columns, use-case cards, gradient CTA)
- `docs/` — original reference docs, 3-level: intro, integration-project-guide, installation, why-external-integration/, forms/ (setup/ with one page per form group, operations, logs, workspace), connectors/, document-types/, resources.md, support.md
- `src/theme/prism-include-languages.ts` — X++ highlighting: Prism `csharp` + exactly 4 extra keywords (`ttsbegin`, `firstonly`, `crosscompany`, `container`); `xpp` fence is an alias. Keep minimal.
- `.github/workflows/deploy.yml` — GitHub Pages deploy on push to main

## Working style

When Denis proposes a correction or wording, do not just execute it verbatim — first analyse whether it is the best approach. If a better alternative exists, present it with reasoning (or implement it and explain the choices made); polished blends of his drafts are welcome.

## Updating a doc page

Pattern used to expand the message-type pages (`docs/message-types/*`). Pull from **three sources**:

1. **Blog post** — the matching tutorial on denistrunin.com (markdown at `C:\GitHub\denistrunin-blog\src\posts`, tag `Integration`). Source of the narrative and the screenshots. Copy PNGs into `docs/<section>/img/` with kebab-case names, and look at each image before writing its caption.
2. **Public repo** — the framework at `C:\GitHub\XppTools` (`DEVTutorial/DEVExternalIntegration` base classes, `DEVExternalIntegrationSamples` samples). Base code examples on these real, public classes and link them on GitHub — no `My…` placeholder names.
3. **Private repo** — the client model at `C:\Users\denis\OneDrive\Projects\Blundstone\Code\BLU_Extension`. Analyse it for extra real-world variants the public samples lack (e.g. bulk export to Service Bus), but **anonymise** — never publish client names (`BLU_`, AusPost, Shopify, Magento, RSEA, carrier codes).

Writing:

- **Simple language** — short sentences, plain words, bold the key terms, no redundancy.
- **Structure** — concise *How it works* → *Setting up and running* (screenshots) → *Building the class* (one shared skeleton, then the per-variant deltas) → *Tutorial* link.
- Use ` ```xpp ` code fences. Do **not** use `{#custom-id}` heading anchors — this project's MDX rejects them; rely on auto-slugs.
- Preview live edits with the `dev` launch config (hot reload); `serve-site` only serves the last `npm run build`. Always finish with `npm run build` to validate links.

## Key decisions

- Docs describe the module (forms → connectors → document types) and **link** to blog tutorials on denistrunin.com — never copy posts. All 12 integration posts listed in `docs/resources.md`.
- Light theme only — dark mode deliberately disabled (`colorMode.disableSwitch`).
- Docs screenshots come from blog sources at `C:\GitHub\denistrunin-blog\src\posts` (filter by tag `Integration`); copied into `docs/**/img/`.
- Hero image `static/img/workspace-hero.png` is anonymized. The on-disk original contains real client names — never publish it unedited.

## Deployment

Live at https://trudax.github.io/d365fointegration (repo TrudAX/d365fointegration, deploys via GitHub Actions on push to main). Google Analytics is wired (G-74S7CMRN5V).
