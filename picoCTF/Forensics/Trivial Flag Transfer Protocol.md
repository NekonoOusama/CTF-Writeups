# 分野:forensics

## 1. 問題概要
.pcapng内のflagを探す。


## 2. 調査過程
## 1

tsharkで通信の全体像の把握
tshark -r tftp.pcapng -q -z io,phs
```
===================================================================  

Protocol Hierarchy Statistics  

Filter:  
frame                                    frames:152413 bytes:47086514  
  eth                                    frames:152413 bytes:47086514   
    ip                                   frames:152399 bytes:47085800     
      udp                                frames:152399 bytes:47085800       
        tftp                             frames:152395 bytes:47084936          
          data                           frames:76192 bytes:42512764            
        ssdp                             frames:4 bytes:864  
    arp                                  frames:14 bytes:714  
===================================================================  
```
## 2
GUIのWiresharkでtftp.pcapngを開き、オブジェクトを個別抽出
操作: ファイル ＞ オブジェクトをエクスポート ＞ TFTP... ＞ すべて保存

• 通信内から以下の5つのファイルが取り出せた。
	• plan（59 bytes）
	• program.deb（138 kB）
	• picture1.bmp / picture2.bmp / picture3.bmp（3枚の画像）


## 3
一番小さいplanを開いたら、VHFRQGURCEBTENZNAQUVQVGJVGU-QHRQVYVTRAPR.PURPXBHGGURCUBGBF　があった。
ROT13で復号したらI USED THE PROGRAM AND HID IT WITH -DUEDILIGENCE. CHECK OUT THE PHOTOSとなった。


## 4
一緒に転送されていた program.deb を展開し、犯人が使ったプログラムの正体を調べた。

dpkg-deb -R program.deb deb_out  

find deb_out -type f  
deb_out/DEBIAN/control  
deb_out/DEBIAN/md5sums  
deb_out/usr/bin/steghide  
deb_out/usr/share/doc/steghide/ABOUT-NLS.gz  
deb_out/usr/share/doc/steghide/BUGS  
deb_out/usr/share/doc/steghide/changelog.Debian.amd64.gz  
deb_out/usr/share/doc/steghide/changelog.Debian.gz  
deb_out/usr/share/doc/steghide/changelog.gz  
deb_out/usr/share/doc/steghide/copyrigh  　
deb_out/usr/share/doc/steghide/CREDITS  
deb_out/usr/share/doc/steghide/HISTORY  
deb_out/usr/share/doc/steghide/LEAME.gz  
deb_out/usr/share/doc/steghide/README.gz  
deb_out/usr/share/doc/steghide/TODO  
deb_out/usr/share/locale/de/LC_MESSAGES/steghide.mo  
deb_out/usr/share/locale/es/LC_MESSAGES/steghide.mo  
deb_out/usr/share/locale/fr/LC_MESSAGES/steghide.mo  
deb_out/usr/share/locale/ro/LC_MESSAGES/steghide.mo  
deb_out/usr/share/man/man1/steghide.1.gz  

中身がステガノグラフィーツールの steghide であると判明。

## 5
steghide extract -sf picture3.bmp -p "DUEDILIGENCE"　を行い、picture3.bmpからflag.txtを抽出し終了。

## 3. 使用したコマンド
tshark -r tftp.pcapng -q -z io,phs  

dpkg-deb -R program.deb deb_out    

steghide extract -sf picture3.bmp -p "DUEDILIGENCE"

## 4. 解法
通信の全体像を把握し、通信がTFTPであり、通信の中で何かファイルがやり取りされていることを理解する

転送されたファイルをWiresharkを使い復元する。GUI版のWiresharkを使うことでファイルが混ざるのを防ぎ、オブジェクトを個別抽出する。

メモの暗号をROT13で解読し、その英文からflagをプログラムと DUEDILIGENCE を使って写真の中に隠したというヒントを得る。

dpkg-deb -R program.deb deb_outを実行し、隠すのに使用したツールを特定する。その結果中身がステガノグラフィーツールのsteghideであると判明する。

特定したツールと、複合したパスフレーズを用いて三枚の画像に対して抽出を実行。

picture3.bmpからflag.txtを得る。終了。

## 5. 学んだこと
くそむずくて笑える。


今後使える「フォレンジック調査の鉄則」まとめ　　


状況・手がかり	　　　　　　　　　　　　|　まず使うべきツール・コマンド  
大量のパケットがある	　　　　　　　　　|　tshark -r ファイル -q -z io,phs で通信の種類（割合）を見る　　  
HTTPやTFTPでファイルが送られている	　 |　Wireshark の オブジェクトをエクスポート (Export Objects) で抜く　　  
英字だけの不自然な文字列（{} あり）	　  |　ROT13（シーザー暗号）を疑う　　  
.deb やアーカイブが落ちている	　　　　　|　dpkg-deb -R や unzip / tar で展開して正体を見る　　  
無圧縮の画像（.bmp や .png）がある　　　|　steghide や zsteg、binwalk でステガノグラフィを疑う　　  




実施日時: 　2026年12月16日

URL:https://learn.cylabacademy.org/learning-paths/16/130
