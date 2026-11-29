# 生成プレイブック — ステージ別の対策

生成前のアートディレクション（`prompt` モード）と、生成後の精錬・仕上げのための実務手順。ステージごとに「テクニック — 対象とする特徴 — 根拠 — 注意」の形で整理した。特徴の定義は [ai-look-catalog.md](ai-look-catalog.md) を参照。

**前提**：これは作品の質と手作り感を高めるためのアートディレクションであり、検出回避の手法ではない。検出器は周波数領域の指紋を見ており（§「検出研究についての注意」）、可視の仕上げでどうにかなる問題ではない。検出を回避できるという約束はしないこと。

---

## Stage 1 — 計画／プロンプト

### 媒体を1つ決め、その物理的欠陥まで指定する
- **対象**：滑らかすぎるグラデーション、ツヤ、様式の均一化（`rendering_coherence` / `generic_stylization`）
- **根拠**：Qiita の38画風実験の結論は「『hand-drawn / illustration』という語だけでは足りない。どう崩すかまで具体的に書かないと、ツルツルした絵に戻る」。効いた指定の例：
  - 基本形：`natural hand-drawn illustration, imperfect organic linework, subtle variations in line thickness, slightly uneven contours, loose human-made strokes, simplified shapes, restrained details, soft matte colors, subtle paper texture, minimal digital polish`
  - インク＋水彩（線と色の版ずれが「人間らしさ」として読まれ、効果が明瞭だった）：`hand-drawn ink and watercolor illustration, loose irregular ink outlines, varied line weight, transparent watercolor washes, subtle pigment bleeding, textured watercolor paper, slightly imperfect registration between line and color`
  - 漫画：`hand-drawn manga illustration, expressive black ink linework, varied pen pressure, screentone shading, simplified background details, energetic natural strokes, subtle imperfections in linework, authentic printed comic texture`
  - 印刷系は欠陥が本質的なので強い：リソグラフ（`limited ink colors, visible grain, imperfect color registration, slightly uneven ink density`）、レトロ印刷（`imperfect print registration, subtle halftone texture, slightly faded colors, rough paper grain, uneven ink coverage`）、木版（`rough carved lines, irregular ink edges`）
- **注意**：媒体用語を混ぜる（水彩＋セル＋3D）と平均化されてデフォルトに戻る。媒体は1つに決め、以降の全指定をその媒体の言葉で書く。チャット型モデルでは画風をまず一語で固定し（フラット／水彩／線画）、「崩し」の一文を足す簡略法もある（Yutaro）。

### HUMAN-MADE / AVOID ブロックの型を使う
- **対象**：過剰な視覚的完璧さ、対称顔、装飾の氾濫、虹色パレット全般
- **根拠**：Qiita が検証した追加ブロック（そのまま使える形）：
```
HUMAN-MADE CHARACTER: preserve natural imperfections, subtle asymmetry, irregular line pressure,
varied spacing, slightly imperfect curves, restrained detail, natural shape variation,
handmade texture, understated visual decisions, avoid excessive visual perfection

AVOID: overly smooth vector curves, glossy gradients, excessive rim lighting, plastic-looking
surfaces, hyper-clean outlines, perfectly symmetrical faces, excessive tiny details,
generic stock-illustration aesthetics, overly polished digital rendering

COMPOSITION: Keep the composition simple and intentional. Use only necessary objects.
Leave generous negative space. Avoid decorative clutter, unnecessary background objects,
excessive accessories, random visual symbols, and over-detailed environments.

COLOUR: Use a restrained limited color palette, slightly muted colors, natural color
relationships, subtle variations within flat areas, and avoid overly saturated
rainbow-like color combinations.
```
  要点は4つ：(1) 不完全さを明示する（`slightly irregular, uneven line pressure, intentional asymmetry`）、(2) 物理的質感を借りる（紙、インクの版ずれ、ハーフトーン）、(3) パレットと余白を数値で縛る、(4) AVOID ブロックを書く。反復要素は「機械的に同一にするな」と明示する（フラットイラストの典型的な露呈点）。
- **注意**：これは自然言語モデルのためのブロック。Danbooru 系モデルでは等価なタグに翻訳すること。

### 数値で縛る
- **対象**：虹色パレット、画面の氾濫、中央埋め（`composition_hierarchy` / `generic_stylization`）
- **根拠**：Qiita のルール3、mdjuku の「要素を減らす」。具体値：**色数3–5色（名前で指定）、余白30–40%以上、背景要素は3つまで、主題は中心から外す**。パレットはくすみ（muted）版にし、彩度の高いアクセントは1つだけ残す（全面くすみは「地味」になる。アクセントは意図的に）。
- **注意**：数値は自然言語モデルで効く。Danbooru 系では `simple background, white background` 等の等価タグを使う。

### 人間の下絵から始める
- **対象**：中央構図、マネキンポーズ、対称性（`composition_hierarchy`）
- **根拠**：ラフなサムネイル構図・棒人間ポーズ・明暗スケッチでも、構造を人間が決めれば構図とポーズの「平均化」が発生源で断てる（Stage 3 の ControlNet Scribble と対）。
- **注意**：描画工程が必要。代替は写真参照＋depth/pose。

### 場面を減らし、手と文字を設計で避ける
- **対象**：グリフ文字、手の破綻（`semantic_coherence` / `anatomy_geometry`）
- **根拠**：mdjuku「要素が少ない＝破綻が少ない。まずは少なく作り、足りないものは後から自分で足す」。既存の指定・PRESERVE LOCK と競合しない新規設計、またはユーザーが変更を承認した場合に限り、「文字なし」「手はポケット／画面外」や `black gloves`、手を深い影に置く設計を候補にする。指定された動作・服装・文字の有無は保持し、それらを隠すことで破綻を避けない。
- **注意**：全画像で手を隠すと、それ自体が癖（tell）になる。回避方法は変えること。

### 媒体別の指定（漫画）
- セル：`cel shading, flat color, 2-step shadow, no gradient shading`（ネガティブに `gradient, airbrush, soft shading, glossy`）。
- スクリーントーン（白黒漫画）：「monochrome / grayscale」とだけ言わない。`black and white manga style, screentones, ink lines, comic book shading, clean line art, high contrast` と、トーンと線の情報を明示する。変換プロンプトの詳細例（crisp_broom）：ハーフトーンドットを明瞭に視認可能に、約45°の整列、密度は明度・素材で変える、ベタ黒とトーン面を区別、紙の質感を微かに、白いハイライトは光源と目だけに。
- **注意**：プロンプトで指定したトーンは「灰色のウォッシュ」になりがち。本物のトーンは Stage 4 で Clip Studio のレイヤーとして貼る方が本物らしい。
- 時代アンカー：`1970s / 1980s` のタグ、Illustrious/NoobAI の年次タグ（`old, early, mid, recent, newest`）は時代を引き寄せる実効的な指定。

### ネガティブプロンプト
- アニメ SD1.5/SDXL の短形（広くコピーされている形）：`lowres, bad anatomy, bad hands, text, error, missing fingers, extra digit, fewer digits, cropped, worst quality, low quality, normal quality, jpeg artifacts, signature, watermark, username, blurry, bad feet`
- **AI臭対策のネガティブ**（多くのガイドが欠く部分）：`glossy, 3d, render, cgi, plastic, smooth shading, gradient shading, symmetrical, centred composition, oversaturated, rim light` を足す。Aquarelle の公開ネガティブはまさにこの型（`…, 3d, realistic, photorealistic, render, cgi, glossy, modern, contemporary`）。
- Embedding で置き換える：`EasyNegative`（アニメ/イラスト向け）、`badhandv4 / bad-hands-5`、`ng_deepnegative_v1_75t`、`bad-artist-anime`。1トークンで約30語分。
- **注意**：(a) 長いコピペ・ネガティブは害になる。「30語以内、目に見える問題を直すためだけに足し、シード固定で1つずつ変える」（GenPrompto）。(b) 品質タグのパラドックス：`masterpiece, best quality, 8k, hyperdetailed` は磨き上げられたクラスタ（＝同じ顔）側へ引く。外して／弱めて比較すること。ただし Danbooru 系では品質タグが上位分布の選択そのものでもあるため、チェックポイントの意図する分布との兼ね合いで判断する。(c) **Flux には本当の意味のネガティブプロンプトがない**（CFG≈1 設計）。ガイダンス・LoRA・肯定形の言い換えで誘導する。SD3/3.5 のネガティブは弱く精錬用にとどまる。

### モデル別プロンプト方言（混ぜない）
以下は**モデル固有**の話であり、他モデルへ持ち込むと無言で効かなくなる。

| 系統 | 肯定の書き方 | 品質の仕組み | ネガティブの挙動 |
|---|---|---|---|
| Illustrious XL / NoobAI | Danbooru タグ、15–40タグ、色は物に付ける（`red scarf`） | `masterpiece, best quality` ＋年次タグ | 実効 CFG 約3–7、ネガティブ有効 |
| Pony V6 XL | タグ＋多少の英語 | 接頭辞 `score_9, score_8_up, score_7_up, score_6_up, score_5_up, score_4_up` ＋ `source_*` ＋ `rating_*` | スコアタグは Illustrious では無意味。持ち込まない |
| Pony V7 | AuraFlow アーキテクチャ | スコアタグは明示的に弱い。V6 の LoRA は引き継げない | — |
| SDXL ベース | 自然文 | — | 短く狙ったネガティブ、CFG 5–9 |
| Flux.1 / Krea | 自然言語、媒体・カメラの具体文 | — | CFG ネガティブなし。肯定形で誘導 |
| NovelAI (NAI) | Danbooru 風タグ＋ v4 以降は自然言語、`{}` 強調 | 品質タグ＋ UC（Undesired Content）プリセット | 手書きネガティブの代わりに UC 強度 |
| Midjourney / Niji | 短いフレーズ＋パラメータ | — | `--no …` リスト。家のツヤを切るには `--style raw`、`--stylize 50–150` |

作画家タグについて：Illustrious/NoobAI では作画家タグが強い画風制御になる（Danbooru 学習で名前が残っている。順序は 人数→キャラクター→作品→作画家→一般タグ）。Pony V6 は作画家名が意図的に除去・難読化されているためほぼ効かず、`source_anime` ＋画風 LoRA を使う。ただし存命作家の名前の使用は最も効果的な単一レバーであると同時に、倫理・権利の面で最も議論のある選択でもある。本スキルでは **媒体＋時代＋出版社/ジャンルの記述子**（例：`1990s shoujo manga, delicate lines, soft screentones, floral background`）を既定とし、作画家タグはユーザーが明示的に選んだ場合のみ使う。

---

## Stage 2 — 生成設定

### チェックポイント選択が最強の設定
- **対象**：均一性の特徴すべて
- **根拠**：Raydance の6モデル比較の結論「モデルをプロンプトより先に選べ。デフォルトの見た目が最も強い設定である」。同じ書き換えプロンプトが Qwen-Image-2.1 では完全に効き、HiDream-O1-Image と Z-Image Turbo ではほぼ無効だった。Krea の処方も同型で、生の未後訓練ベース＋100万枚未満の手選別画像での意見のある後訓練。
- **注意**：実務への翻訳は「サンプルが既に目標の媒体に見えるチェックポイントを選ぶ」「ツヤのある『完璧なアニメ』マージとプロンプトで戦うより、焼き込みの浅い Illustrious/NoobAI の素体＋画風 LoRA を優先」。焼き込みが浅いほど造形は弱くなるので、精錬パス（Stage 3）の予算を確保すること。

### 画風 LoRA（Illustrious、Civitai カードで確認済み）
いずれも**モデル固有**。ベースが違えば挙動は変わる。

| LoRA | 効果 | 公開設定 |
|---|---|---|
| Sketchbook Ink & Wash（ニューロン誘導型、学習なし） | 線の見える鉛筆/インクのストローク、テクスチャ紙の上の淡い水彩、絵本調 | トリガーなし。強度 1（linear、低くするほど淡い）。768×1024、20 steps、CFG 4.5、DPM++ 2M Karras。prefectIllustriousXL v4.0 で検証 |
| Soft Gouache Sketch（ニューロン誘導型） | 柔らかいスケッチ線、淡い粉状の色、温かいベージュ紙＋斑点、チーク。「デジタルセルではなく色紙の上のガッシュ/水彩」 | 上記と同系の設定。他の LoRA と重ねられる |
| Warm Sepia Cel（ニューロン誘導型） | 黒線→温かい茶インク、フラットで落ち着いた色、羊皮紙の背景。明るい色は小さいアクセントとしてだけ残る | 強度 約0.5 で軽く、1 で全面 |
| Aquarelle（学習型） | 1970–80年代の手描きアニメ、インク＋ウォッシュ、成熟した表情の顔 | トリガー `aquarelle` を**先頭**に。0.85–1.0。Euler a、CFG 5.0–5.2、28–30 steps。短いプロンプト（5–8タグ）が長いものに勝つ |
| iwatomushi style（Anima/Illustrious/Pony/Krea2） | 「粗く不均一な線、深い影、本物の紙目、落ち着いた印刷色」。v10 は「平らでなく描かれている…肌・布・空に不均一で混沌とした質感」 | トリガーを先頭、強度 1.0。DPM++ 2M SDE、25 steps、CFG 5、832×1248。**hires-fix 1.5×、denoise 0.35 —「紙目と粗い線は高解像度で出る。hires なしだと目に見えて単純になる」**。プロンプト末尾に `rough uneven linework, halftone texture` を足すと粉・粒が増える |
| Pastel Cel & Soft Sketch（Illustrious） | クリーンなセル形、ミュートなパステル、頬の紅の**ハッチング**が見える、細いインク線。「過度に3D・エアブラシに感じない」 | 0.75–1.0（甘い点 0.85）。Euler a、25–30 steps、CFG 5–7。`blush` と組むとハッチが発動 |

- 一般則：画風 LoRA は同時に1つだけ（競合する画風 LoRA は互いを吸収・相殺する。Aquarelle は競合に吸収される）。画風 LoRA は 0.6–1.0、キャラクター LoRA はその下に重ね、総 LoRA 重量は約1.5以下（Pony ガイドの目安）でアーティファクトが増え始める。
- **注意（未検証の留保）**：ニューロン誘導型 LoRA は 2026年11月の単一作者による新興リリースで、主に1つのチェックポイント（prefectIllustriousXL v4.0）でのみ検証されている。カード自身の記述でも**クロスチェックポイントの挙動は未検証**。Aquarelle の Anima 版は CFG/steps が異なり Turbo LoRA が別途必要になるなど、派生先ごとに設定が変わる。

### CFG 帯域
- **対象**：彩度過多、プラスチック肌
- **根拠**：高 CFG は彩度とプラスチック感を上げる（Imagen の知見）。手描き調の LoRA カード群は CFG 4.5–5.2 に集まる。Illustrious の手描き調では **4.5–5.5** が目安で、7超は避ける。
- **注意**：Danbooru 系で CFG を下げすぎるとタグが無視される。

### 生成サイズとサンプラー
- モデルのネイティブバケットで生成する（SDXL 約1024、縦長 832×1248 / 768×1024）。ネイティブ超のサイズで直接生成すると人物の重複や作り込みが発生する。拡大は Stage 3 のパスで行う。
- Euler a 25–30 steps がアニメ LoRA の一般的な推奨で、その僅かな柔らかさが手描き媒体に合う。チェックポイントごとに一度 A/B してプロファイルとして固定する。

### バッチ生成とキュレーション
- **対象**：機能的破綻（58.7% クラス）
- **根拠**：Kamali et al. — 人手で選別された AI 画像は、同じプロンプトの無選別出力の 84% より写実的と判定された。生成して、機能的に整合した1枚を残す。
- **注意**：キュレーションが直すのは整合性であって、様式の均一性ではない。

---

## Stage 3 — 再描画／精錬

### ControlNet
- **対象**：構図、比率、ポーズ（発生源で直す）
- **根拠**：ラフスケッチには **Scribble**（構造のみ）、清書インクには **Lineart (anime)**、Canny は全エッジを拾いアニメには忙しすぎることが多い。Scribble の重みは **0.5–0.95、開始 0.6**。漫画実務家の検証設定：scribble、強度 0.85、start/end 0 / 0.9、30 steps、CFG 6.5、DPM++ 2M Karras、denoise 1.0（txt2img＋ControlNet）。要点は「lineart モードは欲しくない色・細部までコピーした。scribble は『誰がどこに立ち、体がどちらを向くか』だけを保持し、塗りをモデルに任せた」。「画風の半分はスケッチから来る。スケッチが既に作者のものなら、画風 LoRA を無理に重ねない」。
- Anime Lineart プリプロセッサ（ComfyUI ControlNet Aux）は Canny の「エッジのスープ」ではなく意図的な線を抽出する。既存の絵の再インク・再配色・画風替えに使い、Reference ControlNet と組み合わせるとキャラクター一貫性が保てる。

### Hires-fix / img2img アップスケール（denoise 対応表）
denoise が全てのダイヤル（Tantabus）：

| Denoise | 用途 |
|---|---|
| 0.1–0.25 | 清掃・統一、貼り付けた要素の馴染ませ、圧縮の潰れ除去 |
| **0.2–0.3** | **アップスケールの定石**：ネイティブバケットで生成 → Lanczos 1.5× → 同じプロンプト/モデルで img2img し、補間に実在の細部を足す |
| 0.3–0.45 | 仕上げパス。構図・細部を保持する標準の hires-fix 範囲（ガイドにより 0.35–0.55 と幅がある。低く始める） |
| 0.5–0.65 | LoRA での画風替え、スケッチ→レンダリング、表情・時間帯の変更 |
| 0.7–0.9 | 「同じ着想、新しい画像」のみ |

- **注意**：1ステップで 1.5× 超は耳・尾・人物を発明する。小さいステップを2回に分ける。SD-Upscale / Ultimate SD Upscale は **denoise 0.3（0.2–0.4、顔が漂うので 0.5 超厳禁）**、タイル重なり 64。アニメ向けアップスケーラは **4x-AnimeSharp / Real-ESRGAN anime / waifu2x（denoise 0）** を、写真系 4x-UltraSharp＋GFPGAN/CodeFormer より優先する（後者は「肌を過剰に滑らかにし顔を変える」＝最終段で AI臭を再導入する）。

### ADetailer / FaceDetailer
- **対象**：全身構図での顔・目の溶け、手
- **根拠**：YOLO 検出→クロップ→クロップ拡大→img2img 再描画→フェザー貼り付け。アニメ設定：検出器は `anime_face_yolov8.pt`（実写顔モデルではない）、**denoise 0.4–0.5（ADetailer ガイド）／0.35–0.5（FaceDetailer ガイド）、guide_size 512（SDXL/Flux は 768）、bbox 閾値 約0.5、フェザー ≥5、マスクぼかし 4–8**。2台目に `hand_yolov8n.pt` を手専用プロンプトで。
- **注意（AI臭の観点で重要）**：汎用プロンプトのディテイラー・パスは顔をモデルのデフォルトのツヤ画風で再描画し、「貼り付けた」ように見える。対策は denoise を下げる、フェザー/クロップ係数を上げる、ディテイラーにも本体と同じ画風・媒体タグ＋ネガティブを与える（例：マットな目／ツヤのあるハイライトなし）。ディテイラーが直すのは解像度不足（全身像の40pxの顔）であって画風ではない。

### 対象を絞ったインペイント
- 破綻した1点だけ：軽い清掃 0.35–0.5、手・目の描き直し 0.55–0.75、置換 0.8–1.0。「only masked」＋パディング 32–64px＋マスクぼかし 4–8。モデルは文脈を少ししか見ないので、インペイント用プロンプトにキャラクターのタグを再記する。

### 画風替えパス
- 構図は気に入ったが描画がツヤツヤな場合：画風 LoRA を**足して** img2img 0.5–0.65。
- **注意**：線の忠実度は一部失われる。Stage 4 で再インクする前提。

---

## Stage 4 — 後処理（生成器の外で仕上げる）

アニメ仕上げの実務ガイド（Anchor FX Academy）は「強いプロンプトで70%。最後の30%は仕上げ——粒状、ビネット、光漏れ、そして平らでプラスチックな AI ルックを壊す制御されたオーバーレイ」と位置づける。設定の目安：ビネット強度 約45%、フィルムグレインは subtle なテクスチャプリセット（顔のクローズアップでは控えめに）、光漏れは柔らかいグロー、温かみ ±15 を**場面の温度に合わせる**。失敗例：全効果を不透明度100%で重ねる（濁る）、既にノイズの多い出力への重い粒状、暖かい火の場面への冷たい漏れ。

**順序が重要**：造形修正/インペイント → 色調 → 線 → トーン/粒状/紙（最後に1回の統一テクスチャで、修正部と無修正部が同じ「フィルム」を共有する） → 色収差/ビネット → クロップ → 書き出し。

### 色調
- **対象**：虹色パレット、潰れた黒、均一なグレーディング
- **根拠**：彩度 **−10〜15%**、黒を少し持ち上げる（カーブスの左下点を上げる）、場面に一貫した色かぶりを1つ、色は全体で受け入れず局所で決め直す。mdjuku「彩度が高すぎたり全体が均一…色味を少し落とし、部分的に色を変えるだけで統一感が出る」。
- **注意**：粒状より先に行い、粒状が新しいグレーディングを統一するようにする。

### 手作業の加筆修正（Clip Studio）
- **対象**：造形の破綻、溶け、死んだ目
- **根拠**：最も具体的な公開ワークフロー（note.com / den2）：(1) 先に破綻を観察して列挙する（武器、顔の細部、脚の角度）。(2) 良い部分を**切り取って移植**する（もう一方の脚、外れた武器のグリップ）。新規レイヤーに置き、端を消しゴム/ぼかしで馴染ませる。(3) **ゆがみツール**を大きなブラシで使い、四肢の角度を直す・部位を広げる（背景の歪みは微かなら許容）。(4) **目は最後に最も丁寧に描き直す**——目は鑑賞者の視線を引く：影の色相をずらす（例：青を足す）、瞳＋ハイライトを描き直す、まつげ・眉を直す。溶けたアクセサリ（髪留め）は手で塗り直す。mdjuku の一般形：直すか、**消す**か。「無理に残すより、無い方がすっきり」。
- **注意**：英語圏の「設定で回避する」文化が飛ばすステージ。顔には実時間の予算を確保すること。

### 線レイヤー
- **対象**：均一・溶けた線
- **根拠**：線を抽出（CSP の線抽出 / ComfyUI Anime Lineart / XDoG）→ 乗算レイヤー → 最悪の箇所を圧力テーパーの G ペンで手描きで再インクし、線幅を変え、**色なぞり**（線の色を下の塗り色に馴染ませる）する。Zenn の技術分析：素朴な自動トレースは「境界が硬く均一なベタ面」になって失敗する。抽出した中心線＋幅プロファイルを*ガイド*として扱い、ストロークに沿って紙目ノイズを足し、線色をピクセルごとに下の塗りと混ぜ、水彩ぼかしレイヤーで連続トーンを復元する——つまり再インクはフィルタではなく描き直しである。

### スクリーントーン／ハーフトーン（編集可能レイヤーで、影形のみ）
- **対象**：偽の灰色ウォッシュ「トーン」、滑らかな陰影
- **根拠**：Clip Studio Paint ではグレースケールの影レイヤーに*レイヤープロパティ*としてトーンを適用する——密度・パターンは後から編集可能で、焼き込まれた AI トーンとは違う。現代の漫画制作は実際に CSP/MediBang/Photoshop でこうしている（Gootaku）。Photoshop 経由：スマートオブジェクト → フィルタギャラリー > スケッチ > ハーフトーンパターン（ドット）＋任意でフィルムグレイン → グラデーションマップで再着色。トーンは**影の形の中だけ**に、角度・スクリーン周波数は1つに統一する。
- **注意**：画像全体への均一なドット被覆は、それ自体が偽トーンの tell（crisp_broom の警告「画像全体を均一なドットで覆うな」）。

### 統一テクスチャ（平坦化した画像に1回だけ）
- **対象**：滑らかなグラデーション、複数ソースの継ぎ目、デジタルの平らさ
- **根拠**：
  - 粒状/ノイズ：Photoshop/Photopea で50%グレーレイヤー → フィルタ > ノイズ > ノイズを加える **2–4%、ガウス分布、モノクロ**（Delv）。Adobe のチュートリアル処方は **8%、均等、モノクロ、描画モード オーバーレイ** を独立レイヤーで。アニメでは平坦部・空・肌に強め、線画からはマスクで外して線を清潔に保つ。日本のガイドは同じ工程を「粒状感を足す（10秒の仕上げ）」と呼ぶ（Yutaro）。
  - 紙テクスチャ：スキャン／紙テクスチャを低不透明度で（オーバーレイ/ソフトライト）、または Clip Studio の紙レイヤー。mdjuku「紙のテクスチャを薄く重ねたり、線に少しだけ手描きのゆらぎを加える…やりすぎない」。Stage 2 のニューロン誘導 LoRA がモデル内で模擬しているのもこれで、後処理で行えばモデル非依存で可逆。
- **注意**：重い粒状は汚くなる（特に既にノイズの多いベース）。微かに、最後に。

### 色収差（弱く）
- **対象**：無菌なデジタルのエッジ。印刷/レンズの不完全さを足す
- **根拠**：Clip Studio Paint 3.0+：フィルタ > 効果 > 色収差——放射状（中心基準）または**横方向**（角度基準、イラストには控えめな方）。強度は低く保つ。80s/90s セル＋VHS 色のレトロフィルムフィルタも同梱。任意のエディタでの手動法（MediBang/Krita 系チュートリアル）：複製×3、R/G/B チャンネルを分離、1–2px ずらす、明るく/オーバーレイ 約50% で合成、ノイズレイヤーをオーバーレイ。
- **注意**：全面に効かせるとグリッチアートになる。エッジ／高コントラストの輪郭だけに（マスクまたは放射状モード）。

### ぼかし/シャープの混合
- 過剰にシャープな AI 出力の上に、複製へ僅かなガウスぼかし（0.3–0.8px）を低不透明度で重ねると「カリカリした」過剰な細部のエッジが取れる。逆に、線抽出後は線レイヤーだけにアンシャープマスクを。Adobe/Delv はともに「過剰なシャープ/明瞭度を下げる」ことをプラスチック感の修正に挙げる。

### 不完全なクロップ／リフレーム、テキストは自分で打つ
- **対象**：完璧なフレーミング、グリフ文字
- **根拠**：Delv は完璧なフレーミング、mdjuku はクロップと余白の再設計を取り上げる。中心を外すクロップや前景要素を画面端で切る処理は、ユーザーが構図・縦横比の変更を認めた場合だけ提案する。看板・タイトルを CSP/Photoshop で組版する場合は、指定された文字の内容・配置を保持する。文字なし生成は後付け組版のための中間工程に限り、文字が必要な完成画像からは省かない。
- **注意**：再利用のため、テキストなしのマスターを保持する。

---

## Stage 5 — 最終チェック（まず掲載サイズ、必要箇所を100–200%拡大）

1. **均一性スキャン**：線幅・描画密度・省略の仕方が作品の意図に沿っているか確認する。まず掲載サイズで主題・動作の読み取りを確認し、均一な密度がそれを妨げる場合だけ、PRESERVE LOCK と画風を守って原因領域の細部を必要最小限に調整する。意図的な均一線・反復・装飾は保ち、均一性だけを理由に変更しない。
2. **ArtistAI 5点**：指・耳 → 背景のテキスト・窓・フェンス → 線・塗りの溶け（髪/服の境界） → 光の方向と目のハイライトの一致 → 模様・しわの反復。
3. **Kamali 5点**：解剖学的 → 様式的（ワックス状・ツヤ・映画的） → **機能的（全ての物が動作し得るか。ストラップ、紐、グリップ、留め具）** → 物理（影・反射・遠近） → 社会文化的/文脈（季節、設定。mdjuku の文脈チェック）。
4. **構図スキャン**：主題がど真ん中か。完全に対称か。レンズ/媒体上の理由のない背景ボケか。再生成の前にクロップで直す。
5. **パレットスキャン**：異なる彩度の高い色相を数える（目標 ≤5色＋アクセント1つ）。肌が画面で最もツヤのある表面になっていないか確認する。
6. **シリーズ一貫性スキャン**：前話・前コマと並べる。同じ顔は*同じキャラクター*では望ましく、*異なるキャラクター*では致命的。画風・線・トーンの周波数が揃っているか確認する（アカウント全体の画風の漂流自体が tell になる、と ArtistAI）。
7. **来歴の正直さ**：モデル/LoRA/プロンプトを記録し、場のルールに従って AI 使用を開示する（mdjuku/ArtistAI の合意。逆方向の冤罪紛争への備えにもなる）。

---

## 検出研究についての注意（読み手への留保）

- 機械的検出器は可視の破綻ではなく**周波数指紋**を見る。Corvi et al.（2023）は GAN・拡散・VQ-GAN のいずれもフーリエ領域に可視のアーティファクト（自己相関の異常な規則パターン）と、中高周波の系統的差異を残すことを示した。FreqCross（ICCV-W 2025）は RGB＋2D-FFT 振幅＋放射エネルギーの融合で SD 3.5 を 97.8% で検出し、合成の署名は正規化周波数 0.1–0.4 に集中する。
- 帰結：(1) 可視の修正（手のインペイント、文字の修正）はスペクトルの指紋に対処しない。(2) 粒状・ノイズ・JPEG・再撮影は検出精度を*下げる*が、それは検出器の脆弱性であり、信頼できる原理的な手法ではない。新しい融合検出器は後処理への頑健さを前提に作られている。(3) 来歴システム（C2PA コンテンツクレデンシャル、SynthID 透かし）は別チャンネルであり、「無い＝人間が描いた」ではない。
- したがって本プレイブックの目標は**アートディレクション**——人間の判断・描画・仕上げが実際に入ったことで手作りに見える作品——であり、mdjuku の線引き（「選んで、直して、説明できる」仕事。AI 使用は必要な場で開示する）に従う。検出回避は目的にしない。

## 未検証・留保事項

- **X/Twitter の日本語スレッド**：本調査では検索の索引が弱く、特定のバイラルスレッドを直接開いて検証できなかった。日本語の証拠は note.com、Qiita、Zenn、ブログ、CSP Tips による。pixiv の一次投稿も直接は開いていない（ログインが必要なコンテンツが多い）。
- **Reddit r/StableDiffusion のスレッド**：サイト制限検索で結果が得られず、英語圏コミュニティの証拠は Civitai のモデルカード/コメント、Reddit の実践を要約するガイド、ADetailer/ComfyUI エコシステムの文書による二手情報。「Reddit の合意」と読める記述は二手情報として扱うこと。
- **LoRA のクロスチェックポイント挙動**：Stage 2 のニューロン誘導型 LoRA は単一チェックポイントでの検証が中心で、他ベースでの挙動は未検証（カード自身の記述による）。
- **検出回避の実効性**：特定の後処理チェーンが検出を回避できることは、見つかった出典のいずれでも実験的に検証されていない。出典が示すのは検出器の脆弱性一般のみ。
- **構図崩壊の研究**：単著プレプリントで、本調査の確認範囲では査読済みでない。傍証としてのみ使う。

## 出典

**特徴と AI 美学（研究・一次）**
- Krea — Releasing Open Weights for FLUX.1 Krea [dev] — https://www.krea.ai/blog/flux-krea-open-source-release
- Raydance — Why do AI images look like AI? The "AI look" is a training choice — https://www.raydance.ai/blog/the-ai-look-is-a-training-choice
- Kamali et al., CHI '25 — https://arxiv.org/html/2502.11989v1
- Declos — AI and Aesthetic Bias, J. Aesthetics and Art Criticism 2026, DOI 10.1093/jaac/kpag027

**検出（技術）**
- Corvi et al. — Intriguing properties of synthetic images: from GANs to diffusion models — https://arxiv.org/html/2304.06408
- Yang — FreqCross, ICCV-W 2025 — https://arxiv.org/pdf/2507.02995

**日本の実務家ソース**
- Qiita (maeda-niku18) — AIっぽくない画像を作る画風プロンプト38種類＋テンプレート — https://qiita.com/maeda-niku18/items/b633dda178c505461080
- mdjuku — AIっぽいデザインの直し方 — https://mdjuku.jp/ai-generated-design-fix.html
- ArtistAI — 生成AI画像の見分け方｜拡大で見る5つの違和感 — https://www.artistai.jp/blog/2026-11-23-gazou-seisei-ai-miwakekata
- Yutaro — 「AIで描いた感」が消えないイラスト｜自然に見せる5つの設定 — https://yutaro-trend-519348.com/not-ai-looking-illustration/
- den2 (note.com) — AI絵の加筆修正 vol.1 — https://note.com/den2_nova/n/n4a3e4605be0c
- crisp_broom (note.com) — 漫画コミック風変換プロンプト — https://note.com/crisp_broom_ai/n/nb2d151fe643a
- jikuchiyo — 白黒マンガ風イラストを描くAIプロンプト集 — https://jikuchiyo.com/black-and-white-manga-style/
- Zenn (sora_kumo) — 画像を元に手書き風イラストを作成する — https://zenn.dev/sora_kumo/articles/illustration-creator

**プロンプト／モデル／ワークフロー（英語）**
- Delv — How to Make AI Images That Don't Look AI-Generated — https://delv.tools/blog/ai-images-that-dont-look-ai-generated
- OutputWeekly — Pony vs. Illustrious vs. SDXL — https://outputweekly.com/news/pony-vs-illustrious-vs-sdxl-whats-the-difference
- SimpliGen — SDXL anime prompting guide (booru tags) — https://www.simpligen.io/prompting-guides/sdxl-booru
- ZeroSkillAI — Advanced Negative Prompt Guide: Embeddings & Weights — https://zeroskillai.com/advanced-negative-prompt-guide-weights-embeddings/
- ArtificialGuy — Sketch to Image with Scribble and Lineart ControlNet — https://artificialguy.com/blog/sketch-to-image-controlnet-scribble-lineart/
- Vivastory Lab (Medium) — Sketch to AI Manga: Does ControlNet Scribble Keep Lines? — https://medium.com/@vivastory.lab/sketch-to-ai-manga-does-controlnet-scribble-keep-lines-f27668ce946d
- ComfyUI KB — Anime Lineart preprocessor — https://comfy.icu/node/AnimeLineArtPreprocessor
- Tantabus — Gen Guide: img2img — https://www.tantabus.ai/pages/genguide-advanced-img2img
- FreakyJolly — ComfyUI FaceDetailer Guide — https://freakyjolly.com/comfyui-face-detailer/

**Civitai LoRA カード**
- Sketchbook Ink & Wash — https://civitai.com/models/3039390/sketchbook-ink-and-wash-neuron-steered-illustrious-xl
- Soft Gouache Sketch — https://civitai.com/models/3039372/soft-gouache-sketch-neuron-steered-illustrious-xl
- Warm Sepia Cel — https://civitai.com/models/3039366/warm-sepia-cel-neuron-steered-illustrious-xl
- Aquarelle — https://civitai.com/models/2739147/aquarelle-a-vintage-anime-watercolor-and-ink-style-illanimakrea-2
- iwatomushi style — https://civitai.com/models/2988535/iwatomushi-style-animaillustriouskrea2mosspony?modelVersionId=3396789
- Pastel Cel & Soft Sketch — https://civitai.com/models/3047773/pastel-cel-and-soft-sketch-illustrious

**後処理**
- Anchor Studio FX Academy — How to Make AI Anime Images Look Less AI — https://www.anchorstudioai.com/fx-academy/make-ai-anime-images-look-less-ai
- Clip Studio Tips — Retro Anime Screenshot with 3.0 Filters — https://tips.clip-studio.com/en-us/articles/9163
- MediBang ART street — Tutorial: adding retro anime effects — https://medibang.com/picture/x92303050508188870008047303/
- Adobe Learn — Add a film grain look to artwork — https://www.adobe.com/learn/photoshop/web/the-unlock-how-to-add-noise-in-adobe-photoshop
- Gootaku — What Is a Screentone? Manga Shading Explained — https://gootaku.com/blog/what-is-screentone
