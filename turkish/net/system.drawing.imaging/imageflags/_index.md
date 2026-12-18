---
title: "Enum ImageFlags"
second_title: "Aspose.Drawing .NET API Referansı"
description: "System.Drawing.Imaging.ImageFlags enum. Bir Image nesnesinde bulunan piksel verisinin özniteliklerini belirtir. Flags özelliği bu enum'un bir üyesini döndürür. Bu enum, üye değerlerinin bit düzeyinde birleştirilmesine izin veren bir FlagsAttribute özniteliğine sahiptir."
type: docs
weight: 750
url: /tr/net/system.drawing.imaging/imageflags/
---
## ImageFlags enumeration

Bir [`Image`](../../system.drawing/image/) nesnesinde bulunan piksel verisinin özniteliklerini belirtir. Flags özelliği bu enum'un bir üyesini döndürür. Bu enum, üye değerlerinin bit düzeyinde birleştirilmesine izin veren bir FlagsAttribute özniteliğine sahiptir.

```csharp
[Flags]
public enum ImageFlags
```

### Değerler

| Ad | Değer | Açıklama |
| --- | --- | --- |
| None | `0` | Biçim bilgisi yok. |
| Scalable | `1` | Piksel verisi ölçeklenebilir. |
| HasAlpha | `2` | Piksel verisi alfa bilgisi içerir. |
| HasTranslucent | `4` | Piksel verisinin 0 (şeffaf) ve 255 (opak) dışındaki alfa değerlerine sahip olduğunu belirtir. |
| PartiallyScalable | `8` | Piksel verisi kısmen ölçeklenebilir, ancak bazı sınırlamalar vardır. |
| ColorSpaceRgb | `10` | Piksel verisi RGB renk uzayı kullanır. |
| ColorSpaceCmyk | `20` | Piksel verisi CMYK renk uzayı kullanır. |
| ColorSpaceGray | `40` | Piksel verisi gri tonlamalıdır. |
| ColorSpaceYcbcr | `80` | Görselin YCBCR renk uzayı kullanılarak depolandığını belirtir. |
| ColorSpaceYcck | `100` | Görselin YCCK renk uzayı kullanılarak depolandığını belirtir. |
| HasRealDpi | `1000` | İnç başına nokta (dpi) bilgisinin görsele kaydedildiğini belirtir. |
| HasRealPixelSize | `2000` | Piksel boyutunun görsele kaydedildiğini belirtir. |
| ReadOnly | `10000` | Piksel verisi yalnızca okunabilir. |
| Caching | `20000` | Piksel verisi daha hızlı erişim için önbelleğe alınabilir. |

### Ayrıca Bakınız

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


