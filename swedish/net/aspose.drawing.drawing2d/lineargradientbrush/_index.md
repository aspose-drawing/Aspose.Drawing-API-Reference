---
title: "Klass LinearGradientBrush"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Aspose.Drawing.Drawing2D.LinearGradientBrush-klass. Inkapslar en pensel med en linjär gradient. Denna klass kan inte ärvas"
type: docs
weight: 310
url: /sv/net/aspose.drawing.drawing2d/lineargradientbrush/
---
## LinearGradientBrush class

Inkapslar en Brush med en linjär gradient. Klassen kan inte ärvas.

```csharp
public sealed class LinearGradientBrush : Brush
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [LinearGradientBrush](lineargradientbrush/#constructor)(Point, Point, Color, Color) | Initierar en ny instans av `LinearGradientBrush`‑klassen med de angivna punkterna och färgerna. |
| [LinearGradientBrush](lineargradientbrush/#constructor_1)(PointF, PointF, Color, Color) | Initierar en ny instans av `LinearGradientBrush`‑klassen med de angivna punkterna och färgerna. |
| [LinearGradientBrush](lineargradientbrush/#constructor_3)(Rectangle, Color, Color, float) | Initierar en ny instans av `LinearGradientBrush`‑klassen baserad på en rektangel, start‑ och slutfärger samt en orienteringsvinkel. |
| [LinearGradientBrush](lineargradientbrush/#constructor_2)(Rectangle, Color, Color, LinearGradientMode) | Initierar en ny instans av `LinearGradientBrush`‑klassen baserad på en rektangel, start‑ och slutfärger samt orientering. |
| [LinearGradientBrush](lineargradientbrush/#constructor_6)(RectangleF, Color, Color, float) | Initierar en ny instans av `LinearGradientBrush`‑klassen baserad på en rektangel, start‑ och slutfärger samt en orienteringsvinkel. |
| [LinearGradientBrush](lineargradientbrush/#constructor_5)(RectangleF, Color, Color, LinearGradientMode) | Initierar en ny instans av `LinearGradientBrush`‑klassen baserad på en rektangel, start‑ och slutfärger samt ett orienteringsläge. |
| [LinearGradientBrush](lineargradientbrush/#constructor_4)(Rectangle, Color, Color, float, bool) | Initierar en ny instans av `LinearGradientBrush`‑klassen baserad på en rektangel, start‑ och slutfärger samt en orienteringsvinkel. |
| [LinearGradientBrush](lineargradientbrush/#constructor_7)(RectangleF, Color, Color, float, bool) | Initierar en ny instans av `LinearGradientBrush`‑klassen baserad på en rektangel, start‑ och slutfärger samt en orienteringsvinkel. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Blend](../../aspose.drawing.drawing2d/lineargradientbrush/blend/) { get; set; } | Hämtar eller anger en Blend som specificerar positioner och faktorer som definierar ett anpassat avtagande för gradienten. |
| [GammaCorrection](../../aspose.drawing.drawing2d/lineargradientbrush/gammacorrection/) { get; set; } | Hämtar eller anger ett värde som indikerar om gamma‑korrektion är aktiverad för detta LinearGradientBrush. |
| [InterpolationColors](../../aspose.drawing.drawing2d/lineargradientbrush/interpolationcolors/) { get; set; } | Hämtar eller anger ett ColorBlend som definierar en flerfärgad linjär gradient. |
| [LinearColors](../../aspose.drawing.drawing2d/lineargradientbrush/linearcolors/) { get; set; } | Hämtar eller anger start- och slutfärgerna för gradienten. |
| [Rectangle](../../aspose.drawing.drawing2d/lineargradientbrush/rectangle/) { get; } | Hämtar en rektangulär region som definierar start- och slutpunkterna för gradienten. |
| [Transform](../../aspose.drawing.drawing2d/lineargradientbrush/transform/) { get; set; } | Hämtar eller anger en kopia av Matrix som definierar en lokal geometrisk transformation för detta LinearGradientBrush. |
| [WrapMode](../../aspose.drawing.drawing2d/lineargradientbrush/wrapmode/) { get; set; } | Hämtar eller anger en WrapMode‑enumeration som indikerar omslagsläget för detta LinearGradientBrush. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| override [Clone](../../aspose.drawing.drawing2d/lineargradientbrush/clone/)() | Skapar en exakt kopia av detta LinearGradientBrush. |
| [Dispose](../../aspose.drawing/brush/dispose/)() | Frigör alla resurser som används av detta Brush-objekt. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/lineargradientbrush/multiplytransform/#multiplytransform)(Matrix) | Multiplicerar Matrix som representerar den lokala geometriska transformen för detta LinearGradientBrush med den angivna Matrix genom att föregå den angivna Matrix. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/lineargradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Multiplicerar Matrix som representerar den lokala geometriska transformen för detta LinearGradientBrush med den angivna Matrix i den angivna ordningen. |
| [ResetTransform](../../aspose.drawing.drawing2d/lineargradientbrush/resettransform/)() | Återställer Transform‑egenskapen till identitet. |
| [RotateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/rotatetransform/#rotatetransform)(float) | Roterar den lokala geometriska transformen med den angivna mängden. Denna metod lägger till rotationen i början av transformen. |
| [RotateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Roterar den lokala geometriska transformationen med den angivna mängden i den angivna ordningen. |
| [ScaleTransform](../../aspose.drawing.drawing2d/lineargradientbrush/scaletransform/#scaletransform)(float, float) | Skalar den lokala geometriska transformen med de angivna värdena. Denna metod lägger till skalningsmatrisen i början av transformen. |
| [ScaleTransform](../../aspose.drawing.drawing2d/lineargradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Skalar den lokala geometriska transformationen med de angivna mängderna i den angivna ordningen. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/lineargradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | Skapar en linjär gradient med en mittfärg och ett linjärt avtagande till en enda färg i båda ändar. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/lineargradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | Skapar en linjär gradient med en mittfärg och ett linjärt avtagande till en enda färg i båda ändar. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/lineargradientbrush/setsigmabellshape/#setsigmabellshape)(float) | Skapar ett gradientavtagande baserat på en klockformad kurva. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/lineargradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | Skapar ett gradientavtagande baserat på en klockformad kurva. |
| [TranslateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/translatetransform/#translatetransform)(float, float) | Översätter den lokala geometriska transformen med de angivna dimensionerna. Denna metod lägger till translationen i början av transformen. |
| [TranslateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Översätter den lokala geometriska transformationen med de angivna dimensionerna i den angivna ordningen. |

### Se även

* class [Brush](../../aspose.drawing/brush/)
* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


