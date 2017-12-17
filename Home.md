* 画像  
　![本体](https://github.com/shu8180/lirc/blob/master/images/%E6%9C%AC%E4%BD%93%EF%BC%91.JPG)  
　![内部](https://github.com/shu8180/lirc/blob/master/images/%E6%9C%AC%E4%BD%93%EF%BC%92.JPG)  
　![内部を斜めから](https://github.com/shu8180/lirc/blob/master/images/%E6%9C%AC%E4%BD%93%EF%BC%93.JPG)  

* 参考サイト  
　Raspbian Stretchで LIRC機能を使った学習リモコン、赤外線リモコンを動かす方法  
　<http://www.neko.ne.jp/~freewing/raspberry_pi/raspberry_pi_stretch_lirc_ir_remote_control_2017/>  
　　「● Raspberry Pi3の GPIO端子の LIRC機能を有効化して リモコン送受信をしてみるテスト  
　　　　この手順で Raspbian Stretchで LIRCの赤外線リモコンを動かせます。」  

* 使用部品  
　1. Raspberry Pi Zero  
　　　<https://www.switch-science.com/catalog/3191/>  
　2. microSD  
　　　<http://kakaku.com/camera/microsd-card/itemlist.aspx?pdf_Spec301=16>  
　3. USB無線超小型LANアダプタ  WDC-150SU2MWH  
　　　<http://www2.elecom.co.jp/network/wireless-lan/adapter/wdc-150su2m/>  
　4. USB → microUSB変換アダプタ  
　　　<https://www.donya.jp/item/27428.html>  
　5. AC-USB変換アダプタ（ダイソー）  
　6. USBケーブル（ダイソー）  
　7. ５ｍｍ赤外線ＬＥＤ　ＯＳＩ５ＦＵ５１１１Ｃ－４０　（５個入）  
　　　<http://akizukidenshi.com/catalog/g/gI-03261/>  
　8. 赤外線リモコン受信モジュール　ＰＬ－ＩＲＭ０１０１（３８ｋＨｚ）シールド付  
　　　<http://akizukidenshi.com/catalog/g/gI-00622/>  
　9. トランジスタ２ＳＣ１８１５ＧＲ　６０Ｖ１５０ｍＡ  
　　　<http://akizukidenshi.com/catalog/g/gI-00881/>  
　10. カーボン抵抗（炭素皮膜抵抗）　１／４Ｗ　1KΩ  
　　　<http://akizukidenshi.com/catalog/g/gR-25102/>  
　11. カーボン抵抗（炭素皮膜抵抗）　１／４Ｗ　100Ω  
　　　<http://akizukidenshi.com/catalog/g/gR-25101/>  
　12. ミニブレッドボード　ＢＢ－６０１（白）  
　　　<http://akizukidenshi.com/catalog/g/gP-05155/>  
　13. ブレッドボード・ジャンパーワイヤ  
　　　<http://akizukidenshi.com/catalog/g/gP-00288/>  
　　　<http://akizukidenshi.com/catalog/g/gC-08933/>  
　14. ダイソー クリアケース  

* インストール  
 ※Raspbian Stretchを使用  
　$ sudo apt-get update  
　$ sudo apt-get -y install vim

　lircをインストール  
　$ sudo apt-get -y install lirc  

　/etc/lirc/lirc_options.confファイルを編集  
　$ sudo vi /etc/lirc/lirc_options.conf  
  driver = default  
　device = /dev/lirc0

　/boot/config.txtを編集して、dtoverlay行を追加  
　$ sudo vi /boot/config.txt  
　dtoverlay=lirc-rpi:gpio_out_pin=3,gpio_in_pin=2,gpio_in_pull=up  

　一旦、再起動  
　$ sudo reboot

　lircd stopで lircdを停止する。  
　$ sudo service lircd stop  

　リモコン受信の動作確認  
　$ mode2 -d /dev/lirc0  

　リモコンの内容を記憶させる（赤外線学習内容の confファイルを全自動で生成してくれる）  
　$ irrecord -n -d /dev/lirc0  
> Using driver devinput on device /dev/lirc0
> 
> irrecord -  application for recording IR-codes for usage with lirc
> Copyright (C) 1998,1999 Christoph Bartelmus(lirc@bartelmus.de)
> 
> 　～～～　省略　～～～
> 　～～～　省略　～～～
> 
> Press RETURN to continue. ← ここでリターンキーを押す
> 
> Usually you should not create a new config file for devinput
> 　～～～　省略　～～～
> Press RETURN to continue. ← ここでリターンキーを押す
> 
> 　外来ノイズ信号の有無をチェックするので何もしないで待つ。
> Checking for ambient light  creating too much disturbances.
> Please don't press any buttons, just wait a few seconds...
> 
> No significant noise (received 0 bytes)
> 　外来ノイズ信号の有無をチェックするので何もしないで待つ。
> 
> Enter name of remote (only ascii, no spaces) : dvd ← リモコンの名前を入力する> （例：dvd）
> ※ dvd.lircd.confのファイル名で赤外線リモコン信号を学習した内容が記録される
> 
> Using dvd.lircd.conf as output filename
> 
> Now start pressing buttons on your remote control.
> 
> It is very important that you press many different buttons randomly
> and hold them down for approximately one second. Each button should
> generate at least one dot but never more than ten dots of output.
> Don't stop pressing buttons until two lines of dots (2x80) have
> been generated.
> 直訳：
> ・リモコンのボタンを１秒程度押して。
> ・ドットが１個以上で 10個を超えない様に。
> ・いろんなボタンを押して。
> ・ドットが 2行になるまでボタンを押して。
> 
> Press RETURN now to start recording. ← ここでリターンキーを押す
> 
> （学習したいリモコンのボタンを下記の要領で押す。）
> ・リモコンのボタンを１秒程度押して。
> ・ドットが１個以上で 10個を超えない様に。
> ・いろんなボタンを押して。
> ・ドットが 2行になるまでボタンを押して。
> リモコンのボタンを押す度にドットが表示される。
> 
> Got gap (108559 us)}
> 
> Please keep on pressing buttons like described above.
> （学習したいリモコンのボタンを同じ要領で押す。）
> リモコンのボタンを押す度にドットが表示される。
> 
> Please enter the name for the next button (press <ENTER> to finish recording)
> VOLP（学習したいリモコンのボタンの名前を入力する。例：VOLPで音量プラス）
> 
> Now hold down button "VOLP".
> （音量プラスボタンを押す。）
> 
> Please enter the name for the next button (press <ENTER> to finish recording)
> VOLM（学習したいリモコンのボタンの名前を入力する。例：VOLMで音量マイナス）
> 
> Now hold down button "VOLM".
> （音量マイナスボタンを押す。）
> 
> Please enter the name for the next button (press <ENTER> to finish recording)
> （リターンキーを押すと学習終了）
> 
> Successfully written config file dvd.lircd.conf

　リモコンの定義ファイルを /etc/lirc/lircd.conf.d/にコピーする  
　$ sudo cp dvd.lircd.conf /etc/lirc/lircd.conf.d/  

　LIRCサービスを再起動  
　$ sudo service lircd restart  

　リモコンの定義内容を確認する  
　$ irsend LIST "" ""  
　　devinputが 2個有ると駄目なので devinput.lircd.confファイルを削除する  
　　$ sudo rm /etc/lirc/lircd.conf.d/devinput.lircd.conf  
　　LIRCサービスを再起動  
　　$ sudo service lircd restart

　リモコンの定義内容を確認する  
　$ irsend LIST dvd ""  

　リモコンの内容を送信する  
　$ irsend SEND_ONCE dvd VOLP


* WebIOpiインストール  
　参考サイト  
　<https://qiita.com/caad1229/items/eac59fc5615ff5701e86>  

　* インストール  
　　$ sudo apt-get install python3-dev python3-pip  
　　
　root@raspberrypi:/usr/local/lib/python3.5/dist-packages/WebIOPi-0.7.1-py3.5-linux-armv6l.egg/webiopi/protocols# vi http.py
　208行目

