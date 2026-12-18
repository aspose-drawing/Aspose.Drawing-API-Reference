---
title: "Struct Rectangle"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "System.Drawing.Rectangle struct. Slaat een set van vier gehele getallen op die de locatie en grootte van een rechthoek vertegenwoordigen."
type: docs
weight: 1000
url: /nl/net/system.drawing/rectangle/
---
## Rectangle structure

Slaat een set van vier gehele getallen op die de locatie en grootte van een rechthoek weergeven.

```csharp
public struct Rectangle : IEquatable<Rectangle>
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Rectangle](rectangle/#constructor_1)(Point, Size) | Initialiseert een nieuw exemplaar van de `Rectangle` struct met de opgegeven locatie en grootte. |
| [Rectangle](rectangle/#constructor)(int, int, int, int) | Initialiseert een nieuw exemplaar van de Rectangle-structuur met de opgegeven locatie en grootte. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Bottom](../../system.drawing/rectangle/bottom/) { get; } | Haalt de y-coördinaat op die de som is van de Y- en Height-eigenschapswaarden van deze Rectangle-structuur. |
| [Height](../../system.drawing/rectangle/height/) { get; set; } | Haalt de hoogte van deze Rectangle-structuur op of stelt deze in. |
| [IsEmpty](../../system.drawing/rectangle/isempty/) { get; } | Haalt een waarde op die aangeeft of alle numerieke eigenschappen van deze `Rectangle` de waarde nul hebben. |
| [Left](../../system.drawing/rectangle/left/) { get; } | Haalt de x-coördinaat van de linkerkant van deze Rectangle-structuur op. |
| [Location](../../system.drawing/rectangle/location/) { get; set; } | Haalt de coördinaten van de linkerbovenhoek van deze Rectangle-structuur op of stelt deze in. |
| [Right](../../system.drawing/rectangle/right/) { get; } | Haalt de x-coördinaat op die de som is van de X- en Width-eigenschapswaarden van deze Rectangle-structuur. |
| [Size](../../system.drawing/rectangle/size/) { get; set; } | Haalt de grootte van deze Rectangle op of stelt deze in. |
| [Top](../../system.drawing/rectangle/top/) { get; } | Haalt de y-coördinaat van de bovenkant van deze Rectangle-structuur op. |
| [Width](../../system.drawing/rectangle/width/) { get; set; } | Haalt de breedte van deze Rectangle-structuur op of stelt deze in. |
| [X](../../system.drawing/rectangle/x/) { get; set; } | Haalt de x-coördinaat van de linkerbovenhoek van deze Rectangle-structuur op of stelt deze in. |
| [Y](../../system.drawing/rectangle/y/) { get; set; } | Haalt de y-coördinaat van de linkerbovenhoek van deze Rectangle-structuur op of stelt deze in. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| static [Ceiling](../../system.drawing/rectangle/ceiling/)(RectangleF) | Converteert de opgegeven RectangleF-structuur naar een Rectangle-structuur door de RectangleF-waarden af te ronden naar de eerstvolgende hogere gehele getallen. |
| static [FromLTRB](../../system.drawing/rectangle/fromltrb/)(int, int, int, int) | Maakt een Rectangle-structuur met de opgegeven randlocaties. |
| static [Inflate](../../system.drawing/rectangle/inflate/)(Rectangle, int, int) | Maakt een `Rectangle` die wordt opgeblazen met de opgegeven hoeveelheid. |
| static [Intersect](../../system.drawing/rectangle/intersect/)(Rectangle, Rectangle) | Retourneert een derde Rectangle-structuur die de intersectie van twee andere Rectangle-structuren weergeeft. Als er geen intersectie is, wordt een lege Rectangle geretourneerd. |
| static [Round](../../system.drawing/rectangle/round/)(RectangleF) | Converteert de opgegeven RectangleF naar een Rectangle door de RectangleF-waarden af te ronden op de dichtstbijzijnde gehele getallen. |
| static [Truncate](../../system.drawing/rectangle/truncate/)(RectangleF) | Converteert de opgegeven RectangleF naar een Rectangle door de RectangleF-waarden af te kappen. |
| static [Union](../../system.drawing/rectangle/union/)(Rectangle, Rectangle) | Haalt een Rectangle-structuur op die de unie van twee Rectangle-structuren bevat. |
| [Contains](../../system.drawing/rectangle/contains/#contains_1)(Point) | Bepaalt of het opgegeven punt zich binnen deze Rectangle-structuur bevindt. |
| [Contains](../../system.drawing/rectangle/contains/#contains_2)(Rectangle) | Bepaalt of het rechthoekige gebied dat wordt weergegeven door *rect* volledig binnen het rechthoekige gebied dat wordt weergegeven door deze `Rectangle` zit. |
| [Contains](../../system.drawing/rectangle/contains/#contains)(int, int) | Bepaalt of het opgegeven punt zich binnen deze Rectangle-structuur bevindt. |
| override [Equals](../../system.drawing/rectangle/equals/#equals_1)(object) | Test of obj een Rectangle-structuur is met dezelfde locatie en grootte als deze Rectangle-structuur. |
| [Equals](../../system.drawing/rectangle/equals/#equals)(Rectangle) | Test of de andere `Rectangle`-structuur dezelfde locatie en grootte heeft als deze `Rectangle`-structuur. |
| override [GetHashCode](../../system.drawing/rectangle/gethashcode/)() | Retourneert de hashcode voor deze Rectangle-structuur. Voor informatie over het gebruik van hashcodes, zie GetHashCode. |
| [Inflate](../../system.drawing/rectangle/inflate/#inflate_1)(Size) | Vergroot deze Rectangle met de opgegeven hoeveelheid. |
| [Inflate](../../system.drawing/rectangle/inflate/#inflate)(int, int) | Vergroot deze Rectangle met de opgegeven hoeveelheid. |
| [Intersect](../../system.drawing/rectangle/intersect/)(Rectangle) | Vervangt deze Rectangle door de intersectie van zichzelf en de opgegeven Rectangle. |
| [IntersectsWith](../../system.drawing/rectangle/intersectswith/)(Rectangle) | Bepaalt of deze rechthoek intersecteert met *rect*. |
| [Offset](../../system.drawing/rectangle/offset/#offset_1)(Point) | Past de locatie van deze rechthoek aan met de opgegeven hoeveelheid. |
| [Offset](../../system.drawing/rectangle/offset/#offset)(int, int) | Past de locatie van deze rechthoek aan met de opgegeven hoeveelheid. |
| override [ToString](../../system.drawing/rectangle/tostring/)() | Converteert de attributen van deze `Rectangle` naar een leesbare tekenreeks. |
| [operator ==](../../system.drawing/rectangle/op_equality/) | Test of twee Rectangle-structuren dezelfde locatie en grootte hebben. |
| [operator !=](../../system.drawing/rectangle/op_inequality/) | Test of twee Rectangle-structuren verschillen in locatie of grootte. |

## Velden

| Naam | Beschrijving |
| --- | --- |
| static readonly [Empty](../../system.drawing/rectangle/empty/) | Stelt een Rectangle-structuur voor waarvan de eigenschappen niet zijn geïnitialiseerd. |

### Zie ook

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


