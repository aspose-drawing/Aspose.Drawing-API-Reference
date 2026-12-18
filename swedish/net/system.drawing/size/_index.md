---
title: "Struktur Size"
second_title: "Aspose.Drawing för .NET API-referens"
description: "System.Drawing.Size‑struktur. Lagrar ett ordnat par heltal som vanligtvis är bredden och höjden på en rektangel."
type: docs
weight: 1040
url: /sv/net/system.drawing/size/
---
## Size structure

Lagrar ett ordnat par av heltal, vanligtvis bredden och höjden på en rektangel.

```csharp
public struct Size : IEquatable<Size>
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [Size](size/#constructor_1)(Point) | Initierar en ny instans av `Size`‑strukturen från den angivna Point. |
| [Size](size/#constructor)(int, int) | Initierar en ny instans av `Size`‑strukturen från de angivna dimensionerna. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Height](../../system.drawing/size/height/) { get; set; } | Hämtar eller anger den vertikala komponenten för denna Size. |
| [IsEmpty](../../system.drawing/size/isempty/) { get; } | Hämtar ett värde som indikerar om denna Size har bredd och höjd på 0. |
| [Width](../../system.drawing/size/width/) { get; set; } | Hämtar eller anger den horisontella komponenten för denna Size. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [Add](../../system.drawing/size/add/)(Size, Size) | Lägger till bredden och höjden av en Size‑struktur till bredden och höjden av en annan Size‑struktur. |
| static [Ceiling](../../system.drawing/size/ceiling/)(SizeF) | Konverterar den angivna SizeF‑strukturen till en Size‑struktur genom att avrunda värdena i Size‑strukturen till nästa högre heltalsvärde. |
| static [Round](../../system.drawing/size/round/)(SizeF) | Konverterar den angivna SizeF-strukturen till en Size-struktur genom att avrunda värdena i SizeF-strukturen till närmaste heltal. |
| static [Subtract](../../system.drawing/size/subtract/)(Size, Size) | Subtraherar bredden och höjden hos en Size-struktur från bredden och höjden hos en annan Size-struktur. |
| static [Truncate](../../system.drawing/size/truncate/)(SizeF) | Konverterar den angivna SizeF-strukturen till en Size-struktur genom att trunkera värdena i SizeF-strukturen till nästa lägre heltal. |
| override [Equals](../../system.drawing/size/equals/#equals_1)(object) | Testar om det angivna objektet är en Size med samma dimensioner som denna Size. |
| [Equals](../../system.drawing/size/equals/#equals)(Size) | Testar om en annan `Size`-struktur har samma storlek som denna `Size`-struktur. |
| override [GetHashCode](../../system.drawing/size/gethashcode/)() | Returnerar en hashkod för denna Size-struktur. |
| override [ToString](../../system.drawing/size/tostring/)() | Konverterar attributen för denna `Size` till en människoläsbar sträng. |
| [operator +](../../system.drawing/size/op_addition/) | Lägger till bredden och höjden av en Size‑struktur till bredden och höjden av en annan Size‑struktur. |
| [operator /](../../system.drawing/size/op_division/#op_division) | Dividerar `Size` med en Int32 och producerar `Size`. (2 operatorer) |
| [operator ==](../../system.drawing/size/op_equality/) | Testar om två Size-strukturer är lika. |
| [explicit operator](../../system.drawing/size/op_explicit/) | Konverterar den angivna Size till en Point. |
| [implicit operator](../../system.drawing/size/op_implicit/) | Konverterar den angivna Size till en SizeF. |
| [operator !=](../../system.drawing/size/op_inequality/) | Testar om två Size-strukturer är olika. |
| [operator *](../../system.drawing/size/op_multiply/#op_multiply) | Multiplicerar en `Size` med en Int32 och producerar `Size`. (4 operatorer) |
| [operator -](../../system.drawing/size/op_subtraction/) | Subtraherar bredden och höjden hos en Size-struktur från bredden och höjden hos en annan Size-struktur. |

## Fält

| Namn | Beskrivning |
| --- | --- |
| static readonly [Empty](../../system.drawing/size/empty/) | Hämtar en Size-struktur som har ett Height- och Width-värde på 0. |

### Se även

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


