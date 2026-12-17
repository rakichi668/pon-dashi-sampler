# PON-DASHI（お笑いライブ用オフラインサンプラー PWA版）

Cloudflare Pages や GitHub Pages にそのままアップロードして公開できる PWA 配布用ファイル一式です。

## 同梱ファイル
- `index.html` — サンプラー本体（PWA対応・使い方ヘルプ付き）
- `manifest.json` — アプリ名・アイコン・独立ウィンドウ起動設定
- `sw.js` — オフライン起動用 Service Worker
- `icon.svg` / `icon-192.png` / `icon-512.png` — アプリアイコン

## 公開方法

### Cloudflare Pages の場合
1. Cloudflare ダッシュボードで **Workers & Pages** → **Create** → **Pages** → **Upload assets**（または GitHub リポジトリ連携）を選択。
2. このフォルダの中身（`index.html`, `manifest.json`, `sw.js`, アイコン類）をそのままアップロードしてデプロイ。

### GitHub Pages の場合
1. 新しいリポジトリを作成し、このフォルダの中身をルートにコミット＆プッシュ。
2. リポジトリの **Settings** → **Pages** で Branch を `main` / `/ (root)` に設定して保存。
3. 発行された `https://<ユーザー名>.github.io/<リポジトリ名>/` を開くとそのまま動作します。

## オフラインでの使い方
- Mac の Chrome / Edge で公開URLを開き、右上の **「アプリ化」** ボタン（またはアドレスバーのインストールアイコン）をクリックすると独立アプリとして追加されます。
- 一度開けば、Wi-Fi のないライブ会場でもオフラインのまま起動・再生できます。
