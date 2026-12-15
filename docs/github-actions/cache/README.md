# GitHub Actions Cache

GitHub Actions のキャッシュ関連資料を集約します。個別資料は内容・目的ごとにサブディレクトリへ配置してください。

## Directory map

- [investigation/](investigation/README.md) — 調査対象、観測事実、ログ
- [analysis/](analysis/README.md) — 数値分析、比較、原因分析
- [proposals/](proposals/README.md) — 改善案、設計、実施計画
- [history/](history/README.md) — 実施した変更と検証結果

## 現時点で共有されている調査前提

以下は作業引き継ぎ時点の情報です。新しいログや調査資料で再確認し、確定事項と仮説を分けて更新してください。

- キャッシュ使用量の表示として、合計 9.23 GB / 10 GB、Windows Visual Studio x64 約 5.9 GB、Windows Ninja ARM64 約 3.3 GB が共有されている。
- Windows では build ディレクトリ全体を actions/cache で保存し、Linux / macOS では sccache を使用している構成が確認されている。
- Windows キャッシュキーには github.sha が含まれており、コミットごとに新しい不変キャッシュが作成される可能性がある。
- macOS のビルドが遅いという前提は置かない。主な懸念は Runner の同時実行枠と占有時間。
- キャッシュの消失・退避の原因は、実際のログとキャッシュ履歴を確認するまで断定しない。
