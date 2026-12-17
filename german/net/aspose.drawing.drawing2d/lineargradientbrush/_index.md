---
title: "Klasse LinearGradientBrush"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Aspose.Drawing.Drawing2D.LinearGradientBrush Klasse. Kapselt einen Pinsel mit einem linearen Farbverlauf. Diese Klasse kann nicht abgeleitet werden."
type: docs
weight: 310
url: /de/net/aspose.drawing.drawing2d/lineargradientbrush/
---
## LinearGradientBrush class

Kapselt einen Pinsel mit einem linearen Verlauf. Diese Klasse kann nicht abgeleitet werden.

```csharp
public sealed class LinearGradientBrush : Brush
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [LinearGradientBrush](lineargradientbrush/#constructor)(Point, Point, Color, Color) | Initialisiert eine neue Instanz der `LinearGradientBrush`-Klasse mit den angegebenen Punkten und Farben. |
| [LinearGradientBrush](lineargradientbrush/#constructor_1)(PointF, PointF, Color, Color) | Initialisiert eine neue Instanz der `LinearGradientBrush`-Klasse mit den angegebenen Punkten und Farben. |
| [LinearGradientBrush](lineargradientbrush/#constructor_3)(Rectangle, Color, Color, float) | Initialisiert eine neue Instanz der `LinearGradientBrush`-Klasse basierend auf einem Rechteck, Start- und Endfarben sowie einem Orientierungwinkel. |
| [LinearGradientBrush](lineargradientbrush/#constructor_2)(Rectangle, Color, Color, LinearGradientMode) | Initialisiert eine neue Instanz der `LinearGradientBrush`-Klasse basierend auf einem Rechteck, Start- und Endfarben sowie einer Orientierung. |
| [LinearGradientBrush](lineargradientbrush/#constructor_6)(RectangleF, Color, Color, float) | Initialisiert eine neue Instanz der `LinearGradientBrush`-Klasse basierend auf einem Rechteck, Start- und Endfarben sowie einem Orientierungwinkel. |
| [LinearGradientBrush](lineargradientbrush/#constructor_5)(RectangleF, Color, Color, LinearGradientMode) | Initialisiert eine neue Instanz der `LinearGradientBrush`-Klasse basierend auf einem Rechteck, Start- und Endfarben sowie einem Orientierungsmodus. |
| [LinearGradientBrush](lineargradientbrush/#constructor_4)(Rectangle, Color, Color, float, bool) | Initialisiert eine neue Instanz der `LinearGradientBrush`-Klasse basierend auf einem Rechteck, Start- und Endfarben sowie einem Orientierungwinkel. |
| [LinearGradientBrush](lineargradientbrush/#constructor_7)(RectangleF, Color, Color, float, bool) | Initialisiert eine neue Instanz der `LinearGradientBrush`-Klasse basierend auf einem Rechteck, Start- und Endfarben sowie einem Orientierungwinkel. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Blend](../../aspose.drawing.drawing2d/lineargradientbrush/blend/) { get; set; } | Ruft ein Blend ab oder legt es fest, das Positionen und Faktoren angibt, die einen benutzerdefinierten Falloff für den Farbverlauf definieren. |
| [GammaCorrection](../../aspose.drawing.drawing2d/lineargradientbrush/gammacorrection/) { get; set; } | Ruft einen Wert ab oder legt ihn fest, der angibt, ob die Gammakorrektur für diesen LinearGradientBrush aktiviert ist. |
| [InterpolationColors](../../aspose.drawing.drawing2d/lineargradientbrush/interpolationcolors/) { get; set; } | Ruft ein ColorBlend ab oder legt es fest, das einen mehrfarbigen linearen Farbverlauf definiert. |
| [LinearColors](../../aspose.drawing.drawing2d/lineargradientbrush/linearcolors/) { get; set; } | Ruft die Start- und Endfarben des Farbverlaufs ab oder legt sie fest. |
| [Rectangle](../../aspose.drawing.drawing2d/lineargradientbrush/rectangle/) { get; } | Ruft einen rechteckigen Bereich ab, der die Start- und Endpunkte des Farbverlaufs definiert. |
| [Transform](../../aspose.drawing.drawing2d/lineargradientbrush/transform/) { get; set; } | Ruft eine Kopie der Matrix ab oder legt sie fest, die eine lokale geometrische Transformation für diesen LinearGradientBrush definiert. |
| [WrapMode](../../aspose.drawing.drawing2d/lineargradientbrush/wrapmode/) { get; set; } | Ruft eine WrapMode-Aufzählung ab oder legt sie fest, die den Wrap-Modus für diesen LinearGradientBrush angibt. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| override [Clone](../../aspose.drawing.drawing2d/lineargradientbrush/clone/)() | Erstellt eine exakte Kopie dieses LinearGradientBrush. |
| [Dispose](../../aspose.drawing/brush/dispose/)() | Gibt alle von diesem Brush-Objekt verwendeten Ressourcen frei. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/lineargradientbrush/multiplytransform/#multiplytransform)(Matrix) | Multipliziert die Matrix, die die lokale geometrische Transformation dieses LinearGradientBrush darstellt, mit der angegebenen Matrix, indem die angegebene Matrix vorangestellt wird. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/lineargradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Multipliziert die Matrix, die die lokale geometrische Transformation dieses LinearGradientBrush darstellt, mit der angegebenen Matrix in der angegebenen Reihenfolge. |
| [ResetTransform](../../aspose.drawing.drawing2d/lineargradientbrush/resettransform/)() | Setzt die Transform-Eigenschaft auf die Identität zurück. |
| [RotateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/rotatetransform/#rotatetransform)(float) | Dreht die lokale geometrische Transformation um den angegebenen Betrag. Diese Methode fügt die Rotation der Transformation voran. |
| [RotateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Dreht die lokale geometrische Transformation um den angegebenen Betrag in der angegebenen Reihenfolge. |
| [ScaleTransform](../../aspose.drawing.drawing2d/lineargradientbrush/scaletransform/#scaletransform)(float, float) | Skaliert die lokale geometrische Transformation um die angegebenen Werte. Diese Methode fügt die Skalierungs-Matrix der Transformation voran. |
| [ScaleTransform](../../aspose.drawing.drawing2d/lineargradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Skaliert die lokale geometrische Transformation um die angegebenen Werte in der angegebenen Reihenfolge. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/lineargradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | Erstellt einen linearen Farbverlauf mit einer Mittelwertfarbe und einem linearen Falloff zu einer einzelnen Farbe an beiden Enden. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/lineargradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | Erstellt einen linearen Farbverlauf mit einer Mittelwertfarbe und einem linearen Falloff zu einer einzelnen Farbe an beiden Enden. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/lineargradientbrush/setsigmabellshape/#setsigmabellshape)(float) | Erstellt einen Farbverlauf-Falloff basierend auf einer glockenförmigen Kurve. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/lineargradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | Erstellt einen Farbverlauf-Falloff basierend auf einer glockenförmigen Kurve. |
| [TranslateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/translatetransform/#translatetransform)(float, float) | Verschiebt die lokale geometrische Transformation um die angegebenen Dimensionen. Diese Methode fügt die Translation der Transformation voran. |
| [TranslateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Verschiebt die lokale geometrische Transformation um die angegebenen Dimensionen in der angegebenen Reihenfolge. |

### Siehe auch

* class [Brush](../../aspose.drawing/brush/)
* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


