# theme-2026 の運用

既存 CSS の上に重ねるスキン上書き。ソースは Sass（[Modern BEM の構成](https://github.com/YoshinoriKanno/doc-modern-bem)）。ページが読むのはコンパイル後の CSS。命名は `modern-bem.md` に従う。

## エントリ（共通 / ページ固有）

| 出力 | 役割 |
|---|---|
| `theme-2026-components.css` | 再利用コンポーネント（button / input / field / check など）。各フローで共通して読む |
| `theme-2026-signup.css` | 会員登録フロー固有（nickname-check / stepper）。登録ページだけ |
| `theme-2026-login.css` | ログインフロー固有（login-social / login-links）。ログインページだけ |

- 共通コンポーネントの体裁変更は全フローに意図的に波及させる
- ページ固有のセレクタを components に書かない
- 購入等を足すときは同様にフロー固有エントリを追加する

## 読み込み対象

- **jQM なしの改善モックにのみ** ページ単位で `<link>` する（比較用の `*-jqm` には載せない）
- 登録系の例: components → signup の順／ログイン: components → login の順
- `BaseLayout` や共通テンプレートへの一括追加は **しない**
- 読み込み順: 本番 CSS → `theme-2026-components.css` → フロー固有 CSS


## 接頭辞・スコープ

現在はクラス名に接頭辞（`t26-` 等）やスコープセレクタ（`body.no-jqm`）を付けていない。jQM ありページには読み込まれない前提のため。

以下のいずれかに該当する場合は接頭辞またはスコープセレクタの導入を検討すること:

- jQM ありページにも読み込む必要が出た場合
- PHP テンプレートで読み込み対象の制御が難しい場合
- サイト全体のスキン置き換えとして拡大する場合

詳細は `docs/theme-2026-caution.md` を参照。

## メディアクエリ

セレクタ内に `@media` をネストする。ネストはブロック末尾に置く。ブレークポイントの単位は **px**（プロパティの長さは rem）。Sass が納品 CSS ではフラット化する。

```scss
.page-content {
  padding-right: 1rem;
  padding-left: 1rem;
  @media (min-width: 768px) {
    padding-right: 2rem;
    padding-left: 2rem;
  }
}
```

## Stylelint

- `stylelint-config-recess-order` でプロパティ順を強制
- `property-no-vendor-prefix: true`
- 対象: `src/styles/**/*.scss`
