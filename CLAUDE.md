# CLAUDE.md

Three.js + Vite. 依存は `three` のみ。素の JS + JSDoc、フレームワークなし。
Node の版は `.nvmrc`（LTS の major 1 行）だけが持ち、CI も Netlify もそこから読む
（`docs/rules.md` R-2026-10-22-01。写しは `tests/node-runtime.test.js` が拒む）。

```bash
npm run dev        # vite
npm test           # node --test "tests/*.test.js"
npm run build      # vite build
```

- `src/catalog/` — **どんな system / organ / scene が存在するか**。ここが唯一の登録先。
  `modelProfiles.js`（各シーンの主張の種類）と `assetManifest.js`（外部 asset の出典）もここ
- `src/models/` — **医学モデル層**。純粋な JS で、`three` も DOM も import しません。
  `node --test` だけで検証できることが条件です。詳細は
  [`src/models/README.md`](src/models/README.md)
- `src/app/` — シーンと UI の接続。`App.js` はシーンの中身を知らない
- `src/scenes/<system>/organs/<organ>.js` — 臓器のジオメトリ。疾患シーン間で再利用する
- `src/scenes/<system>/scenes/<scene>/` — 1 シーン = 1 モジュール
- `src/scenes/shared/` — 全臓器シーンが載る土台（shell / materials / geometry / motion）
- `src/data/<theme>.js`, `src/data/prototypes/<system>.js` — ステージ定義・配色・文言。
  描画コードに文章を書かない
- `src/components/` — 素の DOM の UI パーツ
- `tests/` — カタログ整合性と医学モデルの整合性テスト（`node --test`）
- `docs/model-evidence/<scene>.md` — その主張がどこから来たか
  （Claim → Source → Implementation → Assumption → Validation）
- `docs/model-cards/<scene>.md` — そのモデルが答える問い、答えない問い、
  誤解を生みうる場所
- `docs/architecture/intended-use-and-model-provenance.md` — 用途と出典の境界の所有文書。
  `docs/asset-pipeline.md` — 外部 3D asset の工程と停止条件
- `docs/pathology-explanation-handoff.md` — 病態シーンが臨床家向けと患者向けの
  両方を持つための契約と、その境界。`docs/pulse-engine-poc.md` — Pulse Physiology
  Engine を調べた結果と、なぜまだ何も繋いでいないか
- `docs/follow-ups.md` — **マージ済みだが未確認・未決定・先送りの残課題台帳**。
  一区切りの PR を出すときはここに書き足し、解決したら Resolved へ移す
- `docs/reviews/2026-11-24-brain-launch-medical-review.md` — 脳特化ローンチで**医学レビューが必要な項目**と、
  所有者の公開判断の一覧（構造名 51 件の確認表・高次脳機能の正常／病変の分離検討）
- `docs/rules.md` — **運用ルール台帳**。開発中に決まったルール・こだわりを日付つきで持つ。
  本書は要約で、あちらが時系列の記録。**新しい日付が勝つ**

### 運用ルールは md が持つ。記憶ではなく md を読む（2026-10-16 決定）

**作業の前に読む順は `CLAUDE.md` → [`docs/rules.md`](docs/rules.md) の「現行」節 →
`docs/grand-design.md` §1 の document map → 該当する所有文書です。** 会話の記憶や
前のセッションの印象からルールを思い出さないでください。書いてないルールは
無いルールです。

- **ルールが生まれたら、同じ PR で `docs/rules.md` に 1 項目足す。** セッション中に
  所有者が「以後こうして」「ここはこだわる」と言ったら、それは 1 回の作業指示ではなく
  ルールです。要約が要るなら本書にも同じ趣旨を足しますが、**日付と理由を持つのは
  `docs/rules.md` だけ**です。「あとで書く」は書かれません（教訓台帳と同じ実測）
- **古いルールは消さない。** 変えるときは新しい項目を「現行」の先頭に足し、置き換えた
  項目を「アーカイブ」へ本文ごと移して、どの項目が置き換えたかを書きます
- **矛盾したら、新しい日付が勝つ。** 同じ日なら連番の大きいほう。本書や所有文書の本文が
  `docs/rules.md` の新しい項目と矛盾したら、**新しい項目が勝ち**、見つけた人が本文を
  直します。日付の無い本文は、どの日付つき項目よりも古いものとして扱います
- `npm run rules`（`npm test` からも走ります）が台帳の形を守ります——3 つの欄・
  番号の重複・新しい順・**置き換えられた項目が消されずにアーカイブにあること**・
  アーカイブの項目がどの項目に置き換えられたかを名指ししていること

### 着手する前に、それが誰の何を良くするのか言う

台帳を上から消化するのは作業であって、仕事ではありません。**着手前に
「これは誰の何を良くするのか」を 1 文で言えないなら、やらない。**

実例（2026-09-15、やってしまった側）: entry chunk の gzip を 89.7 → 65.9 kB に
削りました。正しい修正ではありましたが、**その直後に脳アトラスを 3.9 MB
ダウンロードします**。0.6% です。同じ時間で、β が公開しているシーンは
1 件のまま、`heart-anatomy` はゲートの前で止まったままでした。
CLAUDE.md が禁じる「中身のない網羅」の、インフラ版です。

区別の仕方:

- **壊れた計器は直す。** チェックが恒常的に赤い／原因を誤って報告しているのは、
  それ自体が他の全部の信号を殺すので本質的です（F-108 はこれ）
- **予算・重複・整理は、詰まっているときだけ。** 余裕があるうちは台帳に置く
- **公開面を動かす仕事が、ほぼ常に優先。** どの臓器が名前で指せるようになるか、
  どのシーンが公開に入るか

### 同じ車輪を二度作らない

**測る前に、それを測る道具がもうあるか探す。** この repo は検証用の実ブラウザ
基盤を既に持っています。使い捨てスクリプトを書く前にここを見てください。

| 何を測るか | 道具 |
| --- | --- |
| viewport × surface（overflow / 重なり / タッチ目標 / tab 巡回 / 属性の言語） | `npm run verify:ui` |
| 解剖シーンの操作（選択・drag is not click・シート・拡大の支点） | `npm run verify:anatomy` |
| 病態シーンの操作（baseline → disease → reset）と**動画書き出し**（同意画面 → 録画 → 書き出したファイルをブラウザに再生させて 1 フレーム撮る） | `npm run verify:disease` |
| 入門教材（`layout: 'lesson'`）の 3 幅（最初の画面・説明の各場面・手動操作・プレイヤー・キーボード。図の大きさが変わらないか、C が B の横にしか出ないか、描いた値が solver と一致するか、注意書き、図の中の文字の重なりと大きさ、**WebGL を拒むページでも開くか**。**数値と文字を隠した図**も撮る）と、**固定の時計で撮る録画** | `npm run verify:disease -- <dir> <slug> --lesson-only --record-lesson`（`scripts/lib/lesson-drive.mjs`。録画なしなら最後の引数を外す） |
| 患者説明／医学教育の目的（入口・ヘッダーの切替と現在地・直接 URL・再読み込み・戻る・キーボード・公開ゲート） | `npm run verify:purpose`（preview は `-- --dist dist-preview --preview`） |
| ページの離れ方（読む面のその場差し替え・転送が住所欄まで直るか・モデルは別文書・veil・戻る）。**ルートや転送を変えたら走らせる** | `npm run verify:departure` |
| hero のタッチとキーボード | `npm run verify:hero-input` |
| MRI アトラス（左右・十字線の下のラベル・3D ⇄ 断面の双方向選択・表示規約・T2・スマホ幅・**WebGL 無しでも三断面が開くか**）。**絵ではなくページから数で読む**——対称な標準脳は鏡像でも同じに見える（L-185） | `npm run verify:mri`（preview は `-- --dist dist-preview --preview`） |
| MRI アトラスの asset が script の出力と一致するか（入力の SHA-256・グリッド・左右） | `npm run mri:build -- --src <入力> --check`（`--fetch` で取得から） |
| ブランドマークのラスタ（favicon・ICO・Apple Touch・web manifest） | `npm run icons`（`--check` で描画との一致だけ検査） |
| ログイン周り | `npm run verify:auth` |
| 静的サーバ（range・traversal ガード・mount） | `scripts/lib/serve-dist.mjs` |
| Chromium の実行ファイル解決 | `scripts/lib/browser.mjs` |
| カメラの tween が止まるまで待つ（固定時間で待たない） | `scripts/lib/camera.mjs` |
| 端末状態の撮影 | `npm run shots:phone` / `npm run shots:anatomy` |
| 任意の route を 1280 / 390 で撮る（読む面・モデル画面、`--click` で操作後） | `npm run shots:surfaces` |
| モデルカードの写真（実モデルを UI なしで撮る） | `npm run posters`（`--check` で欠けを検査） |

**一度きりの調査で終わらせない。** 使い捨てで測って捨てると、次の人が同じものを
また書きます。測って意味のあったものは、上のどれかに足してください。

**実ブラウザ検証は 1 本ずつ走らせる。** software GL なので 1 本で 4 コアを
使い切り、`verify:anatomy` は脳アトラスで 10 分前後かかります。並行させると
全部が遅くなるだけでなく、`pkill` したあと `chrome` が PPID 1 の孤児として
残り、次の実行を飢えさせます。遅いと感じたら、まず
`ps -eo pid,ppid,time,comm --sort=-time | head` で孤児を疑ってください。

**待つときは、時間ではなく状態を待つ。** 固定の `waitForTimeout` で測った値は
嘘をつきます——実例: 拡大の支点を 600ms 後に測って「124px ずれている」と
報告しましたが、実際は同意カードを閉じた直後のフレーミング tween が
走っている最中でした。pose が止まるまで待つと 0px です。

**git の履歴を測る前に、その clone が shallow でないか確かめる。**
この環境の clone は既定で shallow です。`.git/shallow` に載っている境界 commit には
親が無いので、**`git show --diff-filter=A` はその tree の全ファイルを「追加」と報告し**、
`git merge-base --is-ancestor` は切れた履歴の向こう側に届きません。
実例（F-120）: 「脳の `introducedIn` は main から到達できない」という指摘を受け、
確かめたら確かに `NO` が返り、境界 commit が「brain.glb を追加している」ようにも
見えました。**両方とも truncation の作り出した嘘**で、
`git fetch --unshallow` して測り直すと元の記録が正しく、指摘に従っていれば
無関係な commit を provenance に書き込むところでした。
本当に誤っていたのは心臓の 1 件だけです。
`git rev-parse --is-shallow-repository` が `true` を返すなら、
その履歴からは何も結論しないでください。

### 教訓は md に書く。同じ失敗を二度しない

**間違いを 1 つ見つけたら、それを直す PR の中で、所有文書に 1 項目書いてから
次へ行く。** 別 PR に回さないでください。回した教訓は書かれません——この repo で
「あとで書く」と言った教訓のうち、実際に書かれたものは 1 件もありません。

書く先は、その失敗が何の失敗だったかで決まります。

| 何を間違えたか | 書く先 |
| --- | --- |
| **検証そのもの**が嘘をついた（緑なのに何も測っていなかった） | [`docs/verification-lessons.md`](docs/verification-lessons.md) |
| 3D シーンの**構造**が静かに壊れた | [`docs/architecture-rules.md`](docs/architecture-rules.md) |
| **レンダリング**の失敗モード | [`docs/organ-3d-playbook.md`](docs/organ-3d-playbook.md) |
| 医学的に**単純化**した | [`docs/medical-notes.md`](docs/medical-notes.md) |
| マージしたが**未確認・未決定** | [`docs/follow-ups.md`](docs/follow-ups.md) |
| 上のどれでもない | まず `docs/verification-lessons.md` に置いて、持ち場が見えたら移す |

**自己改善ループは 5 手です。**

1. **ガードを書く** — テスト・検証スクリプト・アサーション
2. **壊す** — 修正を戻す / 条件を反転する / 対象を改名する
3. **赤を確認する** — 赤くならないガードは**存在していません**
4. **戻して緑を確認する**
5. **台帳に 1 項目書く** — 症状・どう見つかったか・いま何が捕まえるか

**3 手目を飛ばさないでください。** `docs/verification-lessons.md` の A 節
8 件は、**全部 2〜3 手目でしか見つかっていません**。どれも書いた時点では正しく見え、
レビューを通り、緑でした。うち 1 件は、テストを追加する編集スクリプトが途中で
落ちて何も書かず、**テストが存在しないまま**ミューテーションが 3 つ素通りしています。

`npm run lessons`（`npm test` からも走ります）が台帳の側を守ります——各項目が
3 つの欄を持つこと、**名指ししたガードが実在すること**、そして
**まだ人しか捕まえられない項目が何件あるか**。その数が下がることが目的で、
**項目を消して下げるのは逆走です。**

### Netlify credits を浪費しない

Netlify の月間 credits には上限があります。**commit の粒度と push の粒度を分けてください。**
ローカルでは小さく commit してよい一方、作業途中の commit ごとに push して
Deploy Preview を連続起動しません。

- 同じ主題の修正・ローカル検証・自己レビューを完了してから、まとめて push する
- push は、レビュー可能な状態になったとき、または実画面・実機確認に Deploy Preview が
  必要な節目に限る。単なる進捗保存のためには push しない
- push 前に可能な検証をローカルで終え、push 後の軽微な修正往復を減らす
- 文書だけの変更など、実画面確認が不要な PR は Preview Deploy を前提にしない
- CI / Netlify の手動 rerun は、失敗原因を確認し、再実行で意味のある結果が得られる場合だけ行う
- credits が逼迫している期間は、不要なブランチ・Draft PR・自動 Deploy の対象を増やさない

これは下の「1 件直したら 1 本出す」と両立します。**PR は小さく保ち、1 PR の作業中に
何度も push しない**という運用です。医学・認証・公開判定など安全性に関わる修正は、
credits 節約を理由に必要な検証を省略しません。

### マージは小さく、頻繁に

**1 件直したら 1 本出す。** PR を寝かせて複数の主題を積まないでください。

これは好みではなく、実測された費用です。PR #72 は 5 つの独立した主題
（hero の部位名、タップ判定、モバイルレイアウト、44px タッチ床と属性の言語、
拡大の支点）を 1 本に抱えて 59 files / +5,265 まで育ち、その間に main が 2 回進んで
マージ 2 回と競合 1 回を余計に踏みました。さらに実機確認が deploy preview 依存に
なり、**古いバンドルを見ていたのか判別できない往復**が発生しています。
そして最後まで、main には **このブランチが直し終えている不具合が 12 件**
（`verify:ui` で main 18 件 / ブランチ 6 件）残ったままでした。

- **未確認は PR を止める理由になりません。** それが `docs/follow-ups.md` の役目です
  ——「マージ済みだが未確認」を持つのがこの台帳で、Draft で抱え続けることではない。
  未確認の項目は**件数と番号を台帳に書いてから**マージする
- **実機確認は production の 1 本の URL で行う。** preview のキャッシュ疑いを
  毎回切り分けるより安い
- マージを止めてよいのは、**ローカル検証が落ちている**ときと、
  **公開シーン一覧や公開判断が動く**とき（`betaPublicationProblems()` が
  空でなくなるとき）です。それ以外は出す

ルーティングはハッシュ 1 本です。ヘッダーの行き先は `src/catalog/launch.js` の 3 つ
（`#/functions` 高次脳機能・`#/brain-anatomy` 脳解剖・`#/mri-atlas` MRIアトラス。2026-11-24）。
`#/functions` は高次脳機能の入口で、**常に開いている文書**です（学習テーマを問いとして並べ、
機能モデルが公開されているかを公開一覧から読んで言葉で伝える。`src/app/FunctionsIndex.js`）。
`#/<slug>` が 1 シーン、`#/models` がモデル一覧
（病態モデルが主、解剖は下の棚。機序シーンのパンくず「病態モデル」の戻り先。
載るのは公開ゲートが開けたものだけ。旧 `#/pathology` は `#/models` へ正規化）、
`#/about` が製品の説明・モデル採用ルール・運営、`#/anatomy`（= `#/organs`・`#/explore`）が
解剖の棚（β では臓器を 1 つ実表示する選択画面、preview では全身の Organ Explorer）、
`#/patient` が患者説明の入口（知りたいことから選ぶ。載るのは公開・版固定の医学レビュー・
説明文が揃ったモデルだけ）。同じモデルを患者説明で開くのは `#/<slug>?purpose=patient`
（`src/app/purpose.js`。医学教育が既定で、パラメータ無し）。1 つのシーンが画面を
2 つ持つときは `#/<slug>?view=<name>`（`viewOf`。シーンのモジュールが `views` を
export する。例: `#/cardiac-output` は入門教材、`#/cardiac-output?view=detail` が
詳しいモデル）。ルートは `src/catalog/scenes.js`
から生成されるので、**シーンを増やしても routing に手を入れません**。

---

## 作業は Claude 側で完結させる

**人間に手順書を渡して終わりにしないでください。** 実行できるものは実行し、
結果を報告する。これが既定の進め方です。

- 検証コマンドを「手元で実行してください」と案内しない。CI から実行できるなら
  ワークフローにする（`verify:live` がその例：
  `.github/workflows/verify-live.yml`）。GitHub Actions は
  `mcp__github__actions_run_trigger` で起動でき、ログも読めます
- リポジトリの外にしか無い設定（Netlify / Stripe / Supabase のコンソール）は
  本当に人手が要る数少ない例外です。その場合も、**回数を最小にする**
  ——「変数を UI で毎回設定」ではなく `netlify.toml` に持たせる、のように、
  次回から人手が要らなくなる形に寄せる
- 人手が要る作業を頼むときは、**判断が要る点だけを一度にまとめて**聞く。
  1 手ずつ往復させない

---

## Product definition

> **3Dモデルラボ — 脳を、立体的に理解する。**
> 脳の解剖、神経回路、高次脳機能を、3DモデルとMRIでつなげて学ぶ。
> （2026-11-24 改名・脳特化ローンチ、[ADR](docs/architecture/adr-2026-11-24-brain-launch.md)。
> その前は BYOKI MOTION（2026-09-30、[ADR](docs/architecture/adr-2026-09-30-byoki-motion.md)）、
> さらに前は Medical 3D Lab）

> **Make invisible physiology visible, interactive, and understandable.**
> 見えない病態生理を、3D で動かし、触って理解する。

製品名・タグライン・説明は [`src/data/brand.js`](src/data/brand.js) の 1 か所だけが持ちます。
画面・メタデータ・リンクプレビューに名前を書き写さないでください（`tests/brand.test.js`）。
**初期ローンチは脳だけを公開します**（`LAUNCH_SCOPE`、R-2026-11-24-01）。中心は高次脳機能、
それを支えるのが脳解剖と MRI アトラスで、**3D は手段**です。ほかの臓器と病態モデルは
消していません——記録ごと残っており、範囲を広げれば戻ります。
**「高次脳機能を中心に置く」は「機能モデルを開ける」ではありません**（R-2026-11-24-02）:
`higher-brain-function` は医学レビューが記録されるまで閉じたままで、開いている面に
「どの構造がどの機能を担うか」を書きません。
見る → 動かす → 状態が変わる → なぜ変わったかが分かる、が病態層の中核の体験で、新しいモデルを作る条件は
「操作や時間変化によって、静止画や文章より理解がはっきり深まるか」です
（`docs/adding-a-scene.md` の 0 問目）。

対象は心臓と脳だけではなく **人体全体** です。最終的に anatomy / physiology /
pathology / disease progression / treatment mechanism を臓器横断的に扱います。

**製品は 2 つの層でできています。**

1. **解剖層** — それ自体が利用価値と品質基準を持つ製品です。「名前で指せる」
   ことが提供する価値であって、病態モデルの前座ではありません。到達点は
   `brain-anatomy` と同じ A2 水準（名前で指せる部分に、閉じたメッシュとして
   分かれている）で、**すべての臓器が持ちます**
2. **病態層** — その解剖基盤の上に載る別の層。時間変化・因果・複数変数の連動を
   扱います。病態は解剖を指すので、指す先が無ければ何も主張できません

**この 2 層は独立して品質を上げます。** 解剖の精度・視認性・操作性の改善を
「病態が要求していないから」という理由で後回しにしないでください。
公開βは 2026-09 から 2026-09-22 まで解剖層だけを公開していました
（[ADR](docs/architecture/adr-2026-09-08-anatomy-only-beta.md)）。
2026-09-22 に所有者の判断で機序シーンを 1 本ずつ加えられるようになりました
（[ADR](docs/architecture/adr-2026-09-22-mechanism-scene-in-beta.md)）。
**代用の禁止は残っています**——病態は解剖の「代わり」にはなりません。

禁じているのは**中身のない網羅**です——出典も、名前で指せる分離も、
到達度の記録も無いまま臓器ビューを量産すること。「名前で指せる」を満たさない
「ただ回せるだけの臓器ビュー」は、解剖層の成果として数えません。
どの臓器がいまどこにいるかは [`src/catalog/anatomy.js`](src/catalog/anatomy.js)
が持ち、`tests/anatomy-ledger.test.js` が抜けを検出します。方針は
[`docs/grand-design.md`](docs/grand-design.md) §4.5、臓器ごとの仕様は
[`docs/anatomy-specs.md`](docs/anatomy-specs.md)。

設計判断の source of truth は
[`docs/product-principles.md`](docs/product-principles.md) です。
アプリ全体の完成形・現在地・優先順位と、**どの文書が何を所有しているかの地図**は
[`docs/grand-design.md`](docs/grand-design.md) にあります。触る領域の所有文書が
分からないときは、まずそこの document map を引いてください。
何かを追加・変更する前に、以下を前提にしてください。

- **3D is a means, not the goal.** 2D の静止画より理解が明確に改善しないなら
  3D にしない。「回せると格好いい」は理由にならない
- **Two layers, two quality bars.** 解剖層は「名前で指せること」で、病態層は
  「時間変化・因果・複数変数の連動」で評価します。**病態層の基準を解剖層に
  当てて、解剖の改善を却下しないでください。** 逆も同じです
- **Favor dynamic concepts（病態層の基準）.** 病態シーンは時間変化・因果・
  複数変数の連動があるものを選ぶ。解剖モデルは全臓器ぶん作りますが、
  それは「ただ回せるだけの臓器ビュー」を量産することではありません
- **Accuracy you cannot see is not accuracy.** 名前で指せる部分に分けたなら、
  その境界が実レンダリングで見分けられるところまでが完了条件です
  （[`docs/organ-3d-playbook.md`](docs/organ-3d-playbook.md) 末尾のチェックリスト）
- **One medical source of truth.** 1 つの医学 state から 3D・数値・グラフ・
  ラベル・SNS・教材がすべて派生する。グラフ用に別の近似を書かない
- **Never alter physiology for visual impact.** 見えにくいときに動かすのは
  lighting / camera / color / opacity / animation timing であって、
  臨床パラメータではない
- **Separate medical and visualization parameters.** 臨床的な値は臨床的な名前と
  単位で（`edvMl`, `endDiastolicPressureMmHg`）、演出値はそれと分かる名前で
  （`glowIntensity`, `presentationEmphasis`）
- **Every feature should serve SNS / Interactive / Educational value.**
  「この機能はどの層の、どのユーザー価値を改善するのか？」に答えられない機能は
  追加しない。Interactive Web が中核、SNS は入口、Educational は定着
- **Heart Failure is the reference implementation.** 深く作り込むときは
  `src/scenes/cardiovascular/scenes/heartFailure/` の構造を基準にする。
  モデル層を分離した新しい書き方は `src/models/copd.js` +
  `src/scenes/respiratory/scenes/copd/` を参照

### Organ と Disease を混ぜない

臓器のジオメトリは `src/scenes/<system>/organs/` に、
それを使う 1 つの主題は `src/scenes/<system>/scenes/<scene>/` に置きます。
`normal-lung` と `asthma` は**同じ肺のジオメトリをパラメータ違いで使う 2 つのシーン**
であって、肺を 2 回モデリングしたものではありません。
臓器ビルダーに疾患名を持ち込まないでください。

**このルールが禁じているのは「同じ縮尺・同じ目的で 2 回作ること」です。**
縮尺か目的が違うビルダーが 1 臓器に 2 本あるのは正常で、実際そうなっています——
`organs/heart.js`（全身ビュー用のランドマーク）と heartFailure の
`ventricleGeometry.js`（モデルが解いた壁厚と内腔から生成）、`organs/kidney.js`
（臓器レベル、4 シーンが使用）と `organs/nephron.js`（ネフロン 1 本）、
`organs/brain.js`（形だけ）と `scenes/brainAnatomy/`（標本由来アトラス）。
`scenes/mriAtlas/` もこの例です——`brain.glb` とは別に、MRI のラベルボリュームから作った
面を持ちます（MRI と同じ座標であることが目的。R-2026-11-24-03）。
**片方を「重複」と見て消さないでください。** 各ファイルの冒頭が、自分が何であって
何ではないかを述べています。

系として、**臓器を α に進めてもスケッチは消えません。** これまで起きたのは
「スケッチがそのまま育って named-structure 級になる」（`lungs.js`）か、
「目的の違う 2 本目が増えてスケッチは全身ビュー担当として残る」（heart・腎・脳）の
どちらかで、置き換えは一度も起きていません。仮に本当に用済みになった版があっても、
`src/` に死んだコードとして残さないでください——git が版を持っており、
`git log --follow <path>` で読めます。

### β が公開するのは、解剖と、名指しした機序シーンだけ

現在は **β 公開中**です。公開するのは**解剖モデル**と、
**`BETA_MECHANISM_CANDIDATES` に名指しで載せた機序シーン**だけ。
それ以外はルートもカタログのカードも「TO BE UPDATED / 準備中」で止めています。

**2026-11-24 から、その上に「ローンチスコープ」が 1 枚重なっています。**
`src/catalog/release.js` の `LAUNCH_SCOPE` が公開する臓器を脳に絞っており、
`beta` チャネルの方針は `launchPublicationProblems`（スコープ ＋ 従来のゲート）です。
**スコープは 2 枚目のゲートではありません**——スコープ内であることは何も開けず、
スコープ外のシーンの記録も `betaPublicationProblems` の答えも変えていません
（心臓の解剖は「記録は揃っているが、スコープの外」）。広げるのは `LAUNCH_SCOPE.organs` の
編集で、所有者の判断です（[ADR](docs/architecture/adr-2026-11-24-brain-launch.md)）。

2026-09-22 まで、ここは「公開するのは解剖モデルだけ」でした。所有者の判断で
そのルールを外しています（[ADR](docs/architecture/adr-2026-09-22-mechanism-scene-in-beta.md)）。
**外したのは「解剖だけ」の部分で、それ以外のゲートは 1 つも緩めていません。**

- **代用の禁止は残ります。** 病態シーンを解剖シーンの**代わりに**公開しません
  ——病態モデルはラベルを変えた解剖モデルではないからです。機序シーンが開くのは、
  その臓器の解剖シーンが開いた**あと**であって、その代わりではありません
- **患者向けの機序シーンは、現行の臨床レビューを要求します。** `intendedUses` に
  `patient-explanation` を含む、または患者ビューを持つシーンは、現行レビューが
  無ければ閉じたままです。**β が新たに開けるのは「学習者に向けた機序」**です
- **広いルールではなく、名前の一覧です。** 「記録が揃っている機序シーンは全部開く」
  にはしません。1 本追加するたびに、その 1 本についての公開判断記録が要ります
- **解剖の候補一覧のルールは 1 行も変えていません。** `anatomyClaimProblems` は
  そのままで、そこに機序シーンを載せることはできません

**何件公開しているかは、ここには書きません。** この節は 2026-09-16 まで
「公開しているのは脳と心臓」「現在の公開は 1 件」「`heart-anatomy` はまだ存在しない」
と書いており、**3 つとも間違っていました**。同じ失敗を Explorer の副題もしています
（「目標は脳と心臓の 2 つ」と書いたまま、その上に 3 臓器を並べていました）。
**下の「公開シーンの一覧をどこかに書き写さないでください」は、この節自身にも
かかります。** 数えたいときは `npm run verify:site` が `publishes N` を出します。

**hero に出せない臓器は公開しません。**（2026-09-16 決定）
臓器 hero は解剖の棚（`#/anatomy`）の臓器選択です（2026-09-30 まではトップの hero
でした）。そこに出せない臓器を公開するのは、誰も来ない場所に置くのと同じです
（トップから外れたいまも規則を保つか は F-247）。`src/app/organModels.js` の
`ORGAN_HERO_BUILDERS` に軽量モデルがある臓器が、公開できる範囲の上限です。
膝はこれで止まりました——調べた 6 件で**最良の表面**（6 点が 6 種類の構造を指す）を
持ちながら、hero モデルが無いためです。技術的な制約ではなく製品判断で、
`tests/beta-release.test.js` が 1 か所で固定し、直し方をメッセージに書きます。

**ゲートが通ることと「見たこと」は別です。** B1（肺・肝・腎）は
`verify:anatomy` が 3 件とも通ったあと、全視点をレンダリングして初めて欠陥が
3 つ出ました。B2 でも同じで、**中空の臓器の断面が「肉の塊」になっていた**ことは
絵を見るまで誰も気づいていません。B3 は 3 件で始めて 1 件になりました——眼と耳は
ゲートを通りますが、眼は開始状態が白い球で、耳の蝸牛はコイルばねです（F-132）。
2026-09-16 にはもう一段あって、**公開中の 4 シーン全部でクリック tour が
壊れていました**（安全域フィットの修正でモデルが動いたため）。テストは
1 件も赤くなっていません。**新しい臓器を公開するとき、また共有コードを
触ったときは、必ず実レンダリングと `verify:anatomy` を見てください**
（`npm run shots:anatomy -- --scene <slug> --preview`）。

判定は `src/catalog/release.js` の 1 か所だけが持ちます。
名前が候補一覧にあることは公開ではなく、`betaPublicationProblems()` が空
——登録済み・解剖の主張のみ（model profile の mechanism level が `none`）・
asset release gate 通過・レビュー記録が stale でない・**その asset の hash に
結びついた公開判断記録がある**——のときだけ開きます。
**公開シーンの一覧をどこかに書き写さないでください。**
UI が読む公開一覧は [`src/catalog/publicManifest.js`](src/catalog/publicManifest.js)
の 1 本で、`ready: false` のような仮データは作りません。

開発は止まりません。`npm run dev` は無条件で全部見えますし、
`VITE_ALLOW_PREVIEW=1 npm run build` で作ったビルドは `?preview=1` で
アンロックできます（`?preview=0` で解除）。
**production ビルドはアンロックできません**——`?preview=1` も保存済みの値も
効かず、非公開シーンのコードはそもそもバンドルに入りません。
詳細と β の終わらせ方は [`docs/beta-release.md`](docs/beta-release.md)。

トップページは実物の脳モデルを表示します（3Dモデルラボ、2026-11-24）。約束（h1）と
操作できる脳、3 つの入口（`src/catalog/launch.js`）、4 つの学習テーマ（**問い**——
`src/data/brainFunctionThemes.js`）、学び方、根拠と注意、footer です。モデルは動的 import で、
文字と入口はモデルを待たずに出ます。**MRI のボリュームはトップでは読みません。**
同じ hero の仕組みは解剖の棚（`#/anatomy`）も使っています。順序と対応するシーンは
`src/data/landingHero.js`（`HERO_ORGANS` が目標、`HERO_ROTATION` が実際に見せる分）。

### Scene status

カタログの各シーンは `prototype → alpha → reviewed → production` のどれかです。
`production` 以外は UI に **Prototype** バッジが出ます。
昇格の条件は [`docs/adding-a-scene.md`](docs/adding-a-scene.md) にあります。

**prototype は「形は概略、動きは仮」という約束です。** prototype のまま
臨床的な数値を出したり、精度を主張したりしないでください。

**`alpha` 以上のシーンは、モデル層・evidence dossier・model card・
scope panel の 4 点をセットで持ちます。** どれか 1 つでも欠けていれば、
そのシーンは数値を出す資格がありません。バッジが外れる（`production`）
条件には**臨床レビュー**が含まれます。レビューを受けずに上げないでください。
加えて `src/catalog/modelProfiles.js` に **model profile** を登録し、
`SCENE_MANIFEST` の `modelProfile` から参照します（下の「用途と出典の契約」）。

### 医学表現

- educational conceptual model であって、患者個別シミュレーターでも研究用
  数値シミュレーターでもない。**誤ってはいけないが、完全である必要はない**
- モデル以上の主張をしない。精度を超える桁数を UI に出さない。較正パラメータを
  臨床計測値と同一視しない。一例を一般則として書かない
- 単純化したことは [`docs/medical-notes.md`](docs/medical-notes.md) に必ず書く
- 医学的な値を変えたら `npm test` を通す

### 用途と出典の契約

所有文書は [`docs/architecture/intended-use-and-model-provenance.md`](docs/architecture/intended-use-and-model-provenance.md)。
`tests/model-profiles.test.js` と `tests/asset-manifest.test.js` が守ります。

- **配信レイヤー（SNS / Interactive / Educational）は用途ではない。** 用途は
  general-education / patient-explanation / medical-education の 3 つ。
  clinical-research / clinical-care は別系統で、現行 product に route・entitlement・
  UI・API を足さない
- **Patient explanation は patient-specific ではない。** 患者・家族が医療者の同席の
  有無にかかわらず見られる代表モデルの説明であり、患者データを取らない・保存しない・
  個別化しない・診断や予後予測をしない。用途と課金権限は別軸: `patient: true` の
  シーンは `patient-explanation` を宣言しなければならないが、逆は要求しない
  （無料の患者説明シーンは許容する）
- **主張の種類は 1 つのバッジに潰さない。** geometryBasis / mechanismLevel /
  personalization / intendedUses・prohibitedUses は model profile が、
  `status` は catalog が、レビューは registry が、A スケールは anatomy-specs が持つ。
  `production` は実装成熟度であり、external validation ではない
- **根拠が曖昧なら低い区分へ。** `externally-validated` / `patient-predictive` /
  `clinical-care` を推測で付けない。`literature-calibrated` は、dossier が引用可能な
  範囲を示し、テストがその範囲を固定しているときだけ
- **すべての現行シーンは diagnosis / treatment-selection / dose-selection を
  禁止用途として明示する**
- **外部 3D asset は `src/catalog/assetManifest.js` に記録してから参照する。**
  source・license 判断・hash・座標と単位・変換工程・semantic parts・QA を失わない。
  license は component 単位で記録し、attribution / ShareAlike / acknowledgment の
  obligation を release gate が確認する。`unknown` / `restricted` は release gate 通過
  ではない。QA は formatValidation / semanticIntegrity / anatomyExpertReview /
  visualReview / clinicianReview を分け、確認していないものを passed にしない。
  GLB は transport format であって provenance ではない（procedural の GLB は procedural）。
  procedural のビルダーは消さない。Blender は offline 工程で runtime 依存にしない。
  MCP は操作窓口で記録ではない。raw DICOM・PHI・第三者 binary・token を repo に入れない

### アーキテクチャ規則

3D シーンで静かに壊れたバグの再発防止として、以下を守ってください。
詳細と実例は
[`docs/architecture-rules.md`](docs/architecture-rules.md)。

1. **Semantic geometry** — geometry の利用側は解剖学的な名前で位置を指す。
   曲線の正規化座標（`curve.getPointAt(0.11)`）を利用側に書かない
2. **Local coordinates** — 部分構造は、その部分自身のローカル座標で定義する。
   Valsalva 洞は「大動脈全長の 2.8%」ではなく「大動脈基部の 55%」
3. **Single state ownership** — 描画プロパティの最終値を決める場所は 1 つだけ。
   複数箇所から `material.opacity = ...` を書かない
4. **Physiology vs presentation** — 生理状態と Story の reveal / emphasis を
   分ける。Story は見せ方であり、解剖のサイズを変えてはならない
5. **Anatomical axes** — シーンの解剖軸をコード上に定義し、左右をそこから引く。
   `+x` / `-x` を各自が推測する状態にしない
6. **Visual regression** — 3D シーンは unit test の合格だけでは完成としない。
   実レンダリングの確認まで含めて Definition of Done とする

臓器を問わず繰り返し出てくる**レンダリング上の失敗モード**（収束する先端の UV 極、
両面シェルの二重合成、飽和が自分の修正を隠すこと、シルエットのテーパー対傾斜、
壁から生える構造の根）と、原因を推測せず切り分ける手順は
[`docs/organ-3d-playbook.md`](docs/organ-3d-playbook.md)。
**新しい臓器の形を作り終えたら、末尾のチェックリストを測ってください。**

### 病態モデルの操作を変えるとき

操作 UI・入力・アニメーションとの連携を変える前に
[`docs/pathology-interaction-principles.md`](docs/pathology-interaction-principles.md)
（操作原則 12 項と入力契約）を読んでください。個別モデルの採否（例: 心拍出量の
XY パッド）はそのモデルカードに書き、原則の文書には書きません。

### 新しいシーンを足すとき

[`docs/adding-a-scene.md`](docs/adding-a-scene.md) の
**Scene suitability check**（7 問）と **Scene proposal template** に先に答える。
prototype を 1 つ足すだけなら 7 問すべてに答える必要はありませんが、
**「何が時間とともに変化するのか」** には必ず答えてください。
動かないものを 3D にする理由はありません。
