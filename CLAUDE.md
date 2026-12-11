# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## 概要

モラタメ SP（`www.moratame.net`）の会員登録・ログイン画面を改善するための、静的 UI モック。Astro で HTML を生成する。CSS / JS / 画像などの本番アセットはリポジトリに置かず、本番サイトから絶対 URL で読み込む。リポジトリで持つのは、改善用スキン（theme-2026）の Sass と、少しの JS だけ。

コーディング規約（命名・ファイル名・CSS 設計・コミット）は `.claude/rules/` にあり、自動で読み込まれる。`.cursor/rules/` と内容を同期する（`rules-sync.md`）。

## コマンド

```bash
npm run dev        # 開発サーバ（バックグラウンド起動と後片付けは AGENTS.md）
npm run build      # dist/ に静的 HTML を出力
npm run preview    # dist/ をプレビュー
npm run lint:css   # stylelint（src/styles/**/*.scss）
npx stylelint src/styles/blocks/_button.scss        # 1 ファイルだけ lint
npx stylelint "src/styles/**/*.scss" --fix          # プロパティ順を自動修正
```

テストはない。変更の確認は、ブラウザで該当ページを開いて行う。一覧は `/`（`src/pages/index.astro`）。ページを足したら、この一覧にもリンクを足す。

## アーキテクチャ

### CSS / JS の配信は独自インテグレーション

`integrations/copy-styles-scripts.mjs` が、Astro / Vite の通常の CSS 処理とは別に、次のことをする。

- **開発時**: `/styles/<name>.css` へのリクエストを受けると、`STYLE_ENTRIES` に対応する Sass エントリをその場でコンパイルして返す。`/scripts/*` は `src/scripts/` をそのまま返す。Vite より先に処理するよう、ミドルウェアの先頭に入れている
- **ビルド時**: Sass エントリを `dist/styles/*.css` にコンパイルし、`src/scripts/` を `dist/scripts/` にコピーする。そのあと、全 HTML の `/styles` `/scripts` `/s` `/ui` `/icons` を相対パスに書き換え、CSS 内の `/icons/` も相対パスにする

このため:

- ページからは `<link slot="head" rel="stylesheet" href="/styles/theme-2026-components.css" />` のように、サイトルートからのパスで参照する。`import` しない
- **Sass エントリを新しく作ったら `STYLE_ENTRIES` に登録する**。登録しないと 404 になる
- `base` は設定していない。GitHub Pages（リポジトリ名配下）でも Live Server でも、相対パスへの書き換えでリンクが切れないようにしている
- `build.format: 'preserve'` なので、`src/pages/s/contents/signup-form.astro` は `/s/contents/signup-form.html` になる。URL は本番と同じ

### ページの組み立て

- `src/layouts/BaseLayout.astro` が、本番と同じ `<head>`（jQuery・Smart Banner・本番 CSS）を出す。jQuery Mobile は props で切り替えられ、既定は「なし」
- ヘッダー・ドロワー・フッターは `src/components/`。jQM ありとなしの両方に対応するため、`engine="css"` / `engine="jqm"`（既定は `jqm`）で出力が変わる
- ページは 2 系統ある: 改善モック（theme-2026 を読む・jQM なし）と、比較用の現行コピー（`*-jqm` など・theme-2026 を読まない）。theme-2026 の CSS は `BaseLayout` ではなく、ページごとに `<link>` する

### theme-2026 の Sass

`src/styles/` は Modern BEM 構成（`foundation/` → `blocks/` → `layout/` → `utilities/`）。エントリはフローごとに分かれている。

- `theme-2026-components.scss` — 全フロー共通
- `theme-2026-signup.scss` / `theme-2026-login.scss` — 各フロー固有
- `drawer.scss` — jQM なしのドロワー
- `ui.scss` — `/ui/` の UI ライブラリー（見本ページ）専用

Block を変更したら、`src/pages/ui/` の見本も更新する。混入リスクなどの注意は `docs/theme-2026-caution.md`。

## デプロイ

`main` または `improve/signup-form` に push すると、`.github/workflows/deploy.yml` が GitHub Pages にデプロイする（`withastro/action`、Node 22）。
