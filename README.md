# barcode

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-dependency, ZXing-grade QR Code (V1–40) and 1D barcode encoder/decoder with `core.simd` RGBA-to-luma preprocessing, 8×8 `HybridBinarizer`, perspective Homography, Berlekamp-Massey/Forney Reed-Solomon error correction, 6 business payload protocols, and safe SVG/ASCII/RGBA8 renderers.

- **100% `[pure]`** — zero FFI, zero external dependencies (`core.simd`, `core.math`, `std.strings` only).
- **Decoupled from camera/image codecs** — accepts raw `LumaImage` (e.g. mobile YUV Y-plane) or `RgbaImage`.
- **Safe by default** — pre-allocation dimension/pixel budgets (`MAX_IMAGE_DIM = 8192`, `MAX_IMAGE_PIXELS = 32 MP`, `MAX_RENDER_DIM = 4096`), strict `#RGB`/`#RRGGBB` SVG color validation (anti-XSS), mandatory CRC16-CCITT verification for EMVCo, and `itfAllowedLengths` anti-short-read enforcement for ITF.

## Quick Start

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

Encode and decode 1D barcodes:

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

## Supported Formats (Phase 1 · `0.1.0`)

- **2D**: `QrCode` (ISO/IEC 18004 Model 2, Versions 1–40, `L`/`M`/`Q`/`H`, Numeric / Alphanumeric / UTF-8 Byte / ECI / FNC1, BCH(15,5) + BCH(18,6), Homography perspective correction, GF(256) Berlekamp-Massey + Chien + Forney RS recovery up to 30% damage, `DecodeMulti`).
- **1D** (encode + bidirectional multi-row voting decode): `Ean13`, `Ean8`, `UpcA`, `UpcE`, `Code128`, `Gs1_128`, `Code39` (Full ASCII + optional Mod-43), `Code93` (Full ASCII + dual Mod-47 `C`/`K`), `Itf` / `Itf14` (strict `itfAllowedLengths`), `Codabar` (`A`/`B`/`C`/`D` start/stop).
- **Business Payloads**: `WiFi`, `VCard` / `MeCard`, `OtpAuth` (Base32 validation), `EmvCo` (TLV + mandatory CRC16-CCITT), `Gs1Ai` (`(01)`, `(10)`, `(17)`, `(21)`, `(30)`, raw FNC1/`\x1D`), `Uri` / `Email` / `Tel` / `Sms` / `Geo` / `VEvent`.
- **Renderers**: `ToSvg`, `ToAscii`, `ToRgba`, `ToSvg1D`, `ToAscii1D`, `ToRgba1D`.

## Safety Boundary

`unsafe` is restricted solely to pinned `fixed` buffer pointers and uninitialized pre-sized output buffers inside `src/binarize.lin` for 8-pixel SWAR `U64` (with `core.simd.I32x4` non-LE fallback) RGBA-to-luma conversion and branchless SWAR 8×8 `HybridBinarizer` loops over pre-validated dimensions, each annotated with `// SAFETY:`. All other source files contain zero `unsafe` and zero FFI.

## Performance Baselines

Measured with official Lin `0.22.0-rc.1` on `aarch64-macos` (`lin bench --opt speed --samples 5 --time 200ms .`):

| Benchmark | `0.1.2` Median | `0.1.3` Median | Speedup | `0.1.3` Throughput | B/op (`0.1.2 -> 0.1.3`) | allocs/op (`0.1.2 -> 0.1.3`) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchRgbaToLumaAndBinarize720p` | 10.7 ms | **2.6 ms** | **4.12x** | 1.32 GB/s | 1.8 MB -> 1.8 MB | 6 -> 6 |
| `BenchQrV4Decode` | 418.4 us | **124.9 us** | **3.35x** | 205.4 MB/s | 40.2 KB -> 32.1 KB | 72 -> 23 |
| `BenchCode128Decode` | 2.7 ms | **286.3 us** | **9.43x** | 169.1 MB/s | 99.6 KB -> 59.4 KB | 1388 -> 48 |
| `BenchRsCorrectQrBlock` | 62.2 us | **16.4 us** | **3.79x** | 7.5 MB/s | 1.8 KB -> 169 B | 44 -> 2 |

## Known Limitations

- Phase 2 symbologies (`DataMatrix`, `Pdf417`, `Aztec`) are declared in `BarcodeFormat` as reserved enum variants and return `.Unsupported` when passed to `Encode1D`.
- QR Kanji segments are decoded as raw Shift-JIS bytes in `ScanResult.rawBytes` without transcoding to UTF-8.

## License

Apache-2.0 — see [LICENSE](LICENSE). Built for [Lin](https://github.com/linlang-dev/lin).
