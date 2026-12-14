# Y8K

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Español** · [Français](README.fr.md)

### Un sistema estético nicho y premium (edición tendencias 2027)

**58 estilos visuales + un sistema de color + un flujo de generación de imágenes: un estándar estético que puedes pasar directamente a una IA.**

> Y8K = mirar los estilos en tendencia de 2027 desde el año 8000. Cada estilo lleva una capa futura encima: foil holográfico, cromo, anillos HUD orbitales, paneles de computación espacial, azul luminoso — los elementos insignia del estilo se quedan, el futurismo sube al máximo.

![styles](https://img.shields.io/badge/styles-58-ff5c8a) ![families](https://img.shields.io/badge/families-8-7a5cff) ![trend](https://img.shields.io/badge/trend-2027-00b8a9) ![License](https://img.shields.io/badge/license-MIT-blue)

---

## Qué es esto

Y8K es una biblioteca curada de estilos visuales en tendencia online. Sistematiza los estilos estéticos dispersos en las palabras clave de búsqueda de Pinterest en un estándar **buscable, seleccionable y directamente usable en prompts de generación de imágenes**:

- Cada estilo tiene **nombre en inglés + nombre en chino**: el nombre en inglés es en sí un término de búsqueda, listo para buscar referencias o escribir prompts
- Agrupados en **8 familias**, con rasgos compartidos, casos de uso y frases de búsqueda originales
- Incluye un **sistema de color** (muestras + códigos hex), una **lista de técnicas de diseño**, una **tabla de selección por estado de ánimo** y un **flujo de generación**

Solo dos argumentos de venta: **nicho y premium**. Nada de plantillas genéricas: solo direcciones visuales con memoria.

También es el **estándar estético por defecto para generar imágenes en Muse**: pósters, portadas, visuales de marca, fondos de UI y gráficos sociales usan por defecto la selección de estilo, paleta, composición y prompts de Y8K, salvo que se especifique otro estilo.

## Ejemplos

La misma petición — «haz un póster» — cuatro familias, cuatro mundos. Generados directamente desde prompts Y8K con la capa futura, sin postproducción:

| Soft Gradient | Underground Noise | Kpop Trend | Y2K Desktop |
|---|---|---|---|
| ![Soft Gradient](assets/soft-gradient.webp) | ![Underground Noise](assets/underground-noise.webp) | ![Kpop Trend](assets/kpop-trend.webp) | ![Y2K Desktop](assets/y2k-desktop.webp) |
| Familia de brillo difuso | Familia collage / experimento de composición | Familia coreana / Kpop | Familia digital / Y2K / ciber |

## Por qué

El mayor problema de la generación de imágenes con IA no es la capacidad, es el **promedio estético**. Sin dirección, el modelo devuelve el póster más común del planeta. Y8K convierte la «estética» en decisiones ejecutables:

1. **Primero la familia, luego el estilo**: onírico → brillo difuso; inquieto → ruido underground; nativo de internet → ventana de escritorio
2. **Colores hasta el código hex**: no «paleta premium» sino rojo / azul royal / jengibre pálido, o crema cálido `#EFDC8E` / burdeos profundo `#3D0707`
3. **Plantillas de composición**: título central + collage alrededor, collage a sangre completa, pila libre, matriz de rejilla
4. **Prompts desde términos de búsqueda reales**: `soft gradient dreamy poster` supera a los adjetivos inventados: es una etiqueta estética validada

## Biblioteca de estilos

| Familia | Cantidad | Estilos representativos | Ambiente |
|---|---|---|---|
| A Brillo difuso | 6 | Soft Gradient, Soft Bloom Diffusion, Ethereal Glow | Rosa/azul/violeta de baja saturación, enfoque suave onírico, sanador |
| B Coreana / Kpop | 6 | Korean Free Stack, Kpop Trend Layout, K-pop Deco-core | Scrapbook de stickers, brillo dulce y cool |
| C Surreal / dreamcore | 5 | Dreamcore Pop, Surrealist Collage, New Surrealism | Collage desplazado, sueños inquietantes |
| D Collage / experimento de composición | 5 | Underground Noise, Shredded Editorial, Layer Type | Negro + tipografía roja, grano de semitono, punk |
| E Digital / Y2K / ciber | 10 | Desktop Window Mockup, Cyber-Y2K, Y3K, Liquid Metal | Ventanas simuladas, neón glitch, cromo |
| F Dulce / naíf | 7 | Lolita Script, Pastel Doodle, Naive Illustration, French Lace | Pastel, infantil, hecho a mano |
| G Retro / clásico / arte | 7 | Retro Disco, 90-00s Japanese Mag, Ukiyo-e, Swiss Style | Grano de imprenta, rejillas, pintura que se encuentra con el cine |
| H Sueltos | 12 | New Ugly Grunge, Rave Culture, Arte-Povera, Diagrammatic | Según necesidad |

Direcciones principales (por frecuencia online): **brillo difuso ≈ coreana/Kpop > surreal/dreamcore ≈ ciber-Y2K**, con el color como pista independiente.

## Sistema de color

Lógica: **tríos de choque de alta saturación primero, grises premium de baja saturación como apoyo**.

- Rojo verdadero / azul royal / jengibre pálido — pósters retro de conciertos
- Crema cálido `#EFDC8E` / burdeos profundo `#3D0707`
- Oliva `#7A7710` / verde profundo `#0F5318` / salvia pálida `#D4DCD1`
- **HOLLYWOOD SADCORE**: menta / matcha / lavanda pálida — melancólico, nostálgico, cinematográfico
- Nombres de color frecuentes: morado taro, amarillo limón, rosa nude pálido, rosa melocotón, rosa fruta del dragón, lavanda, azul lago pálido, carbón, azul niebla, verde fluorescente, crema almendra

## Inicio rápido

### Como skill de IA

Carga [SKILL.md](SKILL.md) como skill / prompt de sistema de tu asistente de IA (Muse, Codex, Cursor, etc.) y di simplemente:

> Haz un póster de marca de fragancias, onírico y premium

El asistente elige estilos candidatos de la tabla de selección Y8K (p. ej. Soft Gradient), fija paleta, composición, carácter tipográfico y textura, escribe el prompt y genera.

### Copia un prompt directamente

Plantilla:

```text
[style English name], [palette], [layout], [texture], [mood],
Pinterest aesthetic, niche premium design trend 2027, poster design, high detail
```

Ejemplo (familia de brillo difuso, con capa futura):

```text
Y8K Soft Gradient, pastel pink blue mint diffused glow, holographic light orbs,
floating glass flowers, orbital rings, soft sci-fi HUD lines,
dreamy poster from year 8000, iridescent foil sheen, soft grain,
Pinterest aesthetic, niche premium design trend 2027, high detail
```

Prompt negativo por defecto: `generic stock photo, corporate template, dull colors, cluttered unreadable text` (excepto las familias inquietas/collage: ahí lo lleno y chocante es el punto).

### Lista de técnicas de diseño

| Problema | Solución |
|---|---|
| Tensión visual débil | Agranda el sujeto |
| Atmósfera equivocada | Añade un fondo |
| Falta de detalle | Añade textura |
| Demasiado rígido | Cambia la tipografía |
| Demasiado plano | Superpón elementos |
| Demasiado monótono | Añade contraste |

## Señales de tendencia (recogidas online, actualización continua)

- **Pinterest Predicts 2026**: Gimme Gummy, Neo Deco, Poetcore, Vamp Romantic, Cool Blue, FunHaus, Glitchy Glam — del minimalismo a la textura, la nostalgia, la fantasía y el maximalismo. Fuentes: [Pinterest Predicts 2026](https://business.pinterest.com/pinterest-predicts/2026/), [Pinterest Newsroom](https://newsroom.pinterest.com/news/pinterest-predicts-nonconformity-self-preservation-and-escapism-drive-21-trends-for-2026/?filters=trends)
- **Tendencias gráficas 2026–2027**: pantallas retro CRT/glitch/píxel, cromo líquido, grano, regreso del color cálido, neón sobre casi negro, imperfección dibujada a mano, tipografía grande, objetos cotidianos surrealistas. Fuentes: [Top Design Trends for 2026 and 2027](https://www.kiyoarts.com/blogs/news/design-trends-2026-2027), [Graphic Design Trends 2027](https://brandlic.studio/graphic-design-trends-2027/)
- **Dirección táctil 2027**: tipografía 3D de arcilla mullida, cromo y vidrio líquido, impresión riso, recortes de collage, tipografía cinética, píxeles Y2K/tipografía LED, aspereza de fotocopia, degradados con grano. Fuentes: [Graphic design trends 2027](https://paletoo.com/learn/design-trends-2027), [Graphic Design Trends 2027: 12 Signals](https://www.lovart.ai/blog/design-trends-2027)

## Estructura del repositorio

```text
Y8K/
├── README.md        # Introducción (简体中文)
├── README.zh-TW.md  # 專案介紹（繁體中文）
├── README.en.md     # Project intro (English)
├── README.ja.md     # プロジェクト紹介（日本語）
├── README.ko.md     # 프로젝트 소개 (한국어)
├── README.es.md     # Introducción (Español)
├── README.fr.md     # Présentation (Français)
├── SKILL.md         # El sistema estético completo (skill de IA)
├── skill.yaml       # Metadatos del skill
├── CONTRIBUTING.md  # Cómo contribuir
├── assets/          # Pósters de ejemplo
└── LICENSE          # MIT
```

## Contribuir

Issues y PR bienvenidos: estilos nuevos (con términos de búsqueda en inglés y descripción de rasgos), correcciones de color y obras hechas con Y8K. Los estilos nuevos deben ser buscables online, visualmente distintos y no duplicados.

Si Y8K te ayudó a esquivar el póster «cara promedio de IA», una ⭐ Star ayuda a que más gente lo encuentre.

## License

[MIT](LICENSE)
