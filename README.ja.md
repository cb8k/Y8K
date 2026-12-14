# Y8K

[简体中文](README.md) · [English](README.en.md) · **日本語** · [한국어](README.ko.md)

### ニッチでプレミアムな美学システム（2027 トレンド版）

**58 のビジュアルスタイル + カラーシステム + 画像生成ワークフロー。AI にそのまま渡せる美学スタンダード。**

> Y8K = 西暦 8000 年の視点から 2027 年の流行スタイルを振り返る。各スタイルの上に未来のレイヤーを重ねる：ホログラフィック箔、クローム、軌道 HUD リング、空間コンピューティングパネル、発光ブルー。スタイルの象徴要素は残し、未来感を最大化する。

![styles](https://img.shields.io/badge/styles-58-ff5c8a) ![families](https://img.shields.io/badge/families-8-7a5cff) ![trend](https://img.shields.io/badge/trend-2027-00b8a9) ![License](https://img.shields.io/badge/license-MIT-blue)

---

## これは何か

Y8K は、オンラインで流行するビジュアルスタイルのキュレーションライブラリです。Pinterest などの検索キーワードに散らばる美学スタイルを、**検索可能・選択可能・画像生成プロンプトに直接使える**スタンダードに体系化しました：

- 各スタイルに **英語名 + 中国語名**。英語名自体が検索ワードで、参考画像探しにもプロンプトにもそのまま使える
- **8 つのファミリー**に分類し、共通の特徴、用途、元の検索フレーズを明記
- **カラーシステム**（スウォッチ＋16進コード）、**デザインテクニック集**、**ムード別セレクション表**、**生成ワークフロー**を収録

売りは二つだけ：**ニッチで、プレミアム**。量産テンプレート感を避け、記憶に残るビジュアル方向だけを選ぶ。

[Muse](https://muse.ai) における**画像生成のデフォルト美学スタンダード**でもあります。ポスター、カバー、ブランドビジュアル、UI 背景、SNS グラフィックは、別のスタイルを明示しない限り Y8K でスタイル・配色・レイアウト・プロンプトを決めます。

## 作例

同じ「ポスターを作って」でも、ファミリーが違えば世界が変わる。以下4枚は Y8K プロンプト＋未来レイヤーで直接生成、後処理なし：

| Soft Gradient | Underground Noise | Kpop Trend | Y2K Desktop |
|---|---|---|---|
| ![Soft Gradient](assets/soft-gradient.webp) | ![Underground Noise](assets/underground-noise.webp) | ![Kpop Trend](assets/kpop-trend.webp) | ![Y2K Desktop](assets/y2k-desktop.webp) |
| 拡散グロー系 | コラージュ/レイアウト実験系 | 韓国/Kpop 系 | デジタル/Y2K/サイバー系 |

## なぜ作ったか

AI 画像生成最大の問題は画力ではなく**美学の平均化**です。方向を与えなければ、モデルは地球上で最もありふれたポスターを返します。Y8K は「美学」を実行可能な選択に分解します：

1. **まずファミリー、次にスタイル**：夢幻なら拡散グロー、騒がしさならアンダーグラウンドノイズ、ネット感ならデスクトップウィンドウ
2. **色は16進コードまで**：「プレミアムな配色」ではなく、正紅/ロイヤルブルー/淡い生姜色、あるいはウォームクリーム `#EFDC8E` / 深いバーガンディ `#3D0707`
3. **レイアウトにテンプレート**：中央タイトル＋周囲コラージュ、全面コラージュ、自由スタック、グリッドマトリクス
4. **プロンプトは実際の検索ワード**：`soft gradient dreamy poster` は自作の形容詞より正確。検証済みの美学ラベルだからです

## スタイルライブラリ

| ファミリー | 数 | 代表スタイル | ムード |
|---|---|---|---|
| A 拡散グロー | 6 | Soft Gradient、Soft Bloom Diffusion、Ethereal Glow | 低彩度ピンク/ブルー/バイオレット、ソフトフォーカスの夢幻、癒し |
| B 韓国/Kpop | 6 | Korean Free Stack、Kpop Trend Layout、K-pop Deco-core | ステッカースクラップブック、甘くてクールな輝き |
| C シュール/ドリームコア | 5 | Dreamcore Pop、Surrealist Collage、New Surrealism | ずれたコラージュ、不穏な夢 |
| D コラージュ/レイアウト実験 | 5 | Underground Noise、Shredded Editorial、Layer Type | 黒＋赤文字、ハーフトーン粒子、パンク |
| E デジタル/Y2K/サイバー | 10 | Desktop Window Mockup、Cyber-Y2K、Y3K、Liquid Metal | ウィンドウ擬態、グリッチネオン、クローム |
| F スイート/ナイーブ | 7 | Lolita Script、Pastel Doodle、Naive Illustration、French Lace | パステル、童心、手作り感 |
| G レトロ/クラシック/アート | 7 | Retro Disco、90-00s Japanese Mag、Ukiyo-e、Swiss Style | 印刷粒子、グリッド、絵画×映画 |
| H 単発 | 12 | New Ugly Grunge、Rave Culture、Arte-Povera、Diagrammatic | 必要に応じて |

主導方向（オンライン出現頻度順）：**拡散グロー ≈ 韓国/Kpop > シュール/ドリームコア ≈ サイバーY2K**。カラーは独立トラック。

## カラーシステム

ロジック：**高彩度の衝突トリオを主軸に、低彩度のプレミアムグレーを補助**に。

- 正紅 / ロイヤルブルー / 淡い生姜色 —— レトロなライブポスター
- ウォームクリーム `#EFDC8E` / 深いバーガンディ `#3D0707`
- オリーブ `#7A7710` / 深緑 `#0F5318` / 淡いセージ `#D4DCD1`
- **HOLLYWOOD SADCORE**：ミント / 抹茶 / 淡いラベンダー —— 憂鬱で懐かしい映画感
- 高頻度カラー名：タロパープル、レモンイエロー、淡いヌードピンク、ピーチピンク、ドラゴンフルーツピンク、ラベンダー、淡い湖ブルー、チャコール、ヘイズブルー、蛍光グリーン、アーモンドクリーム

## クイックスタート

### AI スキルとして

[SKILL.md](SKILL.md) を AI アシスタントのスキル／システムプロンプトとして読み込み（Muse、Codex、Cursor など）、こう言うだけ：

> フレグランスブランドのポスターを作って、夢幻でプレミアムに

アシスタントが Y8K セレクション表から候補スタイル（例：Soft Gradient）を選び、配色・レイアウト・書体の気質・質感を決めてプロンプトを書き、生成します。

### プロンプトを直接コピー

テンプレート：

```text
[style English name], [palette], [layout], [texture], [mood],
Pinterest aesthetic, niche premium design trend 2027, poster design, high detail
```

例（拡散グロー系＋未来レイヤー）：

```text
Y8K Soft Gradient, pastel pink blue mint diffused glow, holographic light orbs,
floating glass flowers, orbital rings, soft sci-fi HUD lines,
dreamy poster from year 8000, iridescent foil sheen, soft grain,
Pinterest aesthetic, niche premium design trend 2027, high detail
```

デフォルトのネガティブプロンプト：`generic stock photo, corporate template, dull colors, cluttered unreadable text`（騒がしい/コラージュ系は例外。そこでは満ちて衝突するのが正解）。

### デザインテクニック集

| 問題 | 解決 |
|---|---|
| 画面の張力が弱い | 主体を拡大 |
| 雰囲気が合わない | 背景を加える |
| ディテール不足 | 質感を加える |
| 硬すぎる | 書体を変える |
| 平面的すぎる | 要素を重ねる |
| 単調すぎる | コントラストを加える |

## トレンドシグナル（オンライン収集、継続更新）

- **Pinterest Predicts 2026**：Gimme Gummy、Neo Deco、Poetcore、Vamp Romantic、Cool Blue、FunHaus、Glitchy Glam。ミニマリズムから質感・懐旧・幻想・マキシマリズムへ。出典：[Pinterest Predicts 2026](https://business.pinterest.com/pinterest-predicts/2026/)、[Pinterest Newsroom](https://newsroom.pinterest.com/news/pinterest-predicts-nonconformity-self-preservation-and-escapism-drive-21-trends-for-2026/?filters=trends)
- **2026–2027 グラフィックトレンド**：CRT/グリッチ/ピクセル、液状クローム、粒子質感、暖色の回帰、深底ネオン、手描きの不完全さ、大文字組版、シュールな日常物。出典：[Top Design Trends for 2026 and 2027](https://www.kiyoarts.com/blogs/news/design-trends-2026-2027)、[Graphic Design Trends 2027](https://brandlic.studio/graphic-design-trends-2027/)
- **2027 触感方向**：ふっくら粘土3D文字、クロームと液状ガラス、孔版印刷、コラージュ切り貼り、キネティックタイプ、Y2Kピクセル/LED文字、コピー機の粗さ、粒子グラデーション。出典：[Graphic design trends 2027](https://paletoo.com/learn/design-trends-2027)、[Graphic Design Trends 2027: 12 Signals](https://www.lovart.ai/blog/design-trends-2027)

## リポジトリ構成

```text
Y8K/
├── README.md        # プロジェクト紹介（简体中文）
├── README.en.md     # Project intro (English)
├── README.ja.md     # プロジェクト紹介（日本語）
├── README.ko.md     # 프로젝트 소개 (한국어)
├── SKILL.md         # 美学システム本体（AI スキル）
├── skill.yaml       # スキルメタデータ
├── CONTRIBUTING.md  # 参加方法
├── assets/          # 作例ポスター
└── LICENSE          # MIT
```

## 参加

Issue / PR 歓迎：新スタイル（英語検索ワードと特徴説明付き）、配色修正、Y8K で作った作品。新スタイルの条件：オンラインで検索可能、視覚的特徴が明確、既存と重複しない。

Y8K が「AI 平均顔」ポスター回避に役立ったら、⭐ Star でより多くの人に届けてください。

## License

[MIT](LICENSE)
