# .antigravity — Antigravity 共通常用ルール

`.antigravity` は公開repositoryの名前であり、インストール先ではない。個人スコープで使うときは OS ユーザーhome直下の `~/.gemini/config/` に配置する。常時読み込む入口は [rules/working-agreements.md](rules/working-agreements.md) の一つとし、そこから条件に応じて `docs/` のガイドを読む。配置と起動条件は Antigravity 公式の [Rules](https://antigravity.google/docs/rules/) と [Customization discovery](https://antigravity.google/docs/customization-discovery/) に従う。

Gitでは [許可リスト](.gitignore) のREADME、無視規則、共通ルールとガイドだけを管理する。実設定、機密、生成物、プロジェクト情報は追跡せず、追加時も対象ファイルを名指しでstageする。CLIも共通ルールを参照するが、[CLI固有の設定](https://antigravity.google/docs/cli/using/#settings)は別rootの `~/.gemini/antigravity-cli/` にあり、現時点ではこの配布で設定・追跡しない。将来必要になった項目に限り、実値を含まないサンプルの要否を相談する。Provider固有の選定・Nativeの運用はこの規約で決めない。

移植元: Codex共通運用ルール `18b8f74e016b1e99729b53a5782f33261278fc9a`。共通の判断基準は維持し、入口と参照先の配置、実行環境が提供する機能の扱いだけを調整している。運用時に移植元は不要。
