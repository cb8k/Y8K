# Y8K

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · **Français**

### Un système esthétique niche et premium (édition tendances 2027)

**58 styles visuels + un système de couleurs + un flux de génération d'images : un standard esthétique à passer directement à une IA.**

> Y8K = regarder les styles en tendance de 2027 depuis l'an 8000. Chaque style reçoit une couche future par-dessus : foil holographique, chrome, anneaux HUD orbitaux, panneaux d'informatique spatiale, bleu lumineux — les éléments signature du style restent, le futurisme monte au maximum.

![styles](https://img.shields.io/badge/styles-58-ff5c8a) ![families](https://img.shields.io/badge/families-8-7a5cff) ![trend](https://img.shields.io/badge/trend-2027-00b8a9) ![License](https://img.shields.io/badge/license-MIT-blue)

---

## Qu'est-ce que c'est

Y8K est une bibliothèque curatée de styles visuels en tendance en ligne. Il systématise les styles esthétiques dispersés dans les mots-clés de recherche Pinterest en un standard **recherchable, sélectionnable et directement utilisable dans les prompts de génération d'images** :

- Chaque style a un **nom anglais + un nom chinois** : le nom anglais est lui-même un terme de recherche, prêt pour la chasse aux références ou l'écriture de prompts
- Regroupés en **8 familles**, avec traits communs, cas d'usage et phrases de recherche originales
- Inclut un **système de couleurs** (nuanciers + codes hex), une **liste de techniques de design**, un **tableau de sélection par ambiance** et un **flux de génération**

Deux arguments seulement : **niche et premium**. Aucun look de template générique — uniquement des directions visuelles mémorables.

C'est aussi le **standard esthétique par défaut pour la génération d'images dans Muse** : affiches, couvertures, visuels de marque, fonds d'UI et graphiques sociaux utilisent par défaut la sélection de style, la palette, la composition et les prompts Y8K, sauf si un autre style est explicitement demandé.

## Exemples

Même demande — « fais une affiche » — quatre familles, quatre mondes. Générés directement depuis des prompts Y8K avec la couche future, sans post-traitement :

| Soft Gradient | Underground Noise | Kpop Trend | Y2K Desktop |
|---|---|---|---|
| ![Soft Gradient](assets/soft-gradient.webp) | ![Underground Noise](assets/underground-noise.webp) | ![Kpop Trend](assets/kpop-trend.webp) | ![Y2K Desktop](assets/y2k-desktop.webp) |
| Famille halo diffus | Famille collage / expérience de composition | Famille coréenne / Kpop | Famille numérique / Y2K / cyber |

## Pourquoi

Le plus grand problème de la génération d'images par IA n'est pas la capacité, c'est la **moyenne esthétique**. Sans direction, le modèle renvoie l'affiche la plus commune de la planète. Y8K transforme « l'esthétique » en choix exécutables :

1. **D'abord la famille, ensuite le style** : onirique → halo diffus ; agité → bruit underground ; natif d'internet → fenêtre de bureau
2. **Les couleurs jusqu'au code hex** : pas « palette premium » mais rouge / bleu royal / gingembre pâle, ou crème chaud `#EFDC8E` / bordeaux profond `#3D0707`
3. **Des gabarits de composition** : titre central + collage autour, collage plein cadre, pile libre, matrice en grille
4. **Des prompts issus de vrais termes de recherche** : `soft gradient dreamy poster` bat les adjectifs inventés — c'est une étiquette esthétique validée

## Bibliothèque de styles

| Famille | Nombre | Styles représentatifs | Ambiance |
|---|---|---|---|
| A Halo diffus | 6 | Soft Gradient, Soft Bloom Diffusion, Ethereal Glow | Rose/bleu/violet peu saturés, flou onirique, apaisant |
| B Coréenne / Kpop | 6 | Korean Free Stack, Kpop Trend Layout, K-pop Deco-core | Scrapbook d'autocollants, éclat doux et cool |
| C Surréaliste / dreamcore | 5 | Dreamcore Pop, Surrealist Collage, New Surrealism | Collage décalé, rêves inquiétants |
| D Collage / expérience de composition | 5 | Underground Noise, Shredded Editorial, Layer Type | Noir + typo rouge, grain de simili, punk |
| E Numérique / Y2K / cyber | 10 | Desktop Window Mockup, Cyber-Y2K, Y3K, Liquid Metal | Fenêtres simulées, néon glitch, chrome |
| F Doux / naïf | 7 | Lolita Script, Pastel Doodle, Naive Illustration, French Lace | Pastel, enfantin, fait main |
| G Rétro / classique / art | 7 | Retro Disco, 90-00s Japanese Mag, Ukiyo-e, Swiss Style | Grain d'imprimerie, grilles, peinture rencontre cinéma |
| H Isolés | 12 | New Ugly Grunge, Rave Culture, Arte-Povera, Diagrammatic | Selon besoin |

Directions dominantes (par fréquence en ligne) : **halo diffus ≈ coréenne/Kpop > surréaliste/dreamcore ≈ cyber-Y2K**, la couleur en piste indépendante.

## Système de couleurs

Logique : **trios de choc très saturés d'abord, gris premium peu saturés en soutien**.

- Rouge vrai / bleu royal / gingembre pâle — affiches de concert rétro
- Crème chaud `#EFDC8E` / bordeaux profond `#3D0707`
- Olive `#7A7710` / vert profond `#0F5318` / sauge pâle `#D4DCD1`
- **HOLLYWOOD SADCORE** : menthe / matcha / lavande pâle — mélancolique, nostalgique, cinématographique
- Noms de couleurs fréquents : violet taro, jaune citron, rose nude pâle, rose pêche, rose fruit du dragon, lavande, bleu lac pâle, charbon, bleu brume, vert fluorescent, crème amande

## Démarrage rapide

### Comme skill d'IA

Chargez [SKILL.md](SKILL.md) comme skill / prompt système de votre assistant IA (Muse, Codex, Cursor, etc.), puis dites simplement :

> Fais une affiche de marque de parfum, onirique et premium

L'assistant choisit des styles candidats dans le tableau de sélection Y8K (par ex. Soft Gradient), fixe palette, composition, caractère typographique et texture, écrit le prompt et génère.

### Copier un prompt directement

Gabarit :

```text
[style English name], [palette], [layout], [texture], [mood],
Pinterest aesthetic, niche premium design trend 2027, poster design, high detail
```

Exemple (famille halo diffus, avec couche future) :

```text
Y8K Soft Gradient, pastel pink blue mint diffused glow, holographic light orbs,
floating glass flowers, orbital rings, soft sci-fi HUD lines,
dreamy poster from year 8000, iridescent foil sheen, soft grain,
Pinterest aesthetic, niche premium design trend 2027, high detail
```

Prompt négatif par défaut : `generic stock photo, corporate template, dull colors, cluttered unreadable text` (sauf les familles agitées/collage : là, le plein et le choc sont le but).

### Liste de techniques de design

| Problème | Solution |
|---|---|
| Tension visuelle faible | Agrandir le sujet |
| Mauvaise atmosphère | Ajouter un fond |
| Manque de détail | Ajouter de la texture |
| Trop rigide | Changer la typographie |
| Trop plat | Superposer des éléments |
| Trop monotone | Ajouter du contraste |

## Signaux de tendance (collectés en ligne, mis à jour en continu)

- **Pinterest Predicts 2026** : Gimme Gummy, Neo Deco, Poetcore, Vamp Romantic, Cool Blue, FunHaus, Glitchy Glam — du minimalisme vers la texture, la nostalgie, la fantaisie et le maximalisme. Sources : [Pinterest Predicts 2026](https://business.pinterest.com/pinterest-predicts/2026/), [Pinterest Newsroom](https://newsroom.pinterest.com/news/pinterest-predicts-nonconformity-self-preservation-and-escapism-drive-21-trends-for-2026/?filters=trends)
- **Tendances graphiques 2026–2027** : écrans rétro CRT/glitch/pixel, chrome liquide, grain, retour des couleurs chaudes, néon sur presque noir, imperfection dessinée main, grande typographie, objets quotidiens surréalistes. Sources : [Top Design Trends for 2026 and 2027](https://www.kiyoarts.com/blogs/news/design-trends-2026-2027), [Graphic Design Trends 2027](https://brandlic.studio/graphic-design-trends-2027/)
- **Direction tactile 2027** : typographie 3D en argile moelleuse, chrome et verre liquide, impression riso, découpes de collage, typographie cinétique, pixels Y2K/typo LED, rudesse de photocopie, dégradés grainés. Sources : [Graphic design trends 2027](https://paletoo.com/learn/design-trends-2027), [Graphic Design Trends 2027: 12 Signals](https://www.lovart.ai/blog/design-trends-2027)

## Structure du dépôt

```text
Y8K/
├── README.md        # Présentation (简体中文)
├── README.zh-TW.md  # 專案介紹（繁體中文）
├── README.en.md     # Project intro (English)
├── README.ja.md     # プロジェクト紹介（日本語）
├── README.ko.md     # 프로젝트 소개 (한국어)
├── README.es.md     # Introducción (Español)
├── README.fr.md     # Présentation (Français)
├── SKILL.md         # Le système esthétique complet (skill d'IA)
├── skill.yaml       # Métadonnées du skill
├── CONTRIBUTING.md  # Comment contribuer
├── assets/          # Affiches d'exemple
└── LICENSE          # MIT
```

## Contribuer

Issues et PR bienvenus : nouveaux styles (avec termes de recherche en anglais et description des traits), corrections de couleurs et œuvres réalisées avec Y8K. Les nouveaux styles doivent être recherchables en ligne, visuellement distincts et non dupliqués.

Si Y8K vous a aidé à éviter l'affiche « visage moyen d'IA », une ⭐ Star aide plus de gens à le trouver.

## License

[MIT](LICENSE)
