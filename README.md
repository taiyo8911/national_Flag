# 🌏 いろんな国 - National Flag Viewer

世界各国の国旗を表示・閲覧できるシンプルなWebアプリケーションです。

## 📋 概要

ドロップダウンメニューから国を選択すると、その国の国旗が表示されます。国旗をクリックすると、その国のWikipediaページへ遷移します。

## ✨ 機能

- 🎌 国旗の表示切り替え
- 🔗 各国のWikipediaページへのリンク
- 🖱️ ホバー時のアニメーション効果
- 📱 レスポンシブデザイン

## 🗺️ 対応国

現在、以下の国に対応しています：

- 🇨🇳 中国
- 🇮🇳 インド
- 🇹🇭 タイ
- 🇷🇺 ロシア

## 🚀 使い方

1. ブラウザで `index.html` を開く
2. ドロップダウンメニューから国を選択
3. 国旗が表示される
4. 国旗をクリックすると、Wikipediaページが開く

## 📁 ファイル構成

```
national_Flag/
├── index.html          # メインHTMLファイル
├── script.js           # JavaScript（国旗切り替え機能）
├── css/
│   └── style.css       # スタイルシート
└── image/
    ├── china-national-flag.PNG
    ├── india-national-flag.PNG
    ├── thailand-national-flag.PNG
    └── russia-national-flag.PNG
```

## 🛠️ 技術スタック

- HTML5
- CSS3
- Vanilla JavaScript

## 💻 ローカルでの実行

1. リポジトリをクローン
```bash
git clone <repository-url>
cd national_Flag
```

2. ブラウザでHTMLファイルを開く
```bash
# Macの場合
open index.html

# Linuxの場合
xdg-open index.html

# Windowsの場合
start index.html
```

または、ローカルサーバーを起動：
```bash
# Python 3の場合
python -m http.server 8000

# Node.jsの場合
npx http-server
```

その後、ブラウザで `http://localhost:8000` にアクセス

## 📝 ライセンス

このプロジェクトはオープンソースです。

## 🤝 貢献

プルリクエストを歓迎します。大きな変更の場合は、まずissueを開いて変更内容を議論してください。
