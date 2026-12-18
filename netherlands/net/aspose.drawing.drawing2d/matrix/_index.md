---
title: "Klasse Matrix"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Aspose.Drawing.Drawing2D.Matrix class. Omvat een 3bij3 affine matrix die een geometrische transformatie vertegenwoordigt. Deze klasse kan niet worden geërfd"
type: docs
weight: 330
url: /nl/net/aspose.drawing.drawing2d/matrix/
---
## Matrix class

Omvat een 3x3 affine matrix die een geometrische transformatie vertegenwoordigt. Deze klasse kan niet worden geërfd.

```csharp
public sealed class Matrix : IDisposable
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Matrix](matrix/#constructor)() | Initialiseert een nieuw exemplaar van de Matrix-klasse als de identiteitsmatrix. |
| [Matrix](matrix/#constructor_1)(Rectangle, Point[]) | Initialiseert een nieuw exemplaar van de `Matrix`-klasse naar de geometrische transformatie gedefinieerd door het opgegeven rechthoek en de reeks punten. |
| [Matrix](matrix/#constructor_2)(RectangleF, PointF[]) | Initialiseert een nieuw exemplaar van de `Matrix`-klasse naar de geometrische transformatie gedefinieerd door het opgegeven rechthoek en de reeks punten. |
| [Matrix](matrix/#constructor_3)(float, float, float, float, float, float) | Initialiseert een nieuw exemplaar van de Matrix-klasse met de opgegeven elementen. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Elements](../../aspose.drawing.drawing2d/matrix/elements/) { get; } | Haalt een array van floating-point waarden op die de elementen van deze Matrix vertegenwoordigen. |
| [IsIdentity](../../aspose.drawing.drawing2d/matrix/isidentity/) { get; } | Haalt een waarde op die aangeeft of deze Matrix de identiteitsmatrix is. |
| [IsInvertible](../../aspose.drawing.drawing2d/matrix/isinvertible/) { get; } | Haalt een waarde op die aangeeft of deze Matrix inverteerbaar is. |
| [OffsetX](../../aspose.drawing.drawing2d/matrix/offsetx/) { get; } | Haalt de x-translatiewaarde op (de dx-waarde, of het element in de derde rij en eerste kolom) van deze Matrix. |
| [OffsetY](../../aspose.drawing.drawing2d/matrix/offsety/) { get; } | Haalt de y-translatiewaarde op (de `dy`-waarde, of het element in de derde rij en tweede kolom) van deze Matrix. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [Clone](../../aspose.drawing.drawing2d/matrix/clone/)() | Maakt een exacte kopie van deze Matrix. |
| [Dispose](../../aspose.drawing.drawing2d/matrix/dispose/)() | Geeft alle bronnen vrij die door deze Matrix worden gebruikt. |
| [Invert](../../aspose.drawing.drawing2d/matrix/invert/)() | Keert deze Matrix om, indien deze omkeerbaar is. |
| [Multiply](../../aspose.drawing.drawing2d/matrix/multiply/#multiply)(Matrix) | Vermenigvuldigt deze Matrix met de matrix die is opgegeven in de *matrix*-parameter, door de opgegeven Matrix voor te voegen. |
| [Multiply](../../aspose.drawing.drawing2d/matrix/multiply/#multiply_1)(Matrix, MatrixOrder) | Vermenigvuldigt deze Matrix met de matrix die is opgegeven in de *matrix*-parameter, en in de volgorde die is opgegeven in de *order*-parameter. |
| [Reset](../../aspose.drawing.drawing2d/matrix/reset/)() | Reset deze Matrix zodat deze de elementen van de identiteitsmatrix bevat. |
| [Rotate](../../aspose.drawing.drawing2d/matrix/rotate/#rotate)(float) | Voeg aan deze Matrix een met de klok mee rotatie toe, rond de oorsprong en met de opgegeven hoek. |
| [Rotate](../../aspose.drawing.drawing2d/matrix/rotate/#rotate_1)(float, MatrixOrder) | Past een met de klok mee rotatie toe van een hoeveelheid die is opgegeven in de hoekparameter, rond de oorsprong (nul x- en y-coördinaten) voor deze Matrix. |
| [RotateAt](../../aspose.drawing.drawing2d/matrix/rotateat/#rotateat)(float, PointF) | Past een klokwijzerrotatie toe op deze Matrix rond het punt dat is opgegeven in de point parameter, en door de rotatie voor te voegen. |
| [RotateAt](../../aspose.drawing.drawing2d/matrix/rotateat/#rotateat_1)(float, PointF, MatrixOrder) | Past een klokwijzerrotatie rond het opgegeven punt toe op deze Matrix in de opgegeven volgorde. |
| [Scale](../../aspose.drawing.drawing2d/matrix/scale/#scale)(float, float) | Past de opgegeven schaalvector toe op deze Matrix door de schaalvector voor te voegen. |
| [Scale](../../aspose.drawing.drawing2d/matrix/scale/#scale_1)(float, float, MatrixOrder) | Past de opgegeven schaalvector (scaleX en scaleY) toe op deze Matrix met gebruik van de opgegeven volgorde. |
| [Shear](../../aspose.drawing.drawing2d/matrix/shear/#shear)(float, float) | Past de opgegeven schuifvector toe op deze Matrix door de schuiftransformatie voor te voegen. |
| [Shear](../../aspose.drawing.drawing2d/matrix/shear/#shear_1)(float, float, MatrixOrder) | Past de opgegeven schuifvector toe op deze Matrix in de opgegeven volgorde. |
| [TransformPoints](../../aspose.drawing.drawing2d/matrix/transformpoints/#transformpoints)(PointF[]) | Past de geometrische transformatie die door deze Matrix wordt vertegenwoordigd toe op een opgegeven reeks punten. |
| [TransformPoints](../../aspose.drawing.drawing2d/matrix/transformpoints/#transformpoints_1)(Point[]) | Past de geometrische transformatie die door deze Matrix wordt vertegenwoordigd toe op een opgegeven reeks punten. |
| [TransformVectors](../../aspose.drawing.drawing2d/matrix/transformvectors/)(PointF[]) | Vermenigvuldigt elke vector in een array met de matrix. De translatie-elementen van deze matrix (derde rij) worden genegeerd. |
| [Translate](../../aspose.drawing.drawing2d/matrix/translate/#translate)(float, float) | Past de opgegeven translatievector (offsetX en offsetY) toe op deze Matrix door de translatievector voor te voegen. |
| [Translate](../../aspose.drawing.drawing2d/matrix/translate/#translate_1)(float, float, MatrixOrder) | Past de opgegeven translatievector toe op deze Matrix in de opgegeven volgorde. |

### Zie ook

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


