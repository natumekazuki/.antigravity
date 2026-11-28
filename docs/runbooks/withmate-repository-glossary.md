# WithMate Repository Glossaryの接続と診断

WithMateが現在のSessionにGlossary接続を提供する場合に扱う。Antigravityへの供給・対応は前提にしない。用語をいつ登録してよいかは[WithMate利用guide](../guides/withmate.md)、操作方法の正本は現在のSessionが提供するMCP契約と、提供される場合はmanaged `withmate-glossary` Skillである。この配布元でSkill・store・権限表を複製しない。

## 読み取りだけで接続を確かめる

managed HTTPが提供される場合は `withmate-glossary-http`（`/mcp/glossary`）を使い、端末側の永続設定へ手動登録しない。URL・短命tokenを設定・ログへ残さない。永続設定の一覧だけではSessionの一時接続は確認できない。

起動したSessionでMCP toolの公開と、提供される場合はmanaged Skillを確認し、`glossary.list_targets` で許可されたprimary checkoutを読む。Session ID・任意のpath・Additional Directories・別worktreeを対象にすり替えない。`withmate-glossary-v1` のrepository側の正本は `.withmate/glossary.yaml`（schema v1）。ファイルがなくても読取確認で作成しない。schemaやauthorityの差異が問題なら、該当releaseの契約を照合する。managed Skillがあれば本文と `.withmate-managed-skill.json` の `bundleVersion` も照合する。

## 障害を切り分ける

- toolが見えない、またはtransportに接続できない：起動元WithMateと対象Sessionへの供給を確認する。利用不能な場合に限り、現在の操作契約が明示的に許すCLI fallbackを検討する。Sessionのbindingとprimary checkoutを確認できないままwriteしない。
- structuredなauthority・Settings・validationエラー：接続は別経路に変えず、対象・入力を確認する。無効なproactive createや上限超過をexplicit createへ読み替えない。
- revision競合：現在値を読み直して変更目的を再評価する。同じ更新のrevisionだけ差し替えない。結果不明（`effect: unknown`）ならread-backし、新たなwriteを選ぶ前にユーザーへ確認する。

## 手動接続で診断する場合

現在のSessionの操作契約が明示的に対応する場合に限る。Sessionのbinding・対象・権限を確認し、必要な接続情報の実値を固定・複製しない。binding不足は当該Sessionの供給と対応する経路を確認し、別Sessionの値で補わない。managed HTTPと重複登録せず、接続経路を変えて操作対象・承認範囲を広げない。
