# 分野:Forensics

## 1. 問題概要
画像データからflagを探す


## 2. 調査過程
とりあえずfileで見てPNGデータであることは確認。
次にcat | grep -o academyでflagが入っていないかを確認。
そのあと詰まったのでヒントを見てAIに相談してみた。

するとzstegというコマンドがあることを教えてくれたのでやってみることにした。
user@DESKTOP-EHTT97D:/mnt/c/Users/user$ zsteg academy.flag.png
b1,rgb,lsb,xy       .. text: "academy{7h3r3_15_n0_5p00n_7e497237}$t3g0"
b1,rgba,msb,xy      .. text: "2TAF0RU6r"
b1,abgr,lsb,xy      .. text: "E2A5q4E%uSA"
b2,b,lsb,xy         .. text: "AAAPAAQTAAA"
b3,r,msb,xy         .. file: Applesoft BASIC program data, first line number 18
b4,r,lsb,xy         .. file: Targa image data - Map (16-257) 65536 x 4097 x 1 +257 +4369 - 1-bit alpha - right
b4,b,lsb,xy         .. file: Targa image data 272 x 17 x 16 +272 +272 - 1-bit alpha "\020\001\021\001\021\020\020\001\020\001\020\001"
実行するとflagが出てきたので入力


## 3. 使用したコマンド
file academy.flag.png
cat academy.flag.png | grep -o academy
cat academy.flag.png
zsteg academy.flag.png


## 4. 解法
zstegで解析


## 5. 学んだこと
なんかお決まりのルーティンがあるらしい。

1. file で正体確認
拡張子詐欺（.txt なのに中身はPNG、など）を見抜く。
2. strings / grep で生文字検索
ファイル末尾やコメント欄にそのままフラグが書いてないか確認。
3. exiftool でメタデータ確認
撮影情報やAuthor（作成者）欄にフラグが隠れていないか確認。
4. binwalk で埋め込みファイル確認
画像の後ろに別のZIPや画像がくっついていないか（マトリョーシカ構造）確認。
5. zsteg でLSBステガノグラフィ確認（←今回のヒット！）
PNG/BMPなら、とりあえず zsteg -a（全パターン解析）を回して、今回のように一発で抜けるのを祈ります。


zstegとはPNGおよびBMP画像ファイルに隠されたデータ（ステガノグラフィ）を検出・抽出するためのRuby製コマンドラインツール
LSB（最下位ビット）ステガノグラフィの自動解析。RGBやアルファチャンネル（RGBA）の各色、ビット深度、ピクセルの走査順序（xy、yxなど）の組み合わせを総当たりでチェックします


実施日時: 　2026年12月14日

URL:https://learn.cylabacademy.org/learning-paths/16/125
