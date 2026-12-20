# Antigravity 個人設定（WithMate用）

`natumekazuki/.antigravity` は、WithMate で使う共通作業規約・用途別ガイド・テンプレート・Skill を Antigravity 向けに配布するリポジトリである。作業時に常時読み込む入口は [rules/working-agreements.md](rules/working-agreements.md)。Antigravity 単体 CLI・アプリを作業環境には使わず、組込みのサブエージェント・ワークフロー・スケジュール機能（`invoke_subagent`・`define_subagent`・`run_workflow`・`swarm`・`schedule`）も使用しない。

## 構成

| 探したいもの | 場所 |
| --- | --- |
| 作業中の判断・条件付き参照 | [共通入口](rules/working-agreements.md)、[用途別ガイド](docs/guides/) |
| 専門手順 | [配布Skill](skills/) |
| 記入例・履歴 | [記入例](templates/)、[リリースノート](docs/releases/README.md) |

## 管理先とリリース境界

他のプロジェクトでも参照する `rules/working-agreements.md` や用途別ガイドには、共通の作業規約だけを記載する。本リポジトリ固有の保守手順は、この README に置く。

- 課題・残件の管理先は [GitHub Issues](https://github.com/natumekazuki/.antigravity/issues)（外部書き込みは共通入口の承認範囲に従う）。統合先は `main`。
- `vMAJOR.MINOR.PATCH` タグが指すコミットを配布版とし、維持対象は各タグのリリースノートで明示した契約と配布 Skill 名・配置入口とする。破壊的な契約変更は major、互換な変更は minor／patch を上げ、[一覧](docs/releases/README.md) と版別ノートおよび GitHub Release を揃える。
- WithMate の変更を共通規約に反映するときは、前回の確認版から対象版まで、途中のプレビューも含めて変更点を照合する。確認した WithMate の版の範囲と反映内容を、本リポジトリの版別リリースノートに記録する。
- [`.gitignore`](.gitignore) はファイル単位の許可リスト方式とし、実設定・認証・生成物は追跡しない。変更時は `git ls-files -z | git check-ignore -z --no-index --stdin` で誤除外がないことを確認する。

### 版更新のマージ後

1. 既定ブランチに版更新が入った時点のコミット（実統合 SHA）を特定する。PR の作業ブランチ先端や後続の変更が入った既定ブランチ先端で代用しない。統合結果をレビュー済みの全差分と照合し、版番号・リリース一覧・版別ノートが揃っていることを確認する。PR と実統合 SHA の CI を確認し、チェックなしは成功と区別して記録する。
2. マージの承認とは別に、対象版のタグ作成・push・GitHub Release 公開のうち、明示承認を得た操作だけを行う。ローカルと `origin` の同名タグが注釈付きで実統合 SHA を指すか、公開済みの Release の版・本文が一致するか、下書きがないかを確認する。一致するものは再作成しない。不一致、CI の失敗・未確認、判断待ち、下書きがあれば、上書きや付け替え、下書きの公開をせず、該当する操作を保留して相談する。
3. 両方にタグがなければ実統合 SHA に注釈付きタグを作り、`origin` にない対象タグだけを通常の push で送る。`origin` にだけ一致するタグがあれば、作り直さずそのタグをローカルに取得する。`origin` のタグが実統合 SHA を指すことを確認してから、Release が未公開ならタグ名をタイトル、該当版のノートを本文にして公開する。
4. ローカルと `origin` のタグの参照先、公開済みの Release の版・本文・URL と Latest 表示の整合を再確認し、版・実統合 SHA・CI・タグと公開の結果・URL・残件を報告する。

## プロバイダー共通の規約と固有の設定

Codex・Claude・OpenCode・Gemini で共通に使う作業規約・用途別ガイド・テンプレート・共通 Skill は、`.codex` を正本とし、各プロバイダーで共通部分の内容を一致させる。入口ファイル名・ホームパス・設定形式・Skill frontmatter の自動起動制御キー・Hook・モデル指示などは、各プロバイダーの契約に合わせる。認証・実設定・WithMate が供給する一時接続情報・managed Skill は同期しない。

## WithMateでの配置と設定

配置先は OS ユーザーホーム直下の `~/.gemini/config/`（CLI 固有設定 `~/.gemini/antigravity-cli/` は本配布の対象外）。WithMate の運用手順は `v10.0.0-preview.2` の契約を前提とする。

- `rules/working-agreements.md`、`docs/guides/`、`templates/`、`skills/` を同じ相対配置で揃える。
- モデル・Depth の選定は WithMate の `Selection Policy` と実カタログで行い、Session／Glossary MCP も WithMate が Turn ごとに供給する（`mcp_config.json` へ一時接続を永続登録しない）。Antigravity 組込みのサブエージェント・スケジュール機能は共通入口と [WithMate運用原則](docs/guides/withmate.md) に従い一切使わない。
- 配布する Skill は [design-ui-information](skills/design-ui-information/)、[relaygraph](skills/relaygraph/)、[audit-codex-work-quality](skills/audit-codex-work-quality/)、および明示起動専用の [japanese-tech-writing-review](skills/japanese-tech-writing-review/)・[natural-japanese](skills/natural-japanese/)（権利表示は [NOTICE](skills/natural-japanese/NOTICE)・[LICENSE](skills/natural-japanese/LICENSE)）。`agents/openai.yaml` は正本（`.codex`）との一致を保つメタデータとして保持する。
