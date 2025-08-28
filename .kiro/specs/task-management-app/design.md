# 設計ドキュメント

## 概要

Next.js App Router と shadcn/ui を使用したモダンなタスク管理アプリケーションの設計です。React Server Components を活用し、TypeScript で型安全性を確保し、Tailwind CSS でスタイリングを行います。ローカルストレージを使用してデータを永続化し、レスポンシブデザインでマルチデバイス対応を実現します。

## アーキテクチャ

### 技術スタック
- **フレームワーク**: Next.js 14+ (App Router)
- **UI ライブラリ**: shadcn/ui
- **スタイリング**: Tailwind CSS
- **言語**: TypeScript
- **状態管理**: React hooks (useState, useEffect, useContext)
- **データ永続化**: ローカルストレージ
- **アイコン**: Lucide React

### プロジェクト構造
```
src/
├── app/
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── components/
│   ├── ui/           # shadcn/ui コンポーネント
│   ├── task-form.tsx
│   ├── task-item.tsx
│   ├── task-list.tsx
│   ├── task-filters.tsx
│   └── task-stats.tsx
├── lib/
│   ├── utils.ts
│   ├── types.ts
│   └── storage.ts
└── hooks/
    └── use-tasks.ts
```

## コンポーネントとインターフェース

### データモデル

```typescript
export interface Task {
  id: string;
  title: string;
  description: string;
  status: 'todo' | 'in-progress' | 'completed';
  priority: 'low' | 'medium' | 'high';
  createdAt: Date;
  updatedAt: Date;
  completedAt?: Date;
}

export interface TaskFilters {
  search: string;
  status: Task['status'] | 'all';
  priority: Task['priority'] | 'all';
}
```

### コアコンポーネント

#### 1. TaskForm コンポーネント
- **目的**: タスクの作成・編集フォーム
- **使用する shadcn/ui コンポーネント**: Dialog, Form, Input, Textarea, Select, Button
- **機能**: バリデーション、送信処理、キャンセル処理

#### 2. TaskItem コンポーネント
- **目的**: 個別タスクの表示と操作
- **使用する shadcn/ui コンポーネント**: Card, Badge, Button, DropdownMenu
- **機能**: 状態変更、編集、削除、優先度表示

#### 3. TaskList コンポーネント
- **目的**: タスクリストの表示とソート
- **使用する shadcn/ui コンポーネント**: ScrollArea
- **機能**: タスクの一覧表示、ドラッグ&ドロップ（将来拡張）

#### 4. TaskFilters コンポーネント
- **目的**: 検索とフィルタリング機能
- **使用する shadcn/ui コンポーネント**: Input, Select, Button
- **機能**: リアルタイム検索、状態・優先度フィルター

#### 5. TaskStats コンポーネント
- **目的**: タスク統計の表示
- **使用する shadcn/ui コンポーネント**: Card, Progress
- **機能**: 完了率、各状態のタスク数表示

### カスタムフック

#### useTasks フック
```typescript
export interface UseTasksReturn {
  tasks: Task[];
  filteredTasks: Task[];
  filters: TaskFilters;
  addTask: (task: Omit<Task, 'id' | 'createdAt' | 'updatedAt'>) => void;
  updateTask: (id: string, updates: Partial<Task>) => void;
  deleteTask: (id: string) => void;
  setFilters: (filters: Partial<TaskFilters>) => void;
  clearFilters: () => void;
}
```

## データモデル

### Task エンティティ
- **id**: 一意識別子（UUID v4）
- **title**: タスクタイトル（必須、最大100文字）
- **description**: タスク説明（任意、最大500文字）
- **status**: タスク状態（todo | in-progress | completed）
- **priority**: 優先度（low | medium | high）
- **createdAt**: 作成日時
- **updatedAt**: 更新日時
- **completedAt**: 完了日時（完了時のみ）

### ローカルストレージスキーマ
```typescript
interface StorageData {
  tasks: Task[];
  version: string; // データ形式のバージョン管理
}
```

## エラーハンドリング

### エラーの種類と対応

1. **ローカルストレージエラー**
   - ストレージ容量不足
   - データ破損
   - 対応: Toast通知、フォールバック処理

2. **バリデーションエラー**
   - 必須フィールド未入力
   - 文字数制限超過
   - 対応: フォームエラー表示、入力制限

3. **操作エラー**
   - 存在しないタスクの操作
   - 対応: エラーメッセージ表示、状態復元

### エラー表示戦略
- **Toast**: 一時的な操作結果通知
- **Form Errors**: フォーム入力エラー
- **Fallback UI**: データ読み込み失敗時の代替表示

## テスト戦略

### 単体テスト
- **対象**: ユーティリティ関数、カスタムフック
- **ツール**: Jest, React Testing Library
- **カバレッジ**: 主要なビジネスロジック

### 統合テスト
- **対象**: コンポーネント間の連携
- **シナリオ**: タスクのCRUD操作、フィルタリング機能

### E2Eテスト
- **対象**: ユーザーフロー全体
- **ツール**: Playwright（将来的に）
- **シナリオ**: タスク管理の主要ワークフロー

## パフォーマンス最適化

### React最適化
- **useMemo**: フィルタリング結果のメモ化
- **useCallback**: イベントハンドラーのメモ化
- **React.memo**: 不要な再レンダリング防止

### ローカルストレージ最適化
- **デバウンス**: 頻繁な保存操作の制御
- **バッチ更新**: 複数操作の一括処理
- **データ圧縮**: 大量データ時の容量削減

## レスポンシブデザイン

### ブレークポイント
- **Mobile**: < 768px
- **Tablet**: 768px - 1023px  
- **Desktop**: ≥ 1024px

### レイアウト戦略
- **Mobile**: 単一カラム、フルスクリーンダイアログ
- **Tablet**: 2カラム、サイドパネル
- **Desktop**: 3カラム、固定サイドバー

## セキュリティ考慮事項

### データ保護
- **XSS防止**: 入力値のサニタイゼーション
- **データ検証**: TypeScriptによる型チェック
- **ローカルストレージ**: 機密情報の非保存

### アクセシビリティ
- **キーボードナビゲーション**: 全機能のキーボード操作対応
- **スクリーンリーダー**: ARIA属性の適切な設定
- **カラーコントラスト**: WCAG 2.1 AA準拠