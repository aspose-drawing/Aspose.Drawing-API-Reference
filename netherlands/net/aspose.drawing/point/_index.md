---
title: "Struct Point"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Aspose.Drawing.Point struct. Vertegenwoordigt een geordend paar van gehele x- en y-coördinaten die een punt in een tweedimensionaal vlak definiëren"
type: docs
weight: 900
url: /nl/net/aspose.drawing/point/
---
## Point structure

Stelt een geordend paar gehele x‑ en y‑coördinaten voor dat een punt in een tweedimensionaal vlak definieert.

```csharp
public struct Point : IEquatable<Point>
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Point](point/#constructor_1)(int) | Initialiseert een nieuwe instantie van de `Point` struct met coördinaten gespecificeerd door een geheel getal. |
| [Point](point/#constructor)(Size) | Initialiseert een nieuwe instantie van de `Point` struct vanuit een [`Size`](../size/) . |
| [Point](point/#constructor_2)(int, int) | Initialiseert een nieuwe instantie van de `Point` struct met de opgegeven coördinaten. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [IsEmpty](../../aspose.drawing/point/isempty/) { get; } | Haalt een waarde op die aangeeft of dit Point leeg is. |
| [X](../../aspose.drawing/point/x/) { get; set; } | Haalt of stelt de x-coördinaat van dit Point in. |
| [Y](../../aspose.drawing/point/y/) { get; set; } | Haalt of stelt de y-coördinaat van dit Point in. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| static [Add](../../aspose.drawing/point/add/)(Point, Size) | Voegt de opgegeven Size toe aan het opgegeven Point. |
| static [Ceiling](../../aspose.drawing/point/ceiling/)(PointF) | Converteert een [`PointF`](../pointf/) naar een `Point` door een afronding naar boven uit te voeren op alle coördinaten. |
| static [Round](../../aspose.drawing/point/round/)(PointF) | Converteert de opgegeven PointF naar een Point-object door de Point-waarden af te ronden op het dichtstbijzijnde gehele getal. |
| static [Subtract](../../aspose.drawing/point/subtract/)(Point, Size) | Verschuift een `Point` met het negatieve van een gegeven [`Size`](../size/) . |
| static [Truncate](../../aspose.drawing/point/truncate/)(PointF) | Converteert een PointF naar een Point door een afkappende bewerking uit te voeren op alle coördinaten. |
| override [Equals](../../aspose.drawing/point/equals/#equals_1)(object) | Geeft aan of dit Point dezelfde coördinaten bevat als het opgegeven Object. |
| [Equals](../../aspose.drawing/point/equals/#equals)(Point) | Test of een andere `Point`-structuur dezelfde locatie heeft als deze `Point`-structuur. |
| override [GetHashCode](../../aspose.drawing/point/gethashcode/)() | Retourneert een hashcode voor dit Point. |
| [Offset](../../aspose.drawing/point/offset/#offset)(Point) | Verschuift dit Point met het opgegeven Point. |
| [Offset](../../aspose.drawing/point/offset/#offset_1)(int, int) | Verschuift dit Point met de opgegeven hoeveelheid. |
| override [ToString](../../aspose.drawing/point/tostring/)() | Converteert de attributen van dit `Point` naar een leesbare tekenreeks. |
| [operator +](../../aspose.drawing/point/op_addition/) | Verschuift een `Point` met een gegeven [`Size`](../size/) . |
| [operator ==](../../aspose.drawing/point/op_equality/) | Vergelijkt twee Point-objecten. Het resultaat geeft aan of de waarden van de X- en Y-eigenschappen van de twee Point-objecten gelijk zijn. |
| [explicit operator](../../aspose.drawing/point/op_explicit/) | Maakt een [`Size`](../size/) met de coördinaten van het opgegeven `Point`. |
| [implicit operator](../../aspose.drawing/point/op_implicit/) | Converteert de opgegeven Point-structuur naar een PointF-structuur. |
| [operator !=](../../aspose.drawing/point/op_inequality/) | Vergelijkt twee Point-objecten. Het resultaat geeft aan of de waarden van de X- of Y-eigenschappen van de twee Point-objecten ongelijk zijn. |
| [operator -](../../aspose.drawing/point/op_subtraction/) | Verschuift een `Point` met het negatieve van een gegeven [`Size`](../size/) . |

## Velden

| Naam | Beschrijving |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/point/empty/) | Stelt een Point voor waarvan de X- en Y-waarden op nul zijn gezet. |

### Zie ook

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


