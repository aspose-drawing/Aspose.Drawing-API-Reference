---
title: "Class Matrix"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Aspose.Drawing.Drawing2D.Matrix class. Inkapslar en 3×3 affinkommatris som representerar en geometrisk transformation. Klassen kan inte ärvas."
type: docs
weight: 330
url: /sv/net/aspose.drawing.drawing2d/matrix/
---
## Matrix class

Inkapslar en 3×3 affinkmatris som representerar en geometrisk transformation. Denna klass kan inte ärvas.

```csharp
public sealed class Matrix : IDisposable
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [Matrix](matrix/#constructor)() | Initierar en ny instans av Matrix-klassen som identitetsmatris. |
| [Matrix](matrix/#constructor_1)(Rectangle, Point[]) | Initierar en ny instans av `Matrix`-klassen till den geometriska transformation som definieras av den angivna rektangeln och punktarrayen. |
| [Matrix](matrix/#constructor_2)(RectangleF, PointF[]) | Initierar en ny instans av `Matrix`-klassen till den geometriska transformation som definieras av den angivna rektangeln och punktarrayen. |
| [Matrix](matrix/#constructor_3)(float, float, float, float, float, float) | Initierar en ny instans av Matrix-klassen med de angivna elementen. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Elements](../../aspose.drawing.drawing2d/matrix/elements/) { get; } | Hämtar en array av flyttal som representerar elementen i denna Matrix. |
| [IsIdentity](../../aspose.drawing.drawing2d/matrix/isidentity/) { get; } | Hämtar ett värde som indikerar om denna Matrix är identitetsmatrisen. |
| [IsInvertible](../../aspose.drawing.drawing2d/matrix/isinvertible/) { get; } | Hämtar ett värde som indikerar om denna Matrix är inverterbar. |
| [OffsetX](../../aspose.drawing.drawing2d/matrix/offsetx/) { get; } | Hämtar x‑översättningsvärdet (dx‑värdet, eller elementet i den tredje raden och första kolumnen) för denna Matrix. |
| [OffsetY](../../aspose.drawing.drawing2d/matrix/offsety/) { get; } | Hämtar y‑översättningsvärdet ( `dy`‑värdet, eller elementet i den tredje raden och andra kolumnen) för denna Matrix. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Clone](../../aspose.drawing.drawing2d/matrix/clone/)() | Skapar en exakt kopia av denna Matrix. |
| [Dispose](../../aspose.drawing.drawing2d/matrix/dispose/)() | Frigör alla resurser som används av denna Matrix. |
| [Invert](../../aspose.drawing.drawing2d/matrix/invert/)() | Inverterar denna Matrix, om den är inverterbar. |
| [Multiply](../../aspose.drawing.drawing2d/matrix/multiply/#multiply)(Matrix) | Multiplicerar denna Matrix med matrisen som anges i *matrix*-parametern genom att föregå den angivna Matrix. |
| [Multiply](../../aspose.drawing.drawing2d/matrix/multiply/#multiply_1)(Matrix, MatrixOrder) | Multiplicerar denna Matrix med matrisen som anges i *matrix*-parametern, och i den ordning som anges i *order*-parametern. |
| [Reset](../../aspose.drawing.drawing2d/matrix/reset/)() | Återställer denna Matrix så att den har elementen i identitetsmatrisen. |
| [Rotate](../../aspose.drawing.drawing2d/matrix/rotate/#rotate)(float) | Föregår denna Matrix med en medurs rotation kring origo och med den angivna vinkeln. |
| [Rotate](../../aspose.drawing.drawing2d/matrix/rotate/#rotate_1)(float, MatrixOrder) | Tillämpar en medurs rotation i den mängd som anges i vinkelparametern, kring origo (noll x- och y-koordinater) för denna Matrix. |
| [RotateAt](../../aspose.drawing.drawing2d/matrix/rotateat/#rotateat)(float, PointF) | Tillämpar en medurs rotation på denna Matrix runt den punkt som anges i punkt‑parametern, och genom att föregå med rotationen. |
| [RotateAt](../../aspose.drawing.drawing2d/matrix/rotateat/#rotateat_1)(float, PointF, MatrixOrder) | Tillämpar en medurs rotation kring den angivna punkten på denna Matrix i den angivna ordningen. |
| [Scale](../../aspose.drawing.drawing2d/matrix/scale/#scale)(float, float) | Tillämpar den angivna skalningsvektorn på denna Matrix genom att föregå med skalningsvektorn. |
| [Scale](../../aspose.drawing.drawing2d/matrix/scale/#scale_1)(float, float, MatrixOrder) | Tillämpar den angivna skalningsvektorn (scaleX och scaleY) på denna Matrix med den angivna ordningen. |
| [Shear](../../aspose.drawing.drawing2d/matrix/shear/#shear)(float, float) | Tillämpar den angivna skevningsvektorn på denna Matrix genom att föregå med skevningstransformationen. |
| [Shear](../../aspose.drawing.drawing2d/matrix/shear/#shear_1)(float, float, MatrixOrder) | Tillämpar den angivna skevningsvektorn på denna Matrix i den angivna ordningen. |
| [TransformPoints](../../aspose.drawing.drawing2d/matrix/transformpoints/#transformpoints)(PointF[]) | Tillämpar den geometriska transformation som representeras av denna Matrix på en angiven punktarray. |
| [TransformPoints](../../aspose.drawing.drawing2d/matrix/transformpoints/#transformpoints_1)(Point[]) | Tillämpar den geometriska transformation som representeras av denna Matrix på en angiven punktarray. |
| [TransformVectors](../../aspose.drawing.drawing2d/matrix/transformvectors/)(PointF[]) | Multiplicerar varje vektor i en array med matrisen. Översättningselementen i denna matris (tredje raden) ignoreras. |
| [Translate](../../aspose.drawing.drawing2d/matrix/translate/#translate)(float, float) | Tillämpar den angivna translationsvektorn (offsetX och offsetY) på denna Matrix genom att föregå med translationsvektorn. |
| [Translate](../../aspose.drawing.drawing2d/matrix/translate/#translate_1)(float, float, MatrixOrder) | Tillämpar den angivna translationsvektorn på denna Matrix i den angivna ordningen. |

### Se även

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


