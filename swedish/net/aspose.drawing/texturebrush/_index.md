---
title: "Klassen TextureBrush"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Aspose.Drawing.TextureBrush class. Varje egenskap i TextureBrush‑klassen är ett Brush‑objekt som använder en bild för att fylla insidan av en form. Denna klass kan inte ärvas"
type: docs
weight: 1210
url: /sv/net/aspose.drawing/texturebrush/
---
## TextureBrush class

Varje egenskap i klassen TextureBrush är ett Brush-objekt som använder en bild för att fylla insidan av en form. Denna klass kan inte ärvas.

```csharp
public sealed class TextureBrush : Brush
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [TextureBrush](texturebrush/#constructor)(Image) | Initierar en ny instans av `TextureBrush`-klassen som använder den angivna bilden. |
| [TextureBrush](texturebrush/#constructor_3)(Image, RectangleF) | Initierar en ny instans av `TextureBrush`-klassen som använder den angivna bilden och en avgränsande rektangel. |
| [TextureBrush](texturebrush/#constructor_1)(Image, WrapMode) | Initierar en ny instans av `TextureBrush`-klassen som använder den angivna bilden och omslagsläget. |
| [TextureBrush](texturebrush/#constructor_4)(Image, RectangleF, ImageAttributes) | Initierar en ny instans av `TextureBrush`-klassen som använder den angivna bilden, en avgränsande rektangel och bildattribut. |
| [TextureBrush](texturebrush/#constructor_2)(Image, WrapMode, RectangleF) | Initierar en ny instans av `TextureBrush`-klassen som använder den angivna bilden, omslagsläget och en avgränsande rektangel. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Image](../../aspose.drawing/texturebrush/image/) { get; } | Hämtar Image-objektet som är associerat med detta TextureBrush-objekt. |
| [Transform](../../aspose.drawing/texturebrush/transform/) { get; set; } | Hämtar eller anger en kopia av Matrix-objektet som definierar en lokal geometrisk transformation för bilden som är associerad med detta TextureBrush-objekt. |
| [WrapMode](../../aspose.drawing/texturebrush/wrapmode/) { get; set; } | Hämtar eller anger en WrapMode‑enumeration som anger omslagsläget för detta TextureBrush-objekt. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| override [Clone](../../aspose.drawing/texturebrush/clone/)() | Skapar en exakt kopia av detta TextureBrush-objekt. |
| [Dispose](../../aspose.drawing/brush/dispose/)() | Frigör alla resurser som används av detta Brush-objekt. |
| [MultiplyTransform](../../aspose.drawing/texturebrush/multiplytransform/#multiplytransform)(Matrix) | Multiplicerar Matrix-objektet som representerar den lokala geometriska transformationen för detta TextureBrush-objekt med det angivna Matrix-objektet genom att föregå med det angivna Matrix-objektet. |
| [MultiplyTransform](../../aspose.drawing/texturebrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Multiplicerar Matrix-objektet som representerar den lokala geometriska transformationen för detta TextureBrush-objekt med det angivna Matrix-objektet i den angivna ordningen. |
| [ResetTransform](../../aspose.drawing/texturebrush/resettransform/)() | Återställer Transform-egenskapen för detta TextureBrush-objekt till identitet. |
| [RotateTransform](../../aspose.drawing/texturebrush/rotatetransform/#rotatetransform)(float) | Roterar den lokala geometriska transformationen för detta TextureBrush-objekt med den angivna mängden. Denna metod föregår rotationen till transformationen. |
| [RotateTransform](../../aspose.drawing/texturebrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Roterar den lokala geometriska transformationen för detta TextureBrush-objekt med den angivna mängden i den angivna ordningen. |
| [ScaleTransform](../../aspose.drawing/texturebrush/scaletransform/#scaletransform)(float, float) | Skalar den lokala geometriska transformationen för detta TextureBrush-objekt med de angivna värdena. Denna metod föregår skalningsmatrisen till transformationen. |
| [ScaleTransform](../../aspose.drawing/texturebrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Skalar den lokala geometriska transformationen för detta TextureBrush-objekt med de angivna värdena i den angivna ordningen. |
| [TranslateTransform](../../aspose.drawing/texturebrush/translatetransform/#translatetransform)(float, float) | Översätter den lokala geometriska transformationen för detta TextureBrush-objekt med de angivna dimensionerna. Denna metod föregår översättningen till transformationen. |
| [TranslateTransform](../../aspose.drawing/texturebrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Översätter den lokala geometriska transformationen för detta TextureBrush-objekt med de angivna dimensionerna i den angivna ordningen. |

### Se även

* class [Brush](../brush/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


