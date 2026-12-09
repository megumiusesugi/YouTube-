# YukihanaClipPlayer v0.1.0

PC・Androidのブラウザ共通のYouTube区間再生テストページ。YouTube IFrame Player APIを利用するため、APIキー・バックエンドは不要です。

## 公開手順
1. GitHub Desktopで新規リポジトリ `YukihanaClipPlayer` を作成する。
2. リポジトリ直下に `index.html`, `app.js`, `.nojekyll`, `README.md` を配置する。
3. 初回コミットを作成し、Publish repository から公開リポジトリとして公開する（GitHub FreeのPagesを想定）。
4. GitHubのリポジトリ Settings > Pages > Build and deployment > Source: Deploy from a branch > main / (root) > Save。
5. Pages画面に表示されたHTTPS URLをPCとスマホで開く。file://での動作確認は対象外。

## 使い方
初期状態は動画ID `JeaYuL0W0kg` の01:13:30〜01:14:10。区間を再生ボタンを押す。

URL形式： `https://<GitHubユーザー名>.github.io/YukihanaClipPlayer/?v=JeaYuL0W0kg&start=4410&end=4450&speed=2`

v: YouTube ID、start/end: 秒、speed: 再生速度。設定欄でYouTube URLと時刻を入力し、区間URLをコピーすることもできます。

- 速度の選択肢はYouTube APIが返す対応速度に限定します。3倍速は保証しません。
- 埋め込み不可の動画やエラー153の場合は通常のYouTubeへのリンクを利用してください。PCではBrowserUtilities v1.1.1が有効なら区間再生指定を引き継ぎます。
- 広告やプレイヤーの標準操作はYouTube側が管理します。
- GitHub Pagesは公開サイトです。個人情報、素材台帳、未公開の企画一覧などをリポジトリへ入れないでください。共有URL自体にも動画ID・区間が含まれます。
- この版は区間再生の検証用です。評価リスト、端末間での評価同期は未実装です。

## 実機テスト
PCとAndroidで、開始時刻、終了時の自動停止、再視聴、速度変更、URLコピーから別端末で同じ区間を開けることを確認してください。問題があれば診断ログをコピーして送ってください。

公式API: https://developers.google.com/youtube/iframe_api_reference?hl=ja
