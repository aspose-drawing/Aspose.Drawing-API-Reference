---
title: "Struct RectangleF"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "System.Drawing.RectangleF struct. Slaat een set van vier floatingpoint‑getallen op die de locatie en grootte van een rechthoek vertegenwoordigen. Voor meer geavanceerde regio‑functies gebruikt u een Region‑object."
type: docs
weight: 1010
url: /nl/net/system.drawing/rectanglef/
---
## RectangleF structure

Slaat een set van vier floating-point getallen op die de locatie en grootte van een rechthoek vertegenwoordigen. Voor meer geavanceerde regiobewerkingen, gebruik een Region-object.

```csharp
public struct RectangleF : IEquatable<RectangleF>
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [RectangleF](rectanglef/#constructor_1)(PointF, SizeF) | Initialiseert een nieuw exemplaar van de RectangleF‑structuur met de opgegeven locatie en grootte. |
| [RectangleF](rectanglef/#constructor)(float, float, float, float) | Initialiseert een nieuw exemplaar van de RectangleF‑structuur met de opgegeven locatie en grootte. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Bottom](../../system.drawing/rectanglef/bottom/) { get; } | Haalt de y‑coördinaat op die de som is van Y en Height van deze RectangleF‑structuur. |
| [Height](../../system.drawing/rectanglef/height/) { get; set; } | Haalt de hoogte op of stelt deze in voor deze RectangleF‑structuur. |
| [IsEmpty](../../system.drawing/rectanglef/isempty/) { get; } | Haalt een waarde op die aangeeft of de Width‑ of Height‑eigenschap van deze RectangleF een waarde van nul heeft. |
| [Left](../../system.drawing/rectanglef/left/) { get; } | Haalt de x‑coördinaat op van de linkerrand van deze RectangleF‑structuur. |
| [Location](../../system.drawing/rectanglef/location/) { get; set; } | Haalt de coördinaten op of stelt ze in van de linkerbovenhoek van deze RectangleF‑structuur. |
| [Right](../../system.drawing/rectanglef/right/) { get; } | Haalt de x‑coördinaat op die de som is van X en Width van deze RectangleF‑structuur. |
| [Size](../../system.drawing/rectanglef/size/) { get; set; } | Haalt de grootte op of stelt deze in voor deze RectangleF. |
| [Top](../../system.drawing/rectanglef/top/) { get; } | Haalt de y‑coördinaat op van de bovenzijde van deze RectangleF‑structuur. |
| [Width](../../system.drawing/rectanglef/width/) { get; set; } | Haalt de breedte op of stelt deze in voor deze RectangleF‑structuur. |
| [X](../../system.drawing/rectanglef/x/) { get; set; } | Haalt de x‑coördinaat op of stelt deze in van de linkerbovenhoek van deze RectangleF‑structuur. |
| [Y](../../system.drawing/rectanglef/y/) { get; set; } | Haalt de x‑coördinaat op of stelt deze in van de linkerbovenhoek van deze RectangleF‑structuur. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| static [FromLTRB](../../system.drawing/rectanglef/fromltrb/)(float, float, float, float) | Maakt een RectangleF‑structuur met de linkerbovenhoek en rechteronderhoek op de opgegeven locaties. |
| static [Inflate](../../system.drawing/rectanglef/inflate/)(RectangleF, float, float) | Maakt en retourneert een opgeblazen kopie van de opgegeven RectangleF‑structuur. De kopie wordt opgeblazen met de opgegeven hoeveelheid. De oorspronkelijke rechthoek blijft ongewijzigd. |
| static [Intersect](../../system.drawing/rectanglef/intersect/)(RectangleF, RectangleF) | Retourneert een RectangleF‑structuur die de intersectie van twee rechthoeken weergeeft. Als er geen intersectie is, wordt een lege RectangleF geretourneerd. |
| static [Union](../../system.drawing/rectanglef/union/)(RectangleF, RectangleF) | Maakt de kleinste mogelijke derde rechthoek die zowel de twee rechthoeken die een unie vormen, kan bevatten. |
| [Contains](../../system.drawing/rectanglef/contains/#contains_1)(PointF) | Bepaalt of het opgegeven punt zich binnen deze RectangleF‑structuur bevindt. |
| [Contains](../../system.drawing/rectanglef/contains/#contains_2)(RectangleF) | Bepaalt of de rechthoekige regio die wordt weergegeven door *rect* volledig binnen deze RectangleF‑structuur is opgenomen. |
| [Contains](../../system.drawing/rectanglef/contains/#contains)(float, float) | Bepaalt of het opgegeven punt zich binnen deze RectangleF‑structuur bevindt. |
| override [Equals](../../system.drawing/rectanglef/equals/#equals_1)(object) | Bepaalt of het opgegeven Object gelijk is aan deze instantie. |
| [Equals](../../system.drawing/rectanglef/equals/#equals)(RectangleF) | Test of een andere `RectangleF`‑structuur dezelfde locatie en grootte heeft als deze `RectangleF`‑structuur. |
| override [GetHashCode](../../system.drawing/rectanglef/gethashcode/)() | Retourneert een hash‑code voor deze instantie. |
| [Inflate](../../system.drawing/rectanglef/inflate/#inflate_1)(SizeF) | Blazen deze RectangleF op met de opgegeven hoeveelheid. |
| [Inflate](../../system.drawing/rectanglef/inflate/#inflate)(float, float) | Blazen deze RectangleF‑structuur op met de opgegeven hoeveelheid. |
| [Intersect](../../system.drawing/rectanglef/intersect/)(RectangleF) | Vervangt deze RectangleF-structuur door de intersectie van zichzelf en de opgegeven RectangleF-structuur. |
| [IntersectsWith](../../system.drawing/rectanglef/intersectswith/)(RectangleF) | Bepaalt of deze rechthoek intersecteert met *rect*. |
| [Offset](../../system.drawing/rectanglef/offset/#offset_1)(PointF) | Past de locatie van deze rechthoek aan met de opgegeven hoeveelheid. |
| [Offset](../../system.drawing/rectanglef/offset/#offset)(float, float) | Past de locatie van deze rechthoek aan met de opgegeven hoeveelheid. |
| override [ToString](../../system.drawing/rectanglef/tostring/)() | Converteert de attributen van deze [`Rectangle`](../rectangle/) naar een menselijk leesbare tekenreeks. |
| [operator ==](../../system.drawing/rectanglef/op_equality/) | Test of twee RectangleF-structuren dezelfde locatie en grootte hebben. |
| [implicit operator](../../system.drawing/rectanglef/op_implicit/) | Converteert de opgegeven Rectangle-structuur naar een RectangleF-structuur. |
| [operator !=](../../system.drawing/rectanglef/op_inequality/) | Test of twee RectangleF-structuren verschillen in locatie of grootte. |

## Velden

| Naam | Beschrijving |
| --- | --- |
| static readonly [Empty](../../system.drawing/rectanglef/empty/) | Stelt een instantie van de RectangleF-klasse voor met zijn leden niet geïnitialiseerd. |

### Zie ook

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


