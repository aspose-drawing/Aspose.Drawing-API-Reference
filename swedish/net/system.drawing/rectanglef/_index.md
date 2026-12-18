---
title: "Struktur RectangleF"
second_title: "Aspose.Drawing för .NET API-referens"
description: "System.Drawing.RectangleF struktur. Lagrar en uppsättning av fyra flyttal som representerar placeringen och storleken på en rektangel. För mer avancerade regionfunktioner, använd ett Region‑objekt."
type: docs
weight: 1010
url: /sv/net/system.drawing/rectanglef/
---
## RectangleF structure

Lagrar en uppsättning av fyra flyttal som representerar platsen och storleken på en rektangel. För mer avancerade regionfunktioner, använd ett Region-objekt.

```csharp
public struct RectangleF : IEquatable<RectangleF>
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [RectangleF](rectanglef/#constructor_1)(PointF, SizeF) | Initierar en ny instans av RectangleF‑strukturen med den angivna platsen och storleken. |
| [RectangleF](rectanglef/#constructor)(float, float, float, float) | Initierar en ny instans av RectangleF‑strukturen med den angivna platsen och storleken. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Bottom](../../system.drawing/rectanglef/bottom/) { get; } | Hämtar y‑koordinaten som är summan av Y och Height för denna RectangleF‑struktur. |
| [Height](../../system.drawing/rectanglef/height/) { get; set; } | Hämtar eller anger höjden för denna RectangleF‑struktur. |
| [IsEmpty](../../system.drawing/rectanglef/isempty/) { get; } | Hämtar ett värde som indikerar om Width‑ eller Height‑egenskapen för denna RectangleF har värdet noll. |
| [Left](../../system.drawing/rectanglef/left/) { get; } | Hämtar x‑koordinaten för den vänstra kanten av denna RectangleF‑struktur. |
| [Location](../../system.drawing/rectanglef/location/) { get; set; } | Hämtar eller anger koordinaterna för det övre vänstra hörnet av denna RectangleF‑struktur. |
| [Right](../../system.drawing/rectanglef/right/) { get; } | Hämtar x‑koordinaten som är summan av X och Width för denna RectangleF‑struktur. |
| [Size](../../system.drawing/rectanglef/size/) { get; set; } | Hämtar eller anger storleken på denna RectangleF. |
| [Top](../../system.drawing/rectanglef/top/) { get; } | Hämtar y‑koordinaten för den övre kanten av denna RectangleF‑struktur. |
| [Width](../../system.drawing/rectanglef/width/) { get; set; } | Hämtar eller anger bredden för denna RectangleF‑struktur. |
| [X](../../system.drawing/rectanglef/x/) { get; set; } | Hämtar eller anger x‑koordinaten för det övre vänstra hörnet av denna RectangleF‑struktur. |
| [Y](../../system.drawing/rectanglef/y/) { get; set; } | Hämtar eller anger x‑koordinaten för det övre vänstra hörnet av denna RectangleF‑struktur. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [FromLTRB](../../system.drawing/rectanglef/fromltrb/)(float, float, float, float) | Skapar en RectangleF‑struktur med övre vänstra hörnet och nedre högra hörnet på de angivna platserna. |
| static [Inflate](../../system.drawing/rectanglef/inflate/)(RectangleF, float, float) | Skapar och returnerar en uppblåst kopia av den angivna RectangleF‑strukturen. Kopian uppblåses med det angivna beloppet. Den ursprungliga rektangeln förblir oförändrad. |
| static [Intersect](../../system.drawing/rectanglef/intersect/)(RectangleF, RectangleF) | Returnerar en RectangleF‑struktur som representerar skärningspunkten mellan två rektanglar. Om det inte finns någon skärning returneras en tom RectangleF. |
| static [Union](../../system.drawing/rectanglef/union/)(RectangleF, RectangleF) | Skapar den minsta möjliga tredje rektangeln som kan innehålla båda två rektanglarna som bildar en union. |
| [Contains](../../system.drawing/rectanglef/contains/#contains_1)(PointF) | Bestämmer om den angivna punkten finns inom denna RectangleF‑struktur. |
| [Contains](../../system.drawing/rectanglef/contains/#contains_2)(RectangleF) | Bestämmer om den rektangulära region som representeras av *rect* är helt innehållen inom denna RectangleF‑struktur. |
| [Contains](../../system.drawing/rectanglef/contains/#contains)(float, float) | Bestämmer om den angivna punkten finns inom denna RectangleF‑struktur. |
| override [Equals](../../system.drawing/rectanglef/equals/#equals_1)(object) | Bestämmer om det angivna objektet är lika med denna instans. |
| [Equals](../../system.drawing/rectanglef/equals/#equals)(RectangleF) | Testar om en annan `RectangleF`‑struktur har samma plats och storlek som denna `RectangleF`‑struktur. |
| override [GetHashCode](../../system.drawing/rectanglef/gethashcode/)() | Returnerar en hash‑kod för denna instans. |
| [Inflate](../../system.drawing/rectanglef/inflate/#inflate_1)(SizeF) | Uppblåser denna RectangleF med det angivna beloppet. |
| [Inflate](../../system.drawing/rectanglef/inflate/#inflate)(float, float) | Uppblåser denna RectangleF‑struktur med det angivna beloppet. |
| [Intersect](../../system.drawing/rectanglef/intersect/)(RectangleF) | Ersätter den här RectangleF-strukturen med skärningspunkten mellan den själv och den angivna RectangleF-strukturen. |
| [IntersectsWith](../../system.drawing/rectanglef/intersectswith/)(RectangleF) | Bestämmer om den här rektangeln skär med *rect*. |
| [Offset](../../system.drawing/rectanglef/offset/#offset_1)(PointF) | Justera placeringen av den här rektangeln med det angivna beloppet. |
| [Offset](../../system.drawing/rectanglef/offset/#offset)(float, float) | Justera placeringen av den här rektangeln med det angivna beloppet. |
| override [ToString](../../system.drawing/rectanglef/tostring/)() | Konverterar attributen för den här [`Rectangle`](../rectangle/) till en mänskligt läsbar sträng. |
| [operator ==](../../system.drawing/rectanglef/op_equality/) | Testar om två RectangleF-strukturer har samma plats och storlek. |
| [implicit operator](../../system.drawing/rectanglef/op_implicit/) | Konverterar den angivna Rectangle-strukturen till en RectangleF-struktur. |
| [operator !=](../../system.drawing/rectanglef/op_inequality/) | Testar om två RectangleF-strukturer skiljer sig åt i plats eller storlek. |

## Fält

| Namn | Beskrivning |
| --- | --- |
| static readonly [Empty](../../system.drawing/rectanglef/empty/) | Representerar en instans av RectangleF-klassen med dess medlemmar oinitierade. |

### Se även

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


