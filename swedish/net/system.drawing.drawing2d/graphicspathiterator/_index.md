---
title: "Klass GraphicsPathIterator"
second_title: "Aspose.Drawing för .NET API-referens"
description: "System.Drawing.Drawing2D.GraphicsPathIterator klass. Tillhandahåller möjligheten att iterera genom delvägar i en GraphicsPath och testa typerna av former som finns i varje delväg. Denna klass kan inte ärvas"
type: docs
weight: 270
url: /sv/net/system.drawing.drawing2d/graphicspathiterator/
---
## GraphicsPathIterator class

Ger möjlighet att iterera genom delvägar i en GraphicsPath och testa formernas typer som finns i varje delväg. Klassen kan inte ärvas.

```csharp
public sealed class GraphicsPathIterator : IDisposable
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [GraphicsPathIterator](graphicspathiterator/)(GraphicsPath) | Initierar en ny instans av klassen `GraphicsPathIterator`. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Count](../../system.drawing.drawing2d/graphicspathiterator/count/) { get; } | Hämtar antalet punkter i vägen. |
| [SubpathCount](../../system.drawing.drawing2d/graphicspathiterator/subpathcount/) { get; } | Hämtar antalet delvägar i vägen. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [CopyData](../../system.drawing.drawing2d/graphicspathiterator/copydata/)(ref PointF[], ref byte[], int, int) | Kopierar egenskapsarrayerna GraphicsPath.PathPoints och GraphicsPath.PathTypes för den associerade [`GraphicsPath`](../graphicspath/) till de två angivna arrayerna. |
| [Dispose](../../system.drawing.drawing2d/graphicspathiterator/dispose/)() | Utför applikationsdefinierade uppgifter som är relaterade till att frigöra, släppa eller återställa ohanterade resurser. |
| [Enumerate](../../system.drawing.drawing2d/graphicspathiterator/enumerate/)(ref PointF[], ref byte[]) | Kopierar egenskapsarrayerna GraphicsPath.PathPoints och GraphicsPath.PathTypes för den associerade [`GraphicsPath`](../graphicspath/) till de två angivna arrayerna. |
| [HasCurve](../../system.drawing.drawing2d/graphicspathiterator/hascurve/)() | Anger om vägen som är associerad med denna `GraphicsPathIterator` innehåller en kurva. |
| [NextMarker](../../system.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker_1)(GraphicsPath) | Detta `GraphicsPathIterator`-objekt har ett [`GraphicsPath`](../graphicspath/)‑objekt associerat med sig. Denna metod ökar det associerade [`GraphicsPath`](../graphicspath/) till nästa markör i dess bana och kopierar alla punkter som finns mellan den aktuella markören och nästa markör (eller slutet av banan) till ett andra [`GraphicsPath`](../graphicspath/)‑objekt som skickas in som parameter. |
| [NextMarker](../../system.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker)(out int, out int) | Ökar `GraphicsPathIterator` till nästa markör i banan och returnerar start‑ och stoppindex via [out]-parametrarna. |
| [NextPathType](../../system.drawing.drawing2d/graphicspathiterator/nextpathtype/)(out byte, out int, out int) | Hämtar startindex och slutindex för nästa grupp datapunkter som alla har samma typ. |
| [NextSubpath](../../system.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath_1)(GraphicsPath, out bool) | Hämtar nästa figur (delväg) från den associerade banan för detta `GraphicsPathIterator`. |
| [NextSubpath](../../system.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath)(out int, out int, out bool) | Flyttar `GraphicsPathIterator` till nästa delväg i banan. Startindex och slutindex för nästa delväg finns i [out]-parametrarna. |
| [Rewind](../../system.drawing.drawing2d/graphicspathiterator/rewind/)() | Spolar tillbaka detta `GraphicsPathIterator` till början av dess associerade bana. |

### Se även

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


