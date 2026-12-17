---
title: "Image.GetThumbnailImage"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Méthode Image. Retourne une miniature pour cette Image"
type: docs
weight: 230
url: /fr/net/aspose.drawing/image/getthumbnailimage/
---
## Image.GetThumbnailImage method

Renvoie une miniature pour cette Image.

```csharp
public Image GetThumbnailImage(int thumbWidth, int thumbHeight, GetThumbnailImageAbort callback, 
    IntPtr callbackData)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| thumbWidth | Int32 | La largeur, en pixels, de l'image miniature demandée. |
| thumbHeight | Int32 | La hauteur, en pixels, de l'image miniature demandée. |
| callback | GetThumbnailImageAbort | Un délégué [`GetThumbnailImageAbort`](../../image.getthumbnailimageabort/). Note Vous devez créer un délégué et passer une référence au délégué comme paramètre *callback*, mais le délégué n'est pas utilisé. |
| callbackData | IntPtr | Doit être zéro. |

### Valeur de retour

Une Image qui représente la miniature.

### Voir aussi

* delegate [GetThumbnailImageAbort](../../image.getthumbnailimageabort/)
* class [Image](../)
* namespace [Aspose.Drawing](../../image/)
* assembly [Aspose.Drawing.Common](../../../)


