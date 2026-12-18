---
title: "GraphicsPathIterator.CopyData"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "GraphicsPathIterator-methode. Kopieert de GraphicsPath.PathPoints-eigenschap en GraphicsPath.PathTypes-eigenschap arrays van de bijbehorende GraphicsPath naar de twee opgegeven arrays"
type: docs
weight: 40
url: /nl/net/aspose.drawing.drawing2d/graphicspathiterator/copydata/
---
## GraphicsPathIterator.CopyData method

Kopieert de GraphicsPath.PathPoints-eigenschap en GraphicsPath.PathTypes-eigenschap arrays van de bijbehorende [`GraphicsPath`](../../graphicspath/) naar de twee opgegeven arrays.

```csharp
public int CopyData(ref PointF[] points, ref byte[] types, int startIndex, int endIndex)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| punten | PointF[]& | Bij terugkeer bevat het een array van System.Drawing.PointF-structuren die de punten in het pad vertegenwoordigen. |
| typen | Byte[]& | Bij terugkeer bevat het een array van bytes die de typen van punten in het pad vertegenwoordigen. |
| startIndex | Int32 | Specificeert de startindex van de arrays. |
| endIndex | Int32 | Specificeert de eindindex van de arrays. |

### Retourwaarde

Het aantal gekopieerde punten.

### Zie ook

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


