---
title: "GraphicsPathIterator.CopyData"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Metodo GraphicsPathIterator. Copia gli array delle proprietà GraphicsPath.PathPoints e GraphicsPath.PathTypes del GraphicsPath associato nei due array specificati."
type: docs
weight: 40
url: /it/net/aspose.drawing.drawing2d/graphicspathiterator/copydata/
---
## GraphicsPathIterator.CopyData method

Copia gli array delle proprietà GraphicsPath.PathPoints e GraphicsPath.PathTypes del [`GraphicsPath`](../../graphicspath/) associato nei due array specificati.

```csharp
public int CopyData(ref PointF[] points, ref byte[] types, int startIndex, int endIndex)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| punti | PointF[]& | Al ritorno, contiene un array di strutture System.Drawing.PointF che rappresentano i punti nel percorso. |
| tipi | Byte[]& | Al ritorno, contiene un array di byte che rappresenta i tipi di punti nel percorso. |
| startIndex | Int32 | Specifica l'indice iniziale degli array. |
| endIndex | Int32 | Specifica l'indice finale degli array. |

### Valore di ritorno

Il numero di punti copiati.

### Vedi anche

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


