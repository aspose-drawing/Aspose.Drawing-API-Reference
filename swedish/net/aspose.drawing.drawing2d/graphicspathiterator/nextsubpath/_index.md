---
title: "GraphicsPathIterator.NextSubpath"
second_title: "Aspose.Drawing för .NET API-referens"
description: "GraphicsPathIterator-metod. Flyttar GraphicsPathIterator till nästa delväg i vägen. Startindexet och slutindexet för nästa delväg finns i utparametrarna."
type: docs
weight: 100
url: /sv/net/aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/
---
## NextSubpath(out int, out int, out bool) {#nextsubpath_1}

Flyttar [`GraphicsPathIterator`](../) till nästa delväg i vägen. Startindexet och slutindexet för nästa delväg finns i [out]-parametrarna.

```csharp
public int NextSubpath(out int startIndex, out int endIndex, out bool isClosed)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| startIndex | Int32& | [out] Tar emot startindexet för nästa delväg. |
| endIndex | Int32& | [out] Tar emot slutindexet för nästa delväg. |
| isClosed | Boolean& | [out] Anger om delvägen är sluten. |

### Returvärde

Antalet datapunkter i den hämtade figuren (delvägen). Om det inte finns fler figurer att hämta, returneras noll.

### Se även

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextSubpath(GraphicsPath, out bool) {#nextsubpath}

Hämtar nästa figur (delväg) från den associerade vägen för denna [`GraphicsPathIterator`](../).

```csharp
public int NextSubpath(GraphicsPath path, out bool isClosed)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| path | GraphicsPath | Ett [`GraphicsPath`](../../graphicspath/) som ska ha sina datapunkter satta för att matcha datapunkterna i den hämtade figuren (delväg) för denna iterator. |
| isClosed | Boolean& | [out] Anger om den aktuella delvägen är sluten. Den är true om figuren är sluten, annars false. |

### Returvärde

Antalet datapunkter i den hämtade figuren (delvägen). Om det inte finns fler figurer att hämta, returneras noll.

### Se även

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


