---
title: "Structure RectangleF"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Structure Aspose.Drawing.RectangleF. Stocke un ensemble de quatre nombres à virgule flottante qui représentent la position et la taille d'un rectangle. Pour des fonctions de région plus avancées, utilisez un objet Region"
type: docs
weight: 1010
url: /fr/net/aspose.drawing/rectanglef/
---
## RectangleF structure

Stocke un ensemble de quatre nombres à virgule flottante qui représentent la position et la taille d'un rectangle. Pour des fonctions de région plus avancées, utilisez un objet Region.

```csharp
public struct RectangleF : IEquatable<RectangleF>
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [RectangleF](rectanglef/#constructor)(PointF, SizeF) | Initialise une nouvelle instance de la structure RectangleF avec l'emplacement et la taille spécifiés. |
| [RectangleF](rectanglef/#constructor_1)(float, float, float, float) | Initialise une nouvelle instance de la structure RectangleF avec l'emplacement et la taille spécifiés. |

## Propriétés

| Nom | Description |
| --- | --- |
| [Bottom](../../aspose.drawing/rectanglef/bottom/) { get; } | Obtient la coordonnée y qui est la somme de Y et de la hauteur de cette structure RectangleF. |
| [Height](../../aspose.drawing/rectanglef/height/) { get; set; } | Obtient ou définit la hauteur de cette structure RectangleF. |
| [IsEmpty](../../aspose.drawing/rectanglef/isempty/) { get; } | Obtient une valeur indiquant si la propriété Width ou Height de ce RectangleF a une valeur de zéro. |
| [Left](../../aspose.drawing/rectanglef/left/) { get; } | Obtient la coordonnée x du bord gauche de cette structure RectangleF. |
| [Location](../../aspose.drawing/rectanglef/location/) { get; set; } | Obtient ou définit les coordonnées du coin supérieur gauche de cette structure RectangleF. |
| [Right](../../aspose.drawing/rectanglef/right/) { get; } | Obtient la coordonnée x qui est la somme de X et de Width de cette structure RectangleF. |
| [Size](../../aspose.drawing/rectanglef/size/) { get; set; } | Obtient ou définit la taille de ce RectangleF. |
| [Top](../../aspose.drawing/rectanglef/top/) { get; } | Obtient la coordonnée y du bord supérieur de cette structure RectangleF. |
| [Width](../../aspose.drawing/rectanglef/width/) { get; set; } | Obtient ou définit la largeur de cette structure RectangleF. |
| [X](../../aspose.drawing/rectanglef/x/) { get; set; } | Obtient ou définit la coordonnée x du coin supérieur gauche de cette structure RectangleF. |
| [Y](../../aspose.drawing/rectanglef/y/) { get; set; } | Obtient ou définit la coordonnée x du coin supérieur gauche de cette structure RectangleF. |

## Méthodes

| Nom | Description |
| --- | --- |
| static [FromLTRB](../../aspose.drawing/rectanglef/fromltrb/)(float, float, float, float) | Crée une structure RectangleF avec le coin supérieur gauche et le coin inférieur droit aux emplacements spécifiés. |
| static [Inflate](../../aspose.drawing/rectanglef/inflate/)(RectangleF, float, float) | Crée et renvoie une copie gonflée de la structure RectangleF spécifiée. La copie est gonflée du montant spécifié. Le rectangle original reste inchangé. |
| static [Intersect](../../aspose.drawing/rectanglef/intersect/)(RectangleF, RectangleF) | Renvoie une structure RectangleF qui représente l'intersection de deux rectangles. S'il n'y a pas d'intersection, un RectangleF vide est renvoyé. |
| static [Union](../../aspose.drawing/rectanglef/union/)(RectangleF, RectangleF) | Crée le plus petit rectangle possible qui peut contenir les deux rectangles formant une union. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains)(PointF) | Détermine si le point spécifié est contenu dans cette structure RectangleF. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains_1)(RectangleF) | Détermine si la région rectangulaire représentée par *rect* est entièrement contenue dans cette structure RectangleF. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains_2)(float, float) | Détermine si le point spécifié est contenu dans cette structure RectangleF. |
| override [Equals](../../aspose.drawing/rectanglef/equals/#equals_1)(object) | Détermine si l'objet spécifié est égal à cette instance. |
| [Equals](../../aspose.drawing/rectanglef/equals/#equals)(RectangleF) | Teste si une autre structure `RectangleF` a le même emplacement et la même taille que cette structure `RectangleF`. |
| override [GetHashCode](../../aspose.drawing/rectanglef/gethashcode/)() | Renvoie un code de hachage pour cette instance. |
| [Inflate](../../aspose.drawing/rectanglef/inflate/#inflate)(SizeF) | Gonfle ce RectangleF du montant spécifié. |
| [Inflate](../../aspose.drawing/rectanglef/inflate/#inflate_1)(float, float) | Gonfle cette structure RectangleF du montant spécifié. |
| [Intersect](../../aspose.drawing/rectanglef/intersect/)(RectangleF) | Remplace cette structure RectangleF par l'intersection d'elle-même et de la structure RectangleF spécifiée. |
| [IntersectsWith](../../aspose.drawing/rectanglef/intersectswith/)(RectangleF) | Détermine si ce rectangle intersecte *rect*. |
| [Offset](../../aspose.drawing/rectanglef/offset/#offset)(PointF) | Ajuste l'emplacement de ce rectangle du montant spécifié. |
| [Offset](../../aspose.drawing/rectanglef/offset/#offset_1)(float, float) | Ajuste l'emplacement de ce rectangle du montant spécifié. |
| override [ToString](../../aspose.drawing/rectanglef/tostring/)() | Convertit les attributs de ce [`Rectangle`](../rectangle/) en une chaîne lisible par l'homme. |
| [operator ==](../../aspose.drawing/rectanglef/op_equality/) | Teste si deux structures RectangleF ont la même position et la même taille. |
| [implicit operator](../../aspose.drawing/rectanglef/op_implicit/) | Convertit la structure Rectangle spécifiée en une structure RectangleF. |
| [operator !=](../../aspose.drawing/rectanglef/op_inequality/) | Teste si deux structures RectangleF diffèrent de position ou de taille. |

## Champs

| Nom | Description |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectanglef/empty/) | Représente une instance de la classe RectangleF dont les membres ne sont pas initialisés. |

### Voir aussi

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


