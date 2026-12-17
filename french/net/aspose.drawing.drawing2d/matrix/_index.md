---
title: "Class Matrix"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Classe Aspose.Drawing.Drawing2D.Matrix. Encapsule une matrice affine 3x3 qui représente une transformation géométrique. Cette classe ne peut pas être héritée."
type: docs
weight: 330
url: /fr/net/aspose.drawing.drawing2d/matrix/
---
## Matrix class

Encapsule une matrice affine 3 × 3 qui représente une transformation géométrique. Cette classe ne peut pas être héritée.

```csharp
public sealed class Matrix : IDisposable
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [Matrix](matrix/#constructor)() | Initialise une nouvelle instance de la classe Matrix en tant que matrice identité. |
| [Matrix](matrix/#constructor_1)(Rectangle, Point[]) | Initialise une nouvelle instance de la classe `Matrix` à la transformation géométrique définie par le rectangle spécifié et le tableau de points. |
| [Matrix](matrix/#constructor_2)(RectangleF, PointF[]) | Initialise une nouvelle instance de la classe `Matrix` à la transformation géométrique définie par le rectangle spécifié et le tableau de points. |
| [Matrix](matrix/#constructor_3)(float, float, float, float, float, float) | Initialise une nouvelle instance de la classe Matrix avec les éléments spécifiés. |

## Propriétés

| Nom | Description |
| --- | --- |
| [Elements](../../aspose.drawing.drawing2d/matrix/elements/) { get; } | Obtient un tableau de valeurs à virgule flottante qui représente les éléments de cette Matrix. |
| [IsIdentity](../../aspose.drawing.drawing2d/matrix/isidentity/) { get; } | Obtient une valeur indiquant si cette Matrix est la matrice identité. |
| [IsInvertible](../../aspose.drawing.drawing2d/matrix/isinvertible/) { get; } | Obtient une valeur indiquant si cette Matrix est inversible. |
| [OffsetX](../../aspose.drawing.drawing2d/matrix/offsetx/) { get; } | Obtient la valeur de translation x (la valeur dx, ou l'élément de la troisième ligne et première colonne) de cette Matrix. |
| [OffsetY](../../aspose.drawing.drawing2d/matrix/offsety/) { get; } | Obtient la valeur de translation y (la valeur `dy`, ou l'élément de la troisième ligne et deuxième colonne) de cette Matrix. |

## Méthodes

| Nom | Description |
| --- | --- |
| [Clone](../../aspose.drawing.drawing2d/matrix/clone/)() | Crée une copie exacte de cette Matrix. |
| [Dispose](../../aspose.drawing.drawing2d/matrix/dispose/)() | Libère toutes les ressources utilisées par cette Matrix. |
| [Invert](../../aspose.drawing.drawing2d/matrix/invert/)() | Inverse cette Matrix, si elle est inversible. |
| [Multiply](../../aspose.drawing.drawing2d/matrix/multiply/#multiply)(Matrix) | Multiplie cette Matrix par la matrice spécifiée dans le paramètre *matrix*, en préfixant la Matrix spécifiée. |
| [Multiply](../../aspose.drawing.drawing2d/matrix/multiply/#multiply_1)(Matrix, MatrixOrder) | Multiplie cette Matrix par la matrice spécifiée dans le paramètre *matrix*, et dans l'ordre spécifié dans le paramètre *order*. |
| [Reset](../../aspose.drawing.drawing2d/matrix/reset/)() | Réinitialise cette Matrix pour qu'elle contienne les éléments de la matrice identité. |
| [Rotate](../../aspose.drawing.drawing2d/matrix/rotate/#rotate)(float) | Préfixe à cette Matrix une rotation horaire, autour de l'origine et selon l'angle spécifié. |
| [Rotate](../../aspose.drawing.drawing2d/matrix/rotate/#rotate_1)(float, MatrixOrder) | Applique une rotation horaire d'une valeur spécifiée dans le paramètre angle, autour de l'origine (coordonnées x et y nulles) pour cette Matrix. |
| [RotateAt](../../aspose.drawing.drawing2d/matrix/rotateat/#rotateat)(float, PointF) | Applique une rotation horaire à cette Matrix autour du point spécifié dans le paramètre point, en préfixant la rotation. |
| [RotateAt](../../aspose.drawing.drawing2d/matrix/rotateat/#rotateat_1)(float, PointF, MatrixOrder) | Applique une rotation horaire autour du point spécifié à cette Matrix dans l'ordre spécifié. |
| [Scale](../../aspose.drawing.drawing2d/matrix/scale/#scale)(float, float) | Applique le vecteur d'échelle spécifié à cette Matrix en préfixant le vecteur d'échelle. |
| [Scale](../../aspose.drawing.drawing2d/matrix/scale/#scale_1)(float, float, MatrixOrder) | Applique le vecteur d'échelle spécifié (scaleX et scaleY) à cette Matrix en utilisant l'ordre spécifié. |
| [Shear](../../aspose.drawing.drawing2d/matrix/shear/#shear)(float, float) | Applique le vecteur de cisaillement spécifié à cette Matrix en préfixant la transformation de cisaillement. |
| [Shear](../../aspose.drawing.drawing2d/matrix/shear/#shear_1)(float, float, MatrixOrder) | Applique le vecteur de cisaillement spécifié à cette Matrix dans l'ordre spécifié. |
| [TransformPoints](../../aspose.drawing.drawing2d/matrix/transformpoints/#transformpoints)(PointF[]) | Applique la transformation géométrique représentée par cette Matrix à un tableau de points spécifié. |
| [TransformPoints](../../aspose.drawing.drawing2d/matrix/transformpoints/#transformpoints_1)(Point[]) | Applique la transformation géométrique représentée par cette Matrix à un tableau de points spécifié. |
| [TransformVectors](../../aspose.drawing.drawing2d/matrix/transformvectors/)(PointF[]) | Multiplie chaque vecteur d'un tableau par la matrice. Les éléments de translation de cette matrice (troisième ligne) sont ignorés. |
| [Translate](../../aspose.drawing.drawing2d/matrix/translate/#translate)(float, float) | Applique le vecteur de translation spécifié (offsetX et offsetY) à cette matrice en préfixant le vecteur de translation. |
| [Translate](../../aspose.drawing.drawing2d/matrix/translate/#translate_1)(float, float, MatrixOrder) | Applique le vecteur de translation spécifié à cette matrice dans l'ordre spécifié. |

### Voir aussi

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


