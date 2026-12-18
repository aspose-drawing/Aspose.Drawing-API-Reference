---
title: "Bitmap.Clone"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Bitmap yöntemi. Rectangle yapısı ile tanımlanan ve belirtilen PixelFormat sıralamasıyla bu Bitmap'in bölümünün bir kopyasını oluşturur."
type: docs
weight: 100
url: /tr/net/aspose.drawing/bitmap/clone/
---
## Clone(Rectangle, PixelFormat) {#clone}

Rectangle yapısı tarafından tanımlanan ve belirtilen PixelFormat sayımıyla bu Bitmap'in bölümünün bir kopyasını oluşturur.

```csharp
public Bitmap Clone(Rectangle rect, PixelFormat format)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| rect | Dikdörtgen | Kopyalanacak bu Bitmap'in bölümünü tanımlar. Koordinatlar bu Bitmap'e göre görecelidir. |
| biçim | PixelFormat | Hedef Bitmap için PixelFormat sıralamasını belirtir. |

### Dönüş Değeri

Bu yöntemin oluşturduğu yeni Bitmap.

### Ayrıca Bakınız

* struct [Rectangle](../../rectangle/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Clone(RectangleF, PixelFormat) {#clone_1}

Belirtilen PixelFormat sayımıyla bu Bitmap'in bölümünün bir kopyasını oluşturur.

```csharp
public Bitmap Clone(RectangleF rect, PixelFormat format)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| rect | RectangleF | Kopyalanacak bu Bitmap'in bölümünü tanımlar. |
| biçim | PixelFormat | Hedef Bitmap için PixelFormat sıralamasını belirtir. |

### Dönüş Değeri

Bu yöntemin oluşturduğu Bitmap.

### İstisnalar

| istisna | koşul |
| --- | --- |
| OutOfMemoryException | *rect* kaynak bitmap sınırlarının dışındadır. |
| ArgumentException | *rect*'in yüksekliği veya genişliği 0. |

### Ayrıca Bakınız

* struct [RectangleF](../../rectanglef/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


