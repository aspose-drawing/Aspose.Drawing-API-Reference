---
title: "Klasse Pen"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Aspose.Drawing.Pen Klasse. Definiert ein Objekt, das zum Zeichnen von Linien und Kurven verwendet wird"
type: docs
weight: 880
url: /de/net/aspose.drawing/pen/
---
## Pen class

Definiert ein Objekt, das zum Zeichnen von Linien und Kurven verwendet wird.

```csharp
public class Pen : IDisposable
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [Pen](pen/#constructor)(Brush) | Initialisiert eine neue Instanz der `Pen`-Klasse mit dem angegebenen Brush. |
| [Pen](pen/#constructor_2)(Color) | Initialisiert eine neue Instanz der `Pen`-Klasse mit dem angegebenen Color. |
| [Pen](pen/#constructor_1)(Brush, float) | Initialisiert eine neue Instanz der Pen-Klasse mit dem angegebenen Brush und Width. |
| [Pen](pen/#constructor_3)(Color, float) | Initialisiert eine neue Instanz der Pen-Klasse mit den angegebenen Color- und Width-Eigenschaften. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Alignment](../../aspose.drawing/pen/alignment/) { get; set; } | Liest oder setzt die Ausrichtung für diesen Pen. |
| [Brush](../../aspose.drawing/pen/brush/) { get; set; } | Liest oder setzt den Brush, der die Attribute dieses Pen bestimmt. |
| [Color](../../aspose.drawing/pen/color/) { get; set; } | Liest oder setzt die Farbe dieses Pen. |
| [CompoundArray](../../aspose.drawing/pen/compoundarray/) { get; set; } | Liest oder setzt ein Array von Werten, das einen compound pen definiert. Ein compound pen zeichnet eine zusammengesetzte Linie, die aus parallelen Linien und Zwischenräumen besteht. |
| [CustomEndCap](../../aspose.drawing/pen/customendcap/) { get; set; } | Liest oder setzt eine benutzerdefinierte Endkappe, die am Ende von mit diesem Pen gezeichneten Linien verwendet wird. |
| [CustomStartCap](../../aspose.drawing/pen/customstartcap/) { get; set; } | Liest oder setzt eine benutzerdefinierte Anfangskappe, die am Anfang von mit diesem Pen gezeichneten Linien verwendet wird. |
| [DashCap](../../aspose.drawing/pen/dashcap/) { get; set; } | Liest oder setzt den Kappenstil, der am Ende der Striche verwendet wird, aus denen gestrichelte Linien mit diesem Pen bestehen. |
| [DashOffset](../../aspose.drawing/pen/dashoffset/) { get; set; } | Liest oder setzt den Abstand vom Start einer Linie bis zum Beginn eines Strichmusters. |
| [DashPattern](../../aspose.drawing/pen/dashpattern/) { get; set; } | Liest oder setzt ein Array von benutzerdefinierten Strichen und Lücken. |
| [DashStyle](../../aspose.drawing/pen/dashstyle/) { get; set; } | Liest oder setzt den Stil, der für gestrichelte Linien mit diesem Pen verwendet wird. |
| [EndCap](../../aspose.drawing/pen/endcap/) { get; set; } | Liest oder setzt den Kappenstil, der am Ende von mit diesem Pen gezeichneten Linien verwendet wird. |
| [LineJoin](../../aspose.drawing/pen/linejoin/) { get; set; } | Liest oder setzt den Verbindungsstil für die Enden von zwei aufeinanderfolgenden Linien, die mit diesem Pen gezeichnet werden. |
| [MiterLimit](../../aspose.drawing/pen/miterlimit/) { get; set; } | Liest oder setzt die Grenze der Dicke der Verbindung an einer Gehrungsecke. |
| [PenType](../../aspose.drawing/pen/pentype/) { get; } | Liest den Stil der mit diesem Pen gezeichneten Linien. |
| [StartCap](../../aspose.drawing/pen/startcap/) { get; set; } | Liest oder setzt den Kappenstil, der am Anfang von mit diesem Pen gezeichneten Linien verwendet wird. |
| [Transform](../../aspose.drawing/pen/transform/) { get; set; } | Liest oder setzt eine Kopie der geometrischen Transformation für diesen Pen. |
| [Width](../../aspose.drawing/pen/width/) { get; set; } | Liest oder setzt die Breite dieses Pen, in Einheiten des zum Zeichnen verwendeten Graphics-Objekts. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [Clone](../../aspose.drawing/pen/clone/)() | Erstellt eine exakte Kopie dieses Pen. |
| [Dispose](../../aspose.drawing/pen/dispose/)() | Gibt alle von diesem Pen verwendeten Ressourcen frei. |
| [MultiplyTransform](../../aspose.drawing/pen/multiplytransform/#multiplytransform)(Matrix) | Multipliziert die Transformationsmatrix für diesen Pen mit der angegebenen Matrix. |
| [MultiplyTransform](../../aspose.drawing/pen/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Multipliziert die Transformationsmatrix für diesen Pen mit der angegebenen Matrix in der angegebenen Reihenfolge. |
| [ResetTransform](../../aspose.drawing/pen/resettransform/)() | Setzt die geometrische Transformationsmatrix für diesen Pen auf die Einheitsmatrix zurück. |
| [RotateTransform](../../aspose.drawing/pen/rotatetransform/#rotatetransform)(float) | Dreht die lokale geometrische Transformation um den angegebenen Winkel. Diese Methode fügt die Rotation der Transformation voran. |
| [RotateTransform](../../aspose.drawing/pen/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Dreht die lokale geometrische Transformation um den angegebenen Winkel in der angegebenen Reihenfolge. |
| [ScaleTransform](../../aspose.drawing/pen/scaletransform/#scaletransform)(float, float) | Skaliert die lokale geometrische Transformation um die angegebenen Faktoren. Diese Methode fügt die Skalierungsmatrix der Transformation voran. |
| [ScaleTransform](../../aspose.drawing/pen/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Skaliert die lokale geometrische Transformation um die angegebenen Faktoren in der angegebenen Reihenfolge. |
| [SetLineCap](../../aspose.drawing/pen/setlinecap/)(LineCap, LineCap, DashCap) | Setzt die Werte, die den Stil der Endkappe bestimmen, die zum Beenden von Linien verwendet wird, die von diesem `Pen` gezeichnet werden. |
| [TranslateTransform](../../aspose.drawing/pen/translatetransform/#translatetransform)(float, float) | Verschiebt die lokale geometrische Transformation um die angegebenen Abmessungen. Diese Methode fügt die Translation der Transformation voran. |
| [TranslateTransform](../../aspose.drawing/pen/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Verschiebt die lokale geometrische Transformation um die angegebenen Abmessungen in der angegebenen Reihenfolge. |

### Siehe auch

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


