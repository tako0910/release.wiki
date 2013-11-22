## [ROM] CyanogenMod 11 for HTC J One
[Experimental] 
* [cm-11-20131122-UNOFFICIAL-m7wlj.zip](http://www.androidfilehost.com/?fid=23212708291680612)

gappsはどれを焼けばいいのかイマイチはっきりしていませんが、とりあえず

[gapps-kk-20131110-artcompatible.zip](http://d-h.st/hSL)を導入すればARTで正常起動できることを確認しています。

### 重要
従来のリカバリでは、ROM/gappsのフラッシュに失敗するので、以下のTWRPをお使いください。
* [openrecovery-twrp-2.6.3.3-m7wlj.img](http://www.androidfilehost.com/?fid=23212708291680616)

ちなみにUSB-OTGは対応させようと頑張りましたが、今のところ動かないようです。

TWRPを初めて作り不安なので、こちらのバグ報告なども同時にお待ちしております。

### 既知の不具合
* HTCロゴのまま起動しない

->初回起動はブートアニメーションが表示されるまで1分程度掛かる場合があります。

* Wi-Fi接続時、DHCPからアドレスが取れない

->静的IPアドレスを割り振ってください。


* スリープから復帰できない場合がある

->電源長押しで再起動してください。

### Changelog
2013/11/22
* とりあえず公開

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