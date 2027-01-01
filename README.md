<p align="center">
  <img src="hermes-icon.png" width="200" alt="Hermes">
</p>

# Hermes

Rust製受信エンジンMentalRayを心臓部に、録画を途中で終わらせないことを目指したWindowsアプリです。録画中でもstoneでプレビューできます。

HermesだけでなくTVTest/TVRockでも使えます。

最新版: Hermes 0.1.462
https://github.com/newfrontierstudio/hermes/releases/tag/v0.1.462録画中でもstoneでプレビューできます。

HermesだけでなくTVTest/TVRockでも使えます。

最新版: Hermes 0.1.462
https://github.com/newfrontierstudio/hermes/releases/tag/v0.1.462録画中でもstoneでプレビューできます。

HermesだけでなくTVTest/TVRockでも使えます。

最新版: Hermes 0.1.462
https://github.com/newfrontierstudio/hermes/releases/tag/v0.1.462

Hermesは、テレビ番組の予約と録画をまとめて扱うWindowsアプリです。その心臓部が、受信エンジンのMentalRayです。

MentalRayは、放送を受け取って録画へ渡す一番大事な部分を、Rustで新しく作ったものです。速く、安定して、長く使える受信を目指しています。

録画は途中で終わらせません。受信が止まっても、終了時刻まで再接続して、同じファイルへ録画を続けます。録画中でも、録画を止めずにMPC-BEでプレビューできます。

## MentalRay

- 受信の心臓部をRustで作り直しました。
- 複数の番組を同時に録画できます。
- 受信が途切れても、終了時刻まで録画を続けます。

## 従来のBonDriverとの違い

従来のBonDriverは、呼ばれたときに放送データを汲み出します。選局やカードの処理で手が止まると、放送データの受け取りも一緒に止まり、映像が欠けることがあります。

MentalRayは、放送データを受け取る専用の流れを持ち、常時汲み続けます。選局やカードの処理は別の流れで並行して行うため、そちらで手間取っても受信は止まりません。

![MentalRayと従来のBonDriverの違い](https://github.com/newfrontierstudio/hermes/releases/download/v0.1.129/mr-vs-bondriver.png)

## 互換性

MentalRayはHermes専用ではありません。

- Hermesで、そのまま使えます。
- TVTestからも使えます。
- TVRockと組み合わせた従来の環境でも使えます。

Hermesへ移っても、使い慣れたTVTest／TVRockの環境へ戻っても、同じMentalRayで受信できます。

## できること

- 番組表を見ながら、見たい番組を予約できます。
- キーワードで番組を自動検索し、見つかった番組を予約できます。
- 録画中の番組を、録画を止めずにMPC-BEでプレビューできます。
- 録画済み番組を一覧から選び、すぐに再生できます。
- 録画先やファイル名を、使いやすい形に設定できます。

好きな番組を、確実に録るためのアプリです。

## インストール

Releases から `Hermes-0.1.462-Setup-x64.exe` をダウンロードして実行してください。

- 受信に必要なものはインストーラーに同梱しています
- アンインストールしても、録画ファイルと設定は削除されません

## ZOOstudio からの移行

設定データの保存先は ZOOstudio と同じ場所（`%LOCALAPPDATA%\ZOOstudioPre`）です。ZOOstudio を使っていた方は、Hermes をインストールすれば予約と設定がそのまま引き継がれます。移行のための手続きはありません。

Hermes 本体はオープンソースではありません。

## 不具合報告

版数・環境・再現手順と、ログのコピーを添えて Issue へお願いします。
