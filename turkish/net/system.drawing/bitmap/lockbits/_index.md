---
title: "Bitmap.LockBits"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Bitmap yöntemi. Bir Bitmap'i sistem belleğine kilitler."
type: docs
weight: 130
url: /tr/net/system.drawing/bitmap/lockbits/
---
## Bitmap.LockBits method

Bir Bitmap'i sistem belleğine kilitler.

```csharp
public BitmapData LockBits(Rectangle rect, ImageLockMode flags, PixelFormat format)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| rect | Dikdörtgen | Bitmap'in kilitlenecek bölümünü belirten bir Rectangle yapısı. |
| flags | ImageLockMode | Bitmap için erişim seviyesini (okuma/yazma) belirten bir ImageLockMode numaralandırması. |
| biçim | PixelFormat | Bu Bitmap'in veri formatını belirten bir PixelFormat numaralandırması. |

### Dönüş Değeri

Bu kilitleme işlemi hakkında bilgi içeren bir BitmapData.

### Ayrıca Bakınız

* class [BitmapData](../../../system.drawing.imaging/bitmapdata/)
* struct [Rectangle](../../rectangle/)
* enum [ImageLockMode](../../../system.drawing.imaging/imagelockmode/)
* enum [PixelFormat](../../../system.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [System.Drawing](../../bitmap/)
* assembly [Aspose.Drawing](../../../)


