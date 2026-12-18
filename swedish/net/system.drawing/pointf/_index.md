---
title: "Struktur PointF"
second_title: "Aspose.Drawing för .NET API-referens"
description: "System.Drawing.PointF‑struktur. Representerar ett ordnat par av flyttaliga x‑ och y‑koordinater som definierar en punkt i ett tvådimensionellt plan."
type: docs
weight: 910
url: /sv/net/system.drawing/pointf/
---
## PointF structure

Representerar ett ordnat par av flyttals‑x‑ och y‑koordinater som definierar en punkt i ett tvådimensionellt plan.

```csharp
public struct PointF : IEquatable<PointF>
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [PointF](pointf/)(float, float) | Initierar en ny instans av PointF‑strukturen med de angivna koordinaterna. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [IsEmpty](../../system.drawing/pointf/isempty/) { get; } | Hämtar ett värde som indikerar om detta PointF är tomt. |
| [X](../../system.drawing/pointf/x/) { get; set; } | Hämtar eller anger x‑koordinaten för detta PointF. |
| [Y](../../system.drawing/pointf/y/) { get; set; } | Hämtar eller anger y‑koordinaten för detta PointF. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [Add](../../system.drawing/pointf/add/#add)(PointF, Size) | Översätter ett givet PointF med en angiven SizeF. |
| static [Add](../../system.drawing/pointf/add/#add_1)(PointF, SizeF) | Översätter ett givet PointF med en angiven SizeF. |
| static [Subtract](../../system.drawing/pointf/subtract/#subtract)(PointF, Size) | Översätter ett `PointF` med den negativa av en given [`Size`](../size/) . |
| static [Subtract](../../system.drawing/pointf/subtract/#subtract_1)(PointF, SizeF) | Översätter ett `PointF` med den negativa av en given [`Size`](../size/) . |
| override [Equals](../../system.drawing/pointf/equals/#equals_1)(object) | Anger om detta PointF innehåller samma koordinater som det angivna objektet. |
| [Equals](../../system.drawing/pointf/equals/#equals)(PointF) | Testar om en annan `PointF`-struktur har samma plats som denna `PointF`-struktur. |
| override [GetHashCode](../../system.drawing/pointf/gethashcode/)() | Returnerar en hash‑kod för denna instans. |
| override [ToString](../../system.drawing/pointf/tostring/)() | Konverterar attributen för detta `PointF` till en människoläsbar sträng. |
| [operator +](../../system.drawing/pointf/op_addition/#op_addition) | Förflyttar ett `PointF` med en given [`Size`](../size/) . (2 operatorer) |
| [operator ==](../../system.drawing/pointf/op_equality/) | Jämför två PointF-strukturer. Resultatet anger om värdena för X- och Y-egenskaperna i de två PointF-strukturerna är lika. |
| [operator !=](../../system.drawing/pointf/op_inequality/) | Bestämmer om koordinaterna för de angivna punkterna inte är lika. |
| [operator -](../../system.drawing/pointf/op_subtraction/#op_subtraction) | Förflyttar ett `PointF` med den negativa av en given [`Size`](../size/) . (2 operatorer) |

## Fält

| Namn | Beskrivning |
| --- | --- |
| static readonly [Empty](../../system.drawing/pointf/empty/) | Representerar en ny instans av PointF-klassen med medlemsdata som lämnas oinitierad. |

### Se även

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


