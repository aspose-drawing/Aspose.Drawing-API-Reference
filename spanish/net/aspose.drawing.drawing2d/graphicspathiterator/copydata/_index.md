---
title: "GraphicsPathIterator.CopyData"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Método GraphicsPathIterator. Copia los arreglos de la propiedad GraphicsPath.PathPoints y GraphicsPath.PathTypes del GraphicsPath asociado en los dos arreglos especificados."
type: docs
weight: 40
url: /es/net/aspose.drawing.drawing2d/graphicspathiterator/copydata/
---
## GraphicsPathIterator.CopyData method

Copia los arreglos de la propiedad GraphicsPath.PathPoints y GraphicsPath.PathTypes del [`GraphicsPath`](../../graphicspath/) asociado en los dos arreglos especificados.

```csharp
public int CopyData(ref PointF[] points, ref byte[] types, int startIndex, int endIndex)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| puntos | PointF[]& | Al regresar, contiene una matriz de estructuras System.Drawing.PointF que representan los puntos en la ruta. |
| tipos | Byte[]& | Al regresar, contiene una matriz de bytes que representa los tipos de puntos en la ruta. |
| startIndex | Int32 | Especifica el índice inicial de las matrices. |
| endIndex | Int32 | Especifica el índice final de las matrices. |

### Valor de retorno

El número de puntos copiados.

### Ver también

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


