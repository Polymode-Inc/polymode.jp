# polymode.jp

株式会社Polymodeの公式ホームページリポジトリ

## 概要

このリポジトリは、GitHub Pagesでホスティングされる「polymode.jp」のソースコードです。
本サイトは **独立した2つの入り口** で構成されています。

- **`polymode.jp/`（メインサイト）** — 受託開発・業務効率化支援・AI導入支援の紹介サイト。生成りの紙と深緑、点線とカメレオンのデザイン（2026-12 に作り直し）。
- **`polymode.jp/ir/`（電子公告）** — 会社法に基づく電子公告専用ページ。法務文書風の簡素な独立デザインで、メインサイトとは相互リンクしません。

## サイト構成

```
polymode.jp/
├── index.html          # トップページ（顧客向け）
├── about.html          # 会社概要（顧客向け）
├── services.html       # 事業内容（顧客向け）
├── ai-onboarding.html  # AI導入支援の定額メニュー（顧客向け）
├── favicon.svg       # ロゴのマーク
├── _includes/          # head・navbar・contact（ご相談の節）・footer
├── css/
│   └── style.css       # メインサイト用の CSS
└── ir/
    └── index.html      # 電子公告（独立ページ・inline style）
```

## デザイン特徴（メインサイト）

- **生成りの紙と深緑**: 地は生成り（#f7f5ef）、文字は墨緑、強調は深緑（#1e5c45）1色。山吹・朱は帯と札とキャラクターだけ
- **点線**: 区切り・下線・囲みを同じ丸い点で描く
- **カメレオン**: 8匹の一家が節の端から顔を出し、立っている面の色に変わる（動きを減らす設定では止まる）
- **書体**: Zen Kaku Gothic New（本文）と Young Serif（番号・メール・ロゴの社名）
- **レスポンシブ**: スマホではナビをメニューにまとめる

IR ページはこのデザインシステムを使わず、白背景・サンセリフの法務文書スタイルで完結しています（`noindex` 指定）。

## 技術スタック

- HTML5
- CSS3（CSS Variables, Flexbox, Grid）
- Vanilla JavaScript（ES6+）
- Jekyll（GitHub Pages 標準）
- GitHub Pages
- Cloudflare Web Analytics（Cookie なしのアクセス解析。メインサイトのみ、`_layouts/default.html` で読み込む。IR には入れない）

## サイトのポジショニング

3本立て。くわしい決まりは `CLAUDE.md` の「メインサイトのコンテンツ方針」。

1. **受託開発**（主役）: 業務システム・Webアプリ。試作 → 本番 → 運用の3段階、参考価格つき
2. **業務効率化支援**: 業務の棚卸し・既製のサービスの導入・連携・AI での省人化
3. **AI導入支援**: 少人数の会社向けの定額メニュー

## ページ詳細

- **トップ（index.html）**: 3本の帯のファーストビュー、受託開発、開発事例、業務効率化支援、AI導入支援、会社と代表、ご相談
- **受託開発と業務効率化支援（services.html）**: つくるもの、進め方と費用（参考価格）、開発事例、業務効率化支援の進め方
- **AI導入支援（ai-onboarding.html）**: こんな方へ、自社での使い方、メニューと価格（定額）、進め方、安心のための決まり
- **会社と代表（about.html）**: 社名の由来、会社概要、代表
- **電子公告（ir/index.html・ir/term<期>.html）**: メインサイトと相互リンクしない独立ページ

## ローカル開発

Liquid（`{{ site.* }}`・`{% include %}`）を使っているので、確認は Jekyll で組み立てる。手元に Ruby が無ければ Docker で:

```bash
docker run --rm -v "$PWD":/src -w /src ruby:3.3-slim bash -c 'gem install -N jekyll:3.10.0 jekyll-seo-tag kramdown-parser-gfm webrick csv base64 bigdecimal logger && jekyll build -d /tmp/site && cp -r /tmp/site /src/.qa_site'
```

静的なファイルだけを見る場合（Liquid は展開されない）：

```bash
# Python 3の場合
python3 -m http.server 8000

# Node.jsのhttpサーバーの場合
npx http-server
```

その後、ブラウザで `http://localhost:8000` にアクセスします。

## デプロイ

mainブランチへのpushにより、GitHub Pagesが自動的に更新されます。

## ライセンス

© 2025 Polymode Inc. All rights reserved.
