---
title: "Bitmap.Clone"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Método Bitmap. Crea una copia de la sección de este Bitmap definida por la estructura Rectangle y con una enumeración PixelFormat especificada."
type: docs
weight: 100
url: /es/net/aspose.drawing/bitmap/clone/
---
## Clone(Rectangle, PixelFormat) {#clone}

Crea una copia de la sección de este Bitmap definida por la estructura Rectangle y con una enumeración PixelFormat especificada.

```csharp
public Bitmap Clone(Rectangle rect, PixelFormat format)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| rect | Rectangle | Define la porción de este Bitmap a copiar. Las coordenadas son relativas a este Bitmap. |
| format | PixelFormat | Especifica la enumeración PixelFormat para el Bitmap de destino. |

### Valor de retorno

El nuevo Bitmap que este método crea.

### Ver también

* struct [Rectangle](../../rectangle/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Clone(RectangleF, PixelFormat) {#clone_1}

Crea una copia de la sección de este Bitmap definida con una enumeración PixelFormat especificada.

```csharp
public Bitmap Clone(RectangleF rect, PixelFormat format)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| rect | RectangleF | Define la porción de este Bitmap a copiar. |
| format | PixelFormat | Especifica la enumeración PixelFormat para el Bitmap de destino. |

### Valor de retorno

El Bitmap que este método crea.

### Excepciones

| excepción | condición |
| --- | --- |
| OutOfMemoryException | *rect* está fuera de los límites del bitmap de origen. |
| ArgumentException | La altura o anchura de *rect* es 0. |

### Ver también

* struct [RectangleF](../../rectanglef/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


