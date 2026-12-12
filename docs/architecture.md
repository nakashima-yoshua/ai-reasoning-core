# 設計方針と議論の経緯

## 出発点

AIが好んで使う表現、人が読むときに負荷のかかる表現、AIに渡すと正答率が上がる表現は、別々に調べられる。AIの出力にある特徴が多く現れても、同じ特徴を入力に加えたときの効果は実験で確かめる必要がある。

当初は自然言語の読み書きと推論を二層に分け、親エージェントが読み書き、子が分析を担う案を考えた。既存コードやテスト結果から出発する場合もあるため、推論を中心に置き、複数の入出力をつなぐ設計に広げた。エージェントの親子関係は実装時に選べる。

## 構成案

```mermaid
flowchart TB
    N["自然言語"] <--> I["Semantic IR"]
    P["プログラミング言語"] <--> I
    I <--> C["AI思考レイヤー"]
    I <--> F["形式言語"]
    I <--> D["データ記述言語"]
    I <--> V["図表"]
```

AI思考レイヤーは、与えられた情報を照合し、判断と根拠、矛盾、未確定事項を返す。層の間では外から検査できる[中間表現](semantic-ir.md)を渡す。モデル内部で使われる表現や推論過程の取得を前提にしない。

| 接続先 | 読み取るもの | 書き出すもの |
| --- | --- | --- |
| 自然言語 | 原文、意図、対象読者、条件 | 読者向けの説明、確認事項 |
| プログラミング言語 | 分岐、入出力、既存テスト | 実装案、テスト候補 |
| 形式言語 | 前提、論理式、検証結果 | 制約、Leanなどで検証する命題 |
| データ記述言語 | XMLやJSONの要素と参照 | 対象の形式に沿ったデータ |
| 図表 | 状態、遷移、関係 | MermaidやUMLの図 |

矢印は目指す変換方向を示す。変換先で表現できない情報は元のIDとともに記録する。たとえば図で省略した例外を、図から説明を再生成するときに失わないようにする。

## 既存リポジトリとの分担

連携候補を以下に示す。各プロジェクトの原本にIDと版で戻れるようにする。

| 参照先 | 利用する情報 |
| --- | --- |
| [system-understanding-architecture](https://github.com/nakashima-yoshua/system-understanding-architecture) | システム全体の理解に必要な資料の配置と読み順 |
| [feature-map-workflow](https://github.com/nakashima-yoshua/feature-map-workflow/blob/main/docs/scope-and-boundaries.md) | 機能別のルール、出典、未解決事項 |
| [architecture-decision-system](https://github.com/nakashima-yoshua/architecture-decision-system) | 設計規則による判定と必要な検証条件 |
| [cli-test-mcp](https://github.com/nakashima-yoshua/cli-test-mcp) | 実行したケースと証跡 |
| [quality-gate](https://github.com/nakashima-yoshua/quality-gate) | 対象リビジョンのレビュー準備状況 |

現行コードの挙動と合意済みの要求を区別する。テストが通った事実は、その挙動を業務上承認したという根拠には使わない。日本語の表現規則には既存の `natural-japanese` を活用する案がある。

## Codexへの接続案

- `UserPromptSubmit` で原文の扱いと入力解釈の方針を追加する。
- 分析を委任する場合は `SubagentStart` で出力形式を指定し、`SubagentStop` で必須項目や根拠の参照先を検査する。不備があれば理由を返し、再試行回数に上限を設ける。
- `Stop` では追加の修正を要求できる。既に生成した回答の表示前差し替えは保証できない。表示前の検査が必要な場合は、呼び出し側が `codex exec --output-schema` の結果を受け取り、検査後に文章化し、最終出力も照合してから表示する。

参照先は [Hooks](https://learn.chatgpt.com/docs/hooks) と [Non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode)。導入時に対象バージョンの挙動を確認する。

## 分割を再検討する条件

当面はこのリポジトリで中間表現と変換の試作を管理する。複数の利用先が独立した版管理を必要としたら `semantic-ir` の分離を検討する。ジョブの隔離、再開、再試行などを複数の用途で運用する段階で `ai-workflow-engine` の必要性を再評価する。
