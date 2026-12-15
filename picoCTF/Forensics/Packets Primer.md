# 分野:Forensics

## 1. 問題概要
.pcapからflagを見つける


## 2. 調査過程
1.
fileで一応見といた。
network-dump.flag.pcap: pcap capture file, microsecond ts (little-endian) - version 2.4 (Ethernet, capture length 262144)

2.
catで中身見たらflagあったけど、正規ルートっぽくないので回答せず。

3.
.pcapのファイルにはtsharkというコマンドを使うらしいからやってみた
tshark network-dump.flag.pcap

user@DESKTOP-EHTT97D:/mnt/c/Users/user$ tshark network-dump.flag.pcap
Capturing on 'eth0'
tshark: Invalid capture filter "network-dump.flag.pcap" for interface '(null)'.

That string isn't a valid capture filter (can't parse filter expression: syntax error).
See the User's Guide for a description of the capture filter syntax.
0 packets captured

4.
ファイルを読み込ませるときは -r を使うらしい。
tshark -r network-dump.flag.pcap

    1   0.000000    10.0.2.15 → 10.0.2.4     TCP 74 48750 → 9000 [SYN] Seq=0 Win=64240 Len=0 MSS=1460 SACK_PERM TSval=2379213156 TSecr=0 WS=128
    2   0.000896     10.0.2.4 → 10.0.2.15    TCP 74 9000 → 48750 [SYN, ACK] Seq=0 Ack=1 Win=65160 Len=0 MSS=1460 SACK_PERM TSval=1760620995 TSecr=2379213156 WS=128
    3   0.001006    10.0.2.15 → 10.0.2.4     TCP 66 48750 → 9000 [ACK] Seq=1 Ack=1 Win=64256 Len=0 TSval=2379213157 TSecr=1760620995
    4   0.001225    10.0.2.15 → 10.0.2.4     TCP 126 48750 → 9000 [PSH, ACK] Seq=1 Ack=1 Win=64256 Len=60 TSval=2379213157 TSecr=1760620995
    5   0.002031     10.0.2.4 → 10.0.2.15    TCP 66 9000 → 48750 [ACK] Seq=1 Ack=61 Win=65152 Len=0 TSval=1760620996 TSecr=2379213157
    6   5.020406 PCSSystemtec_93:ce:73 → PCSSystemtec_af:39:9f ARP 60 Who has 10.0.2.15? Tell 10.0.2.4
    7   5.020454 PCSSystemtec_af:39:9f → PCSSystemtec_93:ce:73 ARP 42 10.0.2.15 is at 08:00:27:af:39:9f
    8   5.031936 PCSSystemtec_af:39:9f → PCSSystemtec_93:ce:73 ARP 42 Who has 10.0.2.4? Tell 10.0.2.15
    9   5.032822 PCSSystemtec_93:ce:73 → PCSSystemtec_af:39:9f ARP 60 10.0.2.4 is at 08:00:27:93:ce:73

これは概要しか読み取れないらしい。

5.
tshark -r network-dump.flag.pcap -q -z follow,tcp,ascii,0を使えとの指示


===================================================================

Follow: tcp,ascii

Filter: tcp.stream eq 0 

Node 0: 10.0.2.15:48750 

Node 1: 10.0.2.4:9000 

60 

a c a d e m y { p 4 c k 3 7 _ 5 h 4 r k _ 5 b 0 c 3 5 8 2 }


===================================================================
でてきた

## 3. 使用したコマンド
file network-dump.flag.pcap
cat network-dump.flag.pcap
tshark network-dump.flag.pcap
tshark -r network-dump.flag.pcap
tshark -r network-dump.flag.pcap -q -z follow,tcp,ascii,0

## 4. 解法
tshark -r network-dump.flag.pcap -q -z follow,tcp,ascii,0で中身のデータ（ペイロード）」だけを抽出する。


## 5. 学んだこと
.pcap（Packet Capture）とは、ネットワーク上を流れる通信データ（パケット）をそのまま記録・保存したファイルの標準フォーマット（拡張子)

tsharkでファイルを読み込むときは -r を付ける


tshark -r network-dump.flag.pcap -q -z follow,tcp,ascii,0　解説
-q（Quiet：静かに）

• 役割: 通常 tshark を実行したときに出る「1行ずつのパケット概要一覧（1 0.000000 ... [SYN] など）」の出力をオフにします。


-z（統計・解析機能の呼び出し）

• 役割: Wiresharkのメニューにある「統計（Statistics）」や「追跡（Follow）」などの高度な解析機能をCUIから呼び出すためのスイッチです。


follow	通信の流れ（ストリーム）を追跡・結合する機能を使う


tcp	追跡するプロトコルの種類


ascii	中身のデータを「ASCII文字（テキスト）」として表示する

0	何番目のストリーム（会話）を追跡するか




実施日時: 　2026年12月15日

URL:https://learn.cylabacademy.org/learning-paths/16/128
