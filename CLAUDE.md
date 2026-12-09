# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## コミュニケーションとワークフロー

- **会話は日本語で行うこと。** ユーザーとのやり取り、commit メッセージ、コード内コメントもすべて日本語に統一する。
- **push する前に必ずドキュメントの整合性を確認すること。** 何らかの変更を push する直前に、`CLAUDE.md` と `README.md` を見直し、現状の構造・方針と齟齬がないか検討する。差分が必要であれば修正を加え、`UPDATE: <更新内容>` という prefix を付けた commit を別途追加してから push する（実装の commit と doc 更新の commit は分ける）。
- commit メッセージの prefix は既存リポジトリの慣習に従う（`UPDATE:` / `FIX:` / 機能追加は prefix なしで簡潔に、など）。

## プロジェクト概要

株式会社Polymode（polymode.jp）のコーポレートサイト。Jekyll製の静的サイトで、GitHub Pagesから配信される（`CNAME` でカスタムドメイン設定）。`main` ブランチへの push で自動デプロイされる。

サイト・コード・コメント・コミットメッセージはすべて日本語。

## サイト構造（重要な前提）

このサイトには独立した2つの入り口がある。**両者は意図的に切り離されている** ので、どちらか一方を編集するときに他方への導線を足さないこと。

- **`polymode.jp/`（メインサイト）** — 顧客向け。他プラットフォームの会社紹介から流入する前提で、`index.html` / `about.html` / `services.html` / `ai-onboarding.html` の4ページ構成。共通の `_layouts/default.html` + ダークテーマで装飾。**IR への導線は持たない**（navbar・footer・CTA いずれにも IR リンクは置かない）。
- **`polymode.jp/ir/`（電子公告）** — 会社法上の電子公告専用。検索流入や宣伝対象ではない（`<meta name="robots" content="noindex">`）。`layout: null` でメインサイトのレイアウトを使わず、白背景・サンセリフの簡素な法務文書スタイルで完全に独立。メインサイトへの戻りリンクも持たない。連絡先は `site.contact.e_mail` のみ提示する。

## メインサイトのコンテンツ方針（重要な前提）

2026-12 に作り直した（ロゴ・配色・文章をまとめて変えた。本人が見本から選んだ）。文言を編集するときは以下の前提を崩さないこと。

- **3本立て**: ①受託開発（主役。業務システム・Webアプリ、必要なら LLM・AI エージェントを組み込む）、②業務効率化支援（業務の棚卸し・既製のサービスの選定と導入・サービスどうしの連携・AI での省人化。個別見積もり）、③AI導入支援（少人数の会社向けの定額メニュー）。ファーストビューの3本の帯の名前もこの3つ。
- **価格**: 受託開発は **参考価格**（試作 20万円〜・本番 80万〜500万円・運用 月額5万円〜）で、「目安／個別にお見積もり」を必ず併記する。業務効率化支援は棚卸し 15万円〜、導入と連携はお見積もり。AI導入支援は **定額**（お試し10万円・初期導入35万円〈業務を1つ足すごとに10万円〉・月額8万円〈作業は月8時間まで〉）で、「表示の価格が総額（消費税は別途いただかない＝免税事業者）」と「環境により個別にお見積もり」を併記する。同時に受ける件数の上限は書かない。
- **代表者の見せ方**: 年齢・学生属性（「現役学生」など）と、始めた年（「2024年から」など）は出さない。**年数を盛らない**（以前の「LLM 開発に3年従事」は実際より長かったので消した）。学歴・42Tokyo・取り組んできたこと・設立など、確かめられる事実だけを書く。
- **事例**: 顧客名を伏せ、業務軸で一般化する。**インターン先の仕事は Polymode の事例として載せない**（以前の4件はインターン先の仕事だった）。自社サービス（スワブロ・過去ポスト診断）は、サービスの精度が上がるまで載せない。
- **書き方**: 決まり文句（「一気通貫」「選ばれる理由」「先進技術で未来を創造」）、英語の飾り小見出し、絵文字、感嘆符は使わない。実績・件数・顧客の声は事実のものだけ。成人向けの事業には一切触れない。

## デザイン（2026-12）

- **世界観**: 生成りの紙（`--paper #f7f5ef`）に墨緑の文字、強調は深緑（`--green #1e5c45`）1色。山吹（`--yellow`）と朱（`--red`）は帯・札・キャラだけ。点線（丸い点）がサイトの印で、区切り・下線・囲みはすべて同じ点で描く。
- **書体**: 本文 Zen Kaku Gothic New、数字と英字の飾り（番号・メール）は Young Serif（ロゴの社名と同じ）。見出しは 500 まで。
- **ロゴ**: ヘッダー・フッターの SVG（`_includes/navbar.html`・`footer.html` に直書き）。原本は保管庫側の `logo.json`。
- **カメレオン（F1〜F8 の一家）**: 各節の端から「ぴょこっ」と顔を出す（`.peek`。スクロールで見えたら上がり、墨色から立っている面の色に変わる）。色の決まりは「紙の上では立っている面の色、色の面の中ではその面の相方の色」。ファーストビューでは、帯ごとに同じ絵を重ねて `clip-path` で切り、帯をまたぐと色が変わる。`prefers-reduced-motion` では動かさない。
- 1ページに出すカメレオンは多くても10匹くらいまで。ループする動き・跳ねる動きは入れない。

## ローカル開発

GitHub Pages と同等の Jekyll ビルドで確認する場合:

```bash
bundle exec jekyll serve
```

Jekyll を入れずに静的ファイルだけ確認する場合（Liquid タグは未展開のまま表示される点に注意）:

```bash
python3 -m http.server 8000
# または
npx http-server
```

## アーキテクチャ

Jekyll の標準構成に従ったテンプレート駆動の静的サイト。

- **`_config.yml`** — サイト全体の設定と会社情報（`site.company.*`、`site.contact.*`）を一元管理。代表者名・住所・資本金などを変更する場合は必ずここを編集する（各 HTML にハードコードしない）。`ir/index.html` も Liquid 経由でここから値を引いている。
- **`_layouts/default.html`** — メインサイトの各ページ専用の外枠。`head` / `navbar` を include し、`{{ content }}` の後に `contact` と `footer` を差し込む。Cloudflare Web Analytics の読み込みもここ（IR には入れない）。`ir/index.html` はこのレイアウトを使わない（`layout: null`）。 `</body>` の直前に Cloudflare Web Analytics（Cookie なしのアクセス解析）のビーコンを置いているので、メインサイトの全ページが計測される。**IR（電子公告）には計測を入れない**（法定の公告ページで、宣伝・集客の対象ではないため）。
- **`_includes/`** — `head.html`（meta・Google Fonts・favicon・CSS）、`navbar.html`（ロゴ・ナビ・スマホのメニュー〈`<details>`〉）、`contact.html`（どのページも最後に出る「ご相談」の節。番号は front matter の `contact_num`）、`footer.html`（サイトマップと、カメレオンを出す・メニューを閉じる inline JS）。
- **メインサイトのページ**（`index.html`, `about.html`, `services.html`, `ai-onboarding.html`）— front matter（`layout: default`, `title`, `description`）+ ボディ。`title` は head で `{{ page.title }} | Polymode Inc.` の形に整形される。
- **`ir/index.html`** — 完全独立の単一HTMLページ。`layout: null` を front matter に指定し、`<!doctype html>` から自前で書く。スタイルは外部 CSS を読まず inline `<style>` で完結（メインサイトのダークテーマ CSS Variables には依存しない）。
- **`css/style.css`** — メインサイト専用の CSS。冒頭の `:root` の変数（色 `--ink` `--green` `--yellow` `--red` `--paper`、余白 `--s1`〜`--s8`、左右の端 `--edge`、点線 `--dot`）を使い回す。カメレオンの線の色は `--k`（体）・`--a`（枝）で、面ごとに差し替える。IR ページからは参照しない。

### コンテンツ編集時の注意

- **メインと IR を相互リンクしない**（[サイト構造](#サイト構造重要な前提) 参照）。ナビ／フッター／CTA に IR リンクを足さない。IR ページからメインへの戻りリンクも足さない。
- ナビ／フッターのリンクを増減する場合は `_includes/navbar.html` と `_includes/footer.html` の両方を更新する。
- ページ間リンクは Jekyll の `{{ site.baseurl }}` を前置すること（navbar/footer はこの方式）。
- 新しい決算公告を追加する際は、`ir/term<期>.html`（貸借対照表と注記。`ir/term1.html` を雛形にする。`layout: null`・inline style）を置き、`ir/index.html` の `<tbody>` 内に行を追記する。公告は5年間載せ続けるので、過去の期のページとURLは消さない。
- 事例は `index.html` と `services.html` の両方にある（同じ文面）。**顧客名を伏せて業務軸で一般化** し、固有名詞は出さない。足すときは両方を直す。
- 会社情報（代表者名・住所・資本金・事業内容）は `_config.yml` の `site.company.*` から引く。`representative`・`address` は電子公告（ir/）が使うので書式を変えない（メインサイトは `representative_name`・`postal`・`address_line` を使う）。
