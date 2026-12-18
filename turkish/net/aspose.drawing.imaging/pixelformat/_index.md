---
title: "Enum PixelFormat"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Aspose.Drawing.Imaging.PixelFormat enum. Görüntüdeki her pikselin renk verisinin biçimini belirtir."
type: docs
weight: 810
url: /tr/net/aspose.drawing.imaging/pixelformat/
---
## PixelFormat enumeration

Görüntüdeki her piksel için renk verisinin biçimini belirtir.

```csharp
public enum PixelFormat
```

### Değerler

| Ad | Değer | Açıklama |
| --- | --- | --- |
| Indexed | `65536` | Piksel verileri renk-indeksli değerler içerir, bu da değerlerin sistem renk tablosundaki renklere bir indeks olduğu, tek tek renk değerleri yerine anlamına gelir. |
| Gdi | `131072` | Piksel verileri GDI renkleri içerir. |
| Alpha | `262144` | Piksel verileri önceden çarpılmamış alfa değerleri içerir. |
| PAlpha | `524288` | Piksel formatı önceden çarpılmış alfa değerleri içerir. |
| Extended | `1048576` | Ayrılmış değer. |
| Canonical | `2097152` | Piksel başına 32 bit varsayılan piksel formatı. Format 24 bit renk derinliği ve 8 bit alfa kanalı belirler. |
| Undefined | `0` | Piksel formatı tanımsızdır. |
| DontCare | `0` | Piksel formatı belirtilmemiştir. |
| Format1bppIndexed | `196865` | Piksel formatının piksel başına 1 bit olduğunu ve indeksli renk kullandığını belirtir. Bu nedenle renk tablosunda iki renk bulunur. |
| Format4bppIndexed | `197634` | Formatın piksel başına 4 bit olduğunu, indeksli olduğunu belirtir. |
| Format8bppIndexed | `198659` | Formatın piksel başına 8 bit olduğunu, indeksli olduğunu belirtir. Bu nedenle renk tablosunda 256 renk bulunur. |
| Format16bppGrayScale | `1052676` | Piksel formatı piksel başına 16 bitten oluşur. Renk bilgisi 65536 gri tonunu belirtir. |
| Format16bppRgb555 | `135173` | Formatın piksel başına 16 bit olduğunu belirtir; kırmızı, yeşil ve mavi bileşenler için her biri 5 bit kullanılır. Kalan bit kullanılmaz. |
| Format16bppRgb565 | `135174` | Formatın piksel başına 16 bit olduğunu; kırmızı bileşen için 5 bit, yeşil bileşen için 6 bit ve mavi bileşen için 5 bit kullanıldığını belirtir. |
| Format16bppArgb1555 | `397319` | Piksel formatı piksel başına 16 bitten oluşur. Renk bilgisi 32.768 renk tonunu belirtir; bunların 5 biti kırmızı, 5 biti yeşil, 5 biti mavi ve 1 biti alfa'dır. |
| Format24bppRgb | `137224` | Formatın piksel başına 24 bit olduğunu; kırmızı, yeşil ve mavi bileşenler için her birine 8 bit kullanıldığını belirtir. |
| Format32bppRgb | `139273` | Formatın piksel başına 32 bit olduğunu belirtir; kırmızı, yeşil ve mavi bileşenler için her biri 8 bit kullanılır. Kalan 8 bit kullanılmaz. |
| Format32bppArgb | `2498570` | Formatın piksel başına 32 bit olduğunu; alfa, kırmızı, yeşil ve mavi bileşenler için her birine 8 bit kullanıldığını belirtir. |
| Format32bppPArgb | `925707` | Formatın piksel başına 32 bit olduğunu belirtir; alfa, kırmızı, yeşil ve mavi bileşenler için her biri 8 bit kullanılır. Kırmızı, yeşil ve mavi bileşenler, alfa bileşenine göre önceden çarpılmıştır. |
| Format48bppRgb | `1060876` | Formatın piksel başına 48 bit olduğunu; kırmızı, yeşil ve mavi bileşenler için her birine 16 bit kullanıldığını belirtir. |
| Format64bppArgb | `3424269` | Formatın piksel başına 64 bit olduğunu; alfa, kırmızı, yeşil ve mavi bileşenler için her birine 16 bit kullanıldığını belirtir. |
| Format64bppPArgb | `1851406` | Formatın piksel başına 64 bit olduğunu belirtir; alfa, kırmızı, yeşil ve mavi bileşenler için her biri 16 bit kullanılır. Kırmızı, yeşil ve mavi bileşenler, alfa bileşenine göre önceden çarpılmıştır. |
| Max | `15` | Bu enum için azami değer. |

### Ayrıca Bakınız

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


