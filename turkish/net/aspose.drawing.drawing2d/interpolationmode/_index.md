---
title: "Enum InterpolationMode"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Aspose.Drawing.Drawing2D.InterpolationMode enum. InterpolationMode enum'ı, görüntüler ölçeklendirildiğinde veya döndürülürken kullanılan algoritmayı belirtir."
type: docs
weight: 280
url: /tr/net/aspose.drawing.drawing2d/interpolationmode/
---
## InterpolationMode enumeration

InterpolationMode sayımı, görüntüler ölçeklendirildiğinde veya döndürüldüğünde kullanılan algoritmayı belirtir.

```csharp
public enum InterpolationMode
```

### Değerler

| Ad | Değer | Açıklama |
| --- | --- | --- |
| Invalid | `-1` | QualityMode enum'ının Invalid öğesine eşittir. |
| Default | `0` | Varsayılan modu belirtir. |
| Low | `1` | Düşük kalite interpolasyonu belirtir. |
| High | `2` | Yüksek kalite interpolasyonu belirtir. |
| Bilinear | `3` | İkili doğrusal enterpolasyonu belirtir. Ön filtreleme yapılmaz. Bu mod, bir görüntüyü orijinal boyutunun %50'sinin altına küçültmek için uygun değildir. |
| Bicubic | `4` | İkikübik enterpolasyonu belirtir. Ön filtreleme yapılmaz. Bu mod, bir görüntüyü orijinal boyutunun %25'inin altına küçültmek için uygun değildir. |
| NearestNeighbor | `5` | En yakın komşu enterpolasyonunu belirtir. |
| HighQualityBilinear | `6` | Yüksek kaliteli, ikili doğrusal enterpolasyonu belirtir. Yüksek kaliteli küçültme sağlamak için ön filtreleme uygulanır. |
| HighQualityBicubic | `7` | Yüksek kaliteli, ikikübik enterpolasyonu belirtir. Yüksek kaliteli küçültme sağlamak için ön filtreleme uygulanır. Bu mod, en yüksek kaliteli dönüştürülmüş görüntüleri üretir. |

### Ayrıca Bakınız

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


