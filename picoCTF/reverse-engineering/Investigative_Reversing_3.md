# 分野:reverse-engineering


## 1. 問題概要
binaryファイルからGhidraを使ってデコンパイルし、bmpファイルからflagを取り出す。


## 2. 調査過程
fileコマンドでbinaryファイルを見て、not strippedって書いてあったのでいつも通りGhidraを使って解くことを確信。   

```
file investigative-reversing-3-mystery
investigative-reversing-3-mystery: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, 
interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 3.2.0, BuildID[sha1]=84b6f32deb8d6ef5099ab1fac1a24f3f273cfaa0, not stripped
```

Ghidraを使ってデコンパイルし、そのコードを読み解く。   

<img width="565" height="1339" alt="image" src="https://github.com/user-attachments/assets/2bb36863-7f71-44a4-a82b-593f602c5220" />

      
codedCharの中身はこちら   

<img width="436" height="216" alt="image" src="https://github.com/user-attachments/assets/25abf6c8-9ba7-4dc1-ae80-7800c292b3d3" />



コードを読んだら、723バイトから始まっていること、最下位ビットが0の時（偶数）だけcodedCharを実行していることが分かった。   
codedCharを見ると、flagの最下位ビットを写真の最下位ビットに隠していることが分かった。   

つまり、自分がやるべきことはPythonで偶数の時だけ最下位ビットを取り出し、flagを復元し、奇数の時は読み込まず飛ばしていくコードを作ればいいと分かった。   
Google colabで昨日使用したPythonコード(Investigative_Reversing_2で使用したもの)を再利用して行った。   

```
with open("investigative-reversing-3-encoded.bmp", "rb") as f:
   data = f.read()

number = 0
char_code = 0
count = 723
flag = None
for i in range(100):
  char_code = 0
  if i % 2 == 0:
    for j in range(8):
      number = (data[count] & 1) << j
      count += 1
      char_code += number
    flag = char_code
    print(chr(flag), end='')
  else:
    count += 1
```

実行したらflagが出てきた。



## 3. 使用したコマンド
file


## 4. 解法
Ghidraを利用してデコンパイルし、読み取ることで操作を理解しPythonでその逆の操作をしてflagを取り出す。


## 5. 学んだこと
初めてAIに頼らず自分でC言語読んで解けたのでうれしかった。
やってること自体は前回のものと変わらなかったので、そこまでの難易度ではないと思った。


実施日時: 　2026年12月30日

URL:https://learn.cylabacademy.org/learning-paths/9/72
