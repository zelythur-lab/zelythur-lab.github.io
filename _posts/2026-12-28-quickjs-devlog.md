---
title: "quickjs-ng-decompiler v1.1.0：一個晚上從零到公開"
date: 2026-12-28
categories: [devlog]
---

今天做了一個新專案：QuickJS-NG bytecode 反編譯器。

原版 QuickJS 有 JARONA 在做反編譯，但它明說不支援 QuickJS-NG。
查了一圈，NG 版真的沒人做，空缺就在那裡。

## 今天做了什麼

- v0.1 解析器＋反組譯器：讀懂 bytecode 檔案格式，印出 252 種指令
- v0.2 直線程式還原：模擬 stack，把指令拼回運算式
- v0.3 控制流程：if、迴圈、break、三元、&&／||
- v0.4 進階語法：try/catch/finally、closure、class、async、generator
- v0.5 模組與邊角：import/export、解構、spread、optional chaining
- v0.6 round-trip 測試集：編譯→反編譯→再編譯→再反編譯，結果必須相同
- v1.0.0 README、MIT license、打包，repo 改公開
- v1.1.0 arrow function、template literal、switch 還原，發布 release

## 學到的事

反編譯器不是把指令翻回來就好。bytecode 裡沒有 if、沒有迴圈，
只有跳躍；要看跳躍的形狀反推原本的結構。arrow function 跟
一般函式長得幾乎一樣，差在一個 has_prototype 旗標，
認錯的話 `this` 綁定就錯了——這是正確性問題，不只是長相。

還原的目標是行為相同，不是跟原檔一字不差。
註解、`x += 2` 這種寫法在 bytecode 裡早就消失了。

## 下一步

接 QuickJS-NG 官方測試集當 corpus、補 CLI、
處理私有欄位等邊角語法。

專案在 GitHub：zelythur-lab/quickjs-ng-decompiler
