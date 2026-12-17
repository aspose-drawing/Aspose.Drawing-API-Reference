---
title: "GraphicsPathIterator.CopyData"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "GraphicsPathIterator-Methode. Kopiert die Eigenschaftsarrays GraphicsPath.PathPoints und GraphicsPath.PathTypes des zugehörigen GraphicsPath in die beiden angegebenen Arrays."
type: docs
weight: 40
url: /de/net/aspose.drawing.drawing2d/graphicspathiterator/copydata/
---
## GraphicsPathIterator.CopyData method

Kopiert die Eigenschaftsarrays GraphicsPath.PathPoints und GraphicsPath.PathTypes des zugehörigen [`GraphicsPath`](../../graphicspath/) in die beiden angegebenen Arrays.

```csharp
public int CopyData(ref PointF[] points, ref byte[] types, int startIndex, int endIndex)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| points | PointF[]& | Bei Rückkehr enthält es ein Array von System.Drawing.PointF-Strukturen, das die Punkte im Pfad darstellt. |
| Typen | Byte[]& | Bei Rückkehr enthält es ein Byte-Array, das die Typen der Punkte im Pfad darstellt. |
| startIndex | Int32 | Gibt den Startindex der Arrays an. |
| endIndex | Int32 | Gibt den Endindex der Arrays an. |

### Rückgabewert

Die Anzahl der kopierten Punkte.

### Siehe auch

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


