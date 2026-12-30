# barcode

[English](README.md) | 简体中文

纯 Lin、零依赖、对标 ZXing 的全能二维码（QR Code V1–40）与一维条码编解码引擎，内置 `core.simd` RGBA 转灰度预处理、8×8 `HybridBinarizer`、透视单应性变换（Homography）、Berlekamp-Massey + Chien + Forney GF(256) Reed-Solomon 纠错、6 大业务载荷协议与安全 SVG/ASCII/RGBA8 渲染器。

- **100% `[pure]`** —— 零 FFI、零外部依赖（仅使用 `core.simd`、`core.math`、`std.strings`）。
- **与摄像头/图片库彻底解耦** —— 直接接收原始 `LumaImage`（如移动端 YUV Y 平面）或 `RgbaImage`。
- **默认安全** —— 分配前严格校验像素预算（`MAX_IMAGE_DIM = 8192`、`MAX_IMAGE_PIXELS = 32 MP`、`MAX_RENDER_DIM = 4096`）、SVG 颜色严格校验 `#RGB`/`#RRGGBB`（防 XSS）、EMVCo 强制校验 CRC16-CCITT、ITF 强制 `itfAllowedLengths` 白名单防短读误识。

## 快速上手

```lin
import barcode

let mat = match barcode.EncodeQr("https://linlang.dev/barcode", .Q) {
	.Ok(m) => m
	.Err(e) => panic(e.ToString())
}
let rgba = match barcode.ToRgba(mat, 4, 4) {
	.Ok(img) => img
	.Err(e) => panic(e.ToString())
}
let res = match barcode.DecodeRgba(rgba, barcode.DecodeOptions.Default()) {
	.Ok(r) => r
	.Err(e) => panic(e.ToString())
}
Println(res.text)
```

一维条码编码与渲染：

```lin
let code = match barcode.EncodeCode128("PKG-2026-12345678") {
	.Ok(c) => c
	.Err(e) => panic(e.ToString())
}
let svg = match barcode.ToSvg1D(code, 3, 60, 12, "#000000", "#ffffff") {
	.Ok(s) => s
	.Err(e) => panic(e.ToString())
}
```

## 支持格式（Phase 1 · `0.1.0`）

- **2D**：`QrCode`（ISO/IEC 18004 Model 2，V1–40、`L`/`M`/`Q`/`H`，Numeric / Alphanumeric / UTF-8 Byte / ECI / FNC1，BCH(15,5) + BCH(18,6)，透视 Homography，GF(256) Berlekamp-Massey + Chien + Forney RS 纠错最高恢复 30% 损毁，`DecodeMulti`）。
- **1D**（编码 + 正反双向多行投票解码）：`Ean13`、`Ean8`、`UpcA`、`UpcE`、`Code128`、`Gs1_128`、`Code39`（Full ASCII + 可选 Mod-43）、`Code93`（Full ASCII + 双校验 `C`/`K` Mod-47）、`Itf` / `Itf14`（强制 `itfAllowedLengths`）、`Codabar`（`A`/`B`/`C`/`D` 起止符校验）。
- **业务载荷协议**：`WiFi`、`VCard` / `MeCard`、`OtpAuth`（Base32 校验）、`EmvCo`（TLV + 强制 CRC16-CCITT）、`Gs1Ai`（`(01)`、`(10)`、`(17)`、`(21)`、`(30)` 及原始 FNC1/`\x1D`）、`Uri` / `Email` / `Tel` / `Sms` / `Geo` / `VEvent`。
- **渲染器**：`ToSvg`、`ToAscii`、`ToRgba`、`ToSvg1D`、`ToAscii1D`、`ToRgba1D`。

## 安全边界说明

`unsafe` 仅限于 `src/binarize.lin` 内对已通过维度预算校验的 `fixed` 缓冲区指针与预分配未初始化输出缓冲执行 8 像素 SWAR `U64`（非小端回退 `core.simd.I32x4`）灰度转换与无分支 SWAR 8×8 分块二值化热循环，每处均附 `// SAFETY:` 注释；其余全部非测试源码零 `unsafe`、零 FFI。

## 性能基线

官方隔离工具链 Lin `0.22.0-rc.1`（`aarch64-macos`，`lin bench --opt speed --samples 5 --time 200ms .`）：

| 基准测试 | `0.1.2` 中位数 | `0.1.3` 中位数 | 加速比 | `0.1.3` 吞吐量 | B/op（`0.1.2 -> 0.1.3`） | allocs/op（`0.1.2 -> 0.1.3`） |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchRgbaToLumaAndBinarize720p` | 10.7 ms | **2.6 ms** | **4.12x** | 1.32 GB/s | 1.8 MB -> 1.8 MB | 6 -> 6 |
| `BenchQrV4Decode` | 418.4 us | **124.9 us** | **3.35x** | 205.4 MB/s | 40.2 KB -> 32.1 KB | 72 -> 23 |
| `BenchCode128Decode` | 2.7 ms | **286.3 us** | **9.43x** | 169.1 MB/s | 99.6 KB -> 59.4 KB | 1388 -> 48 |
| `BenchRsCorrectQrBlock` | 62.2 us | **16.4 us** | **3.79x** | 7.5 MB/s | 1.8 KB -> 169 B | 44 -> 2 |

## 已知限制

- Phase 2 码制（`DataMatrix`、`Pdf417`、`Aztec`）仅预留枚举变体，传入 `Encode1D` 返回 `.Unsupported`。
- QR Kanji 段在 `ScanResult.rawBytes` 中透传原始 Shift-JIS 字节，不做 UTF-8 转码。

## 许可证

Apache-2.0 — 见 [LICENSE](LICENSE)。为 [Lin 语言](https://github.com/linlang-dev/lin) 构建。
