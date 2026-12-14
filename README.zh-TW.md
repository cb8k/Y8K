# Y8K

[简体中文](README.md) · **繁體中文** · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md)

### 小眾高級感審美體系（2027 趨勢版）

**58 個視覺風格 + 配色體系 + 出圖流程，一份可以直接餵給 AI 的審美標準。**

> Y8K = 以西元 8000 年的視角，回看 2027 的流行風格。每個風格之上疊一層未來材質：全息箔、鉻金屬、軌道 HUD、空間運算面板、發光藍——風格的標誌元素保留，未來感拉滿。

![風格](https://img.shields.io/badge/styles-58-ff5c8a) ![家族](https://img.shields.io/badge/families-8-7a5cff) ![趨勢](https://img.shields.io/badge/trend-2027-00b8a9) ![License](https://img.shields.io/badge/license-MIT-blue)

---

## 這是什麼

Y8K 是一套線上流行視覺風格的統籌庫。它把散落在 Pinterest 等平台搜尋關鍵字裡的審美風格，系統化整理成**可檢索、可選型、可直接寫進生圖提示詞**的標準：

- 每個風格都有 **英文名 + 中文名**——英文名本身就是搜尋詞，拿去搜參考圖、餵生圖模型都行
- 按 **8 個家族**歸類，標註共性特徵、適用場景和原始搜尋詞組
- 附 **配色體系**（色卡+色號）、**設計技巧清單**、**按氛圍選型速查表**和**出圖流程**

核心賣點只有兩個：**小眾、高級感**。避開爛大街的模板感，專挑有記憶點的視覺方向。

它同時是 [Muse](https://muse.ai) 裡生圖的**預設審美標準**：生成圖片、海報、封面、品牌視覺、UI 背景、社群圖時，預設按 Y8K 選風格、定配色版式、寫提示詞；明確指定別的風格時除外。

## 效果範例

同一句「做一張海報」，選不同家族就是完全不同的世界——以下四張均由 Y8K 提示詞加未來層直接生成，未做後期：

| Soft Gradient 夢幻瀰散漸變 | Underground Noise 地下噪點 | Kpop Trend Layout | Desktop Window Mockup / Cyber-Y2K |
|---|---|---|---|
| ![Soft Gradient](assets/soft-gradient.webp) | ![Underground Noise](assets/underground-noise.webp) | ![Kpop Trend](assets/kpop-trend.webp) | ![Y2K Desktop](assets/y2k-desktop.webp) |
| 瀰散光暈家族 | 拼貼/版式實驗家族 | 韓系/Kpop 家族 | 數位/Y2K/賽博家族 |

## 為什麼做這個

AI 生圖最大的問題不是畫不出來，而是**審美平均化**——不給方向，模型就給你最常見的那張圖。Y8K 的解法是把「審美」拆成可執行的選擇：

1. **先選家族，再選風格**：夢幻選瀰散光暈，躁動選地下噪點，網感選桌面視窗擬態
2. **配色落到色號**：不說「高級感配色」，說正紅/寶藍/淺薑黃，或暖米黃 `#EFDC8E` / 深棗紅 `#3D0707`
3. **版式有模板**：中心標題+環繞拼貼、滿幅拼貼、自由堆疊、網格矩陣
4. **提示詞用原始搜尋詞**：`soft gradient dreamy poster` 比自己編的形容詞更準，因為它就是平台上被驗證過的審美標籤

## 風格庫一覽

| 家族 | 數量 | 代表風格 | 氛圍 |
|---|---|---|---|
| A 瀰散光暈 | 6 | Soft Gradient、Soft Bloom Diffusion、Ethereal Glow | 低飽和粉藍紫、柔焦夢幻、治癒 |
| B 韓系/Kpop | 6 | Korean Free Stack、Kpop Trend Layout、K-pop Deco-core | 貼紙手帳、甜酷閃亮 |
| C 超現實/夢核 | 5 | Dreamcore Pop、Surrealist Collage、New Surrealism | 錯位拼貼、怪誕夢境 |
| D 拼貼/版式實驗 | 5 | Underground Noise、Shredded Editorial、Layer Type | 黑底紅字、網點肌理、龐克 |
| E 數位/Y2K/賽博 | 10 | Desktop Window Mockup、Cyber-Y2K、Y3K、液態金屬 | 視窗擬態、故障霓虹、鉻金屬 |
| F 甜系/少女/稚拙 | 7 | 蘿莉塔手寫體、粉彩塗鴉、稚拙插畫、法式蕾絲 | 粉彩、童趣、手作感 |
| G 復古/經典/藝術 | 7 | 復古迪斯可、平成日系雜誌、浮世繪、瑞士國際主義 | 膠印顆粒、網格、名畫電影感 |
| H 其他單次 | 12 | 新醜風、銳舞文化、貧窮藝術、圖解式排版 | 按需取用 |

主推方向（按線上出現頻次）：**瀰散光暈 ≈ 韓系/Kpop > 超現實夢核 ≈ 賽博 Y2K**，配色是獨立支線。

## 配色體系

邏輯：**高飽和撞色三色組為主，輔以低飽和高級灰調**。

- 正紅 / 寶藍 / 淺薑黃 —— 復古演出海報
- 暖米黃 `#EFDC8E` / 深棗紅 `#3D0707`
- 橄欖綠 `#7A7710` / 深綠 `#0F5318` / 淺灰綠 `#D4DCD1`
- **HOLLYWOOD SADCORE**：薄荷綠 / 抹茶綠 / 淡薰衣草紫 —— 憂鬱懷舊電影感
- 高頻色名庫：香芋紫、檸檬黃、淺裸粉、蜜桃粉、火龍果粉、薰衣草紫、淺湖藍、炭黑、霧霾藍、螢光綠、奶杏/米白

## 快速開始

### 作為 AI skill 使用

把 [SKILL.md](SKILL.md) 載入為 AI 助理的 skill / 系統提示（Muse、Codex、Cursor 等均可），然後直接說：

> 做一張香氛品牌海報，要夢幻高級感

助理會按 Y8K 選型速查表給出候選風格（如 Soft Gradient），定配色、版式、字體氣質、肌理，再寫提示詞出圖。

### 直接抄提示詞

模板：

```text
[style English name], [palette], [layout], [texture], [mood],
Pinterest aesthetic, niche premium design trend 2027, poster design, high detail
```

範例（瀰散光暈家族加未來層）：

```text
Y8K Soft Gradient, pastel pink blue mint diffused glow, holographic light orbs,
floating glass flowers, orbital rings, soft sci-fi HUD lines,
dreamy poster from year 8000, iridescent foil sheen, soft grain,
Pinterest aesthetic, niche premium design trend 2027, high detail
```

負向詞預設：`generic stock photo, corporate template, dull colors, cluttered unreadable text`（躁動/拼貼家族除外，那裡要的就是滿和撞）。

### 設計技巧清單

| 問題 | 解法 |
|---|---|
| 畫面張力弱 | 放大主體 |
| 氛圍不對 | 加背景 |
| 少細節 | 添加肌理 |
| 太呆板 | 換字體 |
| 畫面太平 | 疊加元素 |
| 太單調 | 加對比 |

## 趨勢訊號（線上採集，持續更新）

- **Pinterest Predicts 2026**：Gimme Gummy（果凍軟糖質感）、Neo Deco（新裝飾藝術）、Poetcore（詩人風）、Vamp Romantic（暗黑浪漫）、Cool Blue（冷藍調）、FunHaus（馬戲條紋）、Glitchy Glam（故障華麗）——整體從極簡轉向質感、懷舊、幻想與極繁。來源：[Pinterest Predicts 2026](https://business.pinterest.com/pinterest-predicts/2026/)、[Pinterest Newsroom](https://newsroom.pinterest.com/news/pinterest-predicts-nonconformity-self-preservation-and-escapism-drive-21-trends-for-2026/?filters=trends)
- **2026–2027 平面趨勢**：CRT/故障/像素復古螢幕、液態鉻與熔融形態、顆粒肌理、暖色回歸、深底霓虹、手繪不完美、大字排版、超現實日常物。來源：[Top Design Trends for 2026 and 2027](https://www.kiyoarts.com/blogs/news/design-trends-2026-2027)、[Graphic Design Trends 2027](https://brandlic.studio/graphic-design-trends-2027/)
- **2027 質感向**：蓬鬆黏土 3D 字、鉻與液態玻璃、孔版印刷、拼貼剪貼、動態字體、Y2K 像素/LED 字、影印粗糲撕邊、顆粒漸變。來源：[Graphic design trends 2027](https://paletoo.com/learn/design-trends-2027)、[Graphic Design Trends 2027: 12 Signals](https://www.lovart.ai/blog/design-trends-2027)

## 倉庫結構

```text
Y8K/
├── README.md        # 專案介紹（简体中文）
├── README.zh-TW.md  # 專案介紹（繁體中文）
├── README.en.md     # Project intro (English)
├── README.ja.md     # プロジェクト紹介（日本語）
├── README.ko.md     # 프로젝트 소개 (한국어)
├── README.es.md     # Introducción (Español)
├── README.fr.md     # Présentation (Français)
├── SKILL.md         # 完整審美體系（AI skill 本體）
├── skill.yaml       # skill 元資料
├── CONTRIBUTING.md  # 參與方式
├── assets/          # 範例海報
└── LICENSE          # MIT
```

## 參與

歡迎提 Issue / PR：補充新風格（請附英文搜尋詞和特徵描述）、修正配色、分享用 Y8K 出的圖。新風格入選標準：線上可檢索、有明確視覺特徵、與現有家族不重複。

如果 Y8K 幫你避開了「AI 平均臉」海報，點個 ⭐ Star 讓更多人看到它。

## License

[MIT](LICENSE)
