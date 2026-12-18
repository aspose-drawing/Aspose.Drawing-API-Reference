---
title: "Klass PathGradientBrush"
second_title: "Aspose.Drawing för .NET API-referens"
description: "System.Drawing.Drawing2D.PathGradientBrush klass. Inkapslar ett Brush‑objekt som fyller insidan av ett GraphicsPath‑objekt med en gradient. Denna klass kan inte ärvas"
type: docs
weight: 390
url: /sv/net/system.drawing.drawing2d/pathgradientbrush/
---
## PathGradientBrush class

Inkapslar ett Brush‑objekt som fyller insidan av ett GraphicsPath‑objekt med en gradient. Klassen kan inte ärvas.

```csharp
public sealed class PathGradientBrush : Brush
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [PathGradientBrush](pathgradientbrush/#constructor)(GraphicsPath) | Initierar en ny instans av klassen `PathGradientBrush` med den angivna vägen. |
| [PathGradientBrush](pathgradientbrush/#constructor_1)(PointF[]) | Initierar en ny instans av klassen `PathGradientBrush` med de angivna punkterna. |
| [PathGradientBrush](pathgradientbrush/#constructor_3)(Point[]) | Initierar en ny instans av klassen `PathGradientBrush` med de angivna punkterna. |
| [PathGradientBrush](pathgradientbrush/#constructor_2)(PointF[], WrapMode) | Initialiserar en ny instans av klassen `PathGradientBrush` med de angivna punkterna och omslagsläget. |
| [PathGradientBrush](pathgradientbrush/#constructor_4)(Point[], WrapMode) | Initialiserar en ny instans av klassen `PathGradientBrush` med de angivna punkterna och omslagsläget. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Blend](../../system.drawing.drawing2d/pathgradientbrush/blend/) { get; set; } | Hämtar eller anger en Blend som specificerar positioner och faktorer som definierar ett anpassat avtagande för gradienten. |
| [CenterColor](../../system.drawing.drawing2d/pathgradientbrush/centercolor/) { get; set; } | Hämtar eller anger färgen i mitten av bangradienten. |
| [CenterPoint](../../system.drawing.drawing2d/pathgradientbrush/centerpoint/) { get; set; } | Hämtar eller anger mittpunkten för bangradienten. |
| [FocusScales](../../system.drawing.drawing2d/pathgradientbrush/focusscales/) { get; set; } | Hämtar eller anger fokuspunkten för gradientnedgången. |
| [InterpolationColors](../../system.drawing.drawing2d/pathgradientbrush/interpolationcolors/) { get; set; } | Hämtar eller anger ett ColorBlend som definierar en flerfärgad linjär gradient. |
| [Rectangle](../../system.drawing.drawing2d/pathgradientbrush/rectangle/) { get; } | Hämtar en omgivande rektangel för denna PathGradientBrush. |
| [SurroundColors](../../system.drawing.drawing2d/pathgradientbrush/surroundcolors/) { get; set; } | Hämtar eller anger en array av färger som motsvarar punkterna i den bana som denna PathGradientBrush fyller. |
| [Transform](../../system.drawing.drawing2d/pathgradientbrush/transform/) { get; set; } | Hämtar eller anger en kopia av Matrix som definierar en lokal geometrisk transformation för denna PathGradientBrush. |
| [WrapMode](../../system.drawing.drawing2d/pathgradientbrush/wrapmode/) { get; set; } | Hämtar eller anger ett WrapMode som indikerar omslagsläget för denna PathGradientBrush. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| override [Clone](../../system.drawing.drawing2d/pathgradientbrush/clone/)() | Skapar en exakt kopia av denna PathGradientBrush. |
| [Dispose](../../system.drawing/brush/dispose/)() | Frigör alla resurser som används av detta Brush-objekt. |
| [MultiplyTransform](../../system.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform)(Matrix) | Uppdaterar penselns transformationsmatris med produkten av penselns transformationsmatris multiplicerad med en annan matris. |
| [MultiplyTransform](../../system.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Uppdaterar penselns transformationsmatris med produkten av penselns transformationsmatris multiplicerad med en annan matris. |
| [ResetTransform](../../system.drawing.drawing2d/pathgradientbrush/resettransform/)() | Återställer Transform‑egenskapen till identitet. |
| [RotateTransform](../../system.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform)(float) | Roterar den lokala geometriska transformen med den angivna mängden. Denna metod lägger till rotationen i början av transformen. |
| [RotateTransform](../../system.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Roterar den lokala geometriska transformationen med den angivna mängden i den angivna ordningen. |
| [ScaleTransform](../../system.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform)(float, float) | Skalar den lokala geometriska transformen med de angivna värdena. Denna metod lägger till skalningsmatrisen i början av transformen. |
| [ScaleTransform](../../system.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Skalar den lokala geometriska transformationen med de angivna mängderna i den angivna ordningen. |
| [SetBlendTriangularShape](../../system.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | Skapar en gradient med en mittfärg och en linjär nedgång till en omgivande färg. |
| [SetBlendTriangularShape](../../system.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | Skapar en gradient med en mittfärg och en linjär avtagning till varje omgivande färg. |
| [SetSigmaBellShape](../../system.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape)(float) | Skapar en gradientpensel som ändrar färg från vägens centrum utåt till vägens gräns. Övergången från en färg till en annan baseras på en klockformad kurva. |
| [SetSigmaBellShape](../../system.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | Skapar en gradientpensel som ändrar färg från vägens centrum utåt till vägens gräns. Övergången från en färg till en annan baseras på en klockformad kurva. |
| [TranslateTransform](../../system.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform)(float, float) | Tillämpar den angivna translationen på den lokala geometriska transformationen. Denna metod förhandslägger translationen till transformationen. |
| [TranslateTransform](../../system.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Tillämpar den angivna translationen på den lokala geometriska transformationen i den angivna ordningen. |

### Se även

* class [Brush](../../system.drawing/brush/)
* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


