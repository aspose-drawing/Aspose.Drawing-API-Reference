---
title: "GraphicsPathIterator.CopyData"
second_title: "Aspose.Drawing för .NET API-referens"
description: "GraphicsPathIterator-metod. Kopierar egenskapsarrayerna GraphicsPath.PathPoints och GraphicsPath.PathTypes från den associerade GraphicsPath till de två angivna arrayerna."
type: docs
weight: 40
url: /sv/net/aspose.drawing.drawing2d/graphicspathiterator/copydata/
---
## GraphicsPathIterator.CopyData method

Kopierar egenskapsarrayerna GraphicsPath.PathPoints och GraphicsPath.PathTypes från den associerade [`GraphicsPath`](../../graphicspath/) till de två angivna arrayerna.

```csharp
public int CopyData(ref PointF[] points, ref byte[] types, int startIndex, int endIndex)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| punkter | PointF[]& | Vid återgång innehåller den en array av System.Drawing.PointF‑strukturer som representerar punkterna i vägen. |
| typer | Byte[]& | Vid återgång innehåller den en byte‑array som representerar typerna av punkter i vägen. |
| startIndex | Int32 | Anger startindex för arrayerna. |
| endIndex | Int32 | Anger slutindex för arrayerna. |

### Returvärde

Antalet kopierade punkter.

### Se även

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


