# 分野:reverse engineering

## 1. 問題概要
binaryとpngを使ってflagを探す。


## 2. 調査過程
1．
とりあえず、いつも通りfileコマンドで見ていった。
```
file investigative-reversing-0-mystery.png
investigative-reversing-0-mystery.png: PNG image data, 1411 x 648, 8-bit/color RGB, non-interlaced

file investigative-reversing-0-mystery
investigative-reversing-0-mystery: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 3.2.0,
BuildID[sha1]=34b772a4f30594e2f30ac431c72667c3e10fa3e9, not stripped
```

binaryの方はELFファイルだった。  
not stripped: これが一番重要です。 開発者が書いた関数名（main など）や変数名などのデバッグ情報が削除されずに残っている状態です。Ghidraやradare2、objdumpなどで解析する際、処理の全体像が非常に追いやすくなります。  
らしい。  



2．
pngなのでzstegで見ていく。  
```
zsteg investigative-reversing-0-mystery.png
[?] 26 bytes of extra data after image end (IEND), offset = 0x1e873
extradata:0         ..
    00000000: 61 63 61 64 65 6d 7e 80  6b 35 7a 73 69 64 36 71  |academ~.k5zsid6q|
    00000010: 5f 37 38 65 36 62 65 38  64 7d                    |_78e6be8d}      |
imagedata           .. text: "PPP@@@@@@@@@@@@"
```

明らかにflagのようなものがあるね。  



3．
正確に元のフラグへ戻すには、先ほどのELFファイルの中身を解析して「どの文字にいくつ足したのか（引いたのか）」というルールを特定するのが一番確実です。らしい。  

```
objdump -d -M intel investigative-reversing-0-mystery | grep -A 80 "<main>:"  
```

これ打ったら  
```
  11a6:       48 89 45 f8             mov    QWORD PTR [rbp-0x8],rax
    11aa:       31 c0                   xor    eax,eax
    11ac:       48 8d 35 55 0e 00 00    lea    rsi,[rip+0xe55]        # 2008 <_IO_stdin_used+0x8>
    11b3:       48 8d 3d 50 0e 00 00    lea    rdi,[rip+0xe50]        # 200a <_IO_stdin_used+0xa>
    11ba:       e8 c1 fe ff ff          call   1080 <fopen@plt>
    11bf:       48 89 45 c0             mov    QWORD PTR [rbp-0x40],rax
    11c3:       48 8d 35 49 0e 00 00    lea    rsi,[rip+0xe49]        # 2013 <_IO_stdin_used+0x13>
    11ca:       48 8d 3d 44 0e 00 00    lea    rdi,[rip+0xe44]        # 2015 <_IO_stdin_used+0x15>
    11d1:       e8 aa fe ff ff          call   1080 <fopen@plt>
```

みたいなのがたくさん出てきた。  
こういうの読むときはGhidraに放り込んでC言語に変換するらしい。  
今回はAIがC言語に直してくれた。  



4．
```
// 1. フラグ（26文字）を読み込む
char flag[26]; // 例: "academy{f0und_1t_78e6be8d}"

// 2. 最初の6文字 ("academ") はそのまま画像に書き込む
fputc(flag[0], image);
fputc(flag[1], image);
fputc(flag[2], image);
fputc(flag[3], image);
fputc(flag[4], image);
fputc(flag[5], image);

// 3. 7文字目〜15文字目 ("y{f0und_1") は、文字コードを +5 して書き込む
for (int i = 6; i <= 14; i++) {
    fputc(flag[i] + 5, image);
}

// 4. 16文字目 ("t") は、文字コードを -3 して書き込む
fputc(flag[15] - 3, image);

// 5. 残りの17文字目〜26文字目 ("_78e6be8d}") はそのまま書き込む
for (int i = 16; i <= 25; i++) {
    fputc(flag[i], image);
}

```

最初の6文字はそのままで、7～15は＋5、16はー3、17～26はそのままらしい。  

それを直すとacademy{f0und_1t_********}  



## 3. 使用したコマンド
file investigative-reversing-0-mystery.png  
file investigative-reversing-0-mystery  
zsteg investigative-reversing-0-mystery.png  
objdump -d -M intel investigative-reversing-0-mystery | grep -A 80 "<main>:"  
objdump -d -M intel investigative-reversing-0-mystery | grep -A 60 "12d2:"  


## 4. 解法
fileで確認して、pngファイルにzstegを使うことでflagの存在と、暗号化されてることがわかる。  
ELFファイルの方をobjdumpで中身を見て、AIなりGhidraなりでC言語に変換する。  
そうするとどの文字がどのようにシフトされているかが分かるので、それに従って元に戻す。  



## 5. 学んだこと
Ghidraの存在。  
pngにはやはりzstegが有効。  

objdump（オブジェクトダンプ）は、コンパイル済みの実行ファイル（機械語）を人間が読める「アセンブリ言語」に翻訳して表示してくれるLinuxの標準コマンドです。  
• -d (--disassemble)：プログラムの命令部分を逆アセンブルして表示する（これがメイン機能です）。  
• -M intel：アセンブリの表示形式を、読みやすい「Intel記法」にするオプションです（これをつけないと記号が多いAT&T記法になり、さらに読みづらくなります）。  



実施日時: 　2026年12月17日

URL:https://learn.cylabacademy.org/learning-paths/9/69
