---
title: "Struktur Rectangle"
second_title: "Aspose.Drawing för .NET API-referens"
description: "System.Drawing.Rectangle-struktur. Lagrar en uppsättning av fyra heltal som representerar platsen och storleken på en rektangel"
type: docs
weight: 1000
url: /sv/net/system.drawing/rectangle/
---
## Rectangle structure

Lagrar en uppsättning av fyra heltal som representerar platsen och storleken på en rektangel.

```csharp
public struct Rectangle : IEquatable<Rectangle>
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [Rectangle](rectangle/#constructor_1)(Point, Size) | Initierar en ny instans av `Rectangle`-strukturen med den angivna platsen och storleken. |
| [Rectangle](rectangle/#constructor)(int, int, int, int) | Initierar en ny instans av Rectangle-strukturen med den angivna platsen och storleken. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Bottom](../../system.drawing/rectangle/bottom/) { get; } | Hämtar y-koordinaten som är summan av Y- och Height-egenskapsvärdena i denna Rectangle-struktur. |
| [Height](../../system.drawing/rectangle/height/) { get; set; } | Hämtar eller anger höjden på denna Rectangle-struktur. |
| [IsEmpty](../../system.drawing/rectangle/isempty/) { get; } | Hämtar ett värde som indikerar om alla numeriska egenskaper i detta `Rectangle` har värdet noll. |
| [Left](../../system.drawing/rectangle/left/) { get; } | Hämtar x-koordinaten för den vänstra kanten av denna Rectangle-struktur. |
| [Location](../../system.drawing/rectangle/location/) { get; set; } | Hämtar eller anger koordinaterna för det övre vänstra hörnet av denna Rectangle-struktur. |
| [Right](../../system.drawing/rectangle/right/) { get; } | Hämtar x-koordinaten som är summan av X- och Width-egenskapsvärdena i denna Rectangle-struktur. |
| [Size](../../system.drawing/rectangle/size/) { get; set; } | Hämtar eller anger storleken på denna Rectangle. |
| [Top](../../system.drawing/rectangle/top/) { get; } | Hämtar y-koordinaten för den övre kanten av denna Rectangle-struktur. |
| [Width](../../system.drawing/rectangle/width/) { get; set; } | Hämtar eller anger bredden på denna Rectangle-struktur. |
| [X](../../system.drawing/rectangle/x/) { get; set; } | Hämtar eller anger x-koordinaten för det övre vänstra hörnet av denna Rectangle-struktur. |
| [Y](../../system.drawing/rectangle/y/) { get; set; } | Hämtar eller anger y-koordinaten för det övre vänstra hörnet av denna Rectangle-struktur. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [Ceiling](../../system.drawing/rectangle/ceiling/)(RectangleF) | Konverterar den angivna RectangleF-strukturen till en Rectangle-struktur genom att avrunda RectangleF-värdena till nästa högre heltal. |
| static [FromLTRB](../../system.drawing/rectangle/fromltrb/)(int, int, int, int) | Skapar en Rectangle-struktur med de angivna kantpositionerna. |
| static [Inflate](../../system.drawing/rectangle/inflate/)(Rectangle, int, int) | Skapar ett `Rectangle` som är utvidgat med det angivna beloppet. |
| static [Intersect](../../system.drawing/rectangle/intersect/)(Rectangle, Rectangle) | Returnerar en tredje Rectangle-struktur som representerar skärningspunkten mellan två andra Rectangle-strukturer. Om det inte finns någon skärning returneras en tom Rectangle. |
| static [Round](../../system.drawing/rectangle/round/)(RectangleF) | Konverterar den angivna RectangleF till en Rectangle genom att avrunda RectangleF‑värdena till närmaste heltal. |
| static [Truncate](../../system.drawing/rectangle/truncate/)(RectangleF) | Konverterar den angivna RectangleF till en Rectangle genom att trunkera RectangleF‑värdena. |
| static [Union](../../system.drawing/rectangle/union/)(Rectangle, Rectangle) | Hämtar en Rectangle-struktur som innehåller unionen av två Rectangle-strukturer. |
| [Contains](../../system.drawing/rectangle/contains/#contains_1)(Point) | Bestämmer om den angivna punkten finns inom denna Rectangle-struktur. |
| [Contains](../../system.drawing/rectangle/contains/#contains_2)(Rectangle) | Bestämmer om det rektangulära området som representeras av *rect* är helt innehållet inom det rektangulära området som representeras av denna `Rectangle`. |
| [Contains](../../system.drawing/rectangle/contains/#contains)(int, int) | Bestämmer om den angivna punkten finns inom denna Rectangle-struktur. |
| override [Equals](../../system.drawing/rectangle/equals/#equals_1)(object) | Testar om obj är en Rectangle-struktur med samma position och storlek som denna Rectangle-struktur. |
| [Equals](../../system.drawing/rectangle/equals/#equals)(Rectangle) | Testar om en annan `Rectangle`-struktur har samma position och storlek som denna `Rectangle`-struktur. |
| override [GetHashCode](../../system.drawing/rectangle/gethashcode/)() | Returnerar hash‑koden för denna Rectangle-struktur. För information om användning av hash‑koder, se GetHashCode. |
| [Inflate](../../system.drawing/rectangle/inflate/#inflate_1)(Size) | Förstorar denna Rectangle med det angivna beloppet. |
| [Inflate](../../system.drawing/rectangle/inflate/#inflate)(int, int) | Förstorar denna Rectangle med det angivna beloppet. |
| [Intersect](../../system.drawing/rectangle/intersect/)(Rectangle) | Ersätter denna Rectangle med skärningen mellan den själv och den angivna Rectangle. |
| [IntersectsWith](../../system.drawing/rectangle/intersectswith/)(Rectangle) | Bestämmer om den här rektangeln skär med *rect*. |
| [Offset](../../system.drawing/rectangle/offset/#offset_1)(Point) | Justera placeringen av den här rektangeln med det angivna beloppet. |
| [Offset](../../system.drawing/rectangle/offset/#offset)(int, int) | Justera placeringen av den här rektangeln med det angivna beloppet. |
| override [ToString](../../system.drawing/rectangle/tostring/)() | Konverterar attributen för denna `Rectangle` till en människoläsbar sträng. |
| [operator ==](../../system.drawing/rectangle/op_equality/) | Testar om två Rectangle-strukturer har samma position och storlek. |
| [operator !=](../../system.drawing/rectangle/op_inequality/) | Testar om två Rectangle-strukturer skiljer sig åt i position eller storlek. |

## Fält

| Namn | Beskrivning |
| --- | --- |
| static readonly [Empty](../../system.drawing/rectangle/empty/) | Representerar en Rectangle-struktur med dess egenskaper oinitierade. |

### Se även

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


