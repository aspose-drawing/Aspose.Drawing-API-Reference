---
title: "Image.GetThumbnailImage"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Image-metod. Returnerar en miniatyr för denna bild."
type: docs
weight: 230
url: /sv/net/aspose.drawing/image/getthumbnailimage/
---
## Image.GetThumbnailImage method

Returnerar en miniatyr för denna `Image`.

```csharp
public Image GetThumbnailImage(int thumbWidth, int thumbHeight, GetThumbnailImageAbort callback, 
    IntPtr callbackData)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| thumbWidth | Int32 | Bredden, i pixlar, för den begärda miniatyrbilden. |
| thumbHeight | Int32 | Höjden, i pixlar, för den begärda miniatyrbilden. |
| callback | GetThumbnailImageAbort | En [`GetThumbnailImageAbort`](../../image.getthumbnailimageabort/) delegat. Observera att du måste skapa en delegat och skicka en referens till delegaten som *callback*-parameter, men delegaten används inte. |
| callbackData | IntPtr | Måste vara 0. |

### Returvärde

En Image som representerar miniatyren.

### Se även

* delegate [GetThumbnailImageAbort](../../image.getthumbnailimageabort/)
* class [Image](../)
* namespace [Aspose.Drawing](../../image/)
* assembly [Aspose.Drawing.Common](../../../)


