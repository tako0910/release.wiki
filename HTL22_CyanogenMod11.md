## [ROM] CyanogenMod 11 for HTC J One
[Experimental] 
* [cm-11-20140116-UNOFFICIAL-m7wlj.zip](http://www.androidfilehost.com/?fid=23311191640114337)

gappsはどれを焼けばいいのかイマイチはっきりしていませんが、とりあえず

[gapps-kk-20131110-artcompatible.zip](http://d-h.st/hSL)を導入すればARTで正常起動できることを確認しています。

(OLD Versions)
* [cm-11-20131206-UNOFFICIAL-m7wlj.zip](http://www.androidfilehost.com/?fid=23252070760973406)
* [cm-11-20131127-UNOFFICIAL-m7wlj.zip](http://www.androidfilehost.com/?fid=23212708291682074)
* [cm-11-20131122-UNOFFICIAL-m7wlj.zip](http://www.androidfilehost.com/?fid=23212708291680612)

### 重要
従来のリカバリでは、ROM/gappsのフラッシュに失敗するので、以下のTWRPをお使いください。
* [openrecovery-twrp-2.6.3.3-m7wlj.img](http://www.androidfilehost.com/?fid=23212708291680616)

USB-OTGは今のところ動きません。

### Changelog
●2014/01/16
* S2W/DT2Wとか、前にフロントエンド無いよって書いたけど、Trickster MOD使えば設定できました。

* センサドライバ更新

* 描画が止まってアプリが落ちる問題が多分解決

* au（KDDI)ネットワークで発着信できない問題を修正

●2013/12/06
* Sweep2Wake/DoubleTap2Wake/Logo2Menu/Logo2Wakeを有効にしました。

設定のためのフロントエンドが無いので、現状はデフォルトから設定を変更する場合、自力でパラメータを変更する必要があります。

http://forum.xda-developers.com/showthread.php?t=2249774

XDAのこのページ辺りが参考になると思います。

* 設定（Settings.apk）にボタン割り当ての項目が追加されました。

* その他、wpa_supplicantのパラメータ等細かいところを色々。

●2013/11/27
* 各種ドライバ更新（GPU,touchscreen等）

* カーネルレベルでは有効だったhTCロゴ部分を無効化（今後どうしましょ、公式では使えないけど。）

ボタン割り当て変更は多分CM公式でまだ未実装なので、暫くお待ち下さい...

* microSDのサポート

●2013/11/22
* とりあえず公開

### 既知の不具合
* HTCロゴのまま起動しない

->初回起動はブートアニメーションが表示されるまで1分程度掛かる場合があります。

* Wi-Fi接続時、DHCPからアドレスが取れない

->静的IPアドレスを割り振ってください。

* スリープから復帰できない場合がある(ARTのみ？)

->電源長押しで再起動してください。

* カメラの比率がおかしい

->プレビュー時はおかしいけど、実際に撮影すると正常みたいです。原因調査中。

* データ通信ができない

->\*#\*#4636#\*#\*で適切なネットワークタイプを指定してみてください。

* 通話ができない

->auLTESIMの場合、LTEに接続可能なネットワークタイプを指定していると発着信出来ないという報告を受けています。

### What works
* 3G/4G
* Wi-Fi
* Bluetooth
* ART（多分）
* など、基本的な機能

### What NOT works
* NFC/FeliCa等の日本機能
* その他色々

### お知らせ
・フィードバック大歓迎。[@tako0910](https://twitter.com/tako0910)までどうぞ。

### よくありそうな質問
・SIMが読めなくなった、データ通信が出来ない！ROM戻しても、RUUしてもなおらない！

「設定」→無線とネットワーク欄の「その他」→「モバイルネットワーク」→「CDMA登録」で、

RUIM/SIMとNVが選択肢にあって、もしNVが選択されている場合、RUIM/SIMを選択し、再起動してみてください。

その項目が存在しない場合は、CyanogenMod10.1を焼いてみてください。

### 注意事項
完全な人柱版。何があっても責任とりません。

どんな未知の不具合が含まれているか分かりません！

導入は自己責任で。AT YOUR OWN LISK!!