# 分野:reverse-engineering


## 1. 問題概要
javaのファイルからパスワードを見つける。


## 2. 調査過程
とりあえずfileコマンドで.javaを見た。
```
user@DESKTOP-EHTT97D:/mnt/c/Users/user$ file SafeOpener.java
SafeOpener.java: Java source, ASCII text
```
よくわからないのでvscodeでコードを開いて中身を確認した。   

<img width="733" height="811" alt="image" src="https://github.com/user-attachments/assets/391a0183-692f-4017-be4d-6113dbbeb201" />

なかみを確認したところ、Base64という文字と暗号化されたKeyが確認できた。   
KeyをBase64で復号したところflagを確認できたので入力して終わり。   


## 3. 使用したコマンド
使用する必要なし   


## 4. 解法
javaファイルの中身を見てBase64で暗号化されたKeyを見つけ、復号する。   


## 5. 学んだこと
リバースエンジニアリングはGhidraを使うもの以外もあるんだなと感じた。   


実施日時: 　2027年1月2日

URL:https://learn.cylabacademy.org/learning-paths/10/74
