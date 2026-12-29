# 分野:reverse-engineering

## 1. 問題概要
暗号化？されてる.bmpファイルをELFファイルをデコンパイルして解く  


## 2. 調査過程
fileコマンドで両方のファイルをしらべる。  
```
file investigative-reversing-2-mystery  
investigative-reversing-2-mystery: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 3.2.0,   
BuildID[sha1]=2d2155d1fe9b3de7809f36ce63468d6e9a9ebbf7, not stripped  

file investigative-reversing-2-encoded.bmp   
investigative-reversing-2-encoded.bmp: PC bitmap, Windows 3.x format, 1765 x 852 x 8, image size 1506336, cbSize 1507414, bits offset 1078  
```
いつも通り、ELFファイルの方からnot strippedがあるのでGhidraでデコンパイルする。

<img width="642" height="1238" alt="スクリーンショット 2026-12-29 150337" src="https://github.com/user-attachments/assets/38ce6a3b-f672-4e46-8430-a7c96bddd054" />

ここは読み解くのが苦手で理解できなかったけど、AIにサポートしてもらいながら理解した。   
やってたこと、   

1.flagのアスキーコード？の8ビットを1ビットずつ取り出す   
2.画像ファイルの1バイトの一番右のビットに取り出したビットを入れる。   

また、デコンパイルから最初に5引いていることは分かったので、Pythonでコードを書いて直す。   
google colabで書いた。   
   

```
with open("investigative-reversing-2-encoded.bmp", "rb") as f:
   data = f.read()

number = 0
char_code = 0
count = 2000
flag = None
for i in range(50):
  char_code = 0
  for j in range(8):
    number = (data[count] & 1) << j
    count += 1
    char_code += number
  flag = char_code + 5
  print(chr(flag), end='')
  
```
解説   
openのとこで"rb"として書くとバイナリとして読み込めるらしい。   
data[2000]とすることで2000バイトから読み込める。   
内側のforで画像ファイルの1ビット目を取り出す。取り出したものをj分スライドさせる。5回目なら5ビット目になるように。   
char_codeに足して1バイトにして、5を足して文字にして終わり。   


実行したらflagが出てきた。   


## 3. 使用したコマンド
file   
zsteg   


## 4. 解法
fileで見るとELFファイルで、not strippedなのでGhidraでデコンパイル。   
デコンパイルから読み取ったことと逆のことをPythonで実装。   
実行してflag入手。   


## 5. 学んだこと
Ghidraの画面ではマウスのホイールクリックで同じ変数を見つけやすくできる。   
Pythonでの実装の仕方。   
AIにやってもらってたら一生できるようになる気がしない。特にデコンパイルされた文字を読み取る過程。   


（追記）   
デコンパイル攻略完了。   

<img width="648" height="1382" alt="image" src="https://github.com/user-attachments/assets/7c09ea73-08bc-46e3-aa86-4258711c7ac6" />
   
   
codeCharの中身   
<img width="532" height="226" alt="image" src="https://github.com/user-attachments/assets/8252576d-4a66-48c5-9d94-f50620ad8c03" />

flag_wordとかにはバイトの情報が入ってて、flag_word[1]は1つ目のバイトのことだよ。ビットではない。   
codeCharのなかではバイトをスワイプさせて取り出したい数字を一ビット目にセットして& 1 (0000,0001のこと)することで一ビット目を取り出してpicture_biteの最下位ビットに埋め込んでるよ。   

実施日時: 　2026年12月29日

URL:https://learn.cylabacademy.org/learning-paths/9/71
