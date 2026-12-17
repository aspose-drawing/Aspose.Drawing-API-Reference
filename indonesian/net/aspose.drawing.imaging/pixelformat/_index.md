---
title: "Enum PixelFormat"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Aspose.Drawing.Imaging.PixelFormat enum. Menentukan format data warna untuk setiap piksel dalam gambar"
type: docs
weight: 810
url: /id/net/aspose.drawing.imaging/pixelformat/
---
## PixelFormat enumeration

Specifies the format of the color data for each pixel in the image.

```csharp
public enum PixelFormat
```

### Nilai

| Nama | Nilai | Description |
| --- | --- | --- |
| Indexed | `65536` | Data piksel berisi nilai yang diindeks warna, yang berarti nilai-nilai tersebut adalah indeks ke warna dalam tabel warna sistem, bukan nilai warna individual. |
| Gdi | `131072` | Data piksel berisi warna GDI. |
| Alpha | `262144` | Data piksel berisi nilai alfa yang tidak dipremultiplikasi. |
| PAlpha | `524288` | Format piksel berisi nilai alfa yang dipremultiplikasi. |
| Extended | `1048576` | Nilai yang dicadangkan. |
| Canonical | `2097152` | Format piksel default sebesar 32 bit per piksel. Format ini menentukan kedalaman warna 24-bit dan saluran alfa 8-bit. |
| Undefined | `0` | Format piksel tidak terdefinisi. |
| DontCare | `0` | Tidak ada format piksel yang ditentukan. |
| Format1bppIndexed | `196865` | Menentukan bahwa format piksel adalah 1 bit per piksel dan menggunakan warna terindeks. Tabel warna karenanya memiliki dua warna. |
| Format4bppIndexed | `197634` | Menentukan bahwa format adalah 4 bit per piksel, terindeks. |
| Format8bppIndexed | `198659` | Menentukan bahwa format adalah 8 bit per piksel, terindeks. Tabel warna karenanya memiliki 256 warna. |
| Format16bppGrayScale | `1052676` | Format piksel adalah 16 bit per piksel. Informasi warna menentukan 65536 nuansa abu-abu. |
| Format16bppRgb555 | `135173` | Menentukan bahwa formatnya adalah 16 bit per piksel; 5 bit masing-masing digunakan untuk komponen merah, hijau, dan biru. Bit yang tersisa tidak digunakan. |
| Format16bppRgb565 | `135174` | Menentukan bahwa format adalah 16 bit per piksel; 5 bit digunakan untuk komponen merah, 6 bit digunakan untuk komponen hijau, dan 5 bit digunakan untuk komponen biru. |
| Format16bppArgb1555 | `397319` | Format piksel adalah 16 bit per piksel. Informasi warna menentukan 32.768 nuansa warna, di mana 5 bit untuk merah, 5 bit untuk hijau, 5 bit untuk biru, dan 1 bit untuk alfa. |
| Format24bppRgb | `137224` | Menentukan bahwa format adalah 24 bit per piksel; 8 bit masing-masing digunakan untuk komponen merah, hijau, dan biru. |
| Format32bppRgb | `139273` | Menentukan bahwa formatnya adalah 32 bit per piksel; 8 bit masing-masing digunakan untuk komponen merah, hijau, dan biru. 8 bit yang tersisa tidak digunakan. |
| Format32bppArgb | `2498570` | Menentukan bahwa format adalah 32 bit per piksel; 8 bit masing-masing digunakan untuk komponen alfa, merah, hijau, dan biru. |
| Format32bppPArgb | `925707` | Menentukan bahwa formatnya adalah 32 bit per piksel; 8 bit masing-masing digunakan untuk komponen alfa, merah, hijau, dan biru. Komponen merah, hijau, dan biru dipremultiplikasi menurut komponen alfa. |
| Format48bppRgb | `1060876` | Menentukan bahwa format adalah 48 bit per piksel; 16 bit masing-masing digunakan untuk komponen merah, hijau, dan biru. |
| Format64bppArgb | `3424269` | Menentukan bahwa format adalah 64 bit per piksel; 16 bit masing-masing digunakan untuk komponen alfa, merah, hijau, dan biru. |
| Format64bppPArgb | `1851406` | Menentukan bahwa formatnya adalah 64 bit per piksel; 16 bit masing-masing digunakan untuk komponen alfa, merah, hijau, dan biru. Komponen merah, hijau, dan biru dipremultiplikasi menurut komponen alfa. |
| Max | `15` | Nilai maksimum untuk enumerasi ini. |

### Lihat Juga

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


