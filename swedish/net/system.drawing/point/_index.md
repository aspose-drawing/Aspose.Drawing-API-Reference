---
title: "Struktur Point"
second_title: "Aspose.Drawing för .NET API-referens"
description: "System.Drawing.Point-struct. Representerar ett ordnat par av heltals-x- och y-koordinater som definierar en punkt i ett tvådimensionellt plan."
type: docs
weight: 900
url: /sv/net/system.drawing/point/
---
## Point structure

Representerar ett ordnat par av heltals‑x‑ och y‑koordinater som definierar en punkt i ett tvådimensionellt plan.

```csharp
public struct Point : IEquatable<Point>
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [Point](point/#constructor)(int) | Initierar en ny instans av `Point`-strukturen med koordinater som anges av ett heltalsvärde. |
| [Point](point/#constructor_2)(Size) | Initierar en ny instans av `Point`-strukturen från en [`Size`](../size/) . |
| [Point](point/#constructor_1)(int, int) | Initierar en ny instans av `Point`-strukturen med de angivna koordinaterna. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [IsEmpty](../../system.drawing/point/isempty/) { get; } | Hämtar ett värde som indikerar om detta Point är tomt. |
| [X](../../system.drawing/point/x/) { get; set; } | Hämtar eller anger x-koordinaten för detta Point. |
| [Y](../../system.drawing/point/y/) { get; set; } | Hämtar eller anger y-koordinaten för detta Point. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [Add](../../system.drawing/point/add/)(Point, Size) | Lägger till den angivna Size till den angivna Point. |
| static [Ceiling](../../system.drawing/point/ceiling/)(PointF) | Konverterar en [`PointF`](../pointf/) till en `Point` genom att utföra en takoperation på alla koordinater. |
| static [Round](../../system.drawing/point/round/)(PointF) | Konverterar den angivna PointF till ett Point-objekt genom att avrunda Point-värdena till närmaste heltal. |
| static [Subtract](../../system.drawing/point/subtract/)(Point, Size) | Översätter en `Point` med den negativa av en given [`Size`](../size/). |
| static [Truncate](../../system.drawing/point/truncate/)(PointF) | Konverterar en PointF till en Point genom att utföra en trunkeringsoperation på alla koordinater. |
| override [Equals](../../system.drawing/point/equals/#equals_1)(object) | Anger om detta Point innehåller samma koordinater som det angivna objektet. |
| [Equals](../../system.drawing/point/equals/#equals)(Point) | Testar om en annan `Point`-struktur har samma plats som denna `Point`-struktur. |
| override [GetHashCode](../../system.drawing/point/gethashcode/)() | Returnerar en hashkod för detta Point. |
| [Offset](../../system.drawing/point/offset/#offset_1)(Point) | Översätter detta Point med det angivna Point. |
| [Offset](../../system.drawing/point/offset/#offset)(int, int) | Översätter detta Point med den angivna mängden. |
| override [ToString](../../system.drawing/point/tostring/)() | Konverterar attributen för detta `Point` till en människoläsbar sträng. |
| [operator +](../../system.drawing/point/op_addition/) | Översätter en `Point` med en given [`Size`](../size/). |
| [operator ==](../../system.drawing/point/op_equality/) | Jämför två Point-objekt. Resultatet anger om värdena för X- och Y-egenskaperna hos de två Point-objekten är lika. |
| [explicit operator](../../system.drawing/point/op_explicit/) | Skapar en [`Size`](../size/) med koordinaterna för det angivna `Point`. |
| [implicit operator](../../system.drawing/point/op_implicit/) | Konverterar den angivna Point-strukturen till en PointF-struktur. |
| [operator !=](../../system.drawing/point/op_inequality/) | Jämför två Point-objekt. Resultatet anger om värdena för X- eller Y-egenskaperna hos de två Point-objekten är olika. |
| [operator -](../../system.drawing/point/op_subtraction/) | Översätter en `Point` med den negativa av en given [`Size`](../size/). |

## Fält

| Namn | Beskrivning |
| --- | --- |
| static readonly [Empty](../../system.drawing/point/empty/) | Representerar ett Point som har X- och Y-värden satta till noll. |

### Se även

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


