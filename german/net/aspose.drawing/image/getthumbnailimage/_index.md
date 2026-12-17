---
title: "Image.GetThumbnailImage"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Image-Methode. Gibt ein Thumbnail für dieses Image zurück."
type: docs
weight: 230
url: /de/net/aspose.drawing/image/getthumbnailimage/
---
## Image.GetThumbnailImage method

Gibt ein Miniaturbild für dieses Bild zurück.

```csharp
public Image GetThumbnailImage(int thumbWidth, int thumbHeight, GetThumbnailImageAbort callback, 
    IntPtr callbackData)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| thumbWidth | Int32 | Die Breite des angeforderten Thumbnail-Bildes in Pixeln. |
| thumbHeight | Int32 | Die Höhe des angeforderten Thumbnail-Bildes in Pixeln. |
| callback | GetThumbnailImageAbort | Ein [`GetThumbnailImageAbort`](../../image.getthumbnailimageabort/) Delegate. Hinweis: Sie müssen einen Delegate erstellen und eine Referenz auf den Delegate als *callback*-Parameter übergeben, aber der Delegate wird nicht verwendet. |
| callbackData | IntPtr | Muss Null sein. |

### Rückgabewert

Ein Image, das das Thumbnail darstellt.

### Siehe auch

* delegate [GetThumbnailImageAbort](../../image.getthumbnailimageabort/)
* class [Image](../)
* namespace [Aspose.Drawing](../../image/)
* assembly [Aspose.Drawing.Common](../../../)


