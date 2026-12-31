# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，16591 字节，SHA-256 `6ef99f60d10fdceb039ce84a9c0657730a31d82a429f492b94d59814127fb22a`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 22124 个字符的 base64 串；`base64.b64decode(...)` 后应为 16591 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `3ecd631c80b2a708144412fd2ce58ae6cdb76b747e2f38bc593fe6b2450f9493` | 6000 | `bda2efd7bfa57fb04eca424b317728209c250103df8124ba7d1c7f2fdab6678e` |
| `part02.txt` | 8000 | `510ba4b1327770b978d66fc4e8e72d17e5d333e731ad27bdd12e66a9a57ab2a8` | 6000 | `55b3648c8b485be74d7b4e0455223fabf39a63225b1dcdd03b23949881ab6569` |
| `part03.txt` | 6124 | `bee2caa4ca593c87e4bb18dba1f60bc9146ee4ff6762b67caa67aa66d7d9d605` | 4591 | `38bdfd5b09e9b85505134215fdea78cb817b38187f722a97b3c9e2e513869c86` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "3ecd631c80b2a708144412fd2ce58ae6cdb76b747e2f38bc593fe6b2450f9493", "decoded_bytes": 6000, "decoded_sha256": "bda2efd7bfa57fb04eca424b317728209c250103df8124ba7d1c7f2fdab6678e"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "510ba4b1327770b978d66fc4e8e72d17e5d333e731ad27bdd12e66a9a57ab2a8", "decoded_bytes": 6000, "decoded_sha256": "55b3648c8b485be74d7b4e0455223fabf39a63225b1dcdd03b23949881ab6569"}, {"part": "part03.txt", "chars": 6124, "text_sha256": "bee2caa4ca593c87e4bb18dba1f60bc9146ee4ff6762b67caa67aa66d7d9d605", "decoded_bytes": 4591, "decoded_sha256": "38bdfd5b09e9b85505134215fdea78cb817b38187f722a97b3c9e2e513869c86"}]
```

