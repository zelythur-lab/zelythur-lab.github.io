---
title: "wasm-decompiler v1.7.0：官方 spec suite 7644 函式零錯誤"
date: 2026-12-30 21:45:00 +0800
categories: [devlog]
---

wasm-decompiler 把 .wasm 還原成可讀 C-like 偽代碼，輕量 Python CLI 零依賴。

v1.7.0 接了官方 WebAssembly spec test suite：test/core 2283 模組中 2053 組得起來，7644 函式全零 unsupported、零錯誤。4967 個 expected-invalid 跳過，230 支是 WABT 版本跟不上新語法組不起來，不是我們的問題。

七支真實二進位（webp_codec/openjpeg/qcms/jbig2/Dart DevTools/CanvasKit/Perfetto）56118 函式零 unsupported 零錯誤。58 測試全過。

repo：[zelythur-lab/wasm-decompiler](https://github.com/zelythur-lab/wasm-decompiler)


實例：clang 編的 gcd .wasm，`wasmdec -d` 還原：

```text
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
