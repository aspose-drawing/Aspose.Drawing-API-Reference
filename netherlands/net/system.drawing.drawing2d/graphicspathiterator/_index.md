---
title: "Klasse GraphicsPathIterator"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "System.Drawing.Drawing2D.GraphicsPathIterator-klasse. Biedt de mogelijkheid om door subpaden in een GraphicsPath te itereren en de typen vormen te testen die in elk subpad zijn opgenomen. Deze klasse kan niet worden geërfd."
type: docs
weight: 270
url: /nl/net/system.drawing.drawing2d/graphicspathiterator/
---
## GraphicsPathIterator class

Biedt de mogelijkheid om door subpaden in een GraphicsPath te itereren en de typen vormen die in elk subpad zijn opgenomen te testen. Deze klasse kan niet worden geërfd.

```csharp
public sealed class GraphicsPathIterator : IDisposable
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [GraphicsPathIterator](graphicspathiterator/)(GraphicsPath) | Initialiseert een nieuw exemplaar van de `GraphicsPathIterator`-klasse. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Count](../../system.drawing.drawing2d/graphicspathiterator/count/) { get; } | Haalt het aantal punten in het pad op. |
| [SubpathCount](../../system.drawing.drawing2d/graphicspathiterator/subpathcount/) { get; } | Haalt het aantal subpaden in het pad op. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [CopyData](../../system.drawing.drawing2d/graphicspathiterator/copydata/)(ref PointF[], ref byte[], int, int) | Kopieert de eigenschap GraphicsPath.PathPoints en de eigenschap GraphicsPath.PathTypes arrays van de geassocieerde [`GraphicsPath`](../graphicspath/) naar de twee opgegeven arrays. |
| [Dispose](../../system.drawing.drawing2d/graphicspathiterator/dispose/)() | Voert door de toepassing gedefinieerde taken uit die verband houden met het vrijgeven, loslaten of resetten van niet-beheerde bronnen. |
| [Enumerate](../../system.drawing.drawing2d/graphicspathiterator/enumerate/)(ref PointF[], ref byte[]) | Kopieert de eigenschap GraphicsPath.PathPoints en de eigenschap GraphicsPath.PathTypes arrays van de geassocieerde [`GraphicsPath`](../graphicspath/) naar de twee opgegeven arrays. |
| [HasCurve](../../system.drawing.drawing2d/graphicspathiterator/hascurve/)() | Geeft aan of het pad dat is geassocieerd met deze `GraphicsPathIterator` een curve bevat. |
| [NextMarker](../../system.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker_1)(GraphicsPath) | Dit `GraphicsPathIterator` object heeft een [`GraphicsPath`](../graphicspath/) object dat eraan gekoppeld is. Deze methode verhoogt het gekoppelde [`GraphicsPath`](../graphicspath/) naar de volgende marker in zijn pad en kopieert alle punten die zich tussen de huidige marker en de volgende marker (of het einde van het pad) bevinden naar een tweede [`GraphicsPath`](../graphicspath/) object dat als parameter wordt doorgegeven. |
| [NextMarker](../../system.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker)(out int, out int) | Verhoogt de `GraphicsPathIterator` naar de volgende marker in het pad en retourneert de start- en stopindexen via de [out] parameters. |
| [NextPathType](../../system.drawing.drawing2d/graphicspathiterator/nextpathtype/)(out byte, out int, out int) | Haalt de startindex en de eindindex op van de volgende groep gegevenspunten die allemaal hetzelfde type hebben. |
| [NextSubpath](../../system.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath_1)(GraphicsPath, out bool) | Haalt de volgende figuur (subpad) op uit het bijbehorende pad van deze `GraphicsPathIterator`. |
| [NextSubpath](../../system.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath)(out int, out int, out bool) | Verplaatst de `GraphicsPathIterator` naar het volgende subpad in het pad. De startindex en eindindex van het volgende subpad staan in de [out] parameters. |
| [Rewind](../../system.drawing.drawing2d/graphicspathiterator/rewind/)() | Zet deze `GraphicsPathIterator` terug naar het begin van het bijbehorende pad. |

### Zie ook

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


