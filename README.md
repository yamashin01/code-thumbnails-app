# GitHub Repository Analyzer

> AI-powered tool to generate descriptions and thumbnails for GitHub repositories

**Status**: 📋 Requirements Finalized - Ready for Development

---

## 📖 プロジェクト概要

GitHub上のオープンソースプロジェクトを分析し、自動的に説明文とサムネイル画像を生成するツールです。技術ブログやポートフォリオサイトでのプロジェクト紹介を効率化します。

### 主要機能

- ✅ **GitHub リポジトリ分析**: パブリックリポジトリから自動的に情報を抽出
- ✅ **AI説明文生成**: Google Gemini APIによる自然で技術的に正確な説明文
- ✅ **サムネイル画像生成**: SVGベースのシンプルで美しい画像
- ✅ **Webアプリ**: ブラウザから簡単に利用可能

---

## 🎯 MVP範囲（最小限の実装）

### 含まれる機能
- GitHub公開リポジトリの分析
- **中文（1段落）の説明文生成** ← シンプルに開始!
- シンプルなSVG画像生成
- PNG/JPG形式でのダウンロード
- Webアプリでの入力・表示

### 含まれない機能（後で追加）
- 短文・詳細の説明文（Phase 2）
- テンプレートカスタマイズ（Phase 3）
- 複数リポジトリ一括処理（Phase 4）

---

## 🏗️ 技術スタック

### フロントエンド
- **Next.js 15** (App Router)
- **React 19**
- **TypeScript**
- **TailwindCSS** + **shadcn/ui**

### バックエンド
- **Next.js Server Actions** (APIキー安全管理)
- **GitHub REST API**
- **Google Gemini API** (gemini-1.5-flash)

### 画像生成
- **SVG生成** (テンプレートベース)
- **sharp** (SVG → PNG/JPG変換)

---

## 📂 プロジェクト構成

```
code-thumbnails-app/
├── app/                       # Next.js App Router
│   ├── actions/
│   │   └── analyze.ts         # Server Action
│   ├── api/
│   ├── page.tsx               # メインページ
│   └── layout.tsx
│
├── components/                # Reactコンポーネント
│   ├── RepositoryForm.tsx     # URL入力フォーム
│   ├── ResultDisplay.tsx      # 結果表示
│   └── ui/                    # shadcn/ui
│
├── lib/                       # コアロジック（将来npm package化）
│   ├── github/
│   │   └── fetcher.ts         # GitHub API
│   ├── ai/
│   │   └── gemini.ts          # Gemini API
│   ├── image/
│   │   └── generator.ts       # SVG画像生成
│   └── types/
│       └── index.ts           # 型定義
│
├── public/
├── .env.local                 # 環境変数（gitignore）
└── package.json
```

---

## 🚀 セットアップ

### 必要な環境
- **Bun** v1.0.20以上 ([インストール方法](https://bun.sh/))
- **Gemini API Key** ([取得方法](https://ai.google.dev/))

> **💡 Note**: このプロジェクトは**Bun**を使用します。高速な開発体験が得られます!
> 詳細: [Bunセットアップガイド](./BUN_SETUP.md)

### クイックスタート

```bash
# 1. Bunインストール（初回のみ）
curl -fsSL https://bun.sh/install | bash

# 2. Next.jsプロジェクト作成
bun create next-app code-thumbnails-app \
  --typescript --tailwind --app --no-src-dir

cd code-thumbnails-app

# 3. 依存関係追加
bun add @google/generative-ai sharp
bun add -D @types/node

# 4. shadcn/ui セットアップ
bunx shadcn-ui@latest init

# 5. 環境変数設定
cp .env.example .env.local
# .env.local に GEMINI_API_KEY を設定

# 6. 開発サーバー起動
bun dev
```

### 環境変数

```bash
# .env.local
GEMINI_API_KEY=your_gemini_api_key_here
```

### 代替: Node.js/pnpmを使う場合

Node.jsを使いたい場合は、`bun` コマンドを `pnpm` に置き換えてください。
詳細は元の[セットアップ手順](./docs/PNPM_SETUP.md)を参照。

---

## 🛣️ 開発ロードマップ

### Week 1: セットアップ + GitHub統合
- [x] プロジェクトセットアップ
- [ ] GitHub API クライアント実装
- [ ] 型定義作成

### Week 2: AI統合 + 画像生成
- [ ] Gemini API統合
- [ ] SVG画像生成実装
- [ ] sharp による画像変換

### Week 3: Webアプリ UI
- [ ] 入力フォーム実装
- [ ] 結果表示コンポーネント
- [ ] Server Action統合

### Week 4: 統合・デプロイ
- [ ] エンドツーエンドテスト
- [ ] ドキュメント作成
- [ ] Vercelデプロイ

---

## 📚 ドキュメント

- [要件仕様書](./requirements-specification.md) - 完全な機能・技術仕様
- [MVP実装プラン](./mvp-implementation-plan.md) - 週次実装計画
- [アーキテクチャ設計](./ARCHITECTURE.md) - システム構成とデータフロー

---

## 🎨 使用例

### 基本的な使い方

```typescript
// 将来のnpm package使用イメージ
import { analyzeRepository } from '@your-org/github-repo-analyzer';

const result = await analyzeRepository({
  repositoryUrl: 'https://github.com/vercel/next.js',
  apiKey: process.env.GEMINI_API_KEY,
  options: {
    descriptionLevel: 'medium',
    imageFormat: 'png',
    language: 'ja',
  }
});

console.log(result.description);
// → "Next.jsは、Reactベースのフルスタックフレームワークで..."

fs.writeFileSync('thumbnail.png', result.thumbnail.png);
```

---

## 🤝 貢献

このプロジェクトはMVP開発中です。Phase 2以降でコントリビューションを歓迎します!

---

## 📄 ライセンス

MIT License

---

## ✅ Next Steps

### すぐに始める

1. **環境構築**
   ```bash
   pnpm create next-app@latest code-thumbnails-app \
     --typescript --tailwind --app
   ```

2. **Gemini API Key取得**
   - https://ai.google.dev/ でアカウント作成
   - API Keyを生成
   - `.env.local` に設定

3. **Week 1開始**
   - [MVP実装プラン](./mvp-implementation-plan.md) のWeek 1を参照
   - GitHub APIクライアント実装から開始

### 開発の進め方

- **MVP優先**: まず動くものを作る
- **段階的追加**: 1機能ずつ実装・テスト
- **早期デプロイ**: Week 4でVercelに公開

---

**Created**: 2025-12-07
**Status**: 📋 Requirements Complete, Ready to Build
**Next Milestone**: Week 1 - GitHub API Integration
# code-thumbnails-app
