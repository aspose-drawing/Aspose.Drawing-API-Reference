---
title: "Struktur SizeF"
second_title: "Aspose.Drawing för .NET API-referens"
description: "System.Drawing.SizeF‑struktur. Lagrar ett ordnat par flyttal som vanligtvis är bredden och höjden på en rektangel."
type: docs
weight: 1050
url: /sv/net/system.drawing/sizef/
---
## SizeF structure

Lagrar ett ordnat par av flyttal, vanligtvis bredden och höjden på en rektangel.

```csharp
public struct SizeF : IEquatable<SizeF>
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [SizeF](sizef/#constructor_1)(PointF) | Initierar en ny instans av `SizeF`‑strukturen. |
| [SizeF](sizef/#constructor_2)(SizeF) | Initierar en ny instans av `SizeF`‑strukturen. |
| [SizeF](sizef/#constructor)(float, float) | Initierar en ny instans av SizeF‑strukturen från de angivna dimensionerna. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Height](../../system.drawing/sizef/height/) { get; set; } | Hämtar eller anger den vertikala komponenten i denna SizeF‑struktur. |
| [IsEmpty](../../system.drawing/sizef/isempty/) { get; } | Hämtar ett värde som indikerar om denna SizeF‑struktur har noll bredd och höjd. |
| [Width](../../system.drawing/sizef/width/) { get; set; } | Hämtar eller anger den horisontella komponenten i denna SizeF‑struktur. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [Add](../../system.drawing/sizef/add/)(SizeF, SizeF) | Lägger till bredden och höjden av en SizeF‑struktur till bredden och höjden av en annan SizeF‑struktur. |
| static [Subtract](../../system.drawing/sizef/subtract/)(SizeF, SizeF) | Subtraherar bredden och höjden av en SizeF‑struktur från bredden och höjden av en annan SizeF‑struktur. |
| override [Equals](../../system.drawing/sizef/equals/#equals_1)(object) | Testar om det angivna objektet är en SizeF‑struktur med samma dimensioner som denna SizeF‑struktur. |
| [Equals](../../system.drawing/sizef/equals/#equals)(SizeF) | Testar om en annan `SizeF`-struktur har samma storlek som denna `SizeF`-struktur. |
| override [GetHashCode](../../system.drawing/sizef/gethashcode/)() | Returnerar en hashkod för denna SizeF-struktur. |
| [ToPointF](../../system.drawing/sizef/topointf/)() | Konverterar en SizeF-struktur till en PointF-struktur. |
| [ToSize](../../system.drawing/sizef/tosize/)() | Konverterar en SizeF-struktur till en Size-struktur. |
| override [ToString](../../system.drawing/sizef/tostring/)() | Konverterar attributen för denna `SizeF` till en människoläsbar sträng. |
| [operator +](../../system.drawing/sizef/op_addition/) | Lägger till bredden och höjden av en SizeF‑struktur till bredden och höjden av en annan SizeF‑struktur. |
| [operator /](../../system.drawing/sizef/op_division/) | Dividerar `SizeF` med en Single och producerar `SizeF`. |
| [operator ==](../../system.drawing/sizef/op_equality/) | Testar om två SizeF-strukturer är lika. |
| [explicit operator](../../system.drawing/sizef/op_explicit/) | Konverterar den angivna `SizeF` till en [`PointF`](../pointf/). |
| [operator !=](../../system.drawing/sizef/op_inequality/) | Testar om två SizeF-strukturer är olika. |
| [operator *](../../system.drawing/sizef/op_multiply/#op_multiply) | Multiplicerar `SizeF` med en Single och producerar `SizeF`. (2 operatorer) |
| [operator -](../../system.drawing/sizef/op_subtraction/) | Subtraherar bredden och höjden av en SizeF‑struktur från bredden och höjden av en annan SizeF‑struktur. |

## Fält

| Namn | Beskrivning |
| --- | --- |
| static readonly [Empty](../../system.drawing/sizef/empty/) | Hämtar en SizeF-struktur som har ett höjd- och breddvärde på 0. |

### Se även

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


