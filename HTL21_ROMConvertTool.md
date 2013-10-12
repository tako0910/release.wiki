## [Tool] HTL21 ROM Convert Tool
### Download
新しいバージョンが良いというわけではなく、ROMのリリース日時に近いバージョンを選ぶと良いと思われます。

うまくいかない場合、別のバージョンを試してみてください。

───

It's not always the case that newer version is good.

You should choose nearly the version of ROM.

If something is wrong, please try another version.

***

[Experimental] 2013/10/12
* （準備中）

### これは何？ (What's this?)
いわゆる、一撃と呼ばれる物です。

CM系海外版(DROID DNA)のROMをHTL21(HTC J butterfly)で使えるように変換するツールです。

現行バージョンでは、Sense系ROMには対応していません。

───

This is ROM converter.

Can convert CM-based ROM for dlx(DROID DNA) to dlxj(HTL21, HTC J butterfly).

Sense-based ROM can't convert in present version.

### 使い方 (How to use)
* Windows

`convert.exe zipfile version [network]`

* Mac, Linux

`convert.pl zipfile version [network]`

zipfileには変換元となる海外版ROMを指定します。

versionは、Android4.2.2（cm10.1）の場合は42を、Android4.3（cm10.2）の場合は43を指定します。

networkは、CDMAで使う場合は1を、GSM/WCDMAで使う場合は2を指定します。指定されなかった場合は1が指定されます。

（もちろん、HTL21はSIMロックが掛かっていますから、通常利用の場合は1しか使用できません。）

───

zipfile -> rom file path

version -> if Android 4.2.2(cm-10.1), set 42 or Android 4.3(cm-10.2), set 43.

network -> if you use CDMA, set 1 or GSM/WCDMA, set 2.
(HTL21 is sim-locked, so normal HTL21 device can set only 1.)

* 使用例 (For example)

`convert.exe C:\Users\tako0910\Downloads\rom.zip 42 1`

`./convert.pl ../rom.zip 43 2`

### 現状の仕様、既知の不具合
* 日本機能は利用不可。（Japanese original function[NFC, FeliCa, IrDA, etc...] can't work.）

* cm-10.2では画面回転が効かない不具合があります。(Bug cm-10.2: Rotate can't work.)

* cm-10.2ではスリープ時にバックライトが点灯したままになる不具合があります。(Bug cm-10.2: Backlignt still ON when sleep.)

　電池が極端に減るわけではありません。また、パネルの種類によって挙動が異なるかもしれません。

### お知らせ
* Javaがインストールされているかつ、パスが通っていないと使用できません。

* Linuxで使う場合、7zaにパスが通っていないと使用できません。

Ubuntuの場合は、`sudo apt-get install p7zip-full`等で行けると思います。

* LinuxでCan't locate Archive/Zip.pm等と言われる場合は、`sudo cpan -fi Archive::Zip`で
解消できると思います。

### 注意事項
全ては自己責任でお願いします。

AT YOUR OWN LISK!!