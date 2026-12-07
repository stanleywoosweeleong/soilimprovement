# 土壤修复 · Soil Recovery

**土壤修复 (Soil Recovery)**, formerly "Huang Soil Atlas", is a single-page reference app on the soil research and field methods of **Dr. Huang Jui-chang (黄瑞彰)**, the "Soil Nutritionist" at Taiwan's Tainan District Agricultural Research and Extension Station (Tainan DARES). It was compiled for Malaysian growers attending his course in Shah Alam on 9 December 2026.

The app is available in **English, 简体中文, 繁體中文 and Bahasa Melayu**. Pick one on first launch; change it later with the globe button in the header. The choice is remembered on that device.

## What's inside

| Tab | Contents |
|---|---|
| Overview | Profile, career timeline (1998–2026) and credits for Dr. Huang, co-authors, writers and organizations |
| Core principles | 13 principles from his papers and interviews (fertilize by the soil, disease triangle, microbes as the "second seed", pH as the fastest lever, and more) |
| Field evidence | Trial charts: melon, bitter gourd, nematodes, root rot, salt remediation, rice rotation; an organic farm case study |
| Soil test checker | Enter a lab report (EC, pH, OM, P, K, Ca, Mg) and get a prioritized prescription, including Dr. Huang's EC-based base-fertilizer rule; plus salt tolerance by crop for common vegetables and fruit (FAO data, converted to EC 1:5 by soil texture; not Dr. Huang's work) |
| Symptom guide | 14 nutrient disorders and root problems: what they look like, causes, and fixes with doses |
| Recovery playbook | Nine steps from diagnosis to monitoring |
| Liquid fertilizer | His fermented High-N / High-P / High-K recipes, a drum-size calculator, and a recipe builder for swapping or leaving out ingredients |
| Works library | 41 papers, handbooks and articles with key findings |
| Glossary | 46 terms explained plainly |
| Sources | Every source used |
| Get microbes | Where to look for mycorrhizal fungi, PSB and *Bacillus* products in Malaysia (sourcing research, not Dr. Huang's recommendations) |

### Pictures

Every main tab has large illustrations, drawn in code so they work offline, follow dark mode and are translated with the rest of the app:

- **Core principles → Principles in pictures**: twelve "Try it" pictures with buttons or sliders: guess or test first, the five factors behind a harvest, the disease triangle, microbes unlocking phosphorus, why covered soil turns salty, nutrients blocking each other, three steps and five rights, microbes guarding the root, the pH lever, how water carries food to the root, coarse fibre versus fast meal, and fertilizer reaching the well. Every principle card has a "See it in a picture" button.
- **Recovery playbook**: a picture in most steps: sampling two depths, breaking the hardpan, flood-leaching and subsurface drains, pH, organic matter, nursery inoculation, the EC base-fertilizer rule, the melon N-P-K split, and rice rotation. A separate card, **Salty soil outside a greenhouse**, compares greenhouse flooding with open-field leaching (rain, drains, planting on the bed slope, mulch). It is clearly marked as FAO guidance, not Dr. Huang's method, and cites FAO Irrigation and Drainage Paper 29 and the FAO Handbook for Saline Soil Management (2018).
- **Liquid fertilizer**: an icon on each brew type; a slider that ferments a drum from day 0 to 60; stirred, never-stirred and too-concentrated brews; how much water to add for a soil drench or leaf spray; which brew at which crop stage; feeding fruit trees by a buried pipe; picture strips for the six ingredient roles, the signs a brew is ready and the cautions; and a bar chart of what each ingredient supplies.
- **Overview**: the whole method as one cycle; a slider that heals a tired soil one recovery step at a time; and a six-question "Be the soil doctor" quiz with a picture for each question, answers explained and a score. **Symptom guide**: tap the part of the plant to filter; a confirm, find the cause, then treat strip; and, after the cards, which leaves show each deficiency first, the nutrient seesaw, quick field checks, and how to read a spray strength. **Soil test checker**: sampling, the EC rule, the lab methods, an icon on each gauge and prescription, a drawing of your soil that changes with the numbers you enter (salt crust, pH colour, organic matter crumbs, algae film, crop health), and a slider that turns up the salt on six crops using the FAO limits for the chosen soil texture. **Get microbes**: what each microbe looks like under the microscope (AMF in a stained root, PSB halos on a test plate, Bacillus and Rhizobium rods, Trichoderma spore heads), the phosphorus picture, where each microbe goes (AMF, PSB, *Bacillus*), reading a product label (good versus risky), icons on the buying checklist, and a strip for multiplying AMF on the farm. **Field evidence**: a crop picture on each trial; the Budai clean-up in three stages (before, deep ploughing, flooding) with an EC meter; the 84-farm survey as range-against-target bars; and the organic farm's move from a hardy melon to a premium one, with an icon on each step they took. Every soil EC number in the pictures and playbook follows the unit and lab method chosen in the soil checker. **Glossary**: a category icon on each term, and a "Which word is it?" game: read a plain meaning (the word itself blanked out), tap one of three words, see green or red at once; eight rounds with a streak, stars at the end, and the missed words to look up.

The picture code is in `src/app.html` between `/*FIGJS*/` and `/*/FIGJS*/` (styles between `/*FIGCSS*/` and `/*/FIGCSS*/`). Teaching sketches are labelled as such; numbers in pictures come from the same sources as the text.

Yields and rates are shown per **acre** (converted from the papers' per-0.1-hectare figures).

### Moving between sections

A bar at the bottom of the screen works like the one in the Plant Physiology app: it shows the section you are in (tap it for a numbered list of all sections), with previous and next buttons and a thin progress line. The nine teaching sections are numbered; the glossary and sources come last, after a divider. A quick double tap moves only one section.

## Install and offline use

The app is a Progressive Web App. Open it once while online and it saves itself on the device, including the fonts it uses; after that it opens with no connection.

- **iPhone / iPad (Safari):** Share → **Add to Home Screen**.
- **Android (Chrome):** menu → **Install app** (or **Add to Home screen**).
- **Desktop (Chrome / Edge):** the install icon in the address bar.

When a new version is published, the app shows "A new version is available" with an **Update** button.

## Using it

Open `index.html` in any modern browser; no build step or server is needed. Fonts load from Google Fonts when online and fall back to system fonts offline.

To publish with GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**.

## Repository layout

```
src/app.html            Editing source of the app (all HTML, CSS and JS). Edit this file.
index.html              Generated standalone app (do not edit by hand)
manifest.webmanifest    Generated PWA manifest
sw.js                   Generated service worker
icons/                  App icons (generated by tools/make_icons.py, committed)
tools/build_all.py      One command that runs every build step in order
tools/make_index.py     Wraps src/app.html into index.html and adds the PWA snippet
tools/pwa_snippet.html  Service-worker registration and update message
tools/make_pwa.py       Writes manifest.webmanifest and sw.js
tools/script_maps.py    Embeds Simplified/Traditional conversion maps into src/app.html
tools/make_icons.py     Draws the app icons
i18n/                   Translation sources and tooling
  RULES.md              Translation rules and terminology table
  src.json, chunkN.json             English strings, by batch
  zh-Hans.chunkN.json, ms.chunkN.json   Translations, by batch (Traditional is generated)
  build.py              Merges every batch, generates Traditional Chinese, validates, embeds
  extract.js, extract2.js           Collect every visible string from the page (Playwright)
```

## Making a change

1. Edit `src/app.html`.
2. If you changed or added visible text, find the new strings with
   `node i18n/extract.js $PWD/src/app.html $PWD/i18n/keys.json` and
   `node i18n/extract2.js $PWD/src/app.html $PWD/i18n/keys.json`,
   then add a new batch `i18n/chunkN.json` (English) with matching
   `i18n/zh-Hans.chunkN.json` and `i18n/ms.chunkN.json`, following `i18n/RULES.md`.
   Batches are picked up automatically; a later batch overrides an earlier one with the same English text.
3. Run **`python3 tools/build_all.py`**. It runs, in order: `i18n/build.py` → `tools/script_maps.py` →
   `tools/make_index.py` → `tools/make_pwa.py`, and stops on the first error (for example a missing translation).
4. Commit `src/`, `index.html`, `sw.js`, `manifest.webmanifest`, `icons/` and `i18n/`, and push.

The build is deterministic: rebuilding without changes produces identical files, so installed apps only
see "A new version is available" when something really changed. Requires Python 3 with `opencc` and `Pillow`;
the extract scripts need Node with Playwright.

### How translation works

The page keeps its English text as written. A small runtime layer finds each piece of visible text, replaces
numbers with placeholders (`{0}`, `{1}`…), and looks up the translation, so dynamic text such as the soil
checker's prescriptions is translated too. Only the parts of the page that change are re-translated.
Traditional Chinese is converted from Simplified Chinese with Taiwan-standard characters, with a few
Taiwan-usage corrections in `i18n/build.py` (`TW_TERMS`).

Each Chinese mode shows one script only: Simplified mode converts any Traditional characters (for example
original paper titles) to Simplified, and Traditional mode does the reverse. English and Malay hide Chinese
labels everywhere except the Works library and Sources tabs, which keep the original titles.

## Notes and limits

- All research, methods and recipes are the work of Dr. Huang Jui-chang and colleagues; see **Credits** at the end of the Overview tab.
- Content is drawn from Dr. Huang's published papers, Tainan DARES handbooks and newsletters, and interviews in Harvest Farm Magazine (豐年) and NewsMarket. Points that are the compiler's interpretation are marked in the app.
- The "Get microbes" tab is independent sourcing research for Malaysia; product availability was not confirmed with suppliers.
- Translations were produced with AI assistance and checked automatically for completeness; a native-speaker review is recommended, especially for Malay.
- This is not an official publication of Tainan DARES or the Ministry of Agriculture, Taiwan.
