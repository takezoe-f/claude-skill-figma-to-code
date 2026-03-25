# Figma to Code

Figma デザインから高精度な UI コードを自動生成する Claude Code スキル。コンポーネントの一意特定によるコンテキスト削減と、Human-in-the-loop の計画レビューで、デザイン通りの実装を実現します。

## 機能

- Figma MCP 経由でデザイン情報（メタデータ・デザインコンテキスト・スクリーンショット）を自動取得
- 既存コンポーネントの自動検出と再利用（Figma Information コメントによる照合）
- Human-in-the-loop による実装計画レビュー（コンポーネントツリー・既存/新規の分類）
- Figma バリアントから TypeScript props への自動マッピング
- デザイントークン・アクセシビリティ・レスポンシブ対応を含むコード生成

## 前提条件

- Figma MCP サーバー（`figma` または `figma-desktop`）が接続済みであること
- Figma URL（node-id を含む）が提供されること

## インストール

```bash
# Claude Code のスキルディレクトリにクローン
git clone https://github.com/takezoe-f/claude-skill-figma-to-code.git ~/.claude/skills/figma-to-code/
```

## 使い方

以下のようなフレーズで起動します：

- `Figmaから実装して` + Figma URL
- `デザインをコードにして`
- `このデザインを実装して`
- `UIを実装して` + Figma リンク
- `/figma-to-code`

## ライセンス

MIT
