# 分野:Forensics

## 1. 問題概要
テキストファイルからflagをみつける

## 2. 調査過程
fileコマンドでとりあえず見てみたら  
flag.txt: PNG image data, 1697 x 608, 8-bit/color RGB, non-interlaced  
となっていた。　  
PNG image dataと書いていたのでflag.txtをflag.pngにコピーして作ってファイルから開いたらflagあった。  

## 3. 使用したコマンド
flag flag.txt  
cp flag.txt flag.png  

## 4. 解法
fileコマンド仕様でPNGファイルということが分かる。  
なので拡張を.pngにして開く  

## 5. 学んだこと
とりあえずfileしとけ  

実施日時: 　2026年12月14日

URL:https://learn.cylabacademy.org/learning-paths/16/124
