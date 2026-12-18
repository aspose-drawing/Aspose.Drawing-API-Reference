---
title: "Struktur Rectangle"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Strukturen Aspose.Drawing.Rectangle. Lagrar en uppsättning av fyra heltal som representerar positionen och storleken på en rektangel"
type: docs
weight: 1000
url: /sv/net/aspose.drawing/rectangle/
---
## Rectangle structure

Lagrar en uppsättning av fyra heltal som representerar platsen och storleken på en rektangel.

```csharp
public struct Rectangle : IEquatable<Rectangle>
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [Rectangle](rectangle/#constructor)(Point, Size) | Initierar en ny instans av `Rectangle`-strukturen med den angivna platsen och storleken. |
| [Rectangle](rectangle/#constructor_1)(int, int, int, int) | Initierar en ny instans av Rectangle-strukturen med den angivna platsen och storleken. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Bottom](../../aspose.drawing/rectangle/bottom/) { get; } | Hämtar y-koordinaten som är summan av Y- och Height-egenskapsvärdena i denna Rectangle-struktur. |
| [Height](../../aspose.drawing/rectangle/height/) { get; set; } | Hämtar eller anger höjden på denna Rectangle-struktur. |
| [IsEmpty](../../aspose.drawing/rectangle/isempty/) { get; } | Hämtar ett värde som indikerar om alla numeriska egenskaper i detta `Rectangle` har värdet noll. |
| [Left](../../aspose.drawing/rectangle/left/) { get; } | Hämtar x-koordinaten för den vänstra kanten av denna Rectangle-struktur. |
| [Location](../../aspose.drawing/rectangle/location/) { get; set; } | Hämtar eller anger koordinaterna för det övre vänstra hörnet av denna Rectangle-struktur. |
| [Right](../../aspose.drawing/rectangle/right/) { get; } | Hämtar x-koordinaten som är summan av X- och Width-egenskapsvärdena i denna Rectangle-struktur. |
| [Size](../../aspose.drawing/rectangle/size/) { get; set; } | Hämtar eller anger storleken på denna Rectangle. |
| [Top](../../aspose.drawing/rectangle/top/) { get; } | Hämtar y-koordinaten för den övre kanten av denna Rectangle-struktur. |
| [Width](../../aspose.drawing/rectangle/width/) { get; set; } | Hämtar eller anger bredden på denna Rectangle-struktur. |
| [X](../../aspose.drawing/rectangle/x/) { get; set; } | Hämtar eller anger x-koordinaten för det övre vänstra hörnet av denna Rectangle-struktur. |
| [Y](../../aspose.drawing/rectangle/y/) { get; set; } | Hämtar eller anger y-koordinaten för det övre vänstra hörnet av denna Rectangle-struktur. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [Ceiling](../../aspose.drawing/rectangle/ceiling/)(RectangleF) | Konverterar den angivna RectangleF-strukturen till en Rectangle-struktur genom att avrunda RectangleF-värdena till nästa högre heltal. |
| static [FromLTRB](../../aspose.drawing/rectangle/fromltrb/)(int, int, int, int) | Skapar en Rectangle-struktur med de angivna kantpositionerna. |
| static [Inflate](../../aspose.drawing/rectangle/inflate/)(Rectangle, int, int) | Skapar ett `Rectangle` som är utvidgat med det angivna beloppet. |
| static [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle, Rectangle) | Returnerar en tredje Rectangle-struktur som representerar skärningspunkten mellan två andra Rectangle-strukturer. Om det inte finns någon skärning returneras en tom Rectangle. |
| static [Round](../../aspose.drawing/rectangle/round/)(RectangleF) | Konverterar den angivna RectangleF till en Rectangle genom att avrunda RectangleF‑värdena till närmaste heltal. |
| static [Truncate](../../aspose.drawing/rectangle/truncate/)(RectangleF) | Konverterar den angivna RectangleF till en Rectangle genom att trunkera RectangleF‑värdena. |
| static [Union](../../aspose.drawing/rectangle/union/)(Rectangle, Rectangle) | Hämtar en Rectangle-struktur som innehåller unionen av två Rectangle-strukturer. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains)(Point) | Bestämmer om den angivna punkten finns inom denna Rectangle-struktur. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_1)(Rectangle) | Bestämmer om det rektangulära området som representeras av *rect* är helt innehållet inom det rektangulära området som representeras av denna `Rectangle`. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_2)(int, int) | Bestämmer om den angivna punkten finns inom denna Rectangle-struktur. |
| override [Equals](../../aspose.drawing/rectangle/equals/#equals_1)(object) | Testar om obj är en Rectangle-struktur med samma position och storlek som denna Rectangle-struktur. |
| [Equals](../../aspose.drawing/rectangle/equals/#equals)(Rectangle) | Testar om en annan `Rectangle`-struktur har samma position och storlek som denna `Rectangle`-struktur. |
| override [GetHashCode](../../aspose.drawing/rectangle/gethashcode/)() | Returnerar hash‑koden för denna Rectangle-struktur. För information om användning av hash‑koder, se GetHashCode. |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate)(Size) | Förstorar denna Rectangle med det angivna beloppet. |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate_1)(int, int) | Förstorar denna Rectangle med det angivna beloppet. |
| [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle) | Ersätter denna Rectangle med skärningen mellan den själv och den angivna Rectangle. |
| [IntersectsWith](../../aspose.drawing/rectangle/intersectswith/)(Rectangle) | Bestämmer om den här rektangeln skär med *rect*. |
| [Offset](../../aspose.drawing/rectangle/offset/#offset)(Point) | Justera placeringen av den här rektangeln med det angivna beloppet. |
| [Offset](../../aspose.drawing/rectangle/offset/#offset_1)(int, int) | Justera placeringen av den här rektangeln med det angivna beloppet. |
| override [ToString](../../aspose.drawing/rectangle/tostring/)() | Konverterar attributen för denna `Rectangle` till en människoläsbar sträng. |
| [operator ==](../../aspose.drawing/rectangle/op_equality/) | Testar om två Rectangle-strukturer har samma position och storlek. |
| [operator !=](../../aspose.drawing/rectangle/op_inequality/) | Testar om två Rectangle-strukturer skiljer sig åt i position eller storlek. |

## Fält

| Namn | Beskrivning |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectangle/empty/) | Representerar en Rectangle-struktur med dess egenskaper oinitierade. |

### Se även

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


