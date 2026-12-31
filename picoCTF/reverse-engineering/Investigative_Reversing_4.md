# 分野:reverse-engineering


## 1. 問題概要
bmpファイルが5個あるのでbinaryファイルをデコンパイルしてbmpファイルからflagを読み取るやつ。


## 2. 調査過程
いつも通りbinaryファイルをfileコマンドで見る。   
```
file investigative-reversing-4-mystery
investigative-reversing-4-mystery: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, 
interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 3.2.0, BuildID[sha1]=b671dc4e37510bec651d650ed78ea135f8cdf702, not stripped
```

not strippedの文字があったので多分Ghidraでデコンパイルしてやると思った。   
Ghidraでデコンパイルしてみると三つくらいの関数が使われてた。   

1.main   
<img width="519" height="487" alt="image" src="https://github.com/user-attachments/assets/16999d37-8ff8-4278-8973-9dcaeed12cac" />

2.encodeAll   
<img width="456" height="452" alt="image" src="https://github.com/user-attachments/assets/30656d97-52a5-46aa-a294-a1e672161fb6" />

3.encodeDataInFile   
<img width="654" height="976" alt="image" src="https://github.com/user-attachments/assets/c11faae2-6be7-4938-9174-6c392b4af3a7" />

4.codedChar   
<img width="473" height="225" alt="image" src="https://github.com/user-attachments/assets/93b41521-e0a2-4499-be84-29f3d0f11e86" />


mainやencodeAllを見てもいまいちわからなかったので、まずはencodeDataInFileとcodedCharを変数の名前を変更しながら読み解くことにした。   
そうすると、変数に代入する名前こそ違うが、やってる操作自体は過去の問題と大差ないことに気が付いたので変数の名前を整えながら操作を読み解くことにした。   

そうすると、最初に2019バイト飛ばしてから5の倍数の時だけ最下位ビットにflagの１ビットを埋め込んでることが分かったので、過去に使用したPythonファイルを必要な部分のみ変更し、実行した。   

<img width="521" height="464" alt="image" src="https://github.com/user-attachments/assets/21018331-a196-47a8-85d6-68194b00f4f2" />

するとflagと思われるものが出てきたが、順番が分からなかったので予測で組み立てたら一発で通ってしまった。   

後で分かったことだが、encodeAllを見てみるとfor構文を利用して5,4,3,2,1の順に減らしてることが読み取れたので、本来はそのように読み取る実行するんだろうなと思った。   


## 3. 使用したコマンド
file   


## 4. 解法
fileコマンドでbinaryファイルをしらべ、Ghidraでデコンパイルをする。   
その後、操作を読み取りPythonで復号するコードを作成。実行してflagを取り出す。   


## 5. 学んだこと
最初は複数の関数に分かれていて混乱したが、分からないところは飛ばして分かりそうなところや実際にflagの操作を行ってそうな所だけ読み取ってみると、どの変数がどの役割を担っているか予測できるのでそこから逆算できる。   
直観でflagを入力する前に、一度最初に飛ばしたmainやencodeAllのところから探しておけばよかった。あくまで練習なので   


実施日時: 　2026年12月31日

URL:https://learn.cylabacademy.org/learning-paths/9/73
