---
title: "Structure Rectangle"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Structure Aspose.Drawing.Rectangle. Stocke un ensemble de quatre entiers qui représentent la position et la taille d'un rectangle"
type: docs
weight: 1000
url: /fr/net/aspose.drawing/rectangle/
---
## Rectangle structure

Stocke un ensemble de quatre entiers qui représentent la position et la taille d'un rectangle .

```csharp
public struct Rectangle : IEquatable<Rectangle>
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [Rectangle](rectangle/#constructor)(Point, Size) | Initialise une nouvelle instance de la structure `Rectangle` avec la position et la taille spécifiées . |
| [Rectangle](rectangle/#constructor_1)(int, int, int, int) | Initialise une nouvelle instance de la structure Rectangle avec la position et la taille spécifiées . |

## Propriétés

| Nom | Description |
| --- | --- |
| [Bottom](../../aspose.drawing/rectangle/bottom/) { get; } | Obtient la coordonnée y qui est la somme des valeurs des propriétés Y et Height de cette structure Rectangle . |
| [Height](../../aspose.drawing/rectangle/height/) { get; set; } | Obtient ou définit la hauteur de cette structure Rectangle . |
| [IsEmpty](../../aspose.drawing/rectangle/isempty/) { get; } | Obtient une valeur indiquant si toutes les propriétés numériques de ce `Rectangle` ont des valeurs zéro . |
| [Left](../../aspose.drawing/rectangle/left/) { get; } | Obtient la coordonnée x du bord gauche de cette structure Rectangle . |
| [Location](../../aspose.drawing/rectangle/location/) { get; set; } | Obtient ou définit les coordonnées du coin supérieur gauche de cette structure Rectangle . |
| [Right](../../aspose.drawing/rectangle/right/) { get; } | Obtient la coordonnée x qui est la somme des valeurs des propriétés X et Width de cette structure Rectangle . |
| [Size](../../aspose.drawing/rectangle/size/) { get; set; } | Obtient ou définit la taille de ce Rectangle . |
| [Top](../../aspose.drawing/rectangle/top/) { get; } | Obtient la coordonnée y du bord supérieur de cette structure Rectangle . |
| [Width](../../aspose.drawing/rectangle/width/) { get; set; } | Obtient ou définit la largeur de cette structure Rectangle . |
| [X](../../aspose.drawing/rectangle/x/) { get; set; } | Obtient ou définit la coordonnée x du coin supérieur gauche de cette structure Rectangle . |
| [Y](../../aspose.drawing/rectangle/y/) { get; set; } | Obtient ou définit la coordonnée y du coin supérieur gauche de cette structure Rectangle . |

## Méthodes

| Nom | Description |
| --- | --- |
| static [Ceiling](../../aspose.drawing/rectangle/ceiling/)(RectangleF) | Convertit la structure RectangleF spécifiée en une structure Rectangle en arrondissant les valeurs de RectangleF à l'entier supérieur suivant. |
| static [FromLTRB](../../aspose.drawing/rectangle/fromltrb/)(int, int, int, int) | Crée une structure Rectangle avec les emplacements des bords spécifiés. |
| static [Inflate](../../aspose.drawing/rectangle/inflate/)(Rectangle, int, int) | Crée un `Rectangle` qui est agrandi du montant spécifié. |
| static [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle, Rectangle) | Renvoie une troisième structure Rectangle qui représente l'intersection de deux autres structures Rectangle. S'il n'y a pas d'intersection, un Rectangle vide est renvoyé. |
| static [Round](../../aspose.drawing/rectangle/round/)(RectangleF) | Convertit le RectangleF spécifié en un Rectangle en arrondissant les valeurs de RectangleF à l'entier le plus proche. |
| static [Truncate](../../aspose.drawing/rectangle/truncate/)(RectangleF) | Convertit le RectangleF spécifié en un Rectangle en tronquant les valeurs de RectangleF. |
| static [Union](../../aspose.drawing/rectangle/union/)(Rectangle, Rectangle) | Obtient une structure Rectangle qui contient l'union de deux structures Rectangle. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains)(Point) | Détermine si le point spécifié est contenu dans cette structure Rectangle. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_1)(Rectangle) | Détermine si la région rectangulaire représentée par *rect* est entièrement contenue dans la région rectangulaire représentée par ce `Rectangle`. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_2)(int, int) | Détermine si le point spécifié est contenu dans cette structure Rectangle. |
| override [Equals](../../aspose.drawing/rectangle/equals/#equals_1)(object) | Teste si obj est une structure Rectangle avec la même position et la même taille que cette structure Rectangle. |
| [Equals](../../aspose.drawing/rectangle/equals/#equals)(Rectangle) | Teste si l'autre structure `Rectangle` a la même position et la même taille que cette structure `Rectangle`. |
| override [GetHashCode](../../aspose.drawing/rectangle/gethashcode/)() | Renvoie le code de hachage de cette structure Rectangle. Pour plus d'informations sur l'utilisation des codes de hachage, voir GetHashCode . |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate)(Size) | Agrandit ce Rectangle du montant spécifié. |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate_1)(int, int) | Agrandit ce Rectangle du montant spécifié. |
| [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle) | Remplace ce Rectangle par l'intersection de lui-même et du Rectangle spécifié. |
| [IntersectsWith](../../aspose.drawing/rectangle/intersectswith/)(Rectangle) | Détermine si ce rectangle intersecte *rect*. |
| [Offset](../../aspose.drawing/rectangle/offset/#offset)(Point) | Ajuste l'emplacement de ce rectangle du montant spécifié. |
| [Offset](../../aspose.drawing/rectangle/offset/#offset_1)(int, int) | Ajuste l'emplacement de ce rectangle du montant spécifié. |
| override [ToString](../../aspose.drawing/rectangle/tostring/)() | Convertit les attributs de ce `Rectangle` en une chaîne lisible par l'homme. |
| [operator ==](../../aspose.drawing/rectangle/op_equality/) | Teste si deux structures Rectangle ont la même position et la même taille. |
| [operator !=](../../aspose.drawing/rectangle/op_inequality/) | Teste si deux structures Rectangle diffèrent par la position ou la taille. |

## Champs

| Nom | Description |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectangle/empty/) | Représente une structure Rectangle dont les propriétés sont laissées non initialisées. |

### Voir aussi

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


