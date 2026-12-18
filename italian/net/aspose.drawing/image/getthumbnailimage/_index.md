---
title: "Image.GetThumbnailImage"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Metodo Image. Restituisce una miniatura per questa Image."
type: docs
weight: 230
url: /it/net/aspose.drawing/image/getthumbnailimage/
---
## Image.GetThumbnailImage method

Restituisce una miniatura per questa Image.

```csharp
public Image GetThumbnailImage(int thumbWidth, int thumbHeight, GetThumbnailImageAbort callback, 
    IntPtr callbackData)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| thumbWidth | Int32 | La larghezza, in pixel, dell'immagine miniatura richiesta. |
| thumbHeight | Int32 | L'altezza, in pixel, dell'immagine miniatura richiesta. |
| callback | GetThumbnailImageAbort | Un delegato [`GetThumbnailImageAbort`](../../image.getthumbnailimageabort/). Nota: è necessario creare un delegato e passare un riferimento al delegato come parametro *callback*, ma il delegato non viene utilizzato. |
| callbackData | IntPtr | Deve essere Zero. |

### Valore di ritorno

Un'Image che rappresenta la miniatura.

### Vedi anche

* delegate [GetThumbnailImageAbort](../../image.getthumbnailimageabort/)
* class [Image](../)
* namespace [Aspose.Drawing](../../image/)
* assembly [Aspose.Drawing.Common](../../../)


