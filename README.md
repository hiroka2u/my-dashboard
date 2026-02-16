# ✨ マイダッシュボード

シンプルでモダンなデザインの個人用ダッシュボード。天気情報とToDoリストを一つの画面で管理できます。

![Dashboard](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

## 🎯 特徴

### 🌤️ 天気情報
- 位置情報に基づいたリアルタイムの天気表示
- 温度、湿度、風速の詳細情報
- 10分ごとの自動更新
- APIキー不要（Open-Meteo API使用）

### ✅ ToDoリスト
- タスクの追加・削除
- チェックボックスで完了状態を管理
- localStorageで自動保存（永続化）
- Enterキーでも素早く追加可能

### 🎨 デザイン
- モダンなグラデーション背景
- カード型レイアウト
- スムーズなアニメーション
- レスポンシブデザイン（モバイル対応）
- ホバーエフェクト

### ⏰ その他
- リアルタイムの日時表示

## 🚀 使い方

1. **ファイルをダウンロード**
   ```bash
   git clone https://github.com/YOUR_USERNAME/my-dashboard.git
   cd my-dashboard
   ```

2. **ブラウザで開く**
   - `dashboard.html` をダブルクリックするか、ブラウザにドラッグ&ドロップ
   - または、お気に入りのブラウザで直接開く

3. **位置情報の許可**
   - 初回起動時にブラウザが位置情報の許可を求めます
   - 許可すると現在地の天気が表示されます
   - 許可しない場合は東京の天気が表示されます

## 📦 必要なもの

- モダンなWebブラウザ（Chrome, Firefox, Safari, Edgeなど）
- インターネット接続（天気情報の取得に必要）

**追加のインストールや依存関係は一切不要！**

## 💡 カスタマイズ

### デフォルトの場所を変更
`dashboard.html` の以下の部分を編集してください：

```javascript
// デフォルト: 東京
const weatherResponse = await fetch(
    'https://api.open-meteo.com/v1/forecast?latitude=35.6762&longitude=139.6503&...'
);
```

緯度・経度を好きな場所に変更できます。

### カラースキームの変更
CSSの以下の部分でグラデーションの色を変更できます：

```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

## 📸 スクリーンショット

（ここにスクリーンショットを追加してください）

## 🌐 デモ

GitHub Pagesでホストする場合は、以下のURLでアクセスできます：
`https://YOUR_USERNAME.github.io/my-dashboard/`

## 🛠️ 技術スタック

- **HTML5** - 構造
- **CSS3** - スタイリング（Flexbox & Grid）
- **Vanilla JavaScript** - 機能実装
- **Open-Meteo API** - 天気データ
- **Nominatim API** - 逆ジオコーディング
- **localStorage** - データ永続化

## 📝 ライセンス

このプロジェクトはMITライセンスの下で公開されています。

## 🤝 コントリビューション

プルリクエストは大歓迎です！バグ報告や機能リクエストは、Issuesで報告してください。

## 📧 お問い合わせ

質問や提案がある場合は、Issueを作成してください。

---

⭐ このプロジェクトが気に入ったら、スターを付けていただけると嬉しいです！
