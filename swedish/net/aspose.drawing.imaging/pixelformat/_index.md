---
title: "Enum PixelFormat"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Aspose.Drawing.Imaging.PixelFormat enum. Anger formatet för färgdata för varje pixel i bilden"
type: docs
weight: 810
url: /sv/net/aspose.drawing.imaging/pixelformat/
---
## PixelFormat enumeration

Anger formatet för färgdata för varje pixel i bilden.

```csharp
public enum PixelFormat
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| Indexed | `65536` | Pixeldata innehåller färgindexerade värden, vilket betyder att värdena är ett index till färger i systemets färgtabell, snarare än individuella färgvärden. |
| Gdi | `131072` | Pixeldata innehåller GDI-färger. |
| Alpha | `262144` | Pixeldata innehåller alfavärden som inte är förmultiplicerade. |
| PAlpha | `524288` | Pixelformatet innehåller förmultiplicerade alfavärden. |
| Extended | `1048576` | Reserverat värde. |
| Canonical | `2097152` | Standardpixelformatet är 32 bitar per pixel. Formatet anger 24-bitars färgdjup och en 8-bitars alfakanal. |
| Undefined | `0` | Pixelformatet är odefinierat. |
| DontCare | `0` | Ingen pixelformat är specificerat. |
| Format1bppIndexed | `196865` | Anger att pixelformatet är 1 bit per pixel och att det använder indexerad färg. Färgtabellen har därför två färger. |
| Format4bppIndexed | `197634` | Anger att formatet är 4 bitar per pixel, indexerat. |
| Format8bppIndexed | `198659` | Anger att formatet är 8 bitar per bildpunkt, indexerat. Färgtabellen har därför 256 färger i sig. |
| Format16bppGrayScale | `1052676` | Pixelformatet är 16 bitar per bildpunkt. Färginformationen specificerar 65 536 nyanser av grått. |
| Format16bppRgb555 | `135173` | Anger att formatet är 16 bitar per bildpunkt; 5 bitar vardera används för de röda, gröna och blå komponenterna. Den återstående biten används inte. |
| Format16bppRgb565 | `135174` | Anger att formatet är 16 bitar per bildpunkt; 5 bitar används för den röda komponenten, 6 bitar för den gröna komponenten och 5 bitar för den blå komponenten. |
| Format16bppArgb1555 | `397319` | Pixelformatet är 16 bitar per bildpunkt. Färginformationen specificerar 32 768 färgnyanser, varav 5 bitar är röd, 5 bitar är grön, 5 bitar är blå och 1 bit är alfa. |
| Format24bppRgb | `137224` | Anger att formatet är 24 bitar per bildpunkt; 8 bitar vardera används för de röda, gröna och blå komponenterna. |
| Format32bppRgb | `139273` | Anger att formatet är 32 bitar per bildpunkt; 8 bitar vardera används för de röda, gröna och blå komponenterna. De återstående 8 bitarna används inte. |
| Format32bppArgb | `2498570` | Anger att formatet är 32 bitar per bildpunkt; 8 bitar vardera används för alfa-, röd-, grön- och blåkomponenterna. |
| Format32bppPArgb | `925707` | Anger att formatet är 32 bitar per bildpunkt; 8 bitar vardera används för alfa-, röd-, grön- och blåkomponenterna. De röda, gröna och blå komponenterna är förmultiplicerade i förhållande till alfa-komponenten. |
| Format48bppRgb | `1060876` | Anger att formatet är 48 bitar per bildpunkt; 16 bitar vardera används för de röda, gröna och blå komponenterna. |
| Format64bppArgb | `3424269` | Anger att formatet är 64 bitar per bildpunkt; 16 bitar vardera används för alfa-, röd-, grön- och blåkomponenterna. |
| Format64bppPArgb | `1851406` | Anger att formatet är 64 bitar per bildpunkt; 16 bitar vardera används för alfa-, röd-, grön- och blåkomponenterna. De röda, gröna och blå komponenterna är förmultiplicerade i förhållande till alfa-komponenten. |
| Max | `15` | Det maximala värdet för den här uppräkningen. |

### Se även

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


