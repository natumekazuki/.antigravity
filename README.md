# .antigravity — Antigravity 共通常用ルール

`.antigravity` は公開repositoryの名前であり、インストール先ではない。個人スコープで使うときは OS ユーザーhome直下の `~/.gemini/config/` に配置する。常時読み込む入口は [rules/working-agreements.md](rules/working-agreements.md) の一つとし、そこから条件に応じて `docs/` のガイドを読む。配置と起動条件は Antigravity 公式の [Rules](https://antigravity.google/docs/rules/) と [Customization discovery](https://antigravity.google/docs/customization-discovery/) に従う。

Gitでは [許可リスト](.gitignore) にファイル単位で記載したREADME、無視規則、共通ルール、ガイド、記入例、Skillだけを管理する。実設定、機密、生成物、プロジェクト情報は追跡せず、追加時も対象ファイルを名指しでstageする。CLIも共通ルールを参照するが、[CLI固有の設定](https://antigravity.google/docs/cli/using/#settings)は別rootの `~/.gemini/antigravity-cli/` にあり、この配布では設定・追跡しない。Provider固有の選定・Nativeの運用はこの規約で決めない。

個人スコープへの配置では `rules/`、`docs/`、`templates/` の相対配置を保つ。[ADR](templates/adr.md)、[レビュー記録](templates/review.md)、[PR本文](templates/pull-request.md)の記入例は、必要な部分だけ使う。

コードコメントは[コードコメント規約](docs/guides/code-comments.md)に従い、コードだけでは読み取れない理由や制約があるときに書く。テストの追加・変更・削除は[テスト変更と保持の判断](docs/guides/test-changes.md)に従う。リリースでは[開発ガイド](docs/guides/development.md#リリースと完了公開の判断)に従い、Gitタグと[リリースノート](docs/releases/README.md)を揃える。

## Skills

個人スコープで使うときは、`skills/<name>/` をディレクトリごと `~/.gemini/config/skills/<name>/` に配置する。共通ルールとガイドを含め、配布元の相対配置を保つ。Antigravity App・CLIはこの場所から `SKILL.md` を検出し、`/<name>` で起動できる。公式の [Agent skills](https://antigravity.google/docs/skills) を参照。CLIで名前が重複する場合は、CLI専用のSkillディレクトリが優先される。

| Skill | 用途・依存関係 |
| --- | --- |
| [design-ui-information](skills/design-ui-information/SKILL.md) | UIの情報設計・実描画確認。[UI guide](docs/guides/ui.md) と製品側の規約を使う。 |
| [natural-japanese](skills/natural-japanese/SKILL.md) | 一般文書の執筆・推敲・自然さ診断。補助スクリプトは `uv` とPython 3.10以上を利用する。依存パッケージは各スクリプトに宣言され、試験的な診断には別途モデルが必要。 |
| [japanese-tech-writing-review](skills/japanese-tech-writing-review/SKILL.md) | 日本語技術文書の論証・構成・Markdown表記。追加CLIは不要。 |
| [relaygraph](skills/relaygraph/SKILL.md) | RelayGraph採用済みrepositoryの関係・変更影響の調査と宣言の検証。既存の `relaygraph` CLIを利用する。 |
| [audit-codex-work-quality](skills/audit-codex-work-quality/SKILL.md) | 固定期間のCodex作業の監査。Python 3.11以上、`sqlite3` CLI、対象のCodex sessionsとWithMate DBが必要。Antigravity自身の記録は監査対象外。 |

`agents/openai.yaml` は移植元のCodex用metadataとして保持する。Antigravityの起動制御には使わない。文章系2件と監査の明示依頼条件は各 `SKILL.md` に記載している。

natural-japaneseの同期元・版・権利表示は [NOTICE](skills/natural-japanese/NOTICE) と [LICENSE](skills/natural-japanese/LICENSE)、技術文書Skillの同梱資料は [出典とライセンス](skills/japanese-tech-writing-review/references/sources.md) を参照。natural-japaneseのNOTICEに記載された同期スクリプトはCodex側のもの。校正用の `calibrate.py` が参照する同期元の `corpus/` は同梱しない。いずれも通常の執筆・診断の実行依存ではない。

natural-japaneseは公開前の `git diff --check` に合わせ、`references/doctypes/memo.md` と `scripts/{lint,outline,terms}.py` の余分な末尾空行だけを除いている。

共通ルールとSkillの移植元は [Codex共通運用ルールの `52a7aa38ec7b0414cfc91e1c79a0a28d02b654cb`](https://github.com/natumekazuki/.codex/tree/52a7aa38ec7b0414cfc91e1c79a0a28d02b654cb)。共通の判断基準とSkillの用途を維持し、配置と実行環境に必要な参照を調整している。ルールとSkillの読み込みに移植元のcheckoutは不要。

## MCP

この配布には永続MCP設定を含めない。WithMate 7.1系がAntigravityのTurnに渡す管理Session・Glossary MCPは、ACP接続時に供給される。Turn限定の接続情報を `mcp_config.json` へ登録せず、managed `withmate-glossary` Skillも複製しない。接続確認は当該WithMate Sessionのtoolを使う。その他の永続MCPが必要な場合は、個人またはworkspaceスコープを選び、[AntigravityのMCP仕様](https://antigravity.google/docs/mcp) に従って配布とは別に設定する。
