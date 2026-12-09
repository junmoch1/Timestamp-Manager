# タイムスタンプ管理マン

YouTube動画のセリフやタイムスタンプを記録・管理するWebアプリです。

## 公開サイト

https://shusuke-ka.github.io/timestamp-manager/

## 使い方

1. 公開サイトにアクセスする
2. YouTube動画のURLとタイトルを登録する
3. 動画を再生しながらタイムスタンプとセリフを記録する

## データの保存について

データはブラウザーのlocalStorageに保存されます。
別の端末やブラウザーとは共有されません。
JSON形式でエクスポート・インポートできます。

## 開発者向け：ローカルでの起動方法

YouTube IFrame Player APIにはHTTPリファラーが必要です。
`index.html` を `file://` で直接開かず、
プロジェクトフォルダーでローカルHTTPサーバーを起動してください。