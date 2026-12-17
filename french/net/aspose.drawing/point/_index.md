---
title: "Structure Point"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Structure Aspose.Drawing.Point. Représente une paire ordonnée d'entiers x et y qui définit un point dans un plan bidimensionnel."
type: docs
weight: 900
url: /fr/net/aspose.drawing/point/
---
## Point structure

Représente une paire ordonnée d'entiers x et y qui définit un point dans un plan bidimensionnel.

```csharp
public struct Point : IEquatable<Point>
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [Point](point/#constructor_1)(int) | Initialise une nouvelle instance de la structure `Point` en utilisant des coordonnées spécifiées par une valeur entière. |
| [Point](point/#constructor)(Size) | Initialise une nouvelle instance de la structure `Point` à partir d'un [`Size`](../size/). |
| [Point](point/#constructor_2)(int, int) | Initialise une nouvelle instance de la structure `Point` avec les coordonnées spécifiées. |

## Propriétés

| Nom | Description |
| --- | --- |
| [IsEmpty](../../aspose.drawing/point/isempty/) { get; } | Obtient une valeur indiquant si ce Point est vide. |
| [X](../../aspose.drawing/point/x/) { get; set; } | Obtient ou définit la coordonnée x de ce Point. |
| [Y](../../aspose.drawing/point/y/) { get; set; } | Obtient ou définit la coordonnée y de ce Point. |

## Méthodes

| Nom | Description |
| --- | --- |
| static [Add](../../aspose.drawing/point/add/)(Point, Size) | Ajoute le Size spécifié au Point spécifié. |
| static [Ceiling](../../aspose.drawing/point/ceiling/)(PointF) | Convertit un [`PointF`](../pointf/) en `Point` en effectuant une opération d'arrondi supérieur sur toutes les coordonnées. |
| static [Round](../../aspose.drawing/point/round/)(PointF) | Convertit le PointF spécifié en objet Point en arrondissant les valeurs du Point à l'entier le plus proche. |
| static [Subtract](../../aspose.drawing/point/subtract/)(Point, Size) | Déplace un `Point` en appliquant le négatif d'un [`Size`](../size/) donné. |
| static [Truncate](../../aspose.drawing/point/truncate/)(PointF) | Convertit un PointF en Point en effectuant une opération de troncature sur toutes les coordonnées. |
| override [Equals](../../aspose.drawing/point/equals/#equals_1)(object) | Spécifie si ce Point contient les mêmes coordonnées que l'objet spécifié. |
| [Equals](../../aspose.drawing/point/equals/#equals)(Point) | Teste si une autre structure `Point` a le même emplacement que cette structure `Point`. |
| override [GetHashCode](../../aspose.drawing/point/gethashcode/)() | Renvoie un code de hachage pour ce Point. |
| [Offset](../../aspose.drawing/point/offset/#offset)(Point) | Déplace ce Point selon le Point spécifié. |
| [Offset](../../aspose.drawing/point/offset/#offset_1)(int, int) | Déplace ce Point selon la quantité spécifiée. |
| override [ToString](../../aspose.drawing/point/tostring/)() | Convertit les attributs de ce `Point` en une chaîne lisible par l'homme. |
| [operator +](../../aspose.drawing/point/op_addition/) | Déplace un `Point` d'une [`Size`](../size/) donnée. |
| [operator ==](../../aspose.drawing/point/op_equality/) | Compare deux objets Point. Le résultat indique si les valeurs des propriétés X et Y des deux objets Point sont égales. |
| [explicit operator](../../aspose.drawing/point/op_explicit/) | Crée une [`Size`](../size/) avec les coordonnées du `Point` spécifié. |
| [implicit operator](../../aspose.drawing/point/op_implicit/) | Convertit la structure Point spécifiée en une structure PointF. |
| [operator !=](../../aspose.drawing/point/op_inequality/) | Compare deux objets Point. Le résultat indique si les valeurs des propriétés X ou Y des deux objets Point sont différentes. |
| [operator -](../../aspose.drawing/point/op_subtraction/) | Déplace un `Point` en appliquant le négatif d'un [`Size`](../size/) donné. |

## Champs

| Nom | Description |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/point/empty/) | Représente un Point dont les valeurs X et Y sont réglées à zéro. |

### Voir aussi

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


