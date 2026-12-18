---
title: "Image.GetThumbnailImage"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Image yöntemi. Bu Image için bir küçük resim döndürür."
type: docs
weight: 230
url: /tr/net/aspose.drawing/image/getthumbnailimage/
---
## Image.GetThumbnailImage method

Bu Görüntü için bir küçük resim döndürür.

```csharp
public Image GetThumbnailImage(int thumbWidth, int thumbHeight, GetThumbnailImageAbort callback, 
    IntPtr callbackData)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| thumbWidth | Int32 | İstenen küçük resim görüntüsünün piksel cinsinden genişliği. |
| thumbHeight | Int32 | İstenen küçük resim görüntüsünün piksel cinsinden yüksekliği. |
| callback | GetThumbnailImageAbort | Bir [`GetThumbnailImageAbort`](../../image.getthumbnailimageabort/) temsilcisi. Not: Bir temsilci oluşturmalı ve temsilciye bir referans *callback* parametresi olarak geçirmelisiniz, ancak temsilci kullanılmaz. |
| callbackData | IntPtr | Sıfır olmalıdır. |

### Dönüş Değeri

Küçük resmi temsil eden bir Image.

### Ayrıca Bakınız

* delegate [GetThumbnailImageAbort](../../image.getthumbnailimageabort/)
* class [Image](../)
* namespace [Aspose.Drawing](../../image/)
* assembly [Aspose.Drawing.Common](../../../)


