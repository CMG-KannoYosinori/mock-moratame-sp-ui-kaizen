# Modern BEM coding rules

このリポジトリの CSS は `Modern BEM`（Block / Element / Modifier）で命名・設計する。

## 命名

- Block: `.block-name`（kebab-case）
- Element: `.block-name__element-name`
- Modifier: `.block-name--modifier-name`

## State vs Modifier

- 静的な見た目の違い: `--`（Modifier）
- 動的な状態: `is-*` または `data-*`
  - 例: `.button.is-loading`、`.button[data-disabled="true"]`

## 禁止

- Element をさらにネストした命名（孫要素をクラス名で表現しない）
  - NG: `.block__el__el__text`
- 親側から別 Block の子を直接スタイリングしない（カプセル化を壊さない）
  - NG: `.card .button { ... }`

## 責務分離

- 余白や配置（`position` / `margin` など）は Block 内の Element（または layout 側のクラス）に閉じ込める
- Block ルートにページコンテキスト依存の絶対配置を持たせない

## ファイル構成

`src/styles/` は [doc-modern-bem](https://github.com/YoshinoriKanno/doc-modern-bem) に従う。1 Block = 1 ファイル（`blocks/_button.scss` など）。エントリは `theme-2026-components.scss`（共通）、`theme-2026-signup.scss`（登録固有）、`drawer.scss`。

- 再利用 UI → `blocks/`
- 配置・ぶら下げなどコンテキスト依存 → `layout/`
- 単一プロパティの汎用クラス → `utilities/`（例: `.u-bold`）
- トークン → `foundation/`

## ユーティリティ

Block に閉じない単一責務の見た目（太字など）は `utilities/` に置き、接頭辞 `u-` を付ける。`blocks/` には置かない。
## Block の粒度（細かく分けすぎない）

Block は **再利用する UI コンポーネントの単位**。見た目や役割が近いだけの断片を新規 Block にしない。

### 新規 `blocks/_*.scss` を足す前に確認すること

1. **既存 Block の Element / Modifier で足りないか** を先に検討する
2. 足りるなら既存ファイルに足す（例: `.form-note--info`、`.field__error`）
3. 次のようなものは **新規 Block にしない**
   - 既存の灰面ボックスと色・文言だけ違う箱（→ Modifier）
   - 既存項目のラベル行・値・項目エラーだけ（→ その Block の Element）
   - `padding` / `margin` / ぶら下げインデントだけ（→ `layout/` または親 Element）
4. 新規 Block にしてよいのは、**他ページでも独立して使い回す部品**（ボタン、ステッパー、ニックネームチェックなど）に限る

### まとめ済みの例（踏襲すること）

| Block | 含めているもの |
|---|---|
| `.field` | `__header` / `__caption` / `__value` / `__error`、確認行は `--confirm` |
| `.form-note` | 警告注記（既定）／`--info`／`--consent`／`--hanging` |
| `.hanging` | `layout/_hanging.scss`（Block ではない） |

迷ったら **既存ファイルを増やす** 方を選ぶ。ファイルを増やさない。

## 参考

- https://github.com/YoshinoriKanno/doc-modern-bem
