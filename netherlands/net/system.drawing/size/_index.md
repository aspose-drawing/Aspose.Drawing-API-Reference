---
title: "Struct Size"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "System.Drawing.Size struct. Slaat een geordend paar gehele getallen op, meestal de breedte en hoogte van een rechthoek."
type: docs
weight: 1040
url: /nl/net/system.drawing/size/
---
## Size structure

Slaat een geordend paar gehele getallen op, meestal de breedte en hoogte van een rechthoek.

```csharp
public struct Size : IEquatable<Size>
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Size](size/#constructor_1)(Point) | Initialiseert een nieuwe instantie van de `Size`‑struct vanuit het opgegeven Point. |
| [Size](size/#constructor)(int, int) | Initialiseert een nieuwe instantie van de `Size`‑struct vanuit de opgegeven afmetingen. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Height](../../system.drawing/size/height/) { get; set; } | Haalt of stelt de verticale component van deze Size in. |
| [IsEmpty](../../system.drawing/size/isempty/) { get; } | Haalt een waarde op die aangeeft of deze Size een breedte en hoogte van 0 heeft. |
| [Width](../../system.drawing/size/width/) { get; set; } | Haalt of stelt de horizontale component van deze Size in. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| static [Add](../../system.drawing/size/add/)(Size, Size) | Voegt de breedte en hoogte van één Size‑structuur toe aan de breedte en hoogte van een andere Size‑structuur. |
| static [Ceiling](../../system.drawing/size/ceiling/)(SizeF) | Converteert de opgegeven SizeF‑structuur naar een Size‑structuur door de waarden van de Size‑structuur af te ronden naar het volgende hogere gehele getal. |
| static [Round](../../system.drawing/size/round/)(SizeF) | Converteert de opgegeven SizeF‑structuur naar een Size‑structuur door de waarden van de SizeF‑structuur af te ronden op de dichtstbijzijnde gehele getallen. |
| static [Subtract](../../system.drawing/size/subtract/)(Size, Size) | Trek de breedte en hoogte van één Size‑structuur af van de breedte en hoogte van een andere Size‑structuur. |
| static [Truncate](../../system.drawing/size/truncate/)(SizeF) | Converteert de opgegeven SizeF‑structuur naar een Size‑structuur door de waarden van de SizeF‑structuur af te kappen op het eerstvolgende lagere gehele getal. |
| override [Equals](../../system.drawing/size/equals/#equals_1)(object) | Test of het opgegeven object een Size is met dezelfde afmetingen als deze Size. |
| [Equals](../../system.drawing/size/equals/#equals)(Size) | Test of een andere `Size`‑structuur dezelfde grootte heeft als deze `Size`‑structuur. |
| override [GetHashCode](../../system.drawing/size/gethashcode/)() | Retourneert een hash‑code voor deze Size‑structuur. |
| override [ToString](../../system.drawing/size/tostring/)() | Converteert de attributen van deze `Size` naar een door mensen leesbare tekenreeks. |
| [operator +](../../system.drawing/size/op_addition/) | Voegt de breedte en hoogte van één Size‑structuur toe aan de breedte en hoogte van een andere Size‑structuur. |
| [operator /](../../system.drawing/size/op_division/#op_division) | Deelt `Size` door een Int32 en produceert `Size`. (2 operatoren) |
| [operator ==](../../system.drawing/size/op_equality/) | Test of twee Size‑structuren gelijk zijn. |
| [explicit operator](../../system.drawing/size/op_explicit/) | Converteert de opgegeven Size naar een Point. |
| [implicit operator](../../system.drawing/size/op_implicit/) | Converteert de opgegeven Size naar een SizeF. |
| [operator !=](../../system.drawing/size/op_inequality/) | Test of twee Size‑structuren verschillend zijn. |
| [operator *](../../system.drawing/size/op_multiply/#op_multiply) | Vermenigvuldigt een `Size` met een Int32 en produceert `Size`. (4 operatoren) |
| [operator -](../../system.drawing/size/op_subtraction/) | Trek de breedte en hoogte van één Size‑structuur af van de breedte en hoogte van een andere Size‑structuur. |

## Velden

| Naam | Beschrijving |
| --- | --- |
| static readonly [Empty](../../system.drawing/size/empty/) | Haalt een Size‑structuur op die een Height‑ en Width‑waarde van 0 heeft. |

### Zie ook

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


