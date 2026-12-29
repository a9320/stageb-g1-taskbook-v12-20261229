# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，13070 字节，SHA-256 `7d94b2d933c3125d9bbd9d183be4239a35cbc7f7fc76f2df03d7fef52103685f`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 17428 个字符的 base64 串；`base64.b64decode(...)` 后应为 13070 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `deecbca5697e97bf8d4f1c07b296df348fa1ff11a7ada722fbfe7ceb6ccd5cce` | 6000 | `de860d6280318ad8bb977e8a024d7b6b38b9891d07b373de6276251459825429` |
| `part02.txt` | 8000 | `1ca2dc9f0fd585d08119ceb64287bb2d540703edcc025b345326f9b06f952bdb` | 6000 | `0f8a9da8d6408e68affa62d4ed2b25a080bd74611334561c8982f842247ca0ae` |
| `part03.txt` | 1428 | `90ccd4523a2fc8c665d8d9baabafaae4e03067d1702a8246721e5467309280ce` | 1070 | `da8fe1e4ef5ff56237ec845ba76c189e247261660a45cbb325f1594c3e987f2a` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "deecbca5697e97bf8d4f1c07b296df348fa1ff11a7ada722fbfe7ceb6ccd5cce", "decoded_bytes": 6000, "decoded_sha256": "de860d6280318ad8bb977e8a024d7b6b38b9891d07b373de6276251459825429"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "1ca2dc9f0fd585d08119ceb64287bb2d540703edcc025b345326f9b06f952bdb", "decoded_bytes": 6000, "decoded_sha256": "0f8a9da8d6408e68affa62d4ed2b25a080bd74611334561c8982f842247ca0ae"}, {"part": "part03.txt", "chars": 1428, "text_sha256": "90ccd4523a2fc8c665d8d9baabafaae4e03067d1702a8246721e5467309280ce", "decoded_bytes": 1070, "decoded_sha256": "da8fe1e4ef5ff56237ec845ba76c189e247261660a45cbb325f1594c3e987f2a"}]
```

