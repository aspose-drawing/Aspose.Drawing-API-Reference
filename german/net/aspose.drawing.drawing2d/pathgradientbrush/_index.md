---
title: "Klasse PathGradientBrush"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Aspose.Drawing.Drawing2D.PathGradientBrush Klasse. Kapselt ein Brush‑Objekt, das das Innere eines GraphicsPath‑Objekts mit einem Farbverlauf füllt. Diese Klasse kann nicht geerbt werden."
type: docs
weight: 360
url: /de/net/aspose.drawing.drawing2d/pathgradientbrush/
---
## PathGradientBrush class

Kapselt ein Brush‑Objekt, das das Innere eines GraphicsPath‑Objekts mit einem Verlauf füllt. Diese Klasse kann nicht abgeleitet werden.

```csharp
public sealed class PathGradientBrush : Brush
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [PathGradientBrush](pathgradientbrush/#constructor)(GraphicsPath) | Initialisiert eine neue Instanz der `PathGradientBrush`‑Klasse mit dem angegebenen Pfad. |
| [PathGradientBrush](pathgradientbrush/#constructor_1)(PointF[]) | Initialisiert eine neue Instanz der `PathGradientBrush`‑Klasse mit den angegebenen Punkten. |
| [PathGradientBrush](pathgradientbrush/#constructor_3)(Point[]) | Initialisiert eine neue Instanz der `PathGradientBrush`‑Klasse mit den angegebenen Punkten. |
| [PathGradientBrush](pathgradientbrush/#constructor_2)(PointF[], WrapMode) | Initialisiert eine neue Instanz der `PathGradientBrush`‑Klasse mit den angegebenen Punkten und dem Wrap‑Modus. |
| [PathGradientBrush](pathgradientbrush/#constructor_4)(Point[], WrapMode) | Initialisiert eine neue Instanz der `PathGradientBrush`‑Klasse mit den angegebenen Punkten und dem Wrap‑Modus. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Blend](../../aspose.drawing.drawing2d/pathgradientbrush/blend/) { get; set; } | Ruft ein Blend ab oder legt es fest, das Positionen und Faktoren angibt, die einen benutzerdefinierten Falloff für den Farbverlauf definieren. |
| [CenterColor](../../aspose.drawing.drawing2d/pathgradientbrush/centercolor/) { get; set; } | Liest oder setzt die Farbe im Zentrum des Pfadverlaufs. |
| [CenterPoint](../../aspose.drawing.drawing2d/pathgradientbrush/centerpoint/) { get; set; } | Liest oder setzt den Mittelpunkt des Pfadverlaufs. |
| [FocusScales](../../aspose.drawing.drawing2d/pathgradientbrush/focusscales/) { get; set; } | Liest oder setzt den Fokuspunkt für den Verlaufabfall. |
| [InterpolationColors](../../aspose.drawing.drawing2d/pathgradientbrush/interpolationcolors/) { get; set; } | Ruft ein ColorBlend ab oder legt es fest, das einen mehrfarbigen linearen Farbverlauf definiert. |
| [Rectangle](../../aspose.drawing.drawing2d/pathgradientbrush/rectangle/) { get; } | Liest ein begrenzendes Rechteck für diesen PathGradientBrush. |
| [SurroundColors](../../aspose.drawing.drawing2d/pathgradientbrush/surroundcolors/) { get; set; } | Liest oder legt ein Array von Farben fest, das den Punkten im Pfad entspricht, den dieser PathGradientBrush füllt. |
| [Transform](../../aspose.drawing.drawing2d/pathgradientbrush/transform/) { get; set; } | Liest oder legt eine Kopie der Matrix fest, die eine lokale geometrische Transformation für diesen PathGradientBrush definiert. |
| [WrapMode](../../aspose.drawing.drawing2d/pathgradientbrush/wrapmode/) { get; set; } | Liest oder legt einen WrapMode fest, der den Wrap‑Modus für diesen PathGradientBrush angibt. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| override [Clone](../../aspose.drawing.drawing2d/pathgradientbrush/clone/)() | Erstellt eine exakte Kopie dieses PathGradientBrush. |
| [Dispose](../../aspose.drawing/brush/dispose/)() | Gibt alle von diesem Brush-Objekt verwendeten Ressourcen frei. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform)(Matrix) | Aktualisiert die Transformationsmatrix des Pinsels mit dem Produkt der Transformationsmatrix des Pinsels, multipliziert mit einer anderen Matrix. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Aktualisiert die Transformationsmatrix des Pinsels mit dem Produkt der Transformationsmatrix des Pinsels, multipliziert mit einer anderen Matrix. |
| [ResetTransform](../../aspose.drawing.drawing2d/pathgradientbrush/resettransform/)() | Setzt die Transform-Eigenschaft auf die Identität zurück. |
| [RotateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform)(float) | Dreht die lokale geometrische Transformation um den angegebenen Betrag. Diese Methode fügt die Rotation der Transformation voran. |
| [RotateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Dreht die lokale geometrische Transformation um den angegebenen Betrag in der angegebenen Reihenfolge. |
| [ScaleTransform](../../aspose.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform)(float, float) | Skaliert die lokale geometrische Transformation um die angegebenen Werte. Diese Methode fügt die Skalierungs-Matrix der Transformation voran. |
| [ScaleTransform](../../aspose.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Skaliert die lokale geometrische Transformation um die angegebenen Werte in der angegebenen Reihenfolge. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | Erstellt einen Farbverlauf mit einer Mittel­farbe und einem linearen Abfall zu einer umgebenden Farbe. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | Erstellt einen Farbverlauf mit einer Mittel­farbe und einem linearen Abfall zu jeder umgebenden Farbe. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape)(float) | Erstellt einen Farbverlauf‑Pinsel, der die Farbe vom Mittelpunkt des Pfads nach außen bis zur Pfadgrenze ändert. Der Übergang von einer Farbe zur anderen basiert auf einer glockenförmigen Kurve. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | Erstellt einen Farbverlauf‑Pinsel, der die Farbe vom Mittelpunkt des Pfads nach außen bis zur Pfadgrenze ändert. Der Übergang von einer Farbe zur anderen basiert auf einer glockenförmigen Kurve. |
| [TranslateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform)(float, float) | Wendet die angegebene Verschiebung auf die lokale geometrische Transformation an. Diese Methode fügt die Verschiebung dem Transformationsvorgang voran. |
| [TranslateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Wendet die angegebene Verschiebung in der angegebenen Reihenfolge auf die lokale geometrische Transformation an. |

### Siehe auch

* class [Brush](../../aspose.drawing/brush/)
* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


