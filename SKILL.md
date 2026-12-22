---
name: web-design-master
description: Unified web/UI design skill integrating 59 design skills (S+A tiers collected 2026-12-22) into one workflow — design-system-first planning, typography, color, UI detail craft, anti-AI-slop rules, UI audit/review, accessibility, mobile layout, landing pages, motion/microinteractions, diagrams, banners/article images, charts/dashboards, and 14 readable style presets. Use when building or redesigning any web page, tool UI, dashboard, landing page, article visuals, or when auditing existing UI for quality, readability, or AI-generated look. Especially for つるかめポータル and カルキア design improvement and AdSense low-value-content countermeasures.
---

# Web Design Master（統合デザインスキル）

2026-12-22に収集・分別したデザイン系AIスキル218件のうちS15件＋A44件＝59件の要点を、
重複を1つに束ねて統合したもの。元リストと出典URLは `references/sources.md`。
既存の frontend-design / design-garden / canvas-design / theme-factory / poster-generator と併用可。
このスキルは「設計→構築→監査→磨き」の実務手順と数値基準を担う。

## 0. 大原則

- **デザインシステムを先に決めてからコードを書く**（ui-ux-pro-max / design-system）。
  スタイル・配色・フォントペア・UXルールを候補から選び、根拠を持って1案に絞る。
  迷ったら方向案を3つ出して比較する（huashu-design / design-shotgun のバリエーション比較）。
- **すべての視覚的選択に目的を持たせる**（antislop）。「なんとなくグラデーション」
  「なんとなくカード」は禁止。装飾は情報か階層か操作の手がかりのどれかであること。
- **AIっぽい定型を避ける**（antislop / antislop-ui / taste-skill / unslop / impeccable）。
  §7の禁止リストを毎回チェックする。
- **実コンテンツで設計する**。ダミー文・ダミー数字で見た目を整えない。
  実データの長さ・桁数・欠けで崩れないか確認する。
- **ブラウザ実機で確認する**（taste-skill / web-design-reviewer）。スクショで見て、
  コード上の意図と実際の見え方の差を潰す。スマホ幅も必ず見る。

## 1. 作業フロー

### 新規・リデザイン
1. ブリーフ確認: 誰が・何のために・主アクションは何か。ブランドの色/書体/形の言語を
   先に聞くか既存から抽出する（brand-landingpage のインタビュー方式）。
2. 方向案: スタイルプリセット（§13）か参考ブランド（awesome-design-md のDESIGN.md）から
   方向を1つ選ぶ。参考は「見た目を借りる」までで、ブランド資産そのものは使わない。
3. トークン定義（§2）→ レイアウト骨格（§3）→ タイポ（§4）→ 色（§5）→ 細部（§6）。
4. 実装（§8 アクセシビリティ、§9 モバイルを最初から込みで）。
5. 監査（§7 AIっぽさ、§10 監査チェックリスト）→ 優先度順に修正 → 実機再確認。

### 既存UIの改善・監査
1. §10の監査を回し、指摘を優先度順（致命→読みやすさ→細部）に並べた1本のレポートにする
   （better-interface 方式）。指摘は file:line か画面位置で具体的に（web-design-guidelines）。
2. 直す順は 階層・余白 → タイポ → 色 → 細部 → 動き。細部から直さない。

## 2. デザインシステム / トークン

（ui-ux-pro-max, design-system, design-tokens, tailwind-design-system, design.md, design-md）

- **3層トークン**: primitive（生の値: 色・寸法）→ semantic（意味: text-primary, surface, border）
  → component（部品固有）。コードは semantic 以下だけを参照し、生hexを散らさない。
- トークン対象: 色（light/dark両方）、余白スケール、文字サイズ体系、角丸、影、モーション時間。
  CSS変数で出すのが基本。Tailwind環境なら設定へ写す（ポータルはPHPなのでCSS変数）。
- **制約のあるスケールを使う**（refactoring-ui）: 余白・サイズは決めた段（4/8/12/16/24/32/48…）
  からだけ選ぶ。任意のpx値を発明しない。
- サイトのビジュアルアイデンティティは DESIGN.md 形式で1ファイルに書いて残す
  （色・書体・余白・部品仕様・禁止事項）。次回作業はそれを読んでから始める。
- コンポーネント仕様には状態（通常/hover/focus/active/disabled/loading/空/エラー）を全部書く
  （interface-design）。状態の欠けが「未完成感」の主因。

## 3. レイアウト・視覚階層

（refactoring-ui, interface-design, frontend-ui-engineering, web-design-engineer, frontend-skill）

- **グレースケール先行**: まず色なしで階層が読めるか確認する。階層は
  サイズ・太さ・色の濃さ・余白の4つで作り、全部を同時に強くしない。
- 主役は1画面に1つ。主アクション（ボタン）は1つだけ目立たせ、副次は弱くする。
- 余白は「関係の近さ」を表す: 関連要素は近く、無関係は遠く。グループ間 > グループ内の余白。
- 枠線より余白と背景色の段差で区切る。枠線を増やすほど安っぽくなる。
- ツール/ダッシュボード画面（interface-design）: 入力→結果の流れを左→右か上→下に一本化、
  結果は入力より大きく。数値には単位と桁区切り、比較には差分と向き（↑↓）を添える。
- 抑制の利いた構成（frontend-skill）: 要素を足す前に引けないか考える。
  カードで全部を囲わない。囲うのは「操作単位」か「比較単位」のときだけ。

## 4. タイポグラフィ

（better-typography, web-typography）

- 書体は1〜2系統。見出しと本文で役割を分け、ペアは性格の対比で選ぶ（ui-ux-pro-maxの
  フォントペア候補の考え方）。日本語は可読性優先（游ゴシック/Noto Sans JP系）、
  英数字の見え方も確認する。
- 文字サイズ体系は比率（1.2〜1.333）で段を作る。本文16px前後、行長は日本語35〜45字程度、
  行送り本文1.6〜1.8、見出し1.3前後。
- 字間: 見出しはわずかに詰め、大文字ラベルは開ける。本文の letter-spacing は原則0。
- 折り返し・省略: `text-wrap: balance`（見出し）/ `pretty`（本文）、
  省略は ellipsis の前に「本当に切ってよいか」を考える。数値は tabular-nums。
- 句読点・括弧のぶら下げ、英単語の改行位置など細部まで見る。
  フォント読み込みは表示崩れ（FOUT/レイアウトシフト）を起こさない方法で。

## 5. 色

（better-colors, refactoring-ui）

- 配色は役割で組む: 背景 / 面 / 文字（主・副・弱）/ 境界 / アクセント / 状態色（成功・警告・危険）。
  アクセントは1色を基本に、増やすなら理由を書く。
- 調色は明度を揃えて作る。同じ色相で明度段（50〜950相当）を用意し、semanticへ割り当てる。
- **コントラスト検証必須**: 本文4.5:1以上、大きい文字・UI部品3:1以上（WCAG AA）。
  薄いグレー文字で「おしゃれ」にしない。色だけで意味を伝えない（アイコン/文字を併記）。
- ダークモードは反転でなく別設計: 背景を真っ黒にせず、影の代わりに面の明度差で階層を作る。

## 6. UI細部の仕上げ

（better-ui, make-interfaces-feel-better, emil-design-eng）

- 角丸は入れ子で調整: 外側半径 − 余白 = 内側半径。全要素同じ半径にしない。
- 影は1方向の光源を決めて統一。濃い影より、境界線＋薄い影の組み合わせ。
- アイコンは光学的に揃える（見た目の重心で合わせ、px一致にこだわらない）。
  状態（hover/active/disabled）でアイコンの見え方も変える。
- 押せるものは押せると分かる形に: hoverで変化、focusで輪郭、activeで沈む。
  タップターゲットは44px以上。
- 「心地よさ」は目立たない細部の積み重ね（emil-design-eng）: 遷移の速さ、押下の反応、
  空状態の文言、読み込み中の見せ方。派手な演出より反応の速さと一貫性。

## 7. AIっぽさ潰し（禁止・注意リスト）

（antislop, antislop-ui, taste-skill, unslop, impeccable のAI痕跡検出）

以下は「デフォルトで出てくる定型」。意図して選んだ場合以外は使わない:

- 紫〜青のグラデーション、意味のないグラデーション文字
- 全部が同じ角丸・同じ影のカードの羅列
- 絵文字をアイコン代わりに使う
- 見出しの1単語だけ色/斜体で強調
- 全大文字の小さいラベル（eyebrow）を全セクションに付ける
- 「01 / 02 / 03」の番号マーカー（順序に意味がない場合）
- 中央寄せのヒーロー＋バッジ＋ボタン2個の定型構成を無自覚に使う
- 汎用的な文言（「革新的な」「シームレスな」「次世代の」等）と中身のないコピー
- ストック写真風の無関係な画像、意味のない抽象図形
- 全要素にfade-and-slide-upのアニメーション
- 薄すぎるグレー文字、細すぎる境界線だらけの画面

代わりに: 題材固有の色・言葉・形を使う。参考画像（実在サイト/ブランド）を先に置き、
アートディレクションを決めてから作る（taste-skill）。作ったら実機スクショで
「AIが作ったように見えるか」を自問して潰す。

## 8. アクセシビリティ・人の多様性

（antislop-human, frontend-ui-engineering, web-design-guidelines）

- コントラストAA、キーボードだけで全操作可能、focusが見える、状態変化が読み上げられる。
- 色・位置・形だけに頼らない。エラーは「どこが・なぜ・どう直すか」を文字で。
- 動きは `prefers-reduced-motion` で止められること。自動再生・点滅は原則なし。
- フォーム: ラベル常時表示、入力例とエラー例、送信後の結果表示。placeholderをラベル代わりにしない。
- 本番品質の基準（frontend-ui-engineering）: レスポンシブ、セマンティックHTML、
  画像alt、見出し階層の正しさは「後で」ではなく最初から。

## 9. モバイル・レスポンシブ

（antislop-layoutmobile）

- ブレークポイントは内容が崩れる所に置く。スマホでは1カラム、主アクションは親指圏内。
- 横スクロール・はみ出し・重なりを実機幅（360/390px）で確認。表は横スクロールか
  カード化のどちらかを意図して選ぶ。
- タップターゲット44px以上、隣接ターゲット間に余白。hover前提の操作を作らない。

## 10. UI監査チェックリスト

（web-design-guidelines, impeccable, better-interface, design-critique, design-review,
web-design-reviewer, unslop）

監査時は以下を順に見て、指摘を優先度順レポートにする:

1. 目的: 主アクションが3秒で分かるか。情報の優先順位が画面と一致しているか
2. 階層: 見出し・本文・補足の段差、余白のグループ化、主役の単一性
3. タイポ: サイズ体系、行長・行送り、折り返し・省略の破綻
4. 色: 役割の一貫性、コントラスト、状態色の誤用
5. 細部: 角丸・影・アイコン・境界線の統一、押せるものの見分け
6. 状態: loading/空/エラー/disabled/focus の欠け
7. モバイル: 崩れ、はみ出し、タップしやすさ
8. アクセシビリティ: キーボード、focus、alt、見出し階層、色依存
9. AIっぽさ: §7リストの該当
10. 文言: 汎用コピー、専門用語の放置、ボタン文言が動作を表しているか

修正は「間隔・色・アイコン・文言・書体・レイアウト・視覚要素」の順に段階を踏む（unslopの9段階を圧縮）。

## 11. ランディング / 集客ページ

（landing-page-design, brand-landingpage）

- 構成: 誰の何の問題を解くか（ヒーロー）→ 根拠（数字・実例）→ 使い方 →
  よくある疑問 → 主アクション。ヒアリング項目（対象・強み・競合・証拠）を先に埋める。
- コピーはベネフィット先行、機能は根拠として後。SEOの見出し構造と両立させる。
- 厳格な視覚ルール: 主アクションは繰り返し置くが形は統一、証拠のない数字を置かない。

## 12. 動き・マイクロインタラクション

（emil-design-eng, interaction-design, microinteractions, transitions）

- 動きには目的: 状態変化の説明、操作への反応、注意の誘導。装飾だけの動きは削る。
- トリガー→ルール→フィードバック→ループ/モードで設計する（microinteractions）:
  トグル、読み込み、フォーム検証、コピー完了など小さい操作こそ丁寧に。
- 時間は短く: UI遷移150〜300ms、ease-out基本。長い・跳ねる動きは理由がある時だけ。
- 本番用CSSトランジションの型（transitions）を使い、JSアニメーションは必要な所だけ。
  reduced-motion対応を忘れない。

## 13. スタイルプリセット（読みやすい14種）

（bergside系A14件を統合。方向決めに1つ選ぶ。混ぜない）

| プリセット | 向き | 要点 |
|---|---|---|
| clean | 汎用・学習サイト | 余白多め、書体明瞭、色数少なめ |
| minimal | ツール・記事 | 要素を削り切り、余白と書体で階層 |
| editorial | 記事・読み物 | 雑誌風グリッド、セリフ見出し、読みのリズム |
| spacious | 記事・LP | 大きい余白と一貫したpadding、呼吸感 |
| bento | トップ・一覧 | カード型モジュールグリッド、走査しやすさ |
| contemporary | 現代的サイト | ミニマル＋bento＋ダーク対応 |
| modern | 記事・ブランド | エディトリアル寄り、色を抑える |
| professional | 仕事・信頼系 | 整った書体と構造、信頼感 |
| sleek | プロダクト | 細い線、意図した配色、一貫した余白 |
| flat | 高速・軽量UI | 2D、鮮やかだが単純、影なし |
| friendly | 初心者向け | 角丸、柔らかい色、親しみ |
| geometric | 構造的UI | 幾何学的な整列、中立色 |
| levels | 集客・申込 | 摩擦を消し行動へ誘導、明快さと速度 |
| storytelling | 紹介・特集 | 物語の流れで視覚と文言を配置 |

つるかめポータル/カルキアの既定方向: clean / editorial / minimal / spacious / bento。
方向を変える時はプリセット名を明示してから作業する。

## 14. 図解・バナー・記事画像

（diagram-design, banner-design, baoyu-infographic, baoyu-cover-image, baoyu-article-illustrator）

- 図解（diagram-design）: フローチャート/シーケンス/状態遷移/ER/タイムライン/象限など
  種類を内容で選ぶ。ブランド色と書体をサイトに合わせ、ラベルは短く、矢印の向きを統一。
- バナー/ヒーロー（banner-design）: アートディレクション案を複数出し、素材は提供物か
  生成物かを明示。文字は最小限、主役1つ、スマホでの可読性確認。
- インフォグラフィック（baoyu-infographic）: レイアウト型×ビジュアルスタイルを先に決める。
  数字は出典と単位を必ず添える。
- 記事カバー（baoyu-cover-image）: 種類・配色・描画・文字・雰囲気の5次元で設計。
  タイトル文字を入れるなら可読性最優先、入れない選択も可。
- 記事内イラスト（baoyu-article-illustrator）: 記事構造を分析し、視覚補助が要る箇所だけに置く。
  Type × Style × Palette を記事内で統一する。装飾だけの画像を量産しない
  （AdSense「有用性の低いコンテンツ」対策としても、画像は中身の補助であること）。

## 15. チャート・ダッシュボード

（chart-designer, data-visualization, build-dashboard）

- グラフ種は問いで選ぶ: 比較=棒、推移=折れ線、割合=積み上げ/円（項目少数のみ）、
  分布=ヒストグラム/散布。装飾的な3D・影は付けない。
- 軸・単位・出典・期間を明示。色はカテゴリ固定（同じ対象は全グラフで同じ色）。
  色覚多様性に配慮し、凡例より直接ラベルを優先。
- ダッシュボード: 重要指標を左上に大きく、フィルターと並べ替え、表とグラフの連動。
  単体HTMLで開ける形も可（build-dashboard）。ツール結果表示（偏差値・ボトルネック等）は
  数値＋位置づけ（平均との差・順位）をセットで見せる。

## 16. つるかめポータル / カルキア適用メモ

- ポータルはPHP・Tailwind前提でない。トークンはCSS変数、部品は既存CSSに寄せる。
- AdSense「有用性の低いコンテンツ」対策の見た目面: テンプレート量産に見えるページ群は
  階層・余白・タイポを整え、ページ固有の実コンテンツ（解説・図解・実数値）が
  主役に見える構成にする。画像404等の未完成要素を残さない。
- レッスンページ: editorial/spacious方向、行長と行送りを最優先。
  ツールページ: minimal/bento方向、入力→結果の一本化と状態表示。
- カルキアはポータルへの言及・リンクを入れない（既存ルール）。見た目の方向は分けてよい。
- 作業後は実機（PC/スマホ幅）スクショで確認してから「反映した」と言う。

## 出典

統合元59件（S15＋A44）の名前・URL・役割は `references/sources.md`。
各スキルの原文をそのまま転載したものではなく、要点を統合・再構成したもの。
taste-skillはセキュリティ監査警告があったため、スクリプト等は取り込まず考え方のみ採用。
web-design-guidelinesはライセンスファイル無しのため、ルールの考え方のみ採用し再配布しない。
awesome-design-mdはMITだがブランド権利は別。参考に留める。
