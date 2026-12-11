# ルールの同期（Cursor / Claude Code）

エージェント向けルールは 2 か所にある。片方を追加・変更・削除・改名したら、もう片方にも同じ変更を反映する。依頼がなくても行う。

| ツール | 場所 |
|---|---|
| Cursor | `.cursor/rules/*.mdc` |
| Claude Code | `.claude/rules/*.md` |

## 対応のさせ方

- ファイル名は拡張子以外そろえる（例: `modern-bem.mdc` と `modern-bem.md`）
- 本文は同じにする。違ってよいのは次の 2 点だけ
  - `.mdc` には先頭にフロントマター（`description` / `alwaysApply: true`）を付ける。`.md` には付けない（`paths` を書かなければ常に読み込まれる）
  - ルール同士の参照は、それぞれの拡張子で書く（`.cursor/rules/` 側は `*.mdc`、`.claude/rules/` 側は `*.md`）
- 両方への変更は同じ Why なので、1 コミットにまとめる
