---
title: "GraphicsPathIterator.NextMarker"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "GraphicsPathIterator methode. Verhoogt de GraphicsPathIterator naar de volgende marker in het pad en retourneert de start- en stopindexen via de out parameters."
type: docs
weight: 80
url: /nl/net/aspose.drawing.drawing2d/graphicspathiterator/nextmarker/
---
## NextMarker(out int, out int) {#nextmarker_1}

Verhoogt de [`GraphicsPathIterator`](../) naar de volgende marker in het pad en retourneert de start- en stopindexen via de [out] parameters.

```csharp
public int NextMarker(out int startIndex, out int endIndex)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| startIndex | Int32& | [out] De door deze parameter geleverde integer-referentie ontvangt de index van het punt dat een subpad start. |
| endIndex | Int32& | [out] De door deze parameter geleverde integer-referentie ontvangt de index van het punt dat het subpad beëindigt waar startIndex naar wijst. |

### Retourwaarde

Het aantal punten tussen deze marker en de volgende.

### Zie ook

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextMarker(GraphicsPath) {#nextmarker}

Dit [`GraphicsPathIterator`](../) object heeft een gekoppeld [`GraphicsPath`](../../graphicspath/) object. Deze methode verhoogt het gekoppelde [`GraphicsPath`](../../graphicspath/) naar de volgende marker in zijn pad en kopieert alle punten die zich tussen de huidige marker en de volgende marker (of het einde van het pad) bevinden naar een tweede [`GraphicsPath`](../../graphicspath/) object dat als parameter wordt doorgegeven.

```csharp
public int NextMarker(GraphicsPath path)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| path | GraphicsPath | Het [`GraphicsPath`](../../graphicspath/) object waarnaar de punten gekopieerd zullen worden. |

### Retourwaarde

Het aantal punten tussen deze marker en de volgende.

### Zie ook

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


