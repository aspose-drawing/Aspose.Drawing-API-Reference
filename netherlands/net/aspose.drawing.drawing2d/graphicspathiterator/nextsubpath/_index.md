---
title: "GraphicsPathIterator.NextSubpath"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "GraphicsPathIterator methode. Verplaatst de GraphicsPathIterator naar het volgende subpad in het pad. De startindex en eindindex van het volgende subpad staan in de out parameters."
type: docs
weight: 100
url: /nl/net/aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/
---
## NextSubpath(out int, out int, out bool) {#nextsubpath_1}

Verplaatst de [`GraphicsPathIterator`](../) naar het volgende subpad in het pad. De startindex en eindindex van het volgende subpad staan in de [out] parameters.

```csharp
public int NextSubpath(out int startIndex, out int endIndex, out bool isClosed)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| startIndex | Int32& | [out] Ontvangt de startindex van het volgende subpad. |
| endIndex | Int32& | [out] Ontvangt de eindindex van het volgende subpad. |
| isClosed | Boolean& | [out] Geeft aan of het subpad gesloten is. |

### Retourwaarde

Het aantal gegevenspunten in de opgehaalde figuur (subpad). Als er geen figuren meer zijn om op te halen, wordt nul geretourneerd.

### Zie ook

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextSubpath(GraphicsPath, out bool) {#nextsubpath}

Haalt de volgende figuur (subpad) op uit het bijbehorende pad van deze [`GraphicsPathIterator`](../).

```csharp
public int NextSubpath(GraphicsPath path, out bool isClosed)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| path | GraphicsPath | Een [`GraphicsPath`](../../graphicspath/) waarvan de gegevenspunten worden ingesteld om overeen te komen met de gegevenspunten van de opgehaalde figuur (subpad) voor deze iterator. |
| isClosed | Boolean& | [out] Geeft aan of het huidige subpad gesloten is. Het is true als de figuur gesloten is, anders false. |

### Retourwaarde

Het aantal gegevenspunten in de opgehaalde figuur (subpad). Als er geen figuren meer zijn om op te halen, wordt nul geretourneerd.

### Zie ook

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


