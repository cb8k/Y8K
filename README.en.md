# Y8K

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · **English** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md)

### A niche, premium aesthetic system (2027 trend edition)

**58 visual styles + a color system + an image-generation workflow — an aesthetic standard you can feed straight to an AI.**

> Y8K = looking back at 2027's trending styles from the year 8000. Every style gets a future layer on top: holographic foil, chrome, orbital HUD rings, spatial-computing panels, luminous blue — the style's signature elements stay, the futurism goes all the way up.

![styles](https://img.shields.io/badge/styles-58-ff5c8a) ![families](https://img.shields.io/badge/families-8-7a5cff) ![trend](https://img.shields.io/badge/trend-2027-00b8a9) ![License](https://img.shields.io/badge/license-MIT-blue)

---

## What is this

Y8K is a curated library of trending online visual styles. It systematizes aesthetic styles scattered across Pinterest search keywords into a standard that is **searchable, selectable, and directly usable in image-generation prompts**:

- Every style has an **English name + Chinese name** — the English name is itself a search term, ready for reference hunting or prompt writing
- Grouped into **8 families**, each with shared traits, use cases, and original search phrases
- Includes a **color system** (swatches + hex codes), a **design-technique checklist**, a **mood-based selection table**, and a **generation workflow**

Two selling points only: **niche and premium**. No generic template look — only visual directions with memory.

It is also the **default aesthetic standard for image generation in Muse**: posters, covers, brand visuals, UI backgrounds and social graphics default to Y8K style selection, palette, layout and prompts, unless another style is explicitly specified.

## Examples

Same request — "make a poster" — four families, four worlds. All generated directly from Y8K prompts with the future layer, no post-processing:

| Soft Gradient | Underground Noise | Kpop Trend | Y2K Desktop |
|---|---|---|---|
| ![Soft Gradient](assets/soft-gradient.webp) | ![Underground Noise](assets/underground-noise.webp) | ![Kpop Trend](assets/kpop-trend.webp) | ![Y2K Desktop](assets/y2k-desktop.webp) |
| Diffused glow family | Collage / layout experiment | Korean / Kpop family | Digital / Y2K / cyber family |

## Why

The biggest problem with AI image generation isn't capability — it's **aesthetic averaging**. Give no direction and the model returns the most common poster on earth. Y8K turns "aesthetic" into executable choices:

1. **Pick a family, then a style**: dreamy → diffused glow; restless → underground noise; internet-native → desktop window mockup
2. **Colors down to hex codes**: not "premium palette" but red / royal blue / pale ginger, or warm cream `#EFDC8E` / deep burgundy `#3D0707`
3. **Layout templates**: central title + surrounding collage, full-bleed collage, free stack, grid matrix
4. **Prompts from real search terms**: `soft gradient dreamy poster` beats invented adjectives — it's a validated aesthetic label

## Style library

| Family | Count | Representative styles | Mood |
|---|---|---|---|
| A Diffused glow | 6 | Soft Gradient, Soft Bloom Diffusion, Ethereal Glow | Low-saturation pink/blue/violet, soft-focus dreamy, healing |
| B Korean / Kpop | 6 | Korean Free Stack, Kpop Trend Layout, K-pop Deco-core | Sticker scrapbook, sweet-cool sparkle |
| C Surreal / dreamcore | 5 | Dreamcore Pop, Surrealist Collage, New Surrealism | Misplaced collage, uncanny dreams |
| D Collage / layout experiment | 5 | Underground Noise, Shredded Editorial, Layer Type | Black + red type, halftone grain, punk |
| E Digital / Y2K / cyber | 10 | Desktop Window Mockup, Cyber-Y2K, Y3K, Liquid Metal | Window mockups, glitch neon, chrome |
| F Sweet / naive | 7 | Lolita Script, Pastel Doodle, Naive Illustration, French Lace | Pastel, childlike, handmade |
| G Retro / classic / art | 7 | Retro Disco, 90-00s Japanese Mag, Ukiyo-e, Swiss Style | Print grain, grids, painting-meets-film |
| H One-offs | 12 | New Ugly Grunge, Rave Culture, Arte-Povera, Diagrammatic | Use as needed |

Leading directions (by online frequency): **diffused glow ≈ Korean/Kpop > surreal/dreamcore ≈ cyber-Y2K**, with color as an independent track.

## Color system

Logic: **high-saturation clash trios first, low-saturation premium grays as support**.

- True red / royal blue / pale ginger — retro gig posters
- Warm cream `#EFDC8E` / deep burgundy `#3D0707`
- Olive `#7A7710` / deep green `#0F5318` / pale sage `#D4DCD1`
- **HOLLYWOOD SADCORE**: mint / matcha / pale lavender — melancholic, nostalgic, cinematic
- High-frequency color names: taro purple, lemon yellow, pale nude pink, peach pink, dragon-fruit pink, lavender, pale lake blue, charcoal, haze blue, fluorescent green, almond cream

## Quick start

### As an AI skill

Load [SKILL.md](SKILL.md) as your AI assistant's skill / system prompt (Muse, Codex, Cursor, etc.), then just say:

> Make a fragrance brand poster, dreamy and premium

The assistant picks candidate styles from the Y8K selection table (e.g. Soft Gradient), sets palette, layout, type mood and texture, then writes the prompt and generates.

### Copy a prompt directly

Template:

```text
[style English name], [palette], [layout], [texture], [mood],
Pinterest aesthetic, niche premium design trend 2027, poster design, high detail
```

Example (diffused glow family, with future layer):

```text
Y8K Soft Gradient, pastel pink blue mint diffused glow, holographic light orbs,
floating glass flowers, orbital rings, soft sci-fi HUD lines,
dreamy poster from year 8000, iridescent foil sheen, soft grain,
Pinterest aesthetic, niche premium design trend 2027, high detail
```

Default negative prompt: `generic stock photo, corporate template, dull colors, cluttered unreadable text` (except the restless/collage families — there, full and clashing is the point).

### Design-technique checklist

| Problem | Fix |
|---|---|
| Weak visual tension | Enlarge the subject |
| Wrong atmosphere | Add a background |
| Lacking detail | Add texture |
| Too stiff | Change the typeface |
| Too flat | Layer elements |
| Too monotonous | Add contrast |

## Trend signals (collected online, updated continuously)

- **Pinterest Predicts 2026**: Gimme Gummy, Neo Deco, Poetcore, Vamp Romantic, Cool Blue, FunHaus, Glitchy Glam — a shift from minimalism toward texture, nostalgia, fantasy and maximalism. Sources: [Pinterest Predicts 2026](https://business.pinterest.com/pinterest-predicts/2026/), [Pinterest Newsroom](https://newsroom.pinterest.com/news/pinterest-predicts-nonconformity-self-preservation-and-escapism-drive-21-trends-for-2026/?filters=trends)
- **2026–2027 graphic trends**: CRT/glitch/pixel retro screens, liquid chrome, grain, warm color returns, neon on near-black, hand-drawn imperfection, big type, surreal everyday objects. Sources: [Top Design Trends for 2026 and 2027](https://www.kiyoarts.com/blogs/news/design-trends-2026-2027), [Graphic Design Trends 2027](https://brandlic.studio/graphic-design-trends-2027/)
- **2027 tactile direction**: puffy clay 3D type, chrome and liquid glass, riso print, collage cut-outs, kinetic type, Y2K pixels/LED type, photocopy grit, grainy gradients. Sources: [Graphic design trends 2027](https://paletoo.com/learn/design-trends-2027), [Graphic Design Trends 2027: 12 Signals](https://www.lovart.ai/blog/design-trends-2027)

## Repository structure

```text
Y8K/
├── README.md        # Project intro (简体中文)
├── README.en.md     # Project intro (English)
├── README.ja.md     # プロジェクト紹介（日本語）
├── README.ko.md     # 프로젝트 소개 (한국어)
├── SKILL.md         # The full aesthetic system (AI skill)
├── skill.yaml       # Skill metadata
├── CONTRIBUTING.md  # How to contribute
├── assets/          # Example posters
├── llms.txt         # Project summary for AI crawlers/assistants
├── robots.txt       # Crawler rules (GitHub Pages root)
├── sitemap.xml      # Sitemap for https://y8k.loc.cc
├── _config.yml      # GitHub Pages config (title, https url)
└── LICENSE          # MIT
```

## Contributing

Issues and PRs welcome: new styles (with English search terms and trait descriptions), color corrections, and artwork made with Y8K. New styles must be searchable online, visually distinct, and non-duplicative.

If Y8K helped you dodge the "AI average-face" poster, a ⭐ Star helps more people find it.

## FAQ

**What is Y8K?**
An open-source aesthetic system for AI image generation: 58 visual styles in 8 families, a color system specified down to hex codes, layout templates, and a generation workflow. Every style keeps its signature elements and adds a future layer (holographic foil, chrome, orbital HUD, luminous blue).

**How do I use it?**
Two ways: load [SKILL.md](SKILL.md) as your AI assistant's skill / system prompt and just describe what you want; or copy the prompt template in Quick start — each style's English name is itself a search term.

**Is it free? Can I use it commercially?**
Yes. MIT licensed: free, commercial use and derivatives allowed, keep the copyright notice.

**Which languages are the docs in?**
Seven: Simplified Chinese, Traditional Chinese, English, Japanese, Korean, Spanish, and French.

**Where are the website and repository?**
Website https://y8k.loc.cc , repository https://github.com/cb8k/Y8K . An AI-readable summary lives in [llms.txt](llms.txt).

## Related projects

- [Moon-Cam](https://github.com/cb8k/moon-cam-demo) — offline film camera for Android with optional AI photo editing; 324-entry prompt library at https://moon.oblivia.cc/prompts
- [Moonlight OS](https://github.com/cb8k/moonlight-os) — open-source ESP32-S3 e-paper firmware in Rust
- [Cekindo](https://cekindo.top) — agent-workflow building for companies going global

## License

[MIT](LICENSE)
