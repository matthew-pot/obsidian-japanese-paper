# Japanese Paper (Torinoko) — Obsidian Theme

**Language:** [English](./README.md) | [日本語 (Japanese)](./README.ja.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-8C8475.svg)](./LICENSE)
[![Obsidian Minimum Version](https://img.shields.io/badge/Obsidian-v1.5.0%2B-1B486B.svg)](https://obsidian.md)
[![Accessibility: WCAG 2.1 AAA / AA](https://img.shields.io/badge/WCAG_2.1-AAA_%2F_AA_Verified-23543A.svg)](#32-pillar-ii--maximizing-legibility-multi-surface-wcag-21-engineering)
[![Color Space: OKLCH Calibrated](https://img.shields.io/badge/Color_Space-OKLCH_Iso--Chromatic-6B4210.svg)](#22-oklch-iso-chromatic-calibration-why-hsl-darkening-fails)

**Japanese Paper (Torinoko)** is a high-legibility, low-strain theme for [Obsidian](https://obsidian.md), crafted by **Matthew (matthew-pot)**. Grounded in a quantitative colorimetric analysis of ***Torinoko-shi Tokugō* (鳥の子紙 特号)**—the finest archival grade of traditional Japanese handmade *washi*—this theme unifies classical Japanese material aesthetics (*Torinoko* eggshell paper, oil-soot *Sumi* ink, and *Iwa-enogu* crushed mineral pigments) with modern perceptual color science (**OKLCH**), **WCAG 2.1 AAA/AA** multi-surface contrast engineering, and zero-jitter **CodeMirror 6** ergonomics.

It ships with two symmetrically calibrated modes:
- **Light Mode — *Torinoko Day* (`#F5EEE0` canvas):** Luminous, glare-free unbleached eggshell *washi* paired with warm oil-soot *Sumi* (`#23211E`) and mineral pigments.
- **Dark Mode — *Sumi-zome Nocturne* (`#201E1B` canvas):** Deep oil-soot sumi-dyed paper paired with soft *Torinoko* shade typography (`#ECE5D7`) for restful nocturnal writing.

### Screenshots

| Light Mode — *Torinoko Day* | Dark Mode — *Sumi-zome Nocturne* |
| :---: | :---: |
| ![Light mode: headings, highlight, callout and numbered list](./images/light-top.png) | ![Dark mode: headings, highlight, callout and numbered list](./images/dark-top.png) |
| ![Light mode: table, task list, internal link and code block](./images/light-lower.png) | ![Dark mode: table, task list, internal link and code block](./images/dark-lower.png) |

---

## Table of Contents

1. [Cultural & Material Origin: What Is *Torinoko-shi*?](#1-cultural--material-origin-what-is-torinoko-shi)
2. [Colorimetric Provenance: Musashino Art University *Zokei File* Analysis](#2-colorimetric-provenance-musashino-art-university-zokei-file-analysis)
   - [2.1 Strict Single-Sheet Isolation & Measured Optical Data](#21-strict-single-sheet-isolation--measured-optical-data)
   - [2.2 OKLCH Iso-Chromatic Calibration (Why HSL Darkening Fails)](#22-oklch-iso-chromatic-calibration-why-hsl-darkening-fails)
3. [Design Philosophy & Engineering Rationale](#3-design-philosophy--engineering-rationale)
   - [3.1 Pillar I — Material Aesthetics (*Kasane*, *Sumi*, and *Iwa-Enogu*)](#31-pillar-i--material-aesthetics-kasane-sumi-and-iwa-enogu)
   - [3.2 Pillar II — Maximizing Legibility (Multi-Surface WCAG 2.1 Engineering)](#32-pillar-ii--maximizing-legibility-multi-surface-wcag-21-engineering)
   - [3.3 Pillar III — Minimizing Visual Stress & Cognitive Friction](#33-pillar-iii--minimizing-visual-stress--cognitive-friction)
   - [3.4 Obsidian & CodeMirror 6 Architectural Decisions](#34-obsidian--codemirror-6-architectural-decisions)
4. [Installation](#4-installation)
5. [Customization (Style Settings Plugin)](#5-customization-style-settings-plugin)
6. [Recommended Companion Fonts & Display Calibration](#6-recommended-companion-fonts--display-calibration)
7. [Compatibility & Repository Structure](#7-compatibility--repository-structure)
8. [Contributing & Accessibility](#8-contributing--accessibility)
9. [License & Credits](#9-license--credits)

---

## 1. Cultural & Material Origin: What Is *Torinoko-shi*?

To understand why this theme looks and feels fundamentally different from both stark white (`#FFFFFF`) modern interfaces and amber/brown "sepia" or "parchment" themes, it helps to understand the unique material heritage of ***Torinoko-shi* (鳥の子紙)**.

### Beyond Western Wood-Pulp Paper and Animal-Skin Parchment
In Western book history, two historical substrates dominate:
1. **Parchment and Vellum:** Untanned animal skins (calf, sheep, or goat) scraped and stretched under tension. Over time, collagen oxidation and skin oils produce rich amber hues (`~#EEDEC0`, HSV saturation `~19%`) and dark peripheral vignettes.
2. **Modern Industrial Paper:** Short cellulose fibers extracted from wood pulp and chemically bleached with chlorine or optical brighteners to create a stark, cold blue-white (`#FFFFFF`) that reflects harsh short-wavelength light and degrades acidically over decades.

Traditional Japanese ***washi* (和紙)** belongs to an entirely different lineage. Hand-sheeted using the cold-water *nagashi-zuki* (流し漉き) technique from the long, supple inner **bast fibers** (*jinpi-sen'i*, 靭皮繊維) of three native shrubs—*Kōzo* (paper mulberry), *Mitsumata*, and *Ganpi*—authentic *washi* requires no harsh bleaching yet lasts for over a thousand years without crumbling.

### *Torinoko-shi*: The "King of Washi" and the Eggshell Metaphor
While many people outside Japan associate *washi* with textured, fibrous decorative paper containing visible plant strands, ***Torinoko-shi*** sits at the opposite pole of refinement and has long been regarded as the **"king of papers"**—the Edo-period encyclopedia *Wakan Sansai Zue* (和漢三才図会) calls it *shiō* (紙王). *Ganpi* paper itself has been made since the Nara period (then called *hishi*, 斐紙), and the name *torinoko* appears from the 14th–15th centuries:

- **Etymology ("Child of a Bird" = Eggshell):** The word *tori-no-ko* (鳥の子) literally translates to *"child of a bird"*—a classical Japanese poetic expression for a **chicken's eggshell**. Both its color (codified in traditional Japanese color nomenclature as *Torinoko-iro*, a tranquil, luminous pale cream devoid of muddy yellow) and its surface texture (extraordinarily dense, smooth, and carrying a gentle satin sheen like an eggshell or fine white porcelain) mirror a fresh eggshell.
- **Wild *Ganpi* Bast Fibers:** *Torinoko-shi* is crafted primarily from ***Ganpi* (雁皮, *Diplomorpha sikokiana*)**, a wild mountain shrub so sensitive that it resists agricultural cultivation and must be harvested by hand from natural forests. *Ganpi* fibers are remarkably fine, short, translucent, and mucilaginous. When interlocked on a bamboo screen, they form a compact, dense, almost grainless sheet free of fiber clumps and bark specks (*chiri*).
- **What *"Tokugō"* (特号, Special Grade) Denotes:** Present-day *Torinoko-shi* is graded by fiber content. In the classification given by the [*Zokei File*](https://zokeifile.musabi.ac.jp/%e9%b3%a5%e3%81%ae%e5%ad%90%e7%b4%99/), ***Tokugō*** (Special Grade) is made from *Ganpi* alone, No. 1 blends *Ganpi* with *Mitsumata*, No. 2 is *Mitsumata* only, and No. 3 adds wood pulp. *Tokugō* is therefore the grade closest to the historical all-*Ganpi* paper that was used for *kana* calligraphy, illustrated handscrolls, *Nihonga* mineral-pigment painting, and sliding-door and folding-screen (*fusuma*, *byōbu*) paper. Brushes glide across *Torinoko-shi Tokugō* without snagging or uncontrolled ink feathering (*nijimi*), allowing the deepest *Sumi* blacks and finest crushed mineral pigments to radiate with crisp clarity.

Translating *Torinoko-shi Tokugō* into a digital writing canvas solves a core dilemma of screen ergonomics: **it achieves the clean, crisp intellectual clarity of white paper while retaining the gentle, non-glare organic warmth of unbleached natural plant fibers.**

---

## 2. Colorimetric Provenance: Musashino Art University *Zokei File* Analysis

Rather than picking an arbitrary warm off-white by eye, every surface token in **Japanese Paper (Torinoko)** is mathematically anchored to a pixel-level colorimetric analysis of an authentic physical specimen documented in the "[Washi (和紙)](https://zokeifile.musabi.ac.jp/%e5%92%8c%e7%b4%99/)" entry of the **[Zokei File — Materials, Tools, and Techniques of Art and Design (造形ファイル — アートとデザインの素材・道具・技法)](https://zokeifile.musabi.ac.jp/)**, an open educational digital archive published online by **Musashino Art University (武蔵野美術大学)** in Tokyo.

### 2.1 Strict Single-Sheet Isolation & Measured Optical Data
In the *Zokei File* photograph of papers made mainly from *Ganpi* (雁皮を主原料とした和紙), three distinct sheets are layered for visual comparison: *Torinoko-shi Tokugō* (top-left), *Ōmi Ganpi-shi* (middle), and *Tosa Ganpi-shi* (bottom). To guarantee complete material purity, the colorimetric pipeline isolated **exclusively** the interior polygon of the *Torinoko-shi Tokugō* specimen (`128,238` pure paper pixels), strictly masking out:
- The underlying *Ōmi Ganpi-shi* and *Tosa Ganpi-shi* sheets.
- The exterior drop shadow cast by the sheet edge onto the layer below.
- An 8-pixel interior boundary margin along every cut edge to eliminate JPEG `8x8` DCT macroblock ringing artifacts.
- The printed black specimen caption (`鳥の子紙 特号`) and its surrounding macroblock halo.

The measured optical distribution of *Torinoko-shi Tokugō* revealed remarkable statistical symmetry and tonal homogeneity:

| Optical Metric | Measured sRGB (`0-255`) | Hexadecimal | Perceptual OKLCH ($L, C, h$) | HSV ($H, S, V$) | Interpretation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Arithmetic sRGB Mean** | `244.77, 237.85, 223.84` | **`#F5EEE0`** | `0.9508, 0.0200, 84.6°` | `40.0°, 8.6%, 96.1%` | Exact generalized base color |
| **Linear-Light Physical Mean** | `244.79, 237.87, 223.87` | **`#F5EEE0`** | `0.9508, 0.0200, 84.6°` | `40.0°, 8.6%, 96.1%` | Zero gamma-averaging skew |
| **Median (P50)** | `245.00, 238.00, 224.00` | **`#F5EEE0`** | `0.9508, 0.0200, 84.6°` | `40.0°, 8.6%, 96.1%` | Symmetric bell-curve distribution |
| **Sheen Highlight Band (P90–P95)** | `248, 241, 227` – `249, 241, 228` | `#F8F1E3`–`#F9F1E4` | `0.9609, 0.0193, 80.1°` | `37.1°–40.0°, 8.4%, 97.6%` | Normalized to Sheen **`#F8F2E6`** |
| **Inner Shade Band (P10–P02)** | `240, 235, 221` – `239, 233, 216` | `#F0EBDD`–`#EFE9D8` | `0.9402–0.9341, 0.0194–0.0235, 90.6°` | `44.2°, 7.9%–9.6%, 94.1%–93.7%` | Perceptual chroma remains invariant ($C \approx 0.020$) |
| **Printed Caption Ink Core (P10)** | `32.0, 28.0, 21.0` | `#201C15` | `0.2286, 0.0144, 81.6°` | `38.2°, 34.4%, 12.5%` | Warm lampblack charcoal affinity |

Notice two critical physical insights:
1. **Triple Convergence on `#F5EEE0`:** The sRGB mean, the physically linear-light RGB mean (computed by linearizing sRGB via IEC 61966-2-1 $\gamma \approx 2.4$ prior to spatial integration), and the pixel median all converge on **`#F5EEE0`**. About 97% of all pixels across the sheet reside within a razor-thin brightness window (HSV Value `93.7%–97.6%`), and saturation stays in an ultra-low band: HSV Saturation `7.3%–10.4%` from P02 to P98, with roughly three quarters of all pixels inside the narrower `7.9%–9.6%` core.
2. **Comparison Against Animal Parchment (`#EEDEC0`):** While animal-skin parchment and *Torinoko-shi* share virtually the same organic warm hue angle (HSL `39°` vs `40°`; OKLCH `83.2°` vs `84.6°`), *Torinoko-shi* exhibits **less than half the chroma** (OKLCH $C = 0.0200$ vs $0.0434$; HSV Saturation `8.6%` vs `19.3%`) and significantly higher lightness (HSL Lightness `92.0%` vs `84.3%`).

> **Note on Intellectual Property & Non-Affiliation:** No photographs, cropped textures, or copyrighted visual assets from Musashino Art University's *Zokei File* are bundled, embedded, or redistributed in this theme. Only statistical colorimetric coordinates derived from optical measurement are used. This project is an independent open-source work by **Matthew (matthew-pot)** and is not officially affiliated with or endorsed by Musashino Art University.

### 2.2 OKLCH Iso-Chromatic Calibration (Why HSL Darkening Fails)
A major pitfall when building a UI theme around a warm off-white base (`#F5EEE0`) is deriving darker secondary surfaces (sidebars, tab bars, code blocks, borders, scrollbars).

If a designer holds HSL hue (`40°`) and HSL saturation (`~40–50%`) roughly steady while lowering HSL lightness—a common approach in CSS design—**perceptual chroma in human vision balloons dramatically**:
- Naive HSL darkening of `#F5EEE0` ($C = 0.020$) produces borders like `#DDD2BC` ($C = 0.032$) and `#9E8F75` ($C = 0.041$, HSV saturation `25.9%`). Visually, the sidebars and borders lose the crisp eggshell purity of *Torinoko-shi* and mutate into muddy tan kraft paper or aged cardboard.

In physical reality, as proven by the measured P10–P02 shade pixels of *Torinoko-shi Tokugō* (`#F0EBDD`, $C = 0.0194$), **shaded *Torinoko* paper maintains a constant, disciplined perceptual chroma ($C \approx 0.020$)**. Therefore, every surface and border token in **Japanese Paper (Torinoko)** is calibrated in the perceptually uniform **OKLCH** color space along an **iso-chromatic curve** ($C \in [0.017, 0.024]$, $h \in [83^\circ, 88^\circ]$). The hue band is a deliberate design constraint rather than a measurement: the darkest measured shade pixels drift slightly toward yellow (up to $h \approx 90.6^\circ$ at P02), and the tokens stop at `87.5°` so that deeper borders never read as yellowed paper.

| Obsidian Base Token | Hex | OKLCH ($L, C, h$) | HSV Sat. | Contrast vs `#F5EEE0` | Architectural Role in Light Mode |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `--color-base-00` (`--washi-sheen`) | **`#F8F2E6`** | `0.9625, 0.0171, 84.6°` | `7.3%` | `1.04 : 1` | Light-receiving eggshell sheen: form inputs & elevated surfaces |
| `--color-base-05` (`--washi-base`) | **`#F5EEE0`** | `0.9508, 0.0200, 84.6°` | `8.6%` | `1.00 : 1` | **Primary Torinoko canvas**: main Markdown editor & reading area |
| `--color-base-10` (`--washi-alt`) | **`#F0EADC`** | `0.9379, 0.0197, 87.5°` | `8.3%` | `1.04 : 1` | Inner shade normalized from the measured P10 (`#F0EBDD`): code blocks & alternate surfaces |
| `--color-base-20` (`--washi-shade`) | **`#ECE5D7`** | `0.9236, 0.0202, 84.6°` | `8.9%` | `1.09 : 1` | Clean iso-chromatic shade: left/right sidebars & tab bar |
| `--color-base-25` (`--washi-kasane-subtle`) | **`#E6DFD1`** | `0.9054, 0.0203, 84.6°` | `9.1%` | `1.15 : 1` | Outer workspace frame: ribbon, titlebar & button hover |
| `--color-base-30` (`--washi-kasane-border`) | **`#DBD4C5`** | `0.8714, 0.0217, 85.9°` | `10.0%` | `1.28 : 1` | Quiet structural pane dividers & subtle rules |
| `--color-base-35` (`--washi-kasane-control`) | **`#C9C2B2`** | `0.8153, 0.0233, 87.2°` | `11.4%` | `1.54 : 1` | Clear affordance borders for text inputs, search & tables |
| `--color-base-40` (`--washi-kasane-frame`) | **`#B3AC9C`** | `0.7458, 0.0238, 87.2°` | `12.8%` | `1.96 : 1` | Hover frames & resting scrollbar thumbs |
| `--color-base-50` (`--washi-kasane-deep`) | **`#8C8475`** | `0.6161, 0.0240, 83.2°` | `16.4%` | **`3.21 : 1`** | Blockquote rules, checkboxes & active guides (**WCAG 1.4.11 AA**) |

---

## 3. Design Philosophy & Engineering Rationale

The theme is governed by three non-negotiable engineering pillars: **Material Aesthetics**, **Maximum Legibility**, and **Minimal Visual Stress**.

### 3.1 Pillar I — Material Aesthetics (*Kasane*, *Sumi*, and *Iwa-Enogu*)
1. **Single-Sheet *Kasane* (襲, Layered Paper Self-Attenuation):** Because *Torinoko-shi* has crisp cut edges rather than charred or oxidized borders, spatial hierarchy in the UI is modeled on *Kasane*—the classical Japanese court and *hyōsō* (scroll-mounting) aesthetic of overlapping identical sheets of white paper, where subtle steps in transmitted and reflected light delineate structure without visual noise.
2. **Oil-Soot *Sumi* (*Yuen-zumi*, 油煙墨) Instead of Pure Black or Western Iron-Gall Ink:** Historically, calligraphy and painting on *Torinoko-shi* used *Yuen-zumi*—ink sticks molded from fine soot harvested by burning plant oils (rapeseed or sesame) mixed with animal glue. Unlike pine-soot ink (*Shōen-zumi*, which leans cool blue) or Western iron-gall ink (which oxidizes toward reddish brown), *Yuen-zumi* (`#23211E`) exhibits a deep, velvety, slightly warm lustrous black that harmonizes organically with `#F5EEE0`.
3. ***Iwa-Enogu* (岩絵具, Natural Mineral Pigments) for Semantic & Syntax Tokens:** All functional accents, links, callouts, and syntax highlighting tokens draw from classical *Nihonga* mineral and botanical pigments that have been painted onto *Torinoko-shi* for centuries:
   - **Iwa-Gunjō / Aitetsu (`#1B486B`, Mineral Azurite / Deep Indigo-Iron):** Internal/external links, active indicators, and code functions.
   - **Shuzumi / Shinshu (`#7D3322`, Vermilion Sumi / Cinnabar):** Inline code, unresolved links, and error states—evoking traditional red *shuzumi* manuscript annotations and *rakkan* seal ink. Its chroma is held to OKLCH `C = 0.107`, in line with the other pigments, so the red does not glare on the page.
   - **Iwa-Rokushō / Chitose-midori (`#23543A`, Mineral Malachite / Pine Green):** String literals, tag graph nodes, and completion/success indicators.
   - **Kodai-murasaki (`#58335A`, Ancient Gromwell Root Purple):** Language keywords.
   - **Ōdo (`#6B4210`, Natural Yellow Ochre) & Taisha (`#6B3716`, Burnt Sienna):** Numeric constants, warnings, and object/CSS properties.
   - **Kihada (`rgba(212, 168, 68, 0.28)`, Translucent Amur Cork-Tree Dye):** Replaces jarring neon-yellow `==highlights==` with the traditional translucent golden-amber botanical dye historically steeped into archival *washi* to repel insects.
4. **Symmetrical Dark Mode (*Sumi-zome Nocturne*, 墨染・夜紙):** Dark mode is not a generic cool-gray slate theme. It represents *Torinoko* paper steeped in deep *Yuen-zumi* (`#201E1B`), upon which typography rises in the exact daylight *Torinoko* tones: `#ECE5D7` (*Torinoko Shade*) for body text, `#F5EEE0` (*Torinoko Base*) for H2/italics, and `#F8F2E6` (*Torinoko Sheen*) for H1/bold emphasis.

### 3.2 Pillar II — Maximizing Legibility (Multi-Surface WCAG 2.1 Engineering)
Many themes claim WCAG compliance by testing text colors solely against their brightest editor background. In Obsidian, however, text routinely appears atop darker composite surfaces: fenced code blocks (`#F0EADC`), sidebars (`#ECE5D7`), ribbon/titlebars (`#E6DFD1`), active file-explorer selections (`rgba(219, 212, 197, 0.55)` composited over `#ECE5D7` $\rightarrow$ `#E3DCCD`), and tinted callouts.

Every ink and pigment in **Japanese Paper (Torinoko)** was audited across **all actual rendering surfaces** using the official WCAG 2.1 relative luminance formula:

#### Light Mode Multi-Surface Contrast Matrix
| Ink / Pigment Token | Hex | vs Sheen `#F8F2E6` | vs Canvas `#F5EEE0` | vs Code `#F0EADC` | vs Sidebar `#ECE5D7` | vs Active Nav `#E3DCCD` | WCAG 2.1 Verdict |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Nōko-zumi** (H1, Bold) | `#1F1D1A` | `15.08 : 1` | **`14.56 : 1`** | `14.02 : 1` | `13.42 : 1` | `12.32 : 1` | **AAA everywhere** (<15:1 on canvas) |
| **Yuen-zumi** (Body Text, H2) | `#23211E` | `14.40 : 1` | **`13.91 : 1`** | `13.39 : 1` | `12.81 : 1` | `11.76 : 1` | **AAA everywhere** |
| **Koboku** (H3, Blockquotes) | `#2C2824` | `13.12 : 1` | **`12.67 : 1`** | `12.19 : 1` | `11.67 : 1` | `10.71 : 1` | **AAA everywhere** |
| **Chūzumi** (H6 Minimum Heading) | `#4A443D` | `8.62 : 1` | **`8.32 : 1`** | `8.01 : 1` | `7.67 : 1` | `7.04 : 1` | **AAA everywhere** |
| **Usu-zumi** (Muted Text, Punct.) | `#504A42` | `7.85 : 1` | **`7.58 : 1`** | **`7.30 : 1`** | `6.98 : 1` | `6.41 : 1` | **AAA on canvas & code** / AA+ |
| **Hai-zumi** (Faint Meta, Comments) | `#635C53` | `5.91 : 1` | **`5.71 : 1`** | **`5.49 : 1`** | `5.26 : 1` | **`4.83 : 1`** | **AA+ across every surface** |
| **Iwa-Gunjō** (Links, Functions) | `#1B486B` | `8.62 : 1` | **`8.32 : 1`** | **`8.01 : 1`** | `7.67 : 1` | `7.04 : 1` | **AAA everywhere** |
| **Shuzumi** (Inline Code, Errors) | `#7D3322` | `7.95 : 1` | **`7.68 : 1`** | **`7.39 : 1`** | `7.07 : 1` | `6.50 : 1` | **AAA on canvas & code** / AA+ |
| **Iwa-Rokushō** (Strings, Success) | `#23543A` | `7.85 : 1` | **`7.58 : 1`** | **`7.29 : 1`** | `6.98 : 1` | `6.41 : 1` | **AAA on canvas & code** / AA+ |
| **Kodai-murasaki** (Keywords) | `#58335A` | `9.25 : 1` | **`8.93 : 1`** | **`8.60 : 1`** | `8.23 : 1` | `7.56 : 1` | **AAA everywhere** |
| **Ōdo** (Numbers, Warnings) | `#6B4210` | `7.81 : 1` | **`7.54 : 1`** | **`7.26 : 1`** | `6.95 : 1` | `6.38 : 1` | **AAA on canvas & code** / AA+ |
| **Taisha** (Code Properties) | `#6B3716` | `8.63 : 1` | **`8.33 : 1`** | **`8.02 : 1`** | `7.67 : 1` | `7.05 : 1` | **AAA everywhere** |

The Active Nav column is measured against `#E3DCCD`, the composite rounded to whole sRGB values. Against the unrounded composite every ratio is `0.02`–`0.04` lower (for example Hai-zumi `4.81 : 1` instead of `4.83 : 1`); no verdict changes.

- **Callout Tinted-Surface Compliance:** All eight semantic callout colors (`red #7D3322`, `orange #824612`, `yellow #73510E`, `green #23543A`, `cyan #1A5561`, `blue #1B486B`, `purple #58335A`, `pink #743F57`) achieve **`5.70 : 1` to `8.04 : 1` (WCAG AA+ to AAA)** even against their own `6.5%` alpha-composited callout backgrounds. *Quote* and *cite* callouts, which Obsidian paints in a neutral mid-gray (`#9E9E9E`, only `2.21 : 1` on its tint), are re-inked with Hai-zumi (`#635C53`, **`5.24 : 1`**; dark mode `#ABA191`, **`5.88 : 1`**). Ordered-list numerals use the same Hai-zumi, so they stay above `5.2 : 1` on every callout tint.
- **Opacity-Free Link Ink:** Unresolved links keep full opacity, so Shuzumi delivers its audited `7.68 : 1` instead of being diluted (an opacity of `0.90` would drop it to `6.08 : 1`). Their "unresolved" state is carried by a dashed underline in both modes rather than by fading.
- **Dark Mode Multi-Surface Compliance:** Body text (`#ECE5D7` on `#201E1B`) achieves **`13.27 : 1` (AAA)**; muted text (`#CCC2B0`) achieves **`9.43 : 1` (AAA)**; faint metadata (`#ABA191`) maintains **`6.52 : 1`** on canvas and **`5.21 : 1` (AA+)** even atop interactive hover surfaces (`#332F2A`); code comments (`#A69C8C`) achieve **`5.70 : 1` (AA+)** on `#272420` code blocks.
- **Dark-Mode Pigments:** On dark surfaces green becomes Seiji (`#A7D8C1`, celadon), at **`10.48 : 1`** on the canvas and `9.74 : 1` on code blocks, and red becomes `#DA8D85`, at **`6.44 : 1`** and `5.98 : 1`. Filled error and success surfaces carry light text (`#F8F2E6`): `6.46 : 1` on red (`#903E2F`), `6.34 : 1` on green (`#2A6345`), and `7.99 : 1` on the red hover state.
- **Notices Audited as a Dark Surface:** Obsidian draws notices on a dark surface even in light mode, where the paper pigments would fall to `1.85 : 1`–`2.03 : 1`. Notices are therefore painted on Koboku (`#2C2824`), and their semantic colors are re-declared for a dark surface in both modes: body text `#ECE5D7` at **`11.67 : 1`**, links `#92BEE3` at **`7.45 : 1`**, success `#A7D8C1` at **`9.22 : 1`**, warnings `#E5C178` at **`8.52 : 1`**, and errors `#DA8D85` at **`5.66 : 1`**. Buttons, icons, inline code, and the progress bar (`10.08 : 1`) inside a notice follow the same dark-surface values.
- **Underlined Links:** Link ink differs from body ink by only `1.67 : 1` in light mode and `1.57 : 1` in dark mode, well under the `3.0 : 1` needed to tell them apart by color alone. Links therefore always carry a `1px` underline, including inside notices.
- **Color-Vision Diversity:** The palette was simulated for protan, deutan, and tritan vision (Machado et al. 2009), with differences measured as OKLab distance × 100. On dark surfaces, Seiji stays clear of red (`18.2` protan / `12.0` deutan), of yellow (`9.4` / `9.0`), and of link blue (`6.5` tritan). The light-mode pigments share nearly the same lightness to reach AAA, so red, ochre, and sienna converge for protan and deutan vision (as low as `1.2`). Status is therefore never carried by hue alone: unresolved links use a dashed underline, notices have a `3px` edge rule (`#B3AC9C`, `6.47 : 1`), and errors and warnings rely on their icons and wording.
- **Non-Text UI Contrast (WCAG 2.1 SC 1.4.11):** Interactive control boundaries that convey state—checkbox borders, blockquote left rules, and active indentation guides (`#8C8475`)—deliver **`3.21 : 1`** against `#F5EEE0` (exceeding the `3.0 : 1` AA threshold), while passive structural pane dividers (`#DBD4C5`, `1.28 : 1`) remain serene and form input fields (`#C9C2B2`, `1.54 : 1` with `#F8F2E6` sheen fill) remain effortlessly locatable.

### 3.3 Pillar III — Minimizing Visual Stress & Cognitive Friction
1. **Natural Short-Wavelength Blue-Light Attenuation:** Pure white (`#FFFFFF`, `B = 255`) emits peak short-wavelength blue radiance on modern LED and OLED monitors. `#F5EEE0` (`R = 245, G = 238, B = 224`) lowers the blue channel's sRGB value by **`12.2%`**—roughly a quarter less blue light in linear terms (about `25%`)—while preserving a high overall lightness (`92%` HSL lightness). This softens bright-screen glare without the hue distortion of aggressive OS orange night-shift filters. (This is a design rationale, not a medical claim.)
2. **Halation & Astigmatic Irradiation Suppression:** Maximum black-on-white contrast (`21.0 : 1`) causes **halation** (irradiation)—where bright background light spills visually across dark character strokes, causing letter edges to shimmer or blur (especially fatiguing for readers with astigmatism). By pairing `#F5EEE0` with `#23211E` (`13.91 : 1`) and capping bold/H1 headings at `#1F1D1A` (`14.56 : 1`), the theme stays within its own **`12 : 1` – `15 : 1`** design target for body text, bold and H1–H3—well above the WCAG AAA minimum of `7 : 1`, but below the harshest extremes. H4–H6 step down on purpose (`11.03`, `9.60` and `8.32 : 1`) so that the heading hierarchy reads through ink density as well as size, and every level remains AAA. With **Bright Eggshell Sheen Canvas** enabled, the H1/bold ink reaches `15.08 : 1`, just above the cap.
3. **Mode-Specific Font Smoothing:** Applying `-webkit-font-smoothing: antialiased` globally in light mode artificially thins delicate horizontal serif/Mincho strokes on macOS and high-DPI displays, forcing extra ciliary muscle accommodation. Conversely, in dark mode, native subpixel rendering causes light-on-dark glyphs to bloom overly thick. This theme scopes `antialiased` / `grayscale` font smoothing **exclusively to `.theme-dark`**, ensuring razor-sharp Mincho hairlines by day and clean, bloom-free letterforms by night.
4. **Zero Horizontal Luminance Shift Across the Reading Column:** Diagonal gradients or tight radial vignettes alter background luminance from the start of a line to its end, forcing micro-adaptations of the pupil during horizontal reading saccades. This theme employs a wide, off-axis peripheral `radial-gradient(125% 115% at 10% 6%, #F8F2E6 0%, #F5EEE0 28%, #F5EEE0 84%, #F1EBDD 100%)` that locks the entire central reading column (`28%–84%`) to a uniform `#F5EEE0` while preserving *Torinoko*'s top-left eggshell luster at the outer periphery. Users who prefer 100% solid color across ultrawide panes can toggle **Flat Paper Surface Mode** in Style Settings.
5. **Bilingual Editorial Typography (Eliminating Dependent CJK Latin Glyphs):** When a Japanese font (`BIZ UDPMincho`, `Yu Mincho`, etc.) is placed first in a CSS `font-family` stack, English words and numbers are rendered using the CJK font's built-in *dependent Latin glyphs* (*jūzoku ōbun*, 従属欧文), which often suffer from awkward kerning and uneven stroke weights. By placing proportional Western book serifs (`Source Serif 4`, `Iowan Old Style`, `Charter`, `Georgia`) **ahead** of Japanese Mincho typefaces, Latin script renders with true editorial proportions while Japanese characters fall through seamlessly to authentic Mincho glyphs—paired with an ergonomic `44rem` line measure (`~36–42` CJK chars / `~65–75` Latin chars per line) and a spacious `1.84` line height.

### 3.4 Obsidian & CodeMirror 6 Architectural Decisions
- **`body`-Scoped Foundation Overrides:** Obsidian's core `app.css` declares `--font-text-theme`, `--line-height-normal`, `--file-line-width`, and `--radius-*` directly on `body`. Declaring theme overrides only on `:root` causes them to be silently overridden by `body` defaults. All typographic and geometric foundation tokens are properly bound to `body`.
- **Strictly Monotonic `--color-base-00` $\rightarrow$ `--color-base-100` Scale:** Preserves full compatibility with third-party Obsidian plugins (Dataview, Kanban, Calendar, Excalidraw, Bases) that rely on monotonic base-token progression, while assigning `--background-primary: var(--washi-base)` (`#F5EEE0`). The scale is monotonic in both modes: in dark mode the sidebars' deeper tone (`#191715`) is set through `--background-secondary`, not by bending the base scale.
- **Callouts Across Obsidian Versions:** Older Obsidian releases define `--callout-color` as an `R, G, B` triplet, while current releases define it as a complete color. The callout tint and its `3.5px` accent rule are each declared in both forms on two different properties; the form the running app cannot use becomes invalid and falls back to transparent, so exactly one of them paints.
- **Grid-Safe Monospace:** The body's `0.016em` letter-spacing is reset to `0` inside inline code and code blocks. Tracking is added to every glyph, so it would otherwise break the strict 1:2 halfwidth/fullwidth grid of CJK coding fonts such as UDEV Gothic.
- **Markdown-Only Luster Scoping:** Scopes the subtle luster gradient strictly to `.workspace-leaf-content[data-type="markdown"] .view-content`, preventing visual bleed into Graph View, Canvas, PDF viewers, or database views.
- **Heading-Only `optimizeLegibility`:** Restricts `text-rendering: optimizeLegibility` to `.inline-title` and `h1`–`h3` so CodeMirror 6 never suffers keystroke lag or cursor drift in long documents.
- **Seamless Multi-Line Live Preview Code Blocks:** Joins `.HyperMD-codeblock-begin`, middle `.HyperMD-codeblock-bg` lines, and `.HyperMD-codeblock-end` into a single unified bordered container rather than slicing code blocks into per-line capsules.
- **Zero-Jitter Inline Code Editing:** Separates `.cm-inline-code:not(.cm-formatting)` from `.cm-formatting-code.cm-inline-code` so revealing backticks when moving the cursor across inline code in Live Preview never causes horizontal text jumps.
- **Non-Clipping Rounded Tables:** Uses `border-collapse: separate; border-spacing: 0` with corner radii rather than `border-collapse: collapse` + `overflow: hidden`, preserving rounded aesthetics without clipping horizontal table scrollbars or Live Preview table controls.

---

## 4. Installation

### Method A: Manual Obsidian Theme Installation (Recommended)
1. Download `Japanese-Paper-Obsidian-Theme.zip` from the [latest release](https://github.com/matthew-pot/obsidian-japanese-paper/releases/latest) and extract it.
2. Copy the extracted **`Japanese Paper (Torinoko)`** folder (containing `manifest.json` and `theme.css`) into your vault's `.obsidian/themes/` directory. Keep the folder name exactly as it is: it must match the `name` in `manifest.json`.
   ```text
   <Your-Vault>/.obsidian/themes/Japanese Paper (Torinoko)/
   ├── manifest.json
   └── theme.css
   ```
   (`.obsidian` is a hidden folder; on macOS press `Cmd + Shift + .` in Finder to show it.)
3. In Obsidian, open **Settings $\rightarrow$ Appearance $\rightarrow$ Themes** and select **`Japanese Paper (Torinoko)`** from the dropdown menu.
4. Set **Base color scheme** under **Settings $\rightarrow$ Appearance** to **Light** for *Torinoko Day* (`#F5EEE0`) or **Dark** for *Sumi-zome Nocturne* (`#201E1B`).

### Method B: Install via BRAT (GitHub Auto-Updates)
1. Install and enable the **BRAT** community plugin in Obsidian.
2. Open BRAT's settings and add a beta theme (or run BRAT's add-beta-theme command from the Command Palette, `Ctrl/Cmd + P`; the exact label differs between BRAT versions).
3. Enter this GitHub repository's URL (`https://github.com/matthew-pot/obsidian-japanese-paper`).

### Method C: Obsidian Community Themes Store
1. Go to **Settings $\rightarrow$ Appearance $\rightarrow$ Themes $\rightarrow$ Manage**.
2. Search for **`Japanese Paper (Torinoko)`**, click **Install and use**.

### Method D: Standalone CSS Snippet
1. Download `theme.css` (optionally rename it to `japanese-paper-torinoko.css` so it displays under a descriptive name in Obsidian's snippet list).
2. Place it inside `<Your-Vault>/.obsidian/snippets/`.
3. Go to **Settings $\rightarrow$ Appearance $\rightarrow$ CSS snippets**, click the reload icon, and toggle it **On**.

---

## 5. Customization (Style Settings Plugin)

If you install the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) community plugin, you can customize the theme interactively under **Settings $\rightarrow$ Style Settings $\rightarrow$ Japanese Paper (Torinoko)**:

| Setting | ID | Default | Description |
| :--- | :--- | :--- | :--- |
| **Flat Paper Surface Mode** | `washi-flat-mode` | `Off` | Disables the subtle peripheral luster gradient and locks the entire Markdown view to the solid base color of the active mode (`#F5EEE0` in light mode, `#201E1B` in dark mode). |
| **Bright Eggshell Sheen Canvas** | `washi-bright-sheen-canvas` | `Off` | Elevates the primary editor background and active tab in Light Mode from `#F5EEE0` to the brighter `#F8F2E6` sheen layer. |
| **Sans-Serif Body Text** | `washi-sans-body` | `Off` | Switches body prose from serif / Mincho typefaces to clean Universal Design sans-serifs (`Inter`, `BIZ UDPGothic`, `Hiragino Sans`). |
| **Maximum Line Width** | `file-line-width` | `44rem` | Customizes `--file-line-width` for narrower focus or wider technical tables. |
| **Body Line Height** | `line-height-normal` | `1.84` | Adjusts `--line-height-normal` smoothly between `1.50` and `2.20` (`0.02` steps). |

---

## 6. Recommended Companion Fonts & Display Calibration

### Optional Open-Source Companion Fonts
The theme works out-of-the-box using built-in system fonts on macOS (`Iowan Old Style` / `Charter` + `Hiragino Mincho ProN`), Windows (`Georgia` + `BIZ UDPMincho` / `Yu Mincho`), Linux, iOS, and Android. Installing the following free, open-source typefaces unlocks its optimal cross-platform typographic pairing:
- **Body (Latin Serif):** [Source Serif 4](https://github.com/adobe-fonts/source-serif) (SIL OFL)
- **Body (Japanese Mincho):** [BIZ UDPMincho](https://fonts.google.com/specimen/BIZ+UDPMincho) or [Shippori Mincho](https://fonts.google.com/specimen/Shippori+Mincho) (SIL OFL)
- **Interface (UI Sans):** [Inter](https://rsms.me/inter/) + [BIZ UDPGothic](https://fonts.google.com/specimen/BIZ+UDPGothic) (SIL OFL)
- **Code (Monospace):** [UDEV Gothic](https://github.com/yuru7/udev-gothic) (merges JetBrains Mono with BIZ UDGothic at strict 1:2 halfwidth/fullwidth alignment) or [JetBrains Mono](https://www.jetbrains.com/lp/mono/)

### Display & Color-Temperature Calibration Notes
Because `#F5EEE0` already carries a lower blue channel than pure white (`12.2%` lower in sRGB value, about `25%` in linear light), running aggressive daytime warm-screen filters (such as strong macOS Night Shift, Windows Night Light, or heavy f.lux warmth during daylight hours) will double-shift the delicate `84.6°` eggshell hue toward orange. For the truest *Torinoko* paper appearance during daytime work, a standard **sRGB / D65 (6500K)** display profile is recommended.

---

## 7. Compatibility & Repository Structure

- **Minimum Obsidian Version:** `v1.5.0+` (Desktop: macOS, Windows, Linux; Mobile: iOS, iPadOS, Android).
- **Supported Core & Views:** Live Preview (CM6), Reading View, Source Mode, Properties (YAML metadata UI), Callouts, Tables, Canvas, Graph View, Search, Modals, and Style Settings.

### GitHub Repository Layout
The repository root follows the layout that BRAT and the official `obsidianmd/obsidian-releases` theme directory expect:

```text
.
├── manifest.json     # Theme metadata (name, version, minAppVersion, author)
├── theme.css         # Pure-English, self-contained Obsidian stylesheet
├── LICENSE           # MIT License
├── screenshot.png    # Community Themes store preview (16:9, 3840x2160 px, rendered natively at 3x for high-DPI screens)
├── README.md         # Primary English documentation
├── README.ja.md      # Full Japanese documentation
└── images/           # README screenshots (light & dark modes)
```
The installable zip is attached to each [release](https://github.com/matthew-pot/obsidian-japanese-paper/releases/latest).

---

## 8. Contributing & Accessibility

- **Reduced Motion:** Respects `@media (prefers-reduced-motion: reduce)` out of the box, neutralizing transitions and animations for vestibular accessibility.
- **Issues & Pull Requests:** Bug reports—especially contrast edge cases with third-party community plugins—are warmly welcomed via GitHub Issues. When proposing color adjustments, please verify both **OKLCH chroma invariance ($C \le 0.025$ for paper surfaces)** and **WCAG 2.1 contrast ratios across composite surfaces**.

---

## 9. License & Credits

- **Author & Copyright:** Copyright (c) 2026 **Matthew (matthew-pot)**
- **License:** Released under the **[MIT License](./LICENSE)**. You are free to use, modify, extract snippets from, and redistribute this theme in personal or commercial workflows, provided the copyright and license notices are preserved.
- **Colorimetric Reference Acknowledgment:** Optical analysis based on the *Torinoko-shi Tokugō* (鳥の子紙 特号) material specimen published in the *Zokei File* (造形ファイル) educational archive by **Musashino Art University (武蔵野美術大学)**.
