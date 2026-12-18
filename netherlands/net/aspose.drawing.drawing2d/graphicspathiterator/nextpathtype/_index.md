---
title: "GraphicsPathIterator.NextPathType"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "GraphicsPathIterator-methode. Haalt de startindex en de eindindex op van de volgende groep gegevenspunten die allemaal hetzelfde type hebben"
type: docs
weight: 90
url: /nl/net/aspose.drawing.drawing2d/graphicspathiterator/nextpathtype/
---
## GraphicsPathIterator.NextPathType method

Haalt de startindex en de eindindex op van de volgende groep gegevenspunten die allemaal hetzelfde type hebben.

```csharp
public int NextPathType(out byte pathType, out int startIndex, out int endIndex)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pathType | Byte& | [out] Ontvangt het punt type dat door alle punten in de groep wordt gedeeld. Mogelijke types kunnen worden opgehaald uit de PathPointType-enumeratie. |
| startIndex | Int32& | [out] Ontvangt de startindex van de groep punten. |
| endIndex | Int32& | [out] Ontvangt de eindindex van de groep punten. |

### Retourwaarde

Deze methode retourneert het aantal gegevenspunten in de groep. Als er geen verdere groepen in het pad zijn, retourneert deze methode 0.

### Zie ook

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


