---
title: "Image.GetThumbnailImage"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Image-methode. Retourneert een miniatuur voor deze Image"
type: docs
weight: 230
url: /nl/net/aspose.drawing/image/getthumbnailimage/
---
## Image.GetThumbnailImage method

Geeft een miniatuur voor deze Image terug.

```csharp
public Image GetThumbnailImage(int thumbWidth, int thumbHeight, GetThumbnailImageAbort callback, 
    IntPtr callbackData)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| thumbWidth | Int32 | De breedte, in pixels, van de aangevraagde miniatuurafbeelding. |
| thumbHeight | Int32 | De hoogte, in pixels, van de aangevraagde miniatuurafbeelding. |
| callback | GetThumbnailImageAbort | Een [`GetThumbnailImageAbort`](../../image.getthumbnailimageabort/) delegate. Opmerking: u moet een delegate maken en een referentie naar de delegate doorgeven als de *callback*-parameter, maar de delegate wordt niet gebruikt. |
| callbackData | IntPtr | Moet nul zijn. |

### Retourwaarde

Een Image die de miniatuur vertegenwoordigt.

### Zie ook

* delegate [GetThumbnailImageAbort](../../image.getthumbnailimageabort/)
* class [Image](../)
* namespace [Aspose.Drawing](../../image/)
* assembly [Aspose.Drawing.Common](../../../)


