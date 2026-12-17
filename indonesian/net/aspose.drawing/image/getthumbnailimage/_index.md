---
title: "Image.GetThumbnailImage"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Metode Image. Mengembalikan thumbnail untuk Image ini."
type: docs
weight: 230
url: /id/net/aspose.drawing/image/getthumbnailimage/
---
## Image.GetThumbnailImage method

Mengembalikan thumbnail untuk Image ini.

```csharp
public Image GetThumbnailImage(int thumbWidth, int thumbHeight, GetThumbnailImageAbort callback, 
    IntPtr callbackData)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| thumbWidth | Int32 | Lebar, dalam piksel, dari gambar thumbnail yang diminta. |
| thumbHeight | Int32 | Tinggi, dalam piksel, dari gambar thumbnail yang diminta. |
| callback | GetThumbnailImageAbort | Sebuah delegasi [`GetThumbnailImageAbort`](../../image.getthumbnailimageabort/). Catatan Anda harus membuat delegasi dan memberikan referensi ke delegasi sebagai parameter *callback*, tetapi delegasi tidak digunakan. |
| callbackData | IntPtr | Harus Zero. |

### Nilai Kembalian

Sebuah Image yang mewakili thumbnail.

### Lihat Juga

* delegate [GetThumbnailImageAbort](../../image.getthumbnailimageabort/)
* class [Image](../)
* namespace [Aspose.Drawing](../../image/)
* assembly [Aspose.Drawing.Common](../../../)


