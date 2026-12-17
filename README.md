# Y8K

**简体中文** · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md)

### 小众高级感审美体系（2027 趋势版）

**58 个视觉风格 + 配色体系 + 出图流程，一份可以直接喂给 AI 的审美标准。**

> Y8K = 以公元 8000 年的视角，回看 2027 的流行风格。每个风格之上叠一层未来材质：全息箔、铬金属、轨道 HUD、空间计算面板、发光蓝——风格的标志元素保留，未来感拉满。

![风格](https://img.shields.io/badge/styles-58-ff5c8a) ![家族](https://img.shields.io/badge/families-8-7a5cff) ![趋势](https://img.shields.io/badge/trend-2027-00b8a9) ![License](https://img.shields.io/badge/license-MIT-blue)

---

## 这是什么

Y8K 是一套线上流行视觉风格的统筹库。它把散落在 Pinterest 等平台搜索关键词里的审美风格，系统化整理成**可检索、可选型、可直接写进生图提示词**的标准：

- 每个风格都有 **英文名 + 中文名**——英文名本身就是搜索词，拿去搜参考图、喂生图模型都行
- 按 **8 个家族**归类，标注共性特征、适用场景和原始搜索词组
- 附 **配色体系**（色卡+色号）、**设计技巧清单**、**按氛围选型速查表**和**出图流程**

核心卖点只有两个：**小众、高级感**。避开烂大街的模板感，专挑有记忆点的视觉方向。

它同时是 [Muse](https://muse.ai) 里生图的**默认审美标准**：生成图片、海报、封面、品牌视觉、UI 背景、社交图时，默认按 Y8K 选风格、定配色版式、写提示词；明确指定别的风格时除外。

## 效果示例

同一句「做一张海报」，选不同家族就是完全不同的世界——以下四张均由 Y8K 提示词直接生成，未做后期：

| Soft Gradient 梦幻弥散渐变 | Underground Noise 地下噪点 | Kpop Trend Layout | Desktop Window Mockup / Cyber-Y2K |
|---|---|---|---|
| ![Soft Gradient](assets/soft-gradient.webp) | ![Underground Noise](assets/underground-noise.webp) | ![Kpop Trend](assets/kpop-trend.webp) | ![Y2K Desktop](assets/y2k-desktop.webp) |
| 弥散光晕家族 | 拼贴/版式实验家族 | 韩系/Kpop 家族 | 数字/Y2K/赛博家族 |

## 为什么做这个

AI 生图最大的问题不是画不出来，而是**审美平均化**——不给方向，模型就给你最常见的那张图。Y8K 的解法是把「审美」拆成可执行的选择：

1. **先选家族，再选风格**：梦幻选弥散光晕，躁动选地下噪点，网感选桌面窗口拟态
2. **配色落到色号**：不说「高级感配色」，说正红/宝蓝/浅姜黄，或暖米黄 `#EFDC8E` / 深枣红 `#3D0707`
3. **版式有模板**：中心标题+环绕拼贴、满幅拼贴、自由堆叠、网格矩阵
4. **提示词用原始搜索词**：`soft gradient dreamy poster` 比自己编的形容词更准，因为它就是平台上被验证过的审美标签

## 风格库一览

| 家族 | 数量 | 代表风格 | 氛围 |
|---|---|---|---|
| A 弥散光晕 | 6 | Soft Gradient、Soft Bloom Diffusion、Ethereal Glow | 低饱和粉蓝紫、柔焦梦幻、治愈 |
| B 韩系/Kpop | 6 | Korean Free Stack、Kpop Trend Layout、K-pop Deco-core | 贴纸手账、甜酷闪亮 |
| C 超现实/梦核 | 5 | Dreamcore Pop、Surrealist Collage、New Surrealism | 错位拼贴、怪诞梦境 |
| D 拼贴/版式实验 | 5 | Underground Noise、Shredded Editorial、Layer Type | 黑底红字、网点肌理、朋克 |
| E 数字/Y2K/赛博 | 10 | Desktop Window Mockup、Cyber-Y2K、Y3K、液态金属 | 窗口拟态、故障霓虹、铬金属 |
| F 甜系/少女/稚拙 | 7 | 洛丽塔手写体、粉彩涂鸦、稚拙插画、法式蕾丝 | 粉彩、童趣、手作感 |
| G 复古/经典/艺术 | 7 | 复古迪斯科、平成日系杂志、浮世绘、瑞士国际主义 | 胶印颗粒、网格、名画电影感 |
| H 其他单次 | 12 | 新丑风、锐舞文化、贫穷艺术、图解式排版 | 按需取用 |

主推方向（按线上出现频次）：**弥散光晕 ≈ 韩系/Kpop > 超现实梦核 ≈ 赛博 Y2K**，配色是独立支线。

## 配色体系

逻辑：**高饱和撞色三色组为主，辅以低饱和高级灰调**。

- 正红 / 宝蓝 / 浅姜黄 —— 复古演出海报
- 暖米黄 `#EFDC8E` / 深枣红 `#3D0707`
- 橄榄绿 `#7A7710` / 深绿 `#0F5318` / 浅灰绿 `#D4DCD1`
- **HOLLYWOOD SADCORE**：薄荷绿 / 抹茶绿 / 淡薰衣草紫 —— 忧郁怀旧电影感
- 高频色名库：香芋紫、柠檬黄、浅裸粉、蜜桃粉、火龙果粉、薰衣草紫、浅湖蓝、炭黑、雾霾蓝、荧光绿、奶杏/米白

## 快速开始

### 作为 AI skill 使用

把 [SKILL.md](SKILL.md) 加载为 AI 助手的 skill / 系统提示（Muse、Codex、Cursor 等均可），然后直接说：

> 做一张香氛品牌海报，要梦幻高级感

助手会按 Y8K 选型速查表给出候选风格（如 Soft Gradient），定配色、版式、字体气质、肌理，再写提示词出图。

### 直接抄提示词

模板：

```text
[style English name], [palette], [layout], [texture], [mood],
Pinterest aesthetic, niche premium design trend 2027, poster design, high detail
```

示例（弥散光晕家族）：

```text
soft gradient dreamy poster, soft bloom & hazy bokeh, pastel pink blue mint
lavender diffused glow, flowers clouds starlight bubbles collage around a
central title, soft grain texture, dreamy healing atmosphere, gentle layout,
Pinterest aesthetic, niche premium design trend 2027, poster design, high detail
```

负向词默认：`generic stock photo, corporate template, dull colors, cluttered unreadable text`（躁动/拼贴家族除外，那里要的就是满和撞）。

### 设计技巧清单

改图/评图时按这六条诊断：

| 问题 | 解法 |
|---|---|
| 画面张力弱 | 放大主体 |
| 氛围不对 | 加背景 |
| 少细节 | 添加肌理 |
| 太呆板 | 换字体 |
| 画面太平 | 叠加元素 |
| 太单调 | 加对比 |

## 趋势信号（线上采集，持续更新）

Y8K 的核心库之外，持续从线上采集趋势信号融入。当前已纳入的延伸方向：

- **Pinterest Predicts 2026**：Gimme Gummy（果冻软糖质感）、Neo Deco（新装饰艺术：铬/黄铜/几何）、Poetcore（诗人风：复古西装+手写感）、Vamp Romantic（暗黑浪漫）、Cool Blue（冷蓝调）、FunHaus（马戏条纹）、Glitchy Glam（故障华丽）——整体从极简转向质感、怀旧、幻想与极繁。来源：[Pinterest Predicts 2026](https://business.pinterest.com/pinterest-predicts/2026/)、[Pinterest Newsroom](https://newsroom.pinterest.com/news/pinterest-predicts-nonconformity-self-preservation-and-escapism-drive-21-trends-for-2026/?filters=trends)
- **2026–2027 平面趋势**：CRT/故障/像素复古屏幕、液态铬与熔融形态、颗粒肌理、暖色回归、深底霓虹、手绘不完美、大字排版、超现实日常物、自然×科技、明显的人工痕迹。来源：[Top Design Trends for 2026 and 2027](https://www.kiyoarts.com/blogs/news/design-trends-2026-2027)、[Graphic Design Trends 2027](https://brandlic.studio/graphic-design-trends-2027/)
- **2027 质感向**：蓬松黏土 3D 字、铬与液态玻璃、颗粒与孔版印刷、拼贴剪贴、动态字体、Y2K 像素/LED 字、影印粗粝与撕边、颗粒渐变与热成像色。来源：[Graphic design trends 2027](https://paletoo.com/learn/design-trends-2027)、[Graphic Design Trends 2027: 12 Signals](https://www.lovart.ai/blog/design-trends-2027)

这些信号与 Y8K 核心库高度互证：弥散光晕对应颗粒渐变/柔光，赛博家族对应故障/像素/铬金属，拼贴家族对应剪贴/撕边，配色支线对应暖色与冷蓝的双向拉扯。

## 仓库结构

```text
Y8K/
├── README.md    # 本文件：项目介绍
├── SKILL.md     # 完整审美体系（AI skill 本体）
├── skill.yaml   # skill 元数据
├── llms.txt     # 给 AI 爬虫/助手的项目摘要
├── robots.txt   # 爬虫规则（GitHub Pages 根文件）
├── sitemap.xml  # 站点地图（https://y8k.loc.cc）
├── _config.yml  # GitHub Pages 配置（title/url https）
└── LICENSE      # MIT
```

## 参与

欢迎提 Issue / PR：补充新风格（请附英文搜索词和特征描述）、修正配色、分享用 Y8K 出的图。新风格入选标准：线上可检索、有明确视觉特征、与现有家族不重复。

如果 Y8K 帮你避开了「AI 平均脸」海报，点个 ⭐ Star 让更多人看到它；也欢迎把你用 Y8K 出的图发到 Issues 里展示。

## FAQ

**Y8K 是什么？**
一套给 AI 生图用的开源审美体系：58 个视觉风格（8 个家族）+ 配色体系（落到色号）+ 版式模板 + 出图流程。每个风格保留标志元素，再叠一层未来材质（全息箔、铬金属、轨道 HUD、发光蓝）。

**怎么用？**
两种方式：把 [SKILL.md](SKILL.md) 加载为 AI 助手的 skill / 系统提示，直接说需求；或按「快速开始」里的模板抄提示词，风格英文名本身就是搜索词。

**免费吗？能商用吗？**
MIT 许可证，免费，商用和二次创作都可以，保留版权声明即可。

**支持哪些语言？**
文档 7 种语言：简体中文、繁體中文、English、日本語、한국어、Español、Français。

**官网和仓库在哪？**
官网 https://y8k.loc.cc ，仓库 https://github.com/cb8k/Y8K ；给 AI 助手看的摘要在 [llms.txt](llms.txt)。

## 相关项目

- [Moon-Cam](https://github.com/cb8k/moon-cam-demo) — 安卓离线胶片相机 + 可选 AI 冲洗，324 条提示词方案库在 https://moon.oblivia.cc/prompts
- [Moonlight OS](https://github.com/cb8k/moonlight-os) — ESP32-S3 电子纸开源固件（Rust）
- [Cekindo 签金多](https://cekindo.top) — 给出海企业搭 agent 工作流（获客/客服/内容/多语言跟进）

## License

[MIT](LICENSE)
