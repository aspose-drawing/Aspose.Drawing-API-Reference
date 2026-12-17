---
title: "Class Matrix"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Aspose.Drawing.Drawing2D.Matrix class. Kapselt eine 3x3 affine Matrix, die eine geometrische Transformation darstellt. Diese Klasse kann nicht abgeleitet werden."
type: docs
weight: 330
url: /de/net/aspose.drawing.drawing2d/matrix/
---
## Matrix class

Kapselt eine 3‑mal‑3 affine Matrix, die eine geometrische Transformation darstellt. Diese Klasse kann nicht abgeleitet werden.

```csharp
public sealed class Matrix : IDisposable
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [Matrix](matrix/#constructor)() | Initialisiert eine neue Instanz der Matrix-Klasse als Einheitsmatrix. |
| [Matrix](matrix/#constructor_1)(Rectangle, Point[]) | Initialisiert eine neue Instanz der `Matrix`-Klasse mit der geometrischen Transformation, die durch das angegebene Rechteck und das Punktarray definiert ist. |
| [Matrix](matrix/#constructor_2)(RectangleF, PointF[]) | Initialisiert eine neue Instanz der `Matrix`-Klasse mit der geometrischen Transformation, die durch das angegebene Rechteck und das Punktarray definiert ist. |
| [Matrix](matrix/#constructor_3)(float, float, float, float, float, float) | Initialisiert eine neue Instanz der Matrix-Klasse mit den angegebenen Elementen. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Elements](../../aspose.drawing.drawing2d/matrix/elements/) { get; } | Gibt ein Array von Fließkommawerten zurück, das die Elemente dieser Matrix darstellt. |
| [IsIdentity](../../aspose.drawing.drawing2d/matrix/isidentity/) { get; } | Gibt einen Wert zurück, der angibt, ob diese Matrix die Einheitsmatrix ist. |
| [IsInvertible](../../aspose.drawing.drawing2d/matrix/isinvertible/) { get; } | Gibt einen Wert zurück, der angibt, ob diese Matrix invertierbar ist. |
| [OffsetX](../../aspose.drawing.drawing2d/matrix/offsetx/) { get; } | Gibt den x-Translationswert (den dx-Wert oder das Element in der dritten Zeile und ersten Spalte) dieser Matrix zurück. |
| [OffsetY](../../aspose.drawing.drawing2d/matrix/offsety/) { get; } | Gibt den y-Translationswert (den `dy`-Wert oder das Element in der dritten Zeile und zweiten Spalte) dieser Matrix zurück. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [Clone](../../aspose.drawing.drawing2d/matrix/clone/)() | Erstellt eine exakte Kopie dieser Matrix. |
| [Dispose](../../aspose.drawing.drawing2d/matrix/dispose/)() | Gibt alle von dieser Matrix verwendeten Ressourcen frei. |
| [Invert](../../aspose.drawing.drawing2d/matrix/invert/)() | Invertiert diese Matrix, falls sie invertierbar ist. |
| [Multiply](../../aspose.drawing.drawing2d/matrix/multiply/#multiply)(Matrix) | Multipliziert diese Matrix mit der im *matrix*-Parameter angegebenen Matrix, indem die angegebene Matrix vorangestellt wird. |
| [Multiply](../../aspose.drawing.drawing2d/matrix/multiply/#multiply_1)(Matrix, MatrixOrder) | Multipliziert diese Matrix mit der im *matrix*-Parameter angegebenen Matrix und in der im *order*-Parameter angegebenen Reihenfolge. |
| [Reset](../../aspose.drawing.drawing2d/matrix/reset/)() | Setzt diese Matrix zurück, sodass sie die Elemente der Einheitsmatrix enthält. |
| [Rotate](../../aspose.drawing.drawing2d/matrix/rotate/#rotate)(float) | Stellt dieser Matrix eine Drehung im Uhrzeigersinn um den Ursprung und um den angegebenen Winkel voran. |
| [Rotate](../../aspose.drawing.drawing2d/matrix/rotate/#rotate_1)(float, MatrixOrder) | Wendet eine Drehung im Uhrzeigersinn in der im Winkel-Parameter angegebenen Menge um den Ursprung (null x- und y-Koordinaten) für diese Matrix an. |
| [RotateAt](../../aspose.drawing.drawing2d/matrix/rotateat/#rotateat)(float, PointF) | Wendet eine Drehung im Uhrzeigersinn um den im point-Parameter angegebenen Punkt auf diese Matrix an und stellt die Drehung voran. |
| [RotateAt](../../aspose.drawing.drawing2d/matrix/rotateat/#rotateat_1)(float, PointF, MatrixOrder) | Wendet eine Drehung im Uhrzeigersinn um den angegebenen Punkt auf diese Matrix in der angegebenen Reihenfolge an. |
| [Scale](../../aspose.drawing.drawing2d/matrix/scale/#scale)(float, float) | Wendet den angegebenen Skalierungsvektor auf diese Matrix an, indem der Skalierungsvektor vorangestellt wird. |
| [Scale](../../aspose.drawing.drawing2d/matrix/scale/#scale_1)(float, float, MatrixOrder) | Wendet den angegebenen Skalierungsvektor (scaleX und scaleY) auf diese Matrix unter Verwendung der angegebenen Reihenfolge an. |
| [Shear](../../aspose.drawing.drawing2d/matrix/shear/#shear)(float, float) | Wendet den angegebenen Scherungsvektor auf diese Matrix an, indem die Scherungstransformation vorangestellt wird. |
| [Shear](../../aspose.drawing.drawing2d/matrix/shear/#shear_1)(float, float, MatrixOrder) | Wendet den angegebenen Scherungsvektor auf diese Matrix in der angegebenen Reihenfolge an. |
| [TransformPoints](../../aspose.drawing.drawing2d/matrix/transformpoints/#transformpoints)(PointF[]) | Wendet die von dieser Matrix dargestellte geometrische Transformation auf ein angegebenes Array von Punkten an. |
| [TransformPoints](../../aspose.drawing.drawing2d/matrix/transformpoints/#transformpoints_1)(Point[]) | Wendet die von dieser Matrix dargestellte geometrische Transformation auf ein angegebenes Array von Punkten an. |
| [TransformVectors](../../aspose.drawing.drawing2d/matrix/transformvectors/)(PointF[]) | Multipliziert jeden Vektor in einem Array mit der Matrix. Die Translationskomponenten dieser Matrix (dritte Zeile) werden ignoriert. |
| [Translate](../../aspose.drawing.drawing2d/matrix/translate/#translate)(float, float) | Wendet den angegebenen Translationsvektor (offsetX und offsetY) auf diese Matrix an, indem der Translationsvektor vorangestellt wird. |
| [Translate](../../aspose.drawing.drawing2d/matrix/translate/#translate_1)(float, float, MatrixOrder) | Wendet den angegebenen Translationsvektor auf diese Matrix in der angegebenen Reihenfolge an. |

### Siehe auch

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


