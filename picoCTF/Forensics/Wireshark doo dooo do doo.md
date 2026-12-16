# 分野:Forensics

## 1. 問題概要
.pcapngファイルからflagを見つける



## 2. 調査過程
1．  
とりまfileした  
file shark1.pcapng  
shark1.pcapng: pcapng capture file - version 1.0  
ちゃんとpcapngだったからOK  


2.  
tshark -r shark1.pcapng -q -z follow,tcp,ascii,0でやったけど、暗号化されてるみたいな文字ばっかで分からんかった。  
| grep academyとか | grep -o '\{[^}]*\}' でやったけど見つからず。  


3.  
プロトコルの全体像を見るコマンドがあるらしい。  
tshark -r shark1.pcapng -q -z io,phs  
```
===================================================================
Protocol Hierarchy Statistics
Filter:

frame                                    frames:987 bytes:1524814
  eth                                    frames:987 bytes:1524814
    ip                                   frames:985 bytes:1524716
      tcp                                frames:985 bytes:1524716
        http                             frames:288 bytes:1158734
          mime_multipart                 frames:142 bytes:78526
          data-text-lines                frames:2 bytes:695
        tls                              frames:43 bytes:75441
    arp                                  frames:2 bytes:98
===================================================================
```
data-text-linesが怪しいと踏んだ。なぜならframes:2だし。


4.
そこが何番目のTCPstreamなのかを特定するためのコマンド  
tshark -r shark1.pcapng -Y "data-text-lines" -T fields -e frame.number -e tcp.stream -e http.request.uri -e http.response.code  

p.stream -e http.request.uri -e http.response.code  
827     5       /       200  
964     14      /latest/meta-data/instance-action       200  


5.
streamの中身を見るコマンド。上で5と14の二つがでてきてどっちか分からんかったからどっちもやった。  
tshark -r shark1.pcapng -q -z follow,http,ascii,5  
tshark -r shark1.pcapng -q -z follow,http,ascii,14  

そしたら5の方でGur synt vf npnqrzl{c33xno00_1_f33_h_********}っていう明らかにflagっぽいやつ出てきた。  


6.
とりあえず、暗号化されてそうなので全アルファベット分スライドさせてみた。  

## Python code  
```
cipher = "Gur synt vf npnqrzl{c33xno00_1_f33_h_********}"  

for shift in range(26):  
    result = ""  

    for c in cipher:  
        if c.isupper():  
            result += chr((ord(c) - 65 - shift) % 26 + 65)  
        elif c.islower():  
            result += chr((ord(c) - 97 - shift) % 26 + 97)  
        else:  
            result += c  

    print(f"Shift {shift}: {result}")  
```

そうするとShift 13: The flag is academy{p33kab00_1_s33_u_********}が出てきたので終わり。ROT13だったみたい。  

## 3. 使用したコマンド
tshark -r shark1.pcapng -q -z io,phs  

tshark -r shark1.pcapng -Y "data-text-lines" -T fields -e frame.number -e tcp.stream -e http.request.uri -e http.response.code  

tshark -r shark1.pcapng -q -z follow,http,ascii,5  


## 4. 解法
プロトコルの全体を見て怪しいやつを見つける。  

その後、怪しいところのTCPstreamが何番かを見つける。  

そのTCPstreamの番号の中身を見る。  

暗号化されているので復号。  


## 5. 学んだこと
pcapngはtsharkでプロトコルの全体像を見る。  

暗号化されたflagの見方。  
「記号 { } がそのまま見えている」場合 → シーザー暗号（ROT13など）  
「英数字だけで末尾に = がある、または文字列が長い」場合 → Base64 / Hex（エンコード）  
「% や \x が混ざっている」場合 → URLエンコード / エスケープ文字  


実施日時: 　2026年12月16日

URL:https://learn.cylabacademy.org/learning-paths/16/129
