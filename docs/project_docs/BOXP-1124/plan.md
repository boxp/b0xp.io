# BOXP-1124: Renovate の新版にリリース後 3 日の待機を付ける

## 目的

boxp 配下で Renovate を運用している現役 repo の新版の待ち期間を、原則 `minimumReleaseAge: 3 days` に揃える（arch・lolice は別票）。

## 変更

- `renovate.json` に `"minimumReleaseAge": "3 days"` を 1 行足す。
- devDependencies の minor/patch 自動マージ設定、`rangeStrategy: bump`、グループは変えない。この repo には PR の CI がないので、自動マージは実際には起きず本人が手動で merge している（現状のまま）。
- 新しい例外は足さない。

## 確認

- Renovate 45.20.1 の `--platform=local --dry-run=lookup` を変更前後で比較。今日公開の wrangler 4.171.1 が外れ、3 日以上前の 4.171.0 が提案されることを確認。
- Renovate 45.20.1 の `renovate-config-validator --strict` 成功。

仕様駆動の Lean/TLA+ は対象外（設定 1 行の変更で、判定は Renovate 側の外部動作）。

## 追記: PR 用の検証 workflow

- この repo には PR の CI が 1 本もなく、`renovate.json` だけの PR を機械的に確かめる手段がなかった（Task Board の CI ゲートも「checks なし」で通らない）。
- boxp/dotfiles #94 と同じ形で `.github/workflows/renovate-config.yml` を足す。`renovate.json` と自身を変える PR / main push でだけ走り、`renovate-config-validator --strict`（Renovate 45.20.1 固定）を実行する。secret なし・`contents: read` のみ・Actions は SHA 固定。
- 依存更新の PR では走らないので、Renovate PR の扱い（本人の手動 merge）は変わらない。必須チェックにも登録しない。
