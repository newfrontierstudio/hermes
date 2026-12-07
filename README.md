<p align="center">
  <img src="hermes-icon.png" width="200" alt="Hermes">
</p>

# Hermes

ZOOstudio の後継です。TVRock も TVTest も要らない、単体で動くスタンドアローンの録画ソフトです。

番組表・予約・おすすめは ZOOstudio を引き継ぎ、受信まわりを Rust で再構築しました。ドライバ層は px4_drv（WinUSB）の改変版です。ユーザーと受信部の間に立ち、情報を運ぶ HUB です。

## インストール

Releases から `Hermes-0.1.14-Setup-x64.exe` をダウンロードして実行してください。

- 受信まわりのユーザーランド一式（DriverHost、BonDriver、ファームウェア）はインストーラーに同梱しています
- アンインストールしても、録画ファイルと設定は削除されません

## ZOOstudio からの移行

設定データの保存先は ZOOstudio と同じ場所（`%LOCALAPPDATA%\ZOOstudioPre`）です。ZOOstudio を使っていた方は、Hermes をインストールすれば予約と設定がそのまま引き継がれます。移行のための手続きはありません。

## px4_drv の改変について

Hermes 本体はオープンソースではありません。ソースコードを公開しているのは、同梱している px4_drv のカスタム版のみです。

Hermes に同梱しているのは、独自に改変したカスタム版の px4_drv（GPL v2）です。改変内容は次の通りです。

- ログの配線：共通コードにあったログの仕組みを Windows 側に接続し、DriverHost の起動・終了、チューナーの開閉、選局の成否をファイルに残すようにした
- MessageBox の抑止条件の統一：CreateBonDriver 失敗時だけ無条件に出ていた MessageBox を、他の箇所と同じく設定で抑止できるようにした（画面のないセッションで止まる問題の修正）
- チューナーの割り当て順：空きレシーバの探索がアドレス順で不定だったのを、Index 順にした
- DriverHost のトレイアイコンを無効化した

カスタム版のソースコードは https://github.com/newfrontierstudio/px4drv-build で公開しています。

## 不具合報告

版数・環境・再現手順と、ログのコピーを添えて Issue へお願いします。
