---
title: "Klass GraphicsPathIterator"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Aspose.Drawing.Drawing2D.GraphicsPathIterator class. Ger möjlighet att iterera genom delvägar i ett GraphicsPath och testa typerna av former som finns i varje delväg. Klassen kan inte ärvas."
type: docs
weight: 240
url: /sv/net/aspose.drawing.drawing2d/graphicspathiterator/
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
| [Count](../../aspose.drawing.drawing2d/graphicspathiterator/count/) { get; } | Hämtar antalet punkter i vägen. |
| [SubpathCount](../../aspose.drawing.drawing2d/graphicspathiterator/subpathcount/) { get; } | Hämtar antalet delvägar i vägen. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [CopyData](../../aspose.drawing.drawing2d/graphicspathiterator/copydata/)(ref PointF[], ref byte[], int, int) | Kopierar egenskapsarrayerna GraphicsPath.PathPoints och GraphicsPath.PathTypes för den associerade [`GraphicsPath`](../graphicspath/) till de två angivna arrayerna. |
| [Dispose](../../aspose.drawing.drawing2d/graphicspathiterator/dispose/)() | Utför applikationsdefinierade uppgifter som är relaterade till att frigöra, släppa eller återställa ohanterade resurser. |
| [Enumerate](../../aspose.drawing.drawing2d/graphicspathiterator/enumerate/)(ref PointF[], ref byte[]) | Kopierar egenskapsarrayerna GraphicsPath.PathPoints och GraphicsPath.PathTypes för den associerade [`GraphicsPath`](../graphicspath/) till de två angivna arrayerna. |
| [HasCurve](../../aspose.drawing.drawing2d/graphicspathiterator/hascurve/)() | Anger om vägen som är associerad med denna `GraphicsPathIterator` innehåller en kurva. |
| [NextMarker](../../aspose.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker)(GraphicsPath) | Detta `GraphicsPathIterator`-objekt har ett [`GraphicsPath`](../graphicspath/)‑objekt associerat med sig. Denna metod ökar det associerade [`GraphicsPath`](../graphicspath/) till nästa markör i dess bana och kopierar alla punkter som finns mellan den aktuella markören och nästa markör (eller slutet av banan) till ett andra [`GraphicsPath`](../graphicspath/)‑objekt som skickas in som parameter. |
| [NextMarker](../../aspose.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker_1)(out int, out int) | Ökar `GraphicsPathIterator` till nästa markör i banan och returnerar start‑ och stoppindex via [out]-parametrarna. |
| [NextPathType](../../aspose.drawing.drawing2d/graphicspathiterator/nextpathtype/)(out byte, out int, out int) | Hämtar startindex och slutindex för nästa grupp datapunkter som alla har samma typ. |
| [NextSubpath](../../aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath)(GraphicsPath, out bool) | Hämtar nästa figur (delväg) från den associerade banan för detta `GraphicsPathIterator`. |
| [NextSubpath](../../aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath_1)(out int, out int, out bool) | Flyttar `GraphicsPathIterator` till nästa delväg i banan. Startindex och slutindex för nästa delväg finns i [out]-parametrarna. |
| [Rewind](../../aspose.drawing.drawing2d/graphicspathiterator/rewind/)() | Spolar tillbaka detta `GraphicsPathIterator` till början av dess associerade bana. |

### Se även

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


