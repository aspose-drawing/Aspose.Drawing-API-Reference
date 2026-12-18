---
title: "Image.GetThumbnailImage"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Método Image. Devuelve una miniatura para esta Image."
type: docs
weight: 230
url: /es/net/aspose.drawing/image/getthumbnailimage/
---
## Image.GetThumbnailImage method

Devuelve una miniatura para esta Image.

```csharp
public Image GetThumbnailImage(int thumbWidth, int thumbHeight, GetThumbnailImageAbort callback, 
    IntPtr callbackData)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| thumbWidth | Int32 | El ancho, en píxeles, de la imagen miniatura solicitada. |
| thumbHeight | Int32 | La altura, en píxeles, de la imagen miniatura solicitada. |
| callback | GetThumbnailImageAbort | Un delegado [`GetThumbnailImageAbort`](../../image.getthumbnailimageabort/). Nota: debe crear un delegado y pasar una referencia al delegado como el parámetro *callback*, pero el delegado no se utiliza. |
| callbackData | IntPtr | Debe ser cero. |

### Valor de retorno

Una Image que representa la miniatura.

### Ver también

* delegate [GetThumbnailImageAbort](../../image.getthumbnailimageabort/)
* class [Image](../)
* namespace [Aspose.Drawing](../../image/)
* assembly [Aspose.Drawing.Common](../../../)


