---
title: "wasm-decompiler v1.0.0：把 .wasm 還原成看得懂的偽代碼"
date: 2026-12-30 07:09:20 +0800
categories: [devlog]
---

WABT 1.0.42 移除了 wasm-decompile，Ghidra 也沒有內建 Wasm 支援，缺口就在那裡。

wasm-decompiler 是輕量 Python CLI（wasmdec，零依賴），把 .wasm 還原成 C-like 偽代碼。昨晚從零做到 v0.9、今天 v1.0，38 測試全過，支援 SIMD/GC/例外/atomics，clang 真實樣本零 unsupported。

repo：https://github.com/zelythur-lab/wasm-decompiler
