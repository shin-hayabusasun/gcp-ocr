# gcp3 - Google Cloud Document AI 統合プロジェクト

Google Cloud Document AI と Next.js を統合した toB システム向けアプリケーションです。
OCR 機能を活用した文書処理と、Prisma + PostgreSQL によるデータ管理を提供します。

## 技術スタック

- **フレームワーク**: [Next.js 15.5.4](https://nextjs.org) (App Router + Turbopack)
- **言語**: TypeScript 5
- **データベース**: PostgreSQL (Prisma ORM)
- **外部API**: Google Cloud Document AI
- **インフラ**: Docker + Docker Compose
- **スタイリング**: Tailwind CSS 4
- **Linter**: ESLint (Next.js 推奨設定)

## プロジェクト構成

```
gcp3/
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   ├── ocr/docai/       # Document AI OCR エンドポイント
│   │   │   ├── items/[id]/      # アイテム CRUD API
│   │   │   └── _debug/dburl/    # DB 接続確認用エンドポイント
│   │   ├── page.tsx             # トップページ
│   │   └── layout.tsx
│   └── components/
│       └── DocAiTester.tsx      # Document AI テスト用コンポーネント
├── prisma/
│   └── schema.prisma            # Prisma スキーマ定義
├── Dockerfile
├── docker-compose.yml
└── .env.local                   # 環境変数（gitignore 対象）
```

## 環境変数の設定

プロジェクトルートに `.env.local` ファイルを作成し、以下の環境変数を設定してください。

### .env.local の書き方

```bash
# ============================================
# Database Configuration
# ============================================
# PostgreSQL 接続 URL
# 形式: postgresql://ユーザー名:パスワード@ホスト:ポート/データベース名?sslmode=require
DATABASE_URL="postgresql://user:password@localhost:5432/mydb?sslmode=require"

# ============================================
# Google Cloud Document AI Configuration
# ============================================

# Document AI の API キー（オプション）
DOCUMENT_AI_API_KEY="AIzaSy..."

# Document AI のプロセッサーリソース名（完全パス）
# 形式: projects/{project-id}/locations/{location}/processors/{processor-id}
DOCUMENT_AI_RESOURCE="projects/your-project-id/locations/us/processors/your-processor-id"

# または、従来のエンドポイント形式（互換性のため）
# DOCUMENT_AI_ENDPOINT="https://us-documentai.googleapis.com/v1/projects/your-project-id/locations/us/processors/your-processor-id:process"

# ============================================
# Google Cloud 認証情報
# ============================================
# 以下のいずれかの方法で認証情報を設定してください

# 方法1: JSON 形式の認証情報を直接設定
GOOGLE_APPLICATION_CREDENTIALS_JSON='{"type":"service_account","project_id":"...","private_key":"..."}'

# 方法2: Base64 エンコードした認証情報
# （JSON ファイルを Base64 エンコードした文字列）
GOOGLE_APPLICATION_CREDENTIALS_BASE64="eyJ0eXBlIjoi..."

# 方法3: サービスアカウントキーファイルのパス
# （ローカル開発時のみ推奨）
# GOOGLE_APPLICATION_CREDENTIALS="/path/to/service-account-key.json"

# ============================================
# Next.js Configuration
# ============================================
# Next.js のテレメトリーを無効化（オプション）
NEXT_TELEMETRY_DISABLED=1

# Node 環境
NODE_ENV=development
```

### 環境変数の詳細説明

#### DATABASE_URL
- **必須**: はい
- **説明**: PostgreSQL データベースへの接続文字列
- **形式**: `postgresql://[ユーザー名]:[パスワード]@[ホスト]:[ポート]/[DB名]?sslmode=[require|disable]`
- **例**: `postgresql://admin:secret123@localhost:5432/gcp3db?sslmode=require`

#### DOCUMENT_AI_RESOURCE
- **必須**: はい（Document AI 機能を使用する場合）
- **説明**: Document AI プロセッサーの完全なリソース名
- **取得方法**: Google Cloud Console の Document AI ページで確認
- **形式**: `projects/[プロジェクトID]/locations/[リージョン]/processors/[プロセッサーID]`

#### Google 認証情報（いずれか1つ）
1. **GOOGLE_APPLICATION_CREDENTIALS_JSON**
   - サービスアカウントキーの JSON をそのまま文字列として設定
   - 改行やエスケープに注意

2. **GOOGLE_APPLICATION_CREDENTIALS_BASE64**
   - JSON ファイルを Base64 エンコードした文字列
   - Windows: `certutil -encode service-account.json temp.b64 && type temp.b64`
   - macOS/Linux: `base64 -i service-account.json`

3. **GOOGLE_APPLICATION_CREDENTIALS**
   - サービスアカウントキーファイルへの絶対パス
   - Docker 環境ではボリュームマウントが必要

## セットアップ手順

### 1. リポジトリのクローンと依存関係のインストール

```bash
# リポジトリのクローン
cd gcp3

# 依存関係のインストール（開発環境の場合）
npm install
```

### 2. 環境変数の設定

`.env.local` ファイルを作成し、上記の環境変数を設定してください。

### 3. データベースのセットアップ

```bash
# Prisma マイグレーションの実行
npx prisma migrate dev

# Prisma Client の生成
npx prisma generate
```

### 4. アプリケーションの起動

#### 開発環境での起動

```bash
npm run dev
```

- アプリケーション: http://localhost:3000
- Hot Reload が有効です

#### Docker での起動（本番環境想定）

```bash
# ビルドと起動
docker compose up -d --build

# ログの確認
docker compose logs -f web

# 停止
docker compose down
```

## API エンドポイント

### OCR API

#### `POST /api/ocr/docai`

Google Cloud Document AI を使用して PDF ファイルから文字を抽出します。

**リクエスト:**
- Method: `POST`
- Content-Type: `multipart/form-data`
- Body:
  - `file`: PDF ファイル（required）

**レスポンス:**
```json
{
  "document": {
    "text": "抽出されたテキスト...",
    "pages": [...],
    "entities": [...]
  }
}
```

**エラーレスポンス:**
```json
{
  "error": "エラーメッセージ"
}
```

**使用例:**
```bash
curl -X POST http://localhost:3000/api/ocr/docai \
  -F "file=@document.pdf"
```

### デバッグ API

#### `GET /api/_debug/dburl`

データベース接続情報を確認します（開発用）。

**レスポンス:**
```json
{
  "hasEnv": true,
  "parsed": {
    "protocol": "postgresql",
    "host": "localhost",
    "port": "5432",
    "db": "/mydb",
    "hasPassword": true,
    "sslmode": "require"
  }
}
```

## Prisma スキーマ

### Item モデル

```prisma
model Item {
  id        Int      @id @default(autoincrement())
  title     String
  createdAt DateTime @default(now())
}
```

### Prisma コマンド

```bash
# スキーマの編集後、マイグレーションを作成
npx prisma migrate dev --name migration_name

# Prisma Studio でデータを確認・編集
npx prisma studio

# データベースをリセット（開発環境のみ）
npx prisma migrate reset
```

## Docker 環境

### Dockerfile の特徴

- Multi-stage build でイメージサイズを最適化
- Prisma Client の生成を含むビルドプロセス
- 本番環境用の最適化設定

### docker-compose.yml

- ポート: 3000
- 環境変数は `.env.production` または直接指定
- 自動再起動: `unless-stopped`

### ビルド・デプロイ手順

```bash
# イメージのビルド
docker compose build

# バックグラウンドで起動
docker compose up -d

# ログの確認
docker compose logs -f web

# コンテナの再起動
docker compose restart web

# 完全なクリーンビルド
docker compose down
docker compose up -d --build --force-recreate
```

## 開発ガイドライン

### コーディング規約

- **Linting**: ESLint (Next.js 推奨設定)
- **型安全性**: TypeScript strict mode
- **`any` 型の禁止**: `@typescript-eslint/no-explicit-any` ルールにより `any` 型の使用は禁止されています
- **エラーハンドリング**: `catch` 節では `unknown` 型を使用し、型ガードで安全に処理

### ファイル分割の方針

- 1 ファイルあたり **300 行程度** を目安に分割
- コンポーネントは責務ごとに分離
- API ルートは機能ごとにディレクトリを分ける

### Git 管理

`.gitignore` で除外されるファイル:
- `.env.local` （環境変数）
- `node_modules/`
- `.next/`
- `prisma/migrations/` （必要に応じて）

## トラブルシューティング

### ビルドエラー: "Type error: Unexpected any"

`any` 型の使用は禁止されています。`unknown` 型を使用し、型ガードで安全に処理してください。

```typescript
// ❌ 悪い例
catch (e: any) {
  console.log(e.message);
}

// ✅ 良い例
catch (e: unknown) {
  const message = e instanceof Error ? e.message : String(e);
  console.log(message);
}
```

### データベース接続エラー

1. `DATABASE_URL` が正しく設定されているか確認
2. PostgreSQL サーバーが起動しているか確認
3. `/api/_debug/dburl` エンドポイントで接続情報を確認

### Document AI エラー

1. `DOCUMENT_AI_RESOURCE` が正しく設定されているか確認
2. Google Cloud の認証情報が正しく設定されているか確認
3. サービスアカウントに Document AI API の権限があるか確認
4. API が有効化されているか確認（Google Cloud Console）

### Docker ビルドが遅い

```bash
# ビルドキャッシュをクリア
docker builder prune

# 完全なクリーンビルド
docker compose build --no-cache
```

## ライセンス

Private Project

## 参考リンク

- [Next.js Documentation](https://nextjs.org/docs)
- [Prisma Documentation](https://www.prisma.io/docs)
- [Google Cloud Document AI](https://cloud.google.com/document-ai/docs)
- [Docker Documentation](https://docs.docker.com)
