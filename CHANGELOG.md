# 変更履歴

## 第1.0版（2026年12月8日）

初回投入。

- `README.md`：リポジトリの目的、フォルダ構成、使い方、注意事項
- `docs/design.md`：システム全体設計の要約（4層構成、役割、データモデル、処理フロー、平日基準）
- `rules/common-rule.md`：共通ルール（質問は1回に最大2つまで、5W2Hを段階的に埋める、未確認の扱い）
- `rules/format.md`：統一フォーマット（報告原文／確認済み事実／5W2H充足状態／タスク候補／AIメモ）
- `rules/member-prompts.md`：担当者向け提示文カタログ
- `ai/`：AIごとの設定方法と指示文（Claude／Gemini／ChatGPT／Apps Script／貼り付け用）
- `templates/sheet-structure.md`：大元スプレッドシート9タブの構造定義
- `templates/csv/`：各タブのヘッダーのみのCSV 9ファイル
- `sample/sample-case.md`：架空のサンプル事例1件
