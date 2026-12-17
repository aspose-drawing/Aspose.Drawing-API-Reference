---
title: "Structure Size"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Structure Aspose.Drawing.Size. Stocke une paire ordonnée d'entiers représentant généralement la largeur et la hauteur d'un rectangle"
type: docs
weight: 1040
url: /fr/net/aspose.drawing/size/
---
## Size structure

Stocke une paire ordonnée d'entiers, généralement la largeur et la hauteur d'un rectangle.

```csharp
public struct Size : IEquatable<Size>
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [Size](size/#constructor)(Point) | Initialise une nouvelle instance de la structure `Size` à partir du Point spécifié. |
| [Size](size/#constructor_1)(int, int) | Initialise une nouvelle instance de la structure `Size` à partir des dimensions spécifiées. |

## Propriétés

| Nom | Description |
| --- | --- |
| [Height](../../aspose.drawing/size/height/) { get; set; } | Obtient ou définit le composant vertical de ce Size. |
| [IsEmpty](../../aspose.drawing/size/isempty/) { get; } | Obtient une valeur indiquant si ce Size a une largeur et une hauteur de 0. |
| [Width](../../aspose.drawing/size/width/) { get; set; } | Obtient ou définit le composant horizontal de ce Size. |

## Méthodes

| Nom | Description |
| --- | --- |
| static [Add](../../aspose.drawing/size/add/)(Size, Size) | Ajoute la largeur et la hauteur d'une structure Size à la largeur et la hauteur d'une autre structure Size. |
| static [Ceiling](../../aspose.drawing/size/ceiling/)(SizeF) | Convertit la structure SizeF spécifiée en une structure Size en arrondissant les valeurs de la structure Size à l'entier supérieur suivant. |
| static [Round](../../aspose.drawing/size/round/)(SizeF) | Convertit la structure SizeF spécifiée en une structure Size en arrondissant les valeurs de la structure SizeF à l'entier le plus proche. |
| static [Subtract](../../aspose.drawing/size/subtract/)(Size, Size) | Soustrait la largeur et la hauteur d'une structure Size de la largeur et de la hauteur d'une autre structure Size. |
| static [Truncate](../../aspose.drawing/size/truncate/)(SizeF) | Convertit la structure SizeF spécifiée en une structure Size en tronquant les valeurs de la structure SizeF à l'entier inférieur suivant. |
| override [Equals](../../aspose.drawing/size/equals/#equals_1)(object) | Teste pour voir si l'objet spécifié est un Size ayant les mêmes dimensions que ce Size. |
| [Equals](../../aspose.drawing/size/equals/#equals)(Size) | Teste si une autre structure `Size` a la même taille que cette structure `Size`. |
| override [GetHashCode](../../aspose.drawing/size/gethashcode/)() | Renvoie un code de hachage pour cette structure Size. |
| override [ToString](../../aspose.drawing/size/tostring/)() | Convertit les attributs de ce `Size` en une chaîne lisible par l'homme. |
| [operator +](../../aspose.drawing/size/op_addition/) | Ajoute la largeur et la hauteur d'une structure Size à la largeur et la hauteur d'une autre structure Size. |
| [operator /](../../aspose.drawing/size/op_division/#op_division) | Divise `Size` par un Int32 produisant `Size`. (2 opérateurs) |
| [operator ==](../../aspose.drawing/size/op_equality/) | Teste si deux structures Size sont égales. |
| [explicit operator](../../aspose.drawing/size/op_explicit/) | Convertit le Size spécifié en un Point. |
| [implicit operator](../../aspose.drawing/size/op_implicit/) | Convertit le Size spécifié en un SizeF. |
| [operator !=](../../aspose.drawing/size/op_inequality/) | Teste si deux structures Size sont différentes. |
| [operator *](../../aspose.drawing/size/op_multiply/#op_multiply_1) | Multiplie un `Size` par un Int32 produisant `Size`. (4 opérateurs) |
| [operator -](../../aspose.drawing/size/op_subtraction/) | Soustrait la largeur et la hauteur d'une structure Size de la largeur et de la hauteur d'une autre structure Size. |

## Champs

| Nom | Description |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/size/empty/) | Obtient une structure Size dont la hauteur et la largeur sont égales à 0. |

### Voir aussi

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


