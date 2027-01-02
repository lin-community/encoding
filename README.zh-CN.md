# encoding

纯 Lin、零依赖字符集转码与 Unicode NFC/NFD 规范化库。

Pure-Lin, zero-dependency character set transcoding and Unicode NFC/NFD normalization library.

[English](README.md) | [简体中文](#简体中文)

---

## 简体中文

### 特性

- **7 种字符集**：`Charset { Ascii; Latin1; Windows1252; Utf16Le; Utf16Be; Gbk; Gb18030 }`。
  - ASCII（严格 7-bit）、ISO-8859-1 / Latin-1、Windows-1252（完整 256 字节映射，5 个未定义字节在 Strict 下拒收）。
  - UTF-16LE / UTF-16BE：支持 BOM 探测（`DetectUtf16Bom`）、匹配 BOM 去除、代理项对编解码（如 `U+1F600`）。
  - GBK（全部 21,791 个 Python-GBK 双字节映射，覆盖完整 6,763 个一二级汉字）与 GB18030（全部 23,940 个双字节映射 + 完整四字节区间表，覆盖 `U+0080..U+10FFFF`，如 `U+0080`、`U+10000`、`U+10FFFF`）。
- **Strict / Replace 双模式**：`ErrorMode { Strict; Replace }`。Strict 返回结构化 `EncodingErrorKind { InvalidSequence; UnmappableChar; TruncatedSequence; LimitExceeded }`；Replace 对非法/截断解码输入输出 `U+FFFD`，对不可映射编码输出 `?`（因为 `U+FFFD` 在 ASCII/Latin-1/Windows-1252/GBK 中本身不可表示）。
- **可复用 `*Into` API**：`DecodeInto` / `EncodeInto` 追加到调用方持有的 `List[U8]` 并返回追加字节数；`*WithLimits` 变体支持显式 `EncodingLimits`。
- **Unicode 规范化**：`NormalizeNfd` / `NormalizeNfc` 提供完整规范分解/组合表（Unicode 17.0 数据）、Hangul 音节算法分解/组合（`U+AC00..U+D7A3` 全 11,172 个音节）、CCC 规范重排与组合阻塞规则；明确不做 NFKC/NFKD。
- **`.rodata` 静态表 + `core.simd.U8x16` + `@NoGC` 内核**：所有 GBK/GB18030 与 Unicode 查表均为静态只读 `.rodata` 表（含 O(1) 两级 BMP 查表与 2048 槽组合哈希表）；热路径采用 `core.simd.U8x16` 向量化通道与带 `// SAFETY:` 证明的 `@NoGC` `fixed` 裸指针写入。
- **纯 Lin、零依赖（`Lin >=0.22.0`）**：无 FFI、无 `@Extern` / `@Link`、无 `std.ffi` / `core.ffi`、无外部库、无全局可变缓冲；全目标可编译。

### 快速示例

```lin
import encoding

fun Example() {
	// GBK <-> UTF-8 往返。
	let gbkBytes = match encoding.Encode(.Gbk, "中文你好", .Strict) {
		.Ok(b) => b
		.Err(_) => return
	}
	match encoding.Decode(.Gbk, gbkBytes.AsSlice(), .Strict) {
		.Ok(s) => Println(s) // 中文你好
		.Err(e) => Println("错误: " + e.ToString())
	}

	// UTF-16LE BOM 探测 + emoji 代理项对。
	let bom: List[U8] = [0xFF as U8, 0xFE as U8, 0x3D as U8, 0xD8 as U8, 0x00 as U8, 0xDE as U8]
	match encoding.DetectUtf16Bom(bom.AsSlice()) {
		.Some(cs) => match cs {
			.Utf16Le => Println("带 BOM 的 UTF-16LE")
			_ => Println("其他 UTF-16")
		}
		.None => Println("无 BOM")
	}
	match encoding.Decode(.Utf16Le, bom.AsSlice(), .Strict) {
		.Ok(s) => Println(s) // 😀
		.Err(e) => Println("错误: " + e.ToString())
	}

	// Unicode NFC/NFD 规范化。
	match encoding.NormalizeNfd("a\u{0323}\u{0302}") {
		.Ok(nfd) => match encoding.NormalizeNfc(nfd) {
			.Ok(nfc) => Println(nfc) // ậ (U+1EAD)
			.Err(e) => Println("错误: " + e.ToString())
		}
		.Err(e) => Println("错误: " + e.ToString())
	}
}
```

### 公开 API

- `errors.lin`：`Charset`、`ErrorMode`、`EncodingErrorKind`、`EncodingError`（`New`、`InvalidSequence`、`UnmappableChar`、`TruncatedSequence`、`LimitExceeded`、`ToString`）、`EncodingLimits`（默认 `maxInputBytes = 64 MiB`、`maxOutputBytes = 128 MiB`、`Default()`）。
- `encoding.lin`：`Decode`、`DecodeInto`、`Encode`、`EncodeInto`、`EncodeSlice`、`EncodeSliceInto`、`DecodeWithLimits`、`DecodeIntoWithLimits`、`EncodeWithLimits`、`EncodeIntoWithLimits`、`EncodeSliceWithLimits`、`EncodeSliceIntoWithLimits`。
- `utf16.lin`：`DetectUtf16Bom -> ?Charset`。
- `normalize.lin`：`NormalizeNfd`、`NormalizeNfc`、`NormalizeNfdInto`、`NormalizeNfcInto`、`NormalizeNfdIntoWithLimits`、`NormalizeNfcIntoWithLimits`。
- 内部模块：`utf8.lin`（SIMD ASCII 扫描与 UTF-8 校验/发射）、`single_byte.lin` / `single_byte_encode.lin`、`utf16_encode.lin`、`gb18030.lin` / `gb18030_decode.lin` / `gb18030_encode.lin`、`normalize_kernel.lin`、`tables_gb.lin`、`tables_unicode.lin` / `tables_unicode_nfd.lin` / `tables_unicode_vals.lin` / `tables_unicode_comp.lin`（由 `tools/gen_tables.py` 生成）。

### 性能基线（`0.1.6`）

使用官方 `Lin 0.22.0`（`--opt speed`，`aarch64-macos`）实测：

```bash
lin bench --opt speed --time 100ms --samples 3 .
```

| 基准 | `0.1.6` 中位数 (`Lin 0.22.0 --opt speed`) | 吞吐 | B/op | allocs/op |
|---|---:|---:|---:|---:|
| `BenchGbkToUtf8_64KB` | **249.3 µs** | **250.7 MB/s** | 158.4 KB | 3 |
| `BenchUtf8ToGbk_64KB` | **168.3 µs** | **371.3 MB/s** | 64.1 KB | 2 |
| `BenchUtf16LeToUtf8_64KB` | **139.2 µs** | **449.0 MB/s** | 185.2 KB | 3 |
| `BenchNormalizeNfc_16KB` | **270.3 µs** | **57.8 MB/s** | 174.6 KB | 5 |
| `BenchNormalizeNfd_16KB` | **226.6 µs** | **69.0 MB/s** | 179.3 KB | 5 |
| `BenchGb18030FourByteDecode_64KB` | **156.9 µs** | **398.3 MB/s** | 45.8 KB | 3 |

说明：通过 `core.simd.U8x16` 向量化 ASCII / UTF-16 批量通道、`@NoGC` `fixed` 裸指针零 `List.Push` 写入、GBK/GB18030 编码 O(1) 两级 BMP 查表、Unicode CCC/NFD O(1) 两级 BMP 表 + 2048 槽静态组合哈希表以及 `(ccc << 21) | cp` 原地组合，全系热路径提速 **1.7×–83×**（纯 ASCII `DecodeInto` 达 **10.7 GB/s**）。所有非测试 `unsafe` 均附带 `// SAFETY:` 证明，保持 100% 向后兼容。

### 验证覆盖

- **Layer 1 金标准向量**：全部 128 个 ASCII 字节；全部 256 个 Latin-1 字节；Windows-1252 特殊字节（0x80–0x9F）与未定义字节；UTF-16LE/BE BOM + emoji 代理项对 `U+1F600`；GBK 金标准串（中文/你好/测试/汉字/全角标点）以及全部 21,791 个已定义 GBK 双字节码穷举往返；GB18030 四字节向量（`U+0080`、`U+00A5`、`U+10000`、`U+1F600`、`U+10FFFF`）与仅 GB18030 映射；Unicode NFC/NFD 34 组向量（拉丁/希腊/越南/韩文/非 BMP 音乐符号、combining marks 乱序重排、组合阻塞）；全部 11,172 个 Hangul 音节穷举。
- **Layer 2 对抗矩阵**：孤立高/低代理项、UTF-16 奇数字节截断、非法 GBK 首/尾字节、非法 GB18030 4 字节及超出 `U+10FFFF` 的指针、编码与规范化输入非法/截断 UTF-8；Strict 精确错误、Replace 精确 `U+FFFD` 输出；`maxInputBytes`/`maxOutputBytes` 边界夹逼（`limit` 通过、`limit - 1` 返回 `.LimitExceeded`、负上限拒收）。
- **Layer 3 压测与并发**：1 MiB 中英混排 GBK/GB18030 逐字节往返 + NFC/NFD 幂等（`NFC(NFC(x)) == NFC(x)`、`NFD(NFC(x)) == NFD(x)`）；编码/解码缩放约束 `t(10N)/t(N) <= 20`；200 步确定性差分覆盖 UTF-16LE/BE、GB18030 与 NFC/NFD，以及全部 23,940 个 GB18030 双字节穷举往返；4 协程并发编解码与规范化通过 `lin test --no-cache --race .`。

### 已知限制（Known Limitations）

- 仅支持上述 7 种字符集；不包含 Big5、Shift-JIS、EUC-KR、ISO-2022-JP、KOI8-R 等。
- 仅支持 Unicode NFC/NFD 两种规范化形式；不包含 NFKC/NFKD、大小写折叠与语言敏感映射。
- 规范化表由 Python 的 Unicode 17.0 数据生成（`tools/gen_tables.py`）：包含该版本全部规范分解/组合（2,081 条分解条目、961 个组合对、968 条非零 CCC、其中 588 条非 BMP 分解条目）；未来 Unicode 版本新增/变更的码点需要重新生成表。
- GBK/GB18030 表来自 Python 的 `gbk` / `gb18030` codec：GBK 共 21,791 条双字节映射；GB18030 共 23,940 条双字节映射 + 207 个四字节指针区间；表外遗留厂商扩展不映射。
- `ErrorMode.Replace` 解码非法输入使用 `U+FFFD`；编码不可映射字符使用 ASCII `?`（0x3F），因为 `U+FFFD` 在 ASCII/Latin-1/Windows-1252/GBK 中不可表示。
- `Encode` 不输出 UTF-16 BOM；`Decode` 仅在 BOM 与所请求 UTF-16 字节序匹配时去除。
- Replace 模式解码畸形多字节序列时按单个首字节（或完整畸形 4 字节形状）消费后重新同步，测试已覆盖该行为。
- 全部 API 为整块缓冲式（无增量流式解码状态对象）；输入/输出由 `EncodingLimits` 约束（默认 64 MiB 输入 / 128 MiB 输出）。

### 开发

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache .
lin test --no-cache --opt speed .
lin test --no-cache --race .
lin test --no-cache --ubsan .
lin bench --opt speed --time 100ms --samples 3 .
python3 tools/gen_tables.py   # 需要时重新生成 src/tables_*.lin
```

## License

[Apache-2.0](LICENSE)
