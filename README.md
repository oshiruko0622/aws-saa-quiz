# AWS SAA 単語マスター - セットアップ手順

## 📁 ファイル構成

```
aws-saa-quiz/
├── index.html      ← アプリ本体
├── words.json      ← 単語データ
├── manifest.json   ← PWA設定
├── sw.js           ← オフライン対応
├── icon-192.png    ← アプリアイコン（小）
└── icon-512.png    ← アプリアイコン（大）
```

## 🚀 公開方法（GitHub Pages）

### 1. GitHubアカウントを作成
- https://github.com にアクセス
- 「Sign up」からアカウント作成

### 2. リポジトリを作成
- GitHubにログイン後、右上の「+」→「New repository」
- Repository name: `aws-saa-quiz`
- Public を選択
- 「Create repository」をクリック

### 3. ファイルをアップロード
- 「uploading an existing file」をクリック
- ダウンロードした6つのファイルをすべてドラッグ＆ドロップ
- 「Commit changes」をクリック

### 4. GitHub Pages を有効化
- リポジトリの「Settings」→「Pages」
- Source: 「Deploy from a branch」
- Branch: 「main」、フォルダ: 「/ (root)」
- 「Save」をクリック
- 数分後に `https://あなたのユーザー名.github.io/aws-saa-quiz/` でアクセス可能に

## 📱 Androidでアプリとして追加

1. Chromeで上記URLを開く
2. 右上の「⋮」メニュー → 「ホーム画面に追加」
3. 「追加」をタップ
4. ホーム画面にアプリアイコンが追加される
5. 以降はアイコンタップで起動（オフラインOK）

## 💻 PCでもアプリとして追加

1. Chromeで上記URLを開く
2. アドレスバー右のインストールアイコン（↓付きの□）をクリック
3. 「インストール」をクリック

## 📂 新しい単語の追加方法

### Claudeとの連携

1. Claudeのチャットで問題文を送信
2. 「words.json形式で出力して」とリクエスト
3. 出力されたJSONをファイルとして保存
4. アプリの「設定」→「JSON読込」でファイルを選択
5. 自動的に新しい単語が追加される

### JSONファイルの形式

```json
{
  "version": "1.0",
  "lastUpdated": "2026-04-21",
  "words": [
    {
      "id": 1,
      "importance": 1,
      "genre": 2,
      "word": "単語名",
      "shortDesc": "簡単な解説 ◆ 箇条書きの区切り",
      "longDesc": "詳しい解説 ◆ 箇条書きの区切り",
      "url": "https://参考URL"
    }
  ]
}
```

### ジャンル番号
1. モニタリングとロギング
2. 信頼性とビジネス継続性
3. デプロイ・プロビジョニング・自動化
4. セキュリティとコンプライアンス
5. ネットワークとコンテンツ配信
6. コストとパフォーマンスの最適化
7. IT業界の一般用語

### 重要度
1（最重要）〜 5（参考程度）

## ⚠️ 注意事項

- 初回アクセス時はインターネット接続が必要です
- 2回目以降はオフラインで動作します
- 単語データはブラウザに保存されます（localStorage）
- ブラウザのデータを消去すると学習記録も消えます
- 定期的にJSON保存でバックアップを取ることをお勧めします
