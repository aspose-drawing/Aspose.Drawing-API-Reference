---
title: "Klasse Bitmap"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Aspose.Drawing.Bitmap-Klasse. Kapselt ein Bitmap, das aus den Pixeldaten für ein Grafikbild und dessen Attributen besteht. Ein Bitmap ist ein Objekt, das zum Arbeiten mit Bildern verwendet wird, die durch Pixeldaten definiert sind."
type: docs
weight: 10
url: /de/net/aspose.drawing/bitmap/
---
## Bitmap class

Kapselt ein Bitmap, das aus den Pixeldaten für ein Grafikbild und dessen Attributen besteht. Ein `Bitmap` ist ein Objekt, das zum Arbeiten mit Bildern verwendet wird, die durch Pixeldaten definiert sind.

```csharp
public class Bitmap : Image
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [Bitmap](bitmap/#constructor)(Image) | Initialisiert eine neue Instanz der `Bitmap`-Klasse aus dem angegebenen vorhandenen Bild. |
| [Bitmap](bitmap/#constructor_6)(Stream) | Initialisiert eine neue Instanz der `Bitmap`-Klasse aus dem angegebenen Datenstrom. |
| [Bitmap](bitmap/#constructor_8)(string) | Initialisiert eine neue Instanz der `Bitmap`-Klasse aus der angegebenen Datei. |
| [Bitmap](bitmap/#constructor_1)(Image, Size) | Initialisiert eine neue Instanz der `Bitmap`-Klasse aus dem angegebenen vorhandenen Bild, skaliert auf die angegebene Größe. |
| [Bitmap](bitmap/#constructor_3)(int, int) | Initialisiert eine neue Instanz der `Bitmap`-Klasse mit der angegebenen Größe. |
| [Bitmap](bitmap/#constructor_7)(Stream, bool) | Initialisiert eine neue Instanz der `Bitmap`-Klasse aus dem angegebenen Datenstrom. |
| [Bitmap](bitmap/#constructor_9)(string, bool) | Initialisiert eine neue Instanz der `Bitmap`-Klasse aus der angegebenen Datei. |
| [Bitmap](bitmap/#constructor_2)(Image, int, int) | Initialisiert eine neue Instanz der `Bitmap`-Klasse aus dem angegebenen vorhandenen Bild, skaliert auf die angegebene Größe. |
| [Bitmap](bitmap/#constructor_4)(int, int, PixelFormat) | Initialisiert eine neue Instanz der `Bitmap`-Klasse mit der angegebenen Größe und dem Format. |
| [Bitmap](bitmap/#constructor_5)(int, int, int, PixelFormat, int[]) | Initialisiert eine neue Instanz der `Bitmap`-Klasse mit der angegebenen Größe und den Pixeldaten. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | Gibt die ganze Zahl zurück, die eine bitweise Kombination von [`ImageFlags`](../../aspose.drawing.imaging/imageflags/) für dieses Bild darstellt. |
| override [FrameDimensionsList](../../aspose.drawing/bitmap/framedimensionslist/) { get; } | Gibt ein Array von GUIDs zurück, das die Abmessungen der Frames innerhalb dieses Bildes darstellt. |
| override [Height](../../aspose.drawing/bitmap/height/) { get; } | Ermittelt die Höhe dieses Bitmaps in Pixeln. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | Gibt die horizontale Auflösung dieses Bildes in Pixel pro Zoll zurück. |
| override [Palette](../../aspose.drawing/bitmap/palette/) { get; set; } | Liest oder legt die für dieses Bild verwendete Farbpalette fest. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | Gibt die Breite und Höhe dieses Bildes zurück. |
| override [PixelFormat](../../aspose.drawing/bitmap/pixelformat/) { get; } | Gibt das Pixel-Format für dieses Bild zurück. |
| override [PropertyIdList](../../aspose.drawing/bitmap/propertyidlist/) { get; } | Gibt die IDs der in diesem Bild gespeicherten Eigenschaftselemente zurück. |
| override [PropertyItems](../../aspose.drawing/bitmap/propertyitems/) { get; } | Ruft alle Eigenschaftselemente (Metadatenstücke) ab, die in diesem Bild gespeichert sind. |
| override [RawFormat](../../aspose.drawing/bitmap/rawformat/) { get; } | Ruft das Dateiformat dieses Bildes ab. |
| [Size](../../aspose.drawing/image/size/) { get; } | Ruft die Breite und Höhe dieses Bildes in Pixeln ab. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | Ruft ein Objekt ab oder legt es fest, das zusätzliche Daten zum Bild bereitstellt. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | Ruft die vertikale Auflösung dieses Bildes in Pixel pro Zoll ab. |
| override [Width](../../aspose.drawing/bitmap/width/) { get; } | Ermittelt die Breite dieses Bitmaps in Pixeln. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [Clone](../../aspose.drawing/image/clone/)() | Erstellt eine exakte Kopie dieses Bildes. |
| [Clone](../../aspose.drawing/bitmap/clone/#clone)(Rectangle, PixelFormat) | Erstellt eine Kopie des Abschnitts dieses Bitmaps, definiert durch die Rectangle-Struktur und mit einer angegebenen PixelFormat-Aufzählung. |
| [Clone](../../aspose.drawing/bitmap/clone/#clone_1)(RectangleF, PixelFormat) | Erstellt eine Kopie des Abschnitts dieses Bitmaps, definiert mit einer angegebenen PixelFormat-Aufzählung. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | Gibt alle von diesem Bild verwendeten Ressourcen frei. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | Ruft die Grenzen des Bildes in der angegebenen Einheit ab. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | Gibt die Anzahl der Frames der angegebenen Dimension zurück. |
| [GetPixel](../../aspose.drawing/bitmap/getpixel/)(int, int) | Ermittelt die Farbe des angegebenen Pixels in diesem Bitmap. |
| override [GetPropertyItem](../../aspose.drawing/bitmap/getpropertyitem/)(int) | Ruft das angegebene Eigenschaftselement aus diesem Bild ab. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Gibt ein Miniaturbild für dieses Bild zurück. |
| [LockBits](../../aspose.drawing/bitmap/lockbits/)(Rectangle, ImageLockMode, PixelFormat) | Sperrt ein Bitmap im Systemspeicher. |
| [MakeTransparent](../../aspose.drawing/bitmap/maketransparent/#maketransparent)() | Macht die angegebene Farbe für dieses Bitmap transparent. |
| [MakeTransparent](../../aspose.drawing/bitmap/maketransparent/#maketransparent_1)(Color) | Macht die angegebene Farbe für dieses Bitmap transparent. |
| [ReadArgb32Pixels](../../aspose.drawing/bitmap/readargb32pixels/)(int[]) | Liest Bitmap-Pixel im ARGB32-Format in das angegebene Array ein. |
| override [RemovePropertyItem](../../aspose.drawing/bitmap/removepropertyitem/)(int) | Entfernt das angegebene Eigenschaftselement aus diesem Bild. |
| override [RotateFlip](../../aspose.drawing/bitmap/rotateflip/)(RotateFlipType) | Diese Methode dreht, spiegelt oder dreht und spiegelt das Bild. |
| [Save](../../aspose.drawing/image/save/)(string) | Speichert dieses Bild in die angegebene Datei oder den angegebenen Stream. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageFormat) | Speichert dieses Bild in den angegebenen Stream im angegebenen Format. |
| [Save](../../aspose.drawing/image/save/)(string, ImageFormat) | Speichert dieses Bild in die angegebene Datei im angegebenen Format. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Speichert dieses Bild in den angegebenen Stream mit dem angegebenen Encoder und den Bild-Encoder-Parametern. |
| [Save](../../aspose.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Speichert dieses Bild in die angegebene Datei mit dem angegebenen Encoder und den Bild-Encoder-Parametern. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(EncoderParameters) | Fügt einen Frame zur Datei oder zum Stream hinzu, die in einem vorherigen Aufruf einer der Image.Save(...)-Methoden angegeben wurden. Verwenden Sie diese Methode, um ausgewählte Frames aus einem Mehrfach-Frame-Bild in ein anderes Mehrfach-Frame-Bild zu speichern. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(Image, EncoderParameters) | Fügt einen Frame zur Datei oder zum Stream hinzu, die in einem vorherigen Aufruf einer der Image.Save(...)-Methoden angegeben wurden. |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | Wählt den Frame aus, der durch die Dimension und den Index angegeben ist. |
| [SetPixel](../../aspose.drawing/bitmap/setpixel/)(int, int, Color) | Setzt die Farbe des angegebenen Pixels in diesem Bitmap. |
| override [SetPropertyItem](../../aspose.drawing/bitmap/setpropertyitem/)(PropertyItem) | Speichert ein Eigenschaftselement (ein Stück Metadaten) in diesem Bild. |
| [SetResolution](../../aspose.drawing/bitmap/setresolution/)(float, float) | Setzt die Auflösung für dieses Bitmap. |
| [UnlockBits](../../aspose.drawing/bitmap/unlockbits/)(BitmapData) | Entsperrt dieses Bitmap aus dem Systemspeicher. |
| [WriteArgb32Pixels](../../aspose.drawing/bitmap/writeargb32pixels/)(int[]) | Schreibt Pixel in das Bitmap. |

### Siehe auch

* class [Image](../image/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


