# 分野:Forensics

## 1. 問題概要
画像データからflagを探す


## 2. 調査過程
とりあえずzstegやったらflagでてきた。  

user@DESKTOP-EHTT97D:/mnt/c/Users/user$ zsteg buildings.png  
b1,rgb,lsb,xy       .. text: "academy{h1d1ng_1n_th3_b1t5}"  
b2,b,lsb,xy         .. text: "XuH}p#8Iy="  
b3,abgr,msb,xy      .. text: "t@Wp-_tH_v\r"  
b4,r,lsb,xy         .. text: "fdD\"\"\"\" "  
b4,r,msb,xy         .. text: "%Q#gpSv0c05"  
b4,g,lsb,xy         .. text: "fDfffDD\"\""  
b4,g,msb,xy         .. text: "f\"fff\"\"DD"  
b4,b,lsb,xy         .. text: "\"$BDDDDf"  
b4,b,msb,xy         .. text: "wwBDDDfUU53w"  
b4,rgb,msb,xy       .. text: "dUcv%F#A`"  
b4,bgr,msb,xy       .. text: " V\"c7Ga4"  
b4,abgr,msb,xy      .. text: "gOC_$_@o"  


## 3. 使用したコマンド 
file buildings.png  
zsteg buildings.png  


## 4. 解法
zstegで解析  


## 5. 学んだこと
ルーティン通りにやればいい。  


実施日時: 　2026年12月14日

URL:https://learn.cylabacademy.org/learning-paths/16/126
