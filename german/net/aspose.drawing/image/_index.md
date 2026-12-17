---
title: "Class Image"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Aspose.Drawing.Image‑Klasse. Eine abstrakte Basisklasse, die Funktionalität für die von Bitmap und Metafile abgeleiteten Klassen bereitstellt."
type: docs
weight: 550
url: /de/net/aspose.drawing/image/
---
## Image class

Eine abstrakte Basisklasse, die Funktionalität für die von Bitmap und Metafile abgeleiteten Klassen bereitstellt.

```csharp
public abstract class Image : IDisposable
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [Image](image/)() | Initialisiert eine neue Instanz der `Image`‑Klasse. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | Gibt die ganze Zahl zurück, die eine bitweise Kombination von [`ImageFlags`](../../aspose.drawing.imaging/imageflags/) für dieses Bild darstellt. |
| abstract [FrameDimensionsList](../../aspose.drawing/image/framedimensionslist/) { get; } | Gibt ein Array von GUIDs zurück, das die Abmessungen der Frames innerhalb dieses Bildes darstellt. |
| abstract [Height](../../aspose.drawing/image/height/) { get; } | Gibt die Höhe dieses Bildes in Pixeln zurück. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | Gibt die horizontale Auflösung dieses Bildes in Pixel pro Zoll zurück. |
| abstract [Palette](../../aspose.drawing/image/palette/) { get; set; } | Liest oder legt die für dieses Bild verwendete Farbpalette fest. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | Gibt die Breite und Höhe dieses Bildes zurück. |
| abstract [PixelFormat](../../aspose.drawing/image/pixelformat/) { get; } | Gibt das Pixel-Format für dieses Bild zurück. |
| abstract [PropertyIdList](../../aspose.drawing/image/propertyidlist/) { get; } | Gibt die IDs der in diesem Bild gespeicherten Eigenschaftselemente zurück. |
| abstract [PropertyItems](../../aspose.drawing/image/propertyitems/) { get; } | Ruft alle Eigenschaftselemente (Metadatenstücke) ab, die in diesem Bild gespeichert sind. |
| abstract [RawFormat](../../aspose.drawing/image/rawformat/) { get; } | Ruft das Dateiformat dieses Bildes ab. |
| [Size](../../aspose.drawing/image/size/) { get; } | Ruft die Breite und Höhe dieses Bildes in Pixeln ab. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | Ruft ein Objekt ab oder legt es fest, das zusätzliche Daten zum Bild bereitstellt. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | Ruft die vertikale Auflösung dieses Bildes in Pixel pro Zoll ab. |
| abstract [Width](../../aspose.drawing/image/width/) { get; } | Gibt die Breite dieses Bildes in Pixeln zurück. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| static [FromFile](../../aspose.drawing/image/fromfile/)(string) | Erstellt ein Bild aus der angegebenen Datei. |
| static [FromStream](../../aspose.drawing/image/fromstream/#fromstream)(Stream) | Erstellt ein Bild aus dem angegebenen Datenstrom. |
| static [FromStream](../../aspose.drawing/image/fromstream/#fromstream_1)(Stream, bool) | Erstellt ein Bild aus dem angegebenen Datenstrom, optional unter Verwendung eingebetteter Farbverwaltungsinformationen in diesem Strom. |
| [Clone](../../aspose.drawing/image/clone/)() | Erstellt eine exakte Kopie dieses Bildes. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | Gibt alle von diesem Bild verwendeten Ressourcen frei. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | Ruft die Grenzen des Bildes in der angegebenen Einheit ab. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | Gibt die Anzahl der Frames der angegebenen Dimension zurück. |
| abstract [GetPropertyItem](../../aspose.drawing/image/getpropertyitem/)(int) | Ruft das angegebene Eigenschaftselement aus diesem Bild ab. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Gibt ein Miniaturbild für dieses Bild zurück. |
| abstract [RemovePropertyItem](../../aspose.drawing/image/removepropertyitem/)(int) | Entfernt das angegebene Eigenschaftselement aus diesem Bild. |
| abstract [RotateFlip](../../aspose.drawing/image/rotateflip/)(RotateFlipType) | Diese Methode dreht, spiegelt oder dreht und spiegelt das Bild. |
| [Save](../../aspose.drawing/image/save/#save_2)(string) | Speichert dieses Bild in die angegebene Datei oder den angegebenen Stream. |
| [Save](../../aspose.drawing/image/save/#save_1)(Stream, ImageFormat) | Speichert dieses Bild in den angegebenen Stream im angegebenen Format. |
| [Save](../../aspose.drawing/image/save/#save_4)(string, ImageFormat) | Speichert dieses Bild in die angegebene Datei im angegebenen Format. |
| [Save](../../aspose.drawing/image/save/#save)(Stream, ImageCodecInfo, EncoderParameters) | Speichert dieses Bild in den angegebenen Stream mit dem angegebenen Encoder und den Bild-Encoder-Parametern. |
| [Save](../../aspose.drawing/image/save/#save_3)(string, ImageCodecInfo, EncoderParameters) | Speichert dieses Bild in die angegebene Datei mit dem angegebenen Encoder und den Bild-Encoder-Parametern. |
| [SaveAdd](../../aspose.drawing/image/saveadd/#saveadd_1)(EncoderParameters) | Fügt einen Frame zur Datei oder zum Stream hinzu, die in einem vorherigen Aufruf einer der Image.Save(...)-Methoden angegeben wurden. Verwenden Sie diese Methode, um ausgewählte Frames aus einem Mehrfach-Frame-Bild in ein anderes Mehrfach-Frame-Bild zu speichern. |
| [SaveAdd](../../aspose.drawing/image/saveadd/#saveadd)(Image, EncoderParameters) | Fügt einen Frame zur Datei oder zum Stream hinzu, die in einem vorherigen Aufruf einer der Image.Save(...)-Methoden angegeben wurden. |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | Wählt den Frame aus, der durch die Dimension und den Index angegeben ist. |
| abstract [SetPropertyItem](../../aspose.drawing/image/setpropertyitem/)(PropertyItem) | Speichert ein Eigenschaftselement (ein Stück Metadaten) in diesem Bild. |
| static [FromHbitmap](../../aspose.drawing/image/fromhbitmap/)(IntPtr) | Erstellt ein Bitmap aus einem Handle zu einem GDI-Bitmap. |
| static [GetPixelFormatSize](../../aspose.drawing/image/getpixelformatsize/)(PixelFormat) | Gibt die Farbtiefe, gemessen in Bits pro Pixel, des angegebenen Pixelformats zurück. |
| static [IsAlphaPixelFormat](../../aspose.drawing/image/isalphapixelformat/)(PixelFormat) | Gibt einen Wert zurück, der angibt, ob das Pixelformat dieses Bildes Alphainformationen enthält. |

## Weitere Mitglieder

| Name | Beschreibung |
| --- | --- |
| delegate [GetThumbnailImageAbort](../../aspose.drawing/image.getthumbnailimageabort) | Stellt eine Rückruffunktion bereit, um zu bestimmen, wann die [`GetThumbnailImage`](./getthumbnailimage/)-Methode die Ausführung vorzeitig abbrechen soll. |

### Siehe auch

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


