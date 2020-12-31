# Summary: SimpleSearchMailMessage

受信メール一覧画面に、受信日の期間指定による検索機能を追加できるbaserCMS専用のプラグインです。  

- 受信メール一覧画面で、受信日による受信メールの検索ができます。
- csvダウンロード時、受信日による検索結果内容に基づいたcsvデータがダウンロードできます。

<p align="center">
	<img src="https://github.com/materializing/SimpleSearchMailMessage/blob/dev/webroot/img/sc_simple_search_mail_message_admin-third.png" alt="受信メール日付検索プラグイン for admin-third">
	<img src="https://github.com/materializing/SimpleSearchMailMessage/blob/dev/webroot/img/sc_simple_search_mail_message_admin-second.png" alt="受信メール日付検索プラグイン for admin-second">
</p>


## Setup, Installation

1. 圧縮ファイルを解凍後、BASERCMS/app/Plugin/SimpleSearchMailMessage に配置します。
2. 管理システムのプラグイン管理に入って、表示されている 受信メール日付検索プラグイン を有効化して下さい。


## Usage

- メールフォーム機能の受信メール一覧画面にアクセスします。
- 画面内の「検索」にアクセスすると検索フォームが表示されます。

### Notice

- メールフォームプラグインが有効な状態で利用してください。


## Dependency

- baserCMSのメールフォーム機能
- baserCMSの管理画面で利用される各種ライブラリ
    - jQuery
    - jQuery UI: Datepicker


## Development Rules

- master ・・・最新版
- dev・・・開発版（baserCMS4系）


## Version Info

|baserCMS|プラグイン|ステータス|備考|
|:--|:--|:--|:--|
|4.4.2|1.0.0|動作可|admin-second対応, admin-thrid対応|
|4.3.0|1.0.0|動作可|admin-second対応, admin-thrid対応|
|4.2.5|1.0.0|動作可|admin-second対応|
