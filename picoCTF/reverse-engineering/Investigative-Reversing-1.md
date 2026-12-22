# 分野:reverse-engineerning

## 1. 問題概要
binaryコードとpngファイル三つからflagを探す。


## 2. 調査過程
写真をzstegで見てみる。
```
zsteg investigative-reversing-1-mystery.png
zsteg investigative-reversing-1-mystery2.png
zsteg investigative-reversing-1-mystery3.png
```
それぞれ
```
png1
[?] 16 bytes of extra data after image end (IEND), offset = 0x1e873
extradata:0         .. text: "ey{An1_c66af33b}"
imagedata           .. text: "PPP@@@@@@@@@@@@"

png2
[?] 2 bytes of extra data after image end (IEND), offset = 0x1e873
extradata:0         ..

    00000000: 76 68                                             |vh              |
imagedata           .. text: "PPP@@@@@@@@@@@@"

png3
[?] 8 bytes of extra data after image end (IEND), offset = 0x1e873
extradata:0         .. text: "cam0tha_"
imagedata           .. text: "PPP@@@@@@@@@@@@"
```

が出てきた。flagの断片が確認できるが、暗号化かなんかされているのでbinaryファイルを使って復号する。  

その前にfileコマンドを使って一応binaryファイル見とく
```
file investigative-reversing-1-mystery
investigative-reversing-1-mystery: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, 
interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 3.2.0, BuildID[sha1]=1b08f7a782a77a6eeb80d7c1d621b4f16f76200a, not stripped
```
not stripped: これが一番重要。 開発者が書いた関数名（main など）や変数名などのデバッグ情報が削除されずに残っている状態なのでGhidraを使ってC言語にして中身を見る。

<img width="493" height="668" alt="image" src="https://github.com/user-attachments/assets/45e9f4bf-4c0b-4167-ad43-4f4405af2b27" />  

これを読んでどのpngファイルのどの文字が変更されているのかをよみとる。（むずい）  
変数を選んでLを押すことで自分で変数の名前を決められるので理解しやすいように設定する。

読み取り、文字を並べるとacademy{An0tha_1_xxxxxxxx}と導き出せるので終わり。


## 3. 使用したコマンド
```
zsteg investigative-reversing-1-mystery.png
zsteg investigative-reversing-1-mystery2.png
zsteg investigative-reversing-1-mystery3.png
```
```
file investigative-reversing-1-mystery
```


## 4. 解法  
pngファイルをzstegで解析してflagの断片を入手。  
fileコマンドでbinaryファイルを見て、なんかいけそうならGhidraを使って解析。  
解析したやつからflagを導き出して終わり。  


## 5. 学んだこと
Ghidraの使いかた。Lを使うと変数名変えられるので便利。  
```

起動後の解析ステップ

Ghidraのウィンドウが開いたら、以下の手順で investigative-reversing-1-mystery の中身を見ることができます。
1. プロジェクト作成:
左上の File -> New Project -> Non-Shared Project を選び、適当な名前（例: ctf）をつけて完了します。
2. ファイルの読み込み:
C:\Users\user\investigative-reversing-1-mystery をGhidraのウィンドウ内にドラッグ＆ドロップし、OK を押します。
3. CodeBrowserを開く:
一覧に追加されたファイルをダブルクリック（またはツールバーの緑色のドラゴンアイコンをクリック）します。
4. 自動解析の実行:
「Analyzeしますか？」というポップアップが出たら Yes を押し、次の画面でそのまま右下の Analyze をクリックします。
5. main 関数を見る:
左側の Symbol Tree ウィンドウで Functions を展開し、main をクリックすると、右側の Decompile ウィンドウにC言語風のソースコードが表示されます。

```



実施日時: 　2026年12月22日  

URL:https://learn.cylabacademy.org/learning-paths/9/70
