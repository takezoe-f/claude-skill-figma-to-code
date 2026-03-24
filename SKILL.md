---
name: figma-to-code
description: >
  Figma デザインから高精度な UI コードを自動生成するスキル。
  コンポーネントの一意特定によるコンテキスト削減と、Human-in-the-loop の計画レビューで
  AIの空間認知の弱点をカバーし、デザイン通りの実装を実現する。
  トリガー: Figma URL が提供された時、「Figmaから実装」「デザインをコードに」
  「このデザインを実装して」「Figma to code」「/figma-to-code」
  「UIを実装して」+ Figma リンク、Figma デザインの実装依頼全般。
  Figma MCP サーバー接続が必要。
metadata:
  mcp-server: figma, figma-desktop
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - Task
---

# Figma to Code - UI デザイン要件定義と実装

Figma デザインから UI コンポーネントの要件定義を行い、高精度な実装を支援するスキル。

## 設計思想

AIがFigma通りに実装できない主な原因は2つ:

1. **コンテキスト過多**: ページ全体を一度に処理すると情報量が多すぎて精度が低下する
2. **空間認知の限界**: デザインの意図（レイアウト・余白・親子関係）を正確に汲み取れない

これを解決するために:
- **コンポーネントの一意特定** → 既存コンポーネントの詳細取得をスキップしコンテキスト削減
- **Human-in-the-loop** → 実装前に計画をレビューし、AIの空間認知ミスを人がカバー

## 前提条件

- Figma MCP サーバーが接続済みであること
- ユーザーが Figma URL（node-id を含む）を提供すること
  - URL形式: `https://figma.com/design/:fileKey/:fileName?node-id=X-Y`
- **または** `figma-desktop` MCP 使用時: Figma デスクトップアプリでノードを選択済み

### MCP サーバー未接続の場合

Figma MCP ツール呼び出しでエラーが発生した場合、以下を案内:

```
Figma MCP サーバーが接続されていません。

セットアップ手順:
1. Figma デスクトップアプリを起動
2. MCP サーバーをインストール: https://developers.figma.com/docs/figma-mcp-server
3. Claude Code を再起動

リモートサーバーの場合:
  claude mcp add --transport http figma https://mcp.figma.com/mcp
```

## 実行フロー

### Phase 1: 情報収集

1. Figma URL（node-id を含む）を確認
2. URL から fileKey と nodeId を抽出
   - URL: `https://figma.com/design/kL9xQn2VwM8pYrTb4ZcHjF/DesignSystem?node-id=42-15`
   - fileKey: `kL9xQn2VwM8pYrTb4ZcHjF`
   - nodeId: `42-15`（ツール呼び出し時は `42:15` に変換）
3. ブランチ URL の場合は branchKey を fileKey として使用
   - `figma.com/design/:fileKey/branch/:branchKey/:fileName` → branchKey を使用

### Phase 2: 既存コンポーネントの確認

**目的**: 既存コンポーネントを特定し、Figma からの詳細取得をスキップしてコンテキストを削減する。

1. プロジェクトのコンポーネントディレクトリを走査
   - 一般的なパス: `components/ui/`, `src/components/`, `app/components/`
2. 各ファイルの先頭コメントから Figma 情報を抽出

   ```typescript
   /**
    * Figma Information:
    * URL: https://www.figma.com/design/ABC123/MyDesign?node-id=11-3265
    * fileKey: ABC123
    * node-id: 11-3265
    */
   ```

3. 新規追加する Figma ノードの情報と照合し、同一コンポーネントを特定
   - **fileKey + node-id が一致** → 既存コンポーネントを再利用（詳細取得スキップ）
   - **Figma 情報がない** → コンポーネント名やプロパティから再利用可能性を判断

### Phase 3: Figma デザイン情報の取得

**新規コンポーネントのみ詳細取得する。既存コンポーネントの詳細取得はスキップ。**

#### Step 1: メタデータ取得（必須・最初）

```
get_metadata(fileKey, nodeId)
```

抽出する情報:
- コンポーネント/フレーム名と階層構造
- レイヤータイプ（COMPONENT, FRAME, INSTANCE）
- バリアントプロパティ名
- 子要素の構造

**確認ポイント**: コンポーネントかフレームか？バリアントプロパティは？子要素の構成は？

#### Step 2: デザインコンテキスト取得（必須・2番目）

```
get_design_context(fileKey, nodeId)
```

抽出する情報:
- 色（変数参照: `colors/iris/950` など）
- スペーシング（padding, gap, margin）
- タイポグラフィ（font family, size, weight）
- ボーダー、シャドウ、エフェクト
- コンポーネントバリアント値

**レスポンスが大きすぎる/切り捨てられた場合**:
1. `get_metadata` でノード構造を把握
2. 必要な子ノードを特定
3. 子ノードごとに `get_design_context` を個別取得

#### Step 3: スクリーンショット取得（必須・3番目）

```
get_screenshot(fileKey, nodeId)
```

実装全体を通してビジュアル検証の基準として使用する。

#### Step 4: 変数定義取得（必要に応じて）

```
get_variable_defs(fileKey, nodeId)
```

デザインが Figma Variables を多用している場合、トークンの整合性確認に使用。

### Phase 4: 実装方針の提案（Human-in-the-loop）

以下の情報を含む実装方針を **ExitPlanMode ツール** で提案し、ユーザーの承認を待つ。

#### 提案に含める内容

**1. コンポーネント構造（ツリー形式）** [最重要]

全コンポーネントを階層構造で表示し、各コンポーネントに（既存）または（新規）のラベルを付ける。

```
ページ名
├── Header（既存: components/ui/header.tsx）
│   ├── Logo（新規）
│   └── Navigation（既存: components/ui/navigation.tsx）
└── Content
    ├── ProductCard（新規）
    │   ├── ProductImage（新規）
    │   ├── Rating（既存: components/ui/rating.tsx）
    │   └── Button（既存: components/ui/button.tsx）
    └── Footer（新規）
```

**2. 既存コンポーネント活用リスト**

| コンポーネント名 | ファイルパス | 用途 |
|---|---|---|
| Button | components/ui/button.tsx | カートに追加ボタン |
| Rating | components/ui/rating.tsx | 商品評価表示 |

**3. 新規作成コンポーネントリスト**

| コンポーネント名 | 配置先 | 主な props | Storybook |
|---|---|---|---|
| ProductCard | components/ui/product-card.tsx | title, price, imageUrl | 必須 |
| Logo | components/icons/logo.tsx | size, color | 任意 |

**4. 実装手順**
- Phase 単位で段階的な実装計画

#### 重要な注意事項

**ExitPlanMode の plan パラメータには、上記の詳細なツリー構造を省略せずにすべて含めること。**
簡略化や要約は禁止。ユーザーが全体像を把握できるよう、完全な情報を提供すること。

### Phase 5: 実装

ユーザー承認後、以下の順序で実装:

1. **コンポーネント実装**
   - 新規コンポーネントのみ Figma デザインをもとに実装
   - 既存コンポーネントはインポートして再利用
   - 既存パターン・コーディング規約を踏襲

2. **Figma 情報の記録**（新規コンポーネントのみ）
   - ファイル先頭に Figma メタデータをコメントとして記載:
   ```typescript
   /**
    * Figma Information:
    * URL: https://www.figma.com/design/ABC123/MyDesign?node-id=42-15
    * fileKey: ABC123
    * node-id: 42-15
    */
   ```

3. **Storybook ファイル作成**（汎用コンポーネントのみ）
   - プロジェクトが Storybook を使用している場合、各コンポーネントの `.stories.tsx` を作成

4. **型定義作成**
   - TypeScript の interface/type を適切に定義

5. **既存コードへの統合**
   - ページコンポーネントへの組み込み
   - ルーティングやステート管理との接続

6. **ビジュアル検証**
   - Phase 3 で取得したスクリーンショットと比較検証
   - レイアウト、タイポグラフィ、色、スペーシングの一致確認

## コンポーネント配置ルール

| ディレクトリ | 対象 | 例 | Storybook |
|---|---|---|:---:|
| `components/ui/` | Figma ライブラリの汎用コンポーネント | Button, Input, Card, Tag | 必須 |
| `components/icons/` | Figma ライブラリの icon コンポーネント | Check, ChevronDown, X | 任意 |
| `app/components/` | ページ固有のコンポーネント | MemberCard, ProjectList | 不要 |

**判断基準**:
- Figma ライブラリから取り込んだ汎用的なもの → `components/ui/`
- Figma ライブラリの icon → `components/icons/`
- 特定ページでしか使わない → `app/components/`（またはページディレクトリ内）

※ 上記はデフォルトのパス。プロジェクトの実際のディレクトリ構造に合わせて調整すること。

## バリアントマッピング

Figma のバリアントプロパティをコードの props に変換する。

| Figma プロパティ | Figma 値 | Code Prop | Code 値 |
|---|---|---|---|
| variant | Primary | variant | "primary" |
| variant | Secondary | variant | "secondary" |
| variant | Outlined | variant | "outline" |
| size | Small | size | "sm" |
| size | Medium | size | "md" |
| size | Large | size | "lg" |
| state | Disabled | disabled | true |

```tsx
// Figma: Button/Primary/Large/Disabled
<Button variant="primary" size="lg" disabled>Text</Button>
```

## コンポーネント再利用の優先順位

**再利用 > 拡張 > 新規作成** の順で検討する。

| Figma デザイン | アクション |
|---|---|
| 既存コンポーネントと完全一致 | 既存を props 指定で使用 |
| 軽微な差異 | 既存 + className で調整 |
| 複数の既存を組み合わせ可能 | コンポジションパターン |
| 新バリアントが必要 | ユーザーに確認の上で既存を拡張 |
| 全く新しいパターン | 新規コンポーネント作成 |

## スタイリングルール

1. **デザインシステムの変数/トークン** を最優先で使用
2. プロジェクトのカラーシステム、タイポグラフィスケール、スペーシングトークンを一貫して使用
3. ハードコードされた色値（`#5774D8` など）は禁止 → デザイントークンにマッピング
4. Figma MCP の出力（React + Tailwind）は参考情報として扱い、プロジェクトの規約に変換

### Figma Variables / Tokens 使用時

Figma で Variables が設定されている場合、MCP は以下のような出力をする:
```jsx
<Button className="text-[var(--semantic/textandicon/component/enabledbutton,#5774D8)]">
```

これをプロジェクトの Tailwind 設定に同期済みのクラスに変換する:
```jsx
<Button className="text-semantic-textandicon-component-enabledbutton">
```

## アセット取扱ルール

- Figma MCP サーバーが `localhost` ソースを返した場合、そのソースを直接使用
- 新しいアイコンパッケージをインストールしない - アセットは Figma ペイロードから取得
- `localhost` ソースが提供されている場合、プレースホルダーを使用・作成しない

## フロントエンド/バックエンド境界

### デフォルトスコープ: フロントエンドのみ

Figma デザインは UI/UX を表現するものであり、フロントエンドコードのみに変換する。

### バックエンド変更が必要な場合

ユーザーに確認してからバックエンド変更を行う:

```
バックエンド変更が必要です

このデザインの実装には以下のバックエンド変更が必要です:
[具体的な変更内容]

選択肢:
1. フロントエンドをモックデータで先行実装（推奨）
2. フロントエンドとバックエンド両方を実装
3. フロントエンドのみ実装し、バックエンド要件をドキュメント化
```

### モックデータパターン

```tsx
// TODO: 実際の API 呼び出しに置き換える
const mockProducts = [{ id: 1, name: "Product 1", price: 99 }]

/**
 * Backend API Required:
 * GET /api/products
 * Response: { products: Array<{id, name, price, imageUrl}> }
 */
export function ProductList() {
  const products = mockProducts
  return <>{/* モックデータでレンダリング */}</>
}
```

## コーディング規約

### TypeScript コンポーネントパターン

```tsx
import * as React from "react"

interface ComponentNameProps extends React.HTMLAttributes<HTMLDivElement> {
  variant?: "primary" | "secondary"  // Figma バリアントからマッピング
  size?: "sm" | "md" | "lg"
}

export const ComponentName = React.forwardRef<HTMLDivElement, ComponentNameProps>(
  ({ className, variant = "primary", size = "md", ...props }, ref) => {
    return (
      <div ref={ref} className={/* プロジェクトのスタイリング */} {...props} />
    )
  }
)

ComponentName.displayName = "ComponentName"
```

### アクセシビリティ要件

- セマンティック HTML: `<button>`, `<nav>`, `<main>`, `<section>`
- ARIA ラベル: セマンティック HTML で不十分な場合
- キーボードナビゲーション: フォーカス状態、タブ順序
- 画像の alt テキスト

## 品質チェックリスト

実装完了前に確認:

- [ ] metadata → context → screenshot の順序で MCP ツールを使用した
- [ ] 既存コンポーネントの再利用を最優先で検討した
- [ ] 新規コンポーネントに Figma Information コメントを記載した
- [ ] Figma バリアントを code props に正しくマッピングした
- [ ] プロジェクトのデザイントークン/変数を使用した（ハードコード禁止）
- [ ] TypeScript の型定義が適切
- [ ] アクセシビリティ属性を含めた
- [ ] レスポンシブデザインに対応した
- [ ] スクリーンショットと比較してビジュアルパリティを確認した
- [ ] フロントエンドディレクトリ内のみで変更した（バックエンドは未許可なら触らない）

## トラブルシューティング

### Figma 出力が切り捨てられる
**原因**: デザインが複雑すぎて一度に返せない
**対処**: `get_metadata` でノード構造を把握し、子ノードごとに `get_design_context` を個別取得

### 実装がデザインと一致しない
**原因**: 空間認知のズレ、スタイル値の見落とし
**対処**: Phase 3 のスクリーンショットと並べて比較。spacing, color, typography を重点確認

### アセットが読み込めない
**原因**: Figma MCP の localhost エンドポイントにアクセスできない
**対処**: Figma MCP サーバーが起動中か確認。localhost URL をそのまま使用

### 既存コンポーネントが認識されない
**原因**: Figma Information コメントが未記載、または fileKey/node-id が不一致
**対処**: コンポーネント名やプロパティから類似性を判断。必要に応じて手動でマッチング
