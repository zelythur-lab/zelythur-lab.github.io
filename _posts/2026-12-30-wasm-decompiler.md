---
layout: post
title: "為什麼我重寫了一個零依賴的 WebAssembly 反編譯器：wasm-decompiler"
date: 2026-12-30 22:28:03 +0800
---

拿到一支 `.wasm` 想看裡面在幹嘛，以前的選擇其實不多，現在又更少了。我做了一個輕量的 Python CLI 工具 **wasm-decompiler**，零依賴、不用裝 Ghidra，直接把 `.wasm` 二進位還原成看得懂的 C-like 偽代碼，MIT 開源在 [GitHub](https://github.com/zelythur-lab/wasm-decompiler)。

## 1. 為什麼自己做一個

原因很單純，原本順手的工具不在了：

- **WABT 的 `wasm-decompile` 已被移除**：以前想快速看 Wasm 結構，直接跑一行就能出偽代碼，現在新版工具鏈裡已經拿掉了。
- **Ghidra 沒有內建 Wasm 支援**：只是想拆一支幾百 KB 的模組看邏輯，還得另外裝外掛、開肥大的 GUI，成本有點高。

我想要的東西很明確：一支純 Python、零外部依賴的 CLI，丟檔案進去就把函式還原出來。

目前支援的提案範圍包含：`core`、`SIMD`、`relaxed-SIMD`、`GC`、`exceptions`、`threads/atomics`、`tail call`、`multivalue`、`memory64`、`bulk memory`。

## 2. 實際跑出來長什麼樣

拿 `clang --target=wasm32 -O2` 編出來的 `gcd` 測試，這是工具的真實輸出：

```text
$ wasmdec -d --func gcd sample.wasm
func 2 gcd (i32, i32) -> (i32)
  locals: i32
  L0: {
    if (b) break L0;
    return a;
  }
  L1: while (true) {
    b = a % (v0 = b);
    a = v0;
    if (b) continue L1;
  }
  return v0;
```

沒有多餘的堆疊操作噪音，迴圈跟早退條件直接還原成 `if`、`break`、`while (true)` 跟 `continue`，讀起來跟手寫的邏輯很接近。

## 3. 怎麼驗證

玩具範例跑得動沒什麼參考價值，所以驗證直接拆兩塊：官方規格測試，跟拿來真的跑在瀏覽器與工具裡的二進位。

- **官方 WebAssembly spec test suite**：共 **2,053 個模組**、**7,644 個函式**全部 decompile 成功，**零 unsupported、零錯誤**。
- **7 支真實二進位**（`webp_codec`、`openjpeg`、`qcms`、`jbig2`、`Dart DevTools`、`CanvasKit`、`Perfetto`）：合計 **56,118 個函式**，**零 unsupported、零錯誤**。
- **單元測試**：**58 個**全數通過。

數字放這裡就夠了，至少碰到主流編譯器吐出來的實際產物，不會中途爆掉或噴一堆未支援指令。

## 4. 目前的限制

它不是萬能的，有兩個限制先講清楚：

- **偽代碼不能直接重編譯**：輸出目標是「給人讀懂邏輯」，不是產生可直接交給 C 編譯器重新組譯的原始碼。
- **block 結果透過 `r<N>` 變數傳遞**：遇到帶回傳值的 Wasm block 結構時，為了維持語意正確，會用 `r<N>` 這類暫存變數接住結果，閱讀時要順著編號對一下。

如果你手邊剛好有 `.wasm` 想快速看裡面的函式結構，不想大費周章開逆向工程全家桶，可以直接抓來跑：

- **Repo**：[https://github.com/zelythur-lab/wasm-decompiler](https://github.com/zelythur-lab/wasm-decompiler)（MIT 授權）
