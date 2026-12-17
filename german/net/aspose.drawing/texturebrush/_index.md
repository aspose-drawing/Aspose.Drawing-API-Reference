---
title: "Klasse TextureBrush"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Aspose.Drawing.TextureBrush-Klasse. Jede Eigenschaft der TextureBrush-Klasse ist ein Brush-Objekt, das ein Bild verwendet, um das Innere einer Form zu füllen. Diese Klasse kann nicht vererbt werden"
type: docs
weight: 1210
url: /de/net/aspose.drawing/texturebrush/
---
## TextureBrush class

Jede Eigenschaft der TextureBrush-Klasse ist ein Brush-Objekt, das ein Bild verwendet, um das Innere einer Form zu füllen. Diese Klasse kann nicht vererbt werden.

```csharp
public sealed class TextureBrush : Brush
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [TextureBrush](texturebrush/#constructor)(Image) | Initialisiert eine neue Instanz der `TextureBrush`-Klasse, die das angegebene Bild verwendet. |
| [TextureBrush](texturebrush/#constructor_3)(Image, RectangleF) | Initialisiert eine neue Instanz der `TextureBrush`-Klasse, die das angegebene Bild und das Begrenzungsrechteck verwendet. |
| [TextureBrush](texturebrush/#constructor_1)(Image, WrapMode) | Initialisiert eine neue Instanz der `TextureBrush`-Klasse, die das angegebene Bild und den Wrap‑Modus verwendet. |
| [TextureBrush](texturebrush/#constructor_4)(Image, RectangleF, ImageAttributes) | Initialisiert eine neue Instanz der `TextureBrush`-Klasse, die das angegebene Bild, das Begrenzungsrechteck und die Bildattribute verwendet. |
| [TextureBrush](texturebrush/#constructor_2)(Image, WrapMode, RectangleF) | Initialisiert eine neue Instanz der `TextureBrush`-Klasse, die das angegebene Bild, den Wrap‑Modus und das Begrenzungsrechteck verwendet. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Image](../../aspose.drawing/texturebrush/image/) { get; } | Liefert das Image-Objekt, das mit diesem TextureBrush-Objekt verknüpft ist. |
| [Transform](../../aspose.drawing/texturebrush/transform/) { get; set; } | Liefert oder setzt eine Kopie des Matrix-Objekts, das eine lokale geometrische Transformation für das mit diesem TextureBrush-Objekt verknüpfte Bild definiert. |
| [WrapMode](../../aspose.drawing/texturebrush/wrapmode/) { get; set; } | Liefert oder setzt eine WrapMode‑Aufzählung, die den Wrap‑Modus für dieses TextureBrush-Objekt angibt. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| override [Clone](../../aspose.drawing/texturebrush/clone/)() | Erstellt eine exakte Kopie dieses TextureBrush-Objekts. |
| [Dispose](../../aspose.drawing/brush/dispose/)() | Gibt alle von diesem Brush-Objekt verwendeten Ressourcen frei. |
| [MultiplyTransform](../../aspose.drawing/texturebrush/multiplytransform/#multiplytransform)(Matrix) | Multipliziert das Matrix-Objekt, das die lokale geometrische Transformation dieses TextureBrush-Objekts darstellt, mit dem angegebenen Matrix-Objekt, indem das angegebene Matrix-Objekt vorangestellt wird. |
| [MultiplyTransform](../../aspose.drawing/texturebrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Multipliziert das Matrix-Objekt, das die lokale geometrische Transformation dieses TextureBrush-Objekts darstellt, mit dem angegebenen Matrix-Objekt in der angegebenen Reihenfolge. |
| [ResetTransform](../../aspose.drawing/texturebrush/resettransform/)() | Setzt die Transform-Eigenschaft dieses TextureBrush-Objekts auf die Identität zurück. |
| [RotateTransform](../../aspose.drawing/texturebrush/rotatetransform/#rotatetransform)(float) | Dreht die lokale geometrische Transformation dieses TextureBrush-Objekts um den angegebenen Betrag. Diese Methode fügt die Rotation der Transformation voran. |
| [RotateTransform](../../aspose.drawing/texturebrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Dreht die lokale geometrische Transformation dieses TextureBrush-Objekts um den angegebenen Betrag in der angegebenen Reihenfolge. |
| [ScaleTransform](../../aspose.drawing/texturebrush/scaletransform/#scaletransform)(float, float) | Skaliert die lokale geometrische Transformation dieses TextureBrush-Objekts um die angegebenen Werte. Diese Methode fügt die Skalierungs‑Matrix der Transformation voran. |
| [ScaleTransform](../../aspose.drawing/texturebrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Skaliert die lokale geometrische Transformation dieses TextureBrush-Objekts um die angegebenen Werte in der angegebenen Reihenfolge. |
| [TranslateTransform](../../aspose.drawing/texturebrush/translatetransform/#translatetransform)(float, float) | Verschiebt die lokale geometrische Transformation dieses TextureBrush-Objekts um die angegebenen Dimensionen. Diese Methode fügt die Translation der Transformation voran. |
| [TranslateTransform](../../aspose.drawing/texturebrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Verschiebt die lokale geometrische Transformation dieses TextureBrush-Objekts um die angegebenen Dimensionen in der angegebenen Reihenfolge. |

### Siehe auch

* class [Brush](../brush/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


