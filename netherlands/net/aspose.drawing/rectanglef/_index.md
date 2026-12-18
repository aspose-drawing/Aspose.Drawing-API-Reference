---
title: "Struct RectangleF"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Aspose.Drawing.RectangleF struct. Slaat een set van vier floating‑point‑getallen op die de locatie en grootte van een rechthoek vertegenwoordigen. Voor meer geavanceerde regio‑functies gebruikt u een Region‑object"
type: docs
weight: 1010
url: /nl/net/aspose.drawing/rectanglef/
---
## RectangleF structure

Slaat een set van vier floating-point getallen op die de locatie en grootte van een rechthoek vertegenwoordigen. Voor meer geavanceerde regiobewerkingen, gebruik een Region-object.

```csharp
public struct RectangleF : IEquatable<RectangleF>
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [RectangleF](rectanglef/#constructor)(PointF, SizeF) | Initialiseert een nieuw exemplaar van de RectangleF‑structuur met de opgegeven locatie en grootte. |
| [RectangleF](rectanglef/#constructor_1)(float, float, float, float) | Initialiseert een nieuw exemplaar van de RectangleF‑structuur met de opgegeven locatie en grootte. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Bottom](../../aspose.drawing/rectanglef/bottom/) { get; } | Haalt de y‑coördinaat op die de som is van Y en Height van deze RectangleF‑structuur. |
| [Height](../../aspose.drawing/rectanglef/height/) { get; set; } | Haalt de hoogte op of stelt deze in voor deze RectangleF‑structuur. |
| [IsEmpty](../../aspose.drawing/rectanglef/isempty/) { get; } | Haalt een waarde op die aangeeft of de Width‑ of Height‑eigenschap van deze RectangleF een waarde van nul heeft. |
| [Left](../../aspose.drawing/rectanglef/left/) { get; } | Haalt de x‑coördinaat op van de linkerrand van deze RectangleF‑structuur. |
| [Location](../../aspose.drawing/rectanglef/location/) { get; set; } | Haalt de coördinaten op of stelt ze in van de linkerbovenhoek van deze RectangleF‑structuur. |
| [Right](../../aspose.drawing/rectanglef/right/) { get; } | Haalt de x‑coördinaat op die de som is van X en Width van deze RectangleF‑structuur. |
| [Size](../../aspose.drawing/rectanglef/size/) { get; set; } | Haalt de grootte op of stelt deze in voor deze RectangleF. |
| [Top](../../aspose.drawing/rectanglef/top/) { get; } | Haalt de y‑coördinaat op van de bovenzijde van deze RectangleF‑structuur. |
| [Width](../../aspose.drawing/rectanglef/width/) { get; set; } | Haalt de breedte op of stelt deze in voor deze RectangleF‑structuur. |
| [X](../../aspose.drawing/rectanglef/x/) { get; set; } | Haalt de x‑coördinaat op of stelt deze in van de linkerbovenhoek van deze RectangleF‑structuur. |
| [Y](../../aspose.drawing/rectanglef/y/) { get; set; } | Haalt de x‑coördinaat op of stelt deze in van de linkerbovenhoek van deze RectangleF‑structuur. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| static [FromLTRB](../../aspose.drawing/rectanglef/fromltrb/)(float, float, float, float) | Maakt een RectangleF‑structuur met de linkerbovenhoek en rechteronderhoek op de opgegeven locaties. |
| static [Inflate](../../aspose.drawing/rectanglef/inflate/)(RectangleF, float, float) | Maakt en retourneert een opgeblazen kopie van de opgegeven RectangleF‑structuur. De kopie wordt opgeblazen met de opgegeven hoeveelheid. De oorspronkelijke rechthoek blijft ongewijzigd. |
| static [Intersect](../../aspose.drawing/rectanglef/intersect/)(RectangleF, RectangleF) | Retourneert een RectangleF‑structuur die de intersectie van twee rechthoeken weergeeft. Als er geen intersectie is, wordt een lege RectangleF geretourneerd. |
| static [Union](../../aspose.drawing/rectanglef/union/)(RectangleF, RectangleF) | Maakt de kleinste mogelijke derde rechthoek die zowel de twee rechthoeken die een unie vormen, kan bevatten. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains)(PointF) | Bepaalt of het opgegeven punt zich binnen deze RectangleF‑structuur bevindt. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains_1)(RectangleF) | Bepaalt of de rechthoekige regio die wordt weergegeven door *rect* volledig binnen deze RectangleF‑structuur is opgenomen. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains_2)(float, float) | Bepaalt of het opgegeven punt zich binnen deze RectangleF‑structuur bevindt. |
| override [Equals](../../aspose.drawing/rectanglef/equals/#equals_1)(object) | Bepaalt of het opgegeven Object gelijk is aan deze instantie. |
| [Equals](../../aspose.drawing/rectanglef/equals/#equals)(RectangleF) | Test of een andere `RectangleF`‑structuur dezelfde locatie en grootte heeft als deze `RectangleF`‑structuur. |
| override [GetHashCode](../../aspose.drawing/rectanglef/gethashcode/)() | Retourneert een hash‑code voor deze instantie. |
| [Inflate](../../aspose.drawing/rectanglef/inflate/#inflate)(SizeF) | Blazen deze RectangleF op met de opgegeven hoeveelheid. |
| [Inflate](../../aspose.drawing/rectanglef/inflate/#inflate_1)(float, float) | Blazen deze RectangleF‑structuur op met de opgegeven hoeveelheid. |
| [Intersect](../../aspose.drawing/rectanglef/intersect/)(RectangleF) | Vervangt deze RectangleF-structuur door de intersectie van zichzelf en de opgegeven RectangleF-structuur. |
| [IntersectsWith](../../aspose.drawing/rectanglef/intersectswith/)(RectangleF) | Bepaalt of deze rechthoek intersecteert met *rect*. |
| [Offset](../../aspose.drawing/rectanglef/offset/#offset)(PointF) | Past de locatie van deze rechthoek aan met de opgegeven hoeveelheid. |
| [Offset](../../aspose.drawing/rectanglef/offset/#offset_1)(float, float) | Past de locatie van deze rechthoek aan met de opgegeven hoeveelheid. |
| override [ToString](../../aspose.drawing/rectanglef/tostring/)() | Converteert de attributen van deze [`Rectangle`](../rectangle/) naar een menselijk leesbare tekenreeks. |
| [operator ==](../../aspose.drawing/rectanglef/op_equality/) | Test of twee RectangleF-structuren dezelfde locatie en grootte hebben. |
| [implicit operator](../../aspose.drawing/rectanglef/op_implicit/) | Converteert de opgegeven Rectangle-structuur naar een RectangleF-structuur. |
| [operator !=](../../aspose.drawing/rectanglef/op_inequality/) | Test of twee RectangleF-structuren verschillen in locatie of grootte. |

## Velden

| Naam | Beschrijving |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectanglef/empty/) | Stelt een instantie van de RectangleF-klasse voor met zijn leden niet geïnitialiseerd. |

### Zie ook

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


