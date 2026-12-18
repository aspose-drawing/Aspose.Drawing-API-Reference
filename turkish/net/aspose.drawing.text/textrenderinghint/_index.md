---
title: "Enum TextRenderingHint"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Aspose.Drawing.Text.TextRenderingHint enum. Metin renderleme kalitesini belirtir"
type: docs
weight: 1200
url: /tr/net/aspose.drawing.text/textrenderinghint/
---
## TextRenderingHint enumeration

Metin işleme kalitesini belirtir.

```csharp
public enum TextRenderingHint
```

### Değerler

| Ad | Değer | Açıklama |
| --- | --- | --- |
| SystemDefault | `0` | Her karakter, sistemin varsayılan renderleme ipucu ile glif bitmap'i kullanılarak çizilir. Metin, kullanıcının sistem için seçtiği font yumuşatma ayarlarıyla çizilecektir. |
| SingleBitPerPixelGridFit | `1` | Her karakter, glif bitmap'i kullanılarak çizilir. İpucu, karakterin gövde ve eğrilik üzerindeki görünümünü iyileştirmek için kullanılır. |
| SingleBitPerPixel | `2` | Her karakter, glif bitmap'i kullanılarak çizilir. İpucu kullanılmaz. |
| AntiAliasGridFit | `3` | Her karakter, ipucu (hinting) ile birlikte antialias uygulanmış glif bitmapi kullanılarak çizilir. Antialias sayesinde çok daha iyi kalite, ancak daha yüksek bir performans maliyeti. |
| AntiAlias | `4` | Her karakter, ipucu olmadan antialias uygulanmış glif bitmapi kullanılarak çizilir. Antialias sayesinde daha iyi kalite. İpucu kapalı olduğu için gövde genişliği farkları fark edilebilir. |
| ClearTypeGridFit | `5` | Her karakter, ipucu ile birlikte glif ClearType bitmapi kullanılarak çizilir. En yüksek kalite ayarı. ClearType yazı tipi özelliklerinden yararlanmak için kullanılır. |

### Ayrıca Bakınız

* namespace [Aspose.Drawing.Text](../../aspose.drawing.text/)
* assembly [Aspose.Drawing.Common](../../)


