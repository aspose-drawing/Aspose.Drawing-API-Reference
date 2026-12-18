---
title: "GraphicsPathIterator.NextPathType"
second_title: "Aspose.Drawing för .NET API-referens"
description: "GraphicsPathIterator-metoden. Hämtar startindexet och slutindexet för nästa grupp av datapunkter som alla har samma typ"
type: docs
weight: 90
url: /sv/net/aspose.drawing.drawing2d/graphicspathiterator/nextpathtype/
---
## GraphicsPathIterator.NextPathType method

Hämtar startindex och slutindex för nästa grupp datapunkter som alla har samma typ.

```csharp
public int NextPathType(out byte pathType, out int startIndex, out int endIndex)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| pathType | Byte& | [out] Tar emot punkttypen som delas av alla punkter i gruppen. Möjliga typer kan hämtas från PathPointType‑enumerationen. |
| startIndex | Int32& | [out] Tar emot startindexet för gruppen av punkter. |
| endIndex | Int32& | [out] Tar emot slutindexet för gruppen av punkter. |

### Returvärde

Denna metod returnerar antalet datapunkter i gruppen. Om det inte finns fler grupper i banan returnerar metoden 0.

### Se även

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


