---
title: "Struct Rectangle"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Aspose.Drawing.Rectangle struct. Slaat een set van vier gehele getallen op die de locatie en grootte van een rechthoek vertegenwoordigen"
type: docs
weight: 1000
url: /nl/net/aspose.drawing/rectangle/
---
## Rectangle structure

Slaat een set van vier gehele getallen op die de locatie en grootte van een rechthoek weergeven.

```csharp
public struct Rectangle : IEquatable<Rectangle>
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Rectangle](rectangle/#constructor)(Point, Size) | Initialiseert een nieuw exemplaar van de `Rectangle` struct met de opgegeven locatie en grootte. |
| [Rectangle](rectangle/#constructor_1)(int, int, int, int) | Initialiseert een nieuw exemplaar van de Rectangle-structuur met de opgegeven locatie en grootte. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Bottom](../../aspose.drawing/rectangle/bottom/) { get; } | Haalt de y-coördinaat op die de som is van de Y- en Height-eigenschapswaarden van deze Rectangle-structuur. |
| [Height](../../aspose.drawing/rectangle/height/) { get; set; } | Haalt de hoogte van deze Rectangle-structuur op of stelt deze in. |
| [IsEmpty](../../aspose.drawing/rectangle/isempty/) { get; } | Haalt een waarde op die aangeeft of alle numerieke eigenschappen van deze `Rectangle` de waarde nul hebben. |
| [Left](../../aspose.drawing/rectangle/left/) { get; } | Haalt de x-coördinaat van de linkerkant van deze Rectangle-structuur op. |
| [Location](../../aspose.drawing/rectangle/location/) { get; set; } | Haalt de coördinaten van de linkerbovenhoek van deze Rectangle-structuur op of stelt deze in. |
| [Right](../../aspose.drawing/rectangle/right/) { get; } | Haalt de x-coördinaat op die de som is van de X- en Width-eigenschapswaarden van deze Rectangle-structuur. |
| [Size](../../aspose.drawing/rectangle/size/) { get; set; } | Haalt de grootte van deze Rectangle op of stelt deze in. |
| [Top](../../aspose.drawing/rectangle/top/) { get; } | Haalt de y-coördinaat van de bovenkant van deze Rectangle-structuur op. |
| [Width](../../aspose.drawing/rectangle/width/) { get; set; } | Haalt de breedte van deze Rectangle-structuur op of stelt deze in. |
| [X](../../aspose.drawing/rectangle/x/) { get; set; } | Haalt de x-coördinaat van de linkerbovenhoek van deze Rectangle-structuur op of stelt deze in. |
| [Y](../../aspose.drawing/rectangle/y/) { get; set; } | Haalt de y-coördinaat van de linkerbovenhoek van deze Rectangle-structuur op of stelt deze in. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| static [Ceiling](../../aspose.drawing/rectangle/ceiling/)(RectangleF) | Converteert de opgegeven RectangleF-structuur naar een Rectangle-structuur door de RectangleF-waarden af te ronden naar de eerstvolgende hogere gehele getallen. |
| static [FromLTRB](../../aspose.drawing/rectangle/fromltrb/)(int, int, int, int) | Maakt een Rectangle-structuur met de opgegeven randlocaties. |
| static [Inflate](../../aspose.drawing/rectangle/inflate/)(Rectangle, int, int) | Maakt een `Rectangle` die wordt opgeblazen met de opgegeven hoeveelheid. |
| static [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle, Rectangle) | Retourneert een derde Rectangle-structuur die de intersectie van twee andere Rectangle-structuren weergeeft. Als er geen intersectie is, wordt een lege Rectangle geretourneerd. |
| static [Round](../../aspose.drawing/rectangle/round/)(RectangleF) | Converteert de opgegeven RectangleF naar een Rectangle door de RectangleF-waarden af te ronden op de dichtstbijzijnde gehele getallen. |
| static [Truncate](../../aspose.drawing/rectangle/truncate/)(RectangleF) | Converteert de opgegeven RectangleF naar een Rectangle door de RectangleF-waarden af te kappen. |
| static [Union](../../aspose.drawing/rectangle/union/)(Rectangle, Rectangle) | Haalt een Rectangle-structuur op die de unie van twee Rectangle-structuren bevat. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains)(Point) | Bepaalt of het opgegeven punt zich binnen deze Rectangle-structuur bevindt. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_1)(Rectangle) | Bepaalt of het rechthoekige gebied dat wordt weergegeven door *rect* volledig binnen het rechthoekige gebied dat wordt weergegeven door deze `Rectangle` zit. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_2)(int, int) | Bepaalt of het opgegeven punt zich binnen deze Rectangle-structuur bevindt. |
| override [Equals](../../aspose.drawing/rectangle/equals/#equals_1)(object) | Test of obj een Rectangle-structuur is met dezelfde locatie en grootte als deze Rectangle-structuur. |
| [Equals](../../aspose.drawing/rectangle/equals/#equals)(Rectangle) | Test of de andere `Rectangle`-structuur dezelfde locatie en grootte heeft als deze `Rectangle`-structuur. |
| override [GetHashCode](../../aspose.drawing/rectangle/gethashcode/)() | Retourneert de hashcode voor deze Rectangle-structuur. Voor informatie over het gebruik van hashcodes, zie GetHashCode. |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate)(Size) | Vergroot deze Rectangle met de opgegeven hoeveelheid. |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate_1)(int, int) | Vergroot deze Rectangle met de opgegeven hoeveelheid. |
| [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle) | Vervangt deze Rectangle door de intersectie van zichzelf en de opgegeven Rectangle. |
| [IntersectsWith](../../aspose.drawing/rectangle/intersectswith/)(Rectangle) | Bepaalt of deze rechthoek intersecteert met *rect*. |
| [Offset](../../aspose.drawing/rectangle/offset/#offset)(Point) | Past de locatie van deze rechthoek aan met de opgegeven hoeveelheid. |
| [Offset](../../aspose.drawing/rectangle/offset/#offset_1)(int, int) | Past de locatie van deze rechthoek aan met de opgegeven hoeveelheid. |
| override [ToString](../../aspose.drawing/rectangle/tostring/)() | Converteert de attributen van deze `Rectangle` naar een leesbare tekenreeks. |
| [operator ==](../../aspose.drawing/rectangle/op_equality/) | Test of twee Rectangle-structuren dezelfde locatie en grootte hebben. |
| [operator !=](../../aspose.drawing/rectangle/op_inequality/) | Test of twee Rectangle-structuren verschillen in locatie of grootte. |

## Velden

| Naam | Beschrijving |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectangle/empty/) | Stelt een Rectangle-structuur voor waarvan de eigenschappen niet zijn geïnitialiseerd. |

### Zie ook

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


