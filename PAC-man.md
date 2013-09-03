## [ROM] P.A.C. Man for HTC J butterfly
[Experimental] [pac_dlxj_4.2-milestone.1.release_20130903-142642.zip](http://www.androidfilehost.com/?fid=23060877490004754)

gappsは[gapps-jb-20130301-signed.zip](http://goo.im/gapps/)を導入すればOK

(Old Version)

[dlxj_PAC_JB_4.2.2-v23.0.0_20130712-155707.zip](http://www.androidfilehost.com/?fid=23043426517778742)

[dlxj_PAC_JB_4.2.2-v23.0.0_20130624-003257.zip](http://www1.axfc.net/uploader/so/2944757.zip)

[dlxj_PAC_JB_4.2.2-v23.0.0_20130613-031737.zip](http://www.androidfilehost.com/?fid=22979706399756129)

[dlxj_PAC_JB_4.2.2-v22.4.0_20130609-184907.zip](http://www.androidfilehost.com/?fid=22979706399755522)

[dlxj_PAC_JB_4.2.2-v22.1.1_20130607-024723.zip](http://www.androidfilehost.com/?fid=22979706399754874)

[dlxj_PAC_JB_4.2.2-v22.1.1_20130531-165944.zip](http://www.androidfilehost.com/?fid=22979706399752977)

[dlxj_PAC_JB_4.2.2-v22.1.1_20130530-013405.zip](http://www.androidfilehost.com/?fid=22979706399752692)

[dlxj_PAC_JB_4.2.2-v22.1.1_20130518-184525.zip](http://www.androidfilehost.com/?fid=22964708692721773)

[dlxj_PAC_JB_4.2.2-v22.1.1_20130513-234306.zip](http://www.androidfilehost.com/?fid=22946563261203948)

[dlxj_PAC_JB_4.2.2-v22.1.1_20130507-152559.zip](http://www1.axfc.net/uploader/so/2894744)

### Changelog
2013/09/03
* 09/03時点での最新ソースコード

2013/07/12
* 07/12時点でのPAC最新ソースコード
* 主にGPU関連の調整
* 話題の、99％の脆弱性を対策

2013/06/24
* 06/24時点でのPAC最新ソースコード
* Bluetooth関連の調整（主に電源管理周り？）
* 音声関連の調整
* 通信関連の調整

2013/06/13
* 06/13時点でのPAC最新ソースコード
* HALO対応

2013/06/09
* 06/09時点でのPAC最新ソースコード
* GPU周りを大幅にアップデート
* CPU周りの調整
* Wi-Fiドライバのアップデート
* オーディオ周りも（ｒｙ
* （アップデート，調整=改善ではないです。何がどうなったのかはあまり把握してません...）

2013/06/07
* 06/07時点でのPAC最新ソースコード
* GPS周りの調整
* 通信周りの調整
* サウンド周りの調整

2013/05/31
* OC/UCの廃止（相当数の個体が起動できなくなるらしいので。）
* GPUドライバの更新
* CPUガバナのinteractive周りの調整

2013/05/30
* 通信周りの調整
* GPU周りの調整
* BluetoothがHIDに対応（実は05/23で対応済）
* Wi-Fiテザリングが出来ない問題を修正
* 動画再生時に画面回転するとフリーズする問題を修正
* その他色々

2013/05/18
* 05/18時点でのP.A.C最新ソースコード
* オーディオ周りの調整
* 通信周りの調整
* カメラ周りの調整
* GPU最低クロック数の上昇
* DPIを480まで弄れるよう修正
* その他色々
* （Paranoidから設定をリセットするか個別にDPIを480に修正すれば、隙間が空く問題が修正できます）
* （調整とは、必ずしも性能が向上した事を意味しません、実験的要素です）
* （今回の修正には@capliozさんに色々と助けていただきました）

2013/05/13
* 05/13時点でのP.A.C最新ソースコード
* LED対応
* カメラ対応
* 起動時のクロックを定格(1.5Ghz)に修正
* Wi-Fiテザリング項目を復活（ただし実際にはまだ機能しない模様）

2013/05/07
* とりあえず公開。現状動く機能はAOKPと同等、要するに日本機能などは動かない。
* CM+AOKP+ParanoidなROMなので、いじれる範囲は結構広くなります。

### What works
* 3G/4G/Wi-Fi
* Bluetooth
* など、基本的な機能

### What NOT works
* NFC/FeliCa等の日本機能
* その他色々

### Unknown
* GPS

### よくありそうな質問
・HTCロゴから先に進まない

画面を適当にタップしてると先に進みます。

・ソフトウェアキーを消したい

設定→Hybrid properties→ParanoidAndroidの設定→インターフェース→ナビゲーションバーを0％に。

### お知らせ
・Sweep2Wakeについて

[http://gadget.takoweb.com/htl21-sweep2wake/](http://gadget.takoweb.com/htl21-sweep2wake/)の「ソフトウェアの導入」の項目から進めれば有効になります。

・動画再生について

動画再生中に画面の向きを変更すると、高確率でGPU描画出来なくなります。（フリーズしたように見える）

もし止まってしまったら、電源ボタンを10秒ほど押してリセットするしかありません。

### 注意事項
S-ONな人は、ROMを焼いた後にzipからboot.imgを取り出して、fastbootで焼いてください。

完全な人柱版。NV情報がおかしくなっても責任とれません（無いとは思うけど、Jの時にNV情報が書き換わったことがあるので。）

他にもどんな未知の不具合が含まれているか分かりません！

導入は自己責任で。AT YOUR OWN LISK!!