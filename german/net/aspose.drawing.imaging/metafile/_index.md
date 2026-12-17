---
title: "Klasse Metafile"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Aspose.Drawing.Imaging.Metafile Klasse. Definiert ein grafisches Metafile. Ein Metafile enthält Datensätze, die eine Sequenz von Grafikoperationen beschreiben, die aufgezeichnet, konstruiert und wiedergegeben werden können. Diese Klasse ist nicht vererbbar."
type: docs
weight: 770
url: /de/net/aspose.drawing.imaging/metafile/
---
## Metafile class

Definiert eine grafische Metadatei. Eine Metadatei enthält Datensätze, die eine Sequenz von Grafikoperationen beschreiben, die aufgezeichnet (erstellt) und wiedergegeben (angezeigt) werden können. Diese Klasse ist nicht vererbbar.

```csharp
public sealed class Metafile : Image
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [Metafile](metafile/#constructor_2)(Stream) | Initialisiert eine neue Instanz der `Metafile`-Klasse aus dem angegebenen Datenstrom. |
| [Metafile](metafile/#constructor_6)(string) | Initialisiert eine neue Instanz der `Metafile`-Klasse aus dem angegebenen Dateinamen. |
| [Metafile](metafile/#constructor_1)(IntPtr, bool) | Initialisiert eine neue Instanz der `Metafile`-Klasse aus dem angegebenen Handle. |
| [Metafile](metafile/#constructor)(IntPtr, EmfType) | Initialisiert eine neue Instanz der `Metafile`-Klasse aus dem angegebenen Handle zu einem Geräte-Kontext und einer EmfType‑Aufzählung, die das Format des Metafile angibt. |
| [Metafile](metafile/#constructor_3)(Stream, IntPtr) | Initialisiert eine neue Instanz der `Metafile`-Klasse aus dem angegebenen Datenstrom und einem Windows-Handle zu einem Geräte-Kontext. /&gt;. |
| [Metafile](metafile/#constructor_7)(string, IntPtr) | Initialisiert eine neue Instanz der `Metafile`-Klasse aus dem angegebenen Dateinamen. |
| [Metafile](metafile/#constructor_4)(Stream, IntPtr, EmfType) | Initialisiert eine neue Instanz der `Metafile`-Klasse aus dem angegebenen Datenstrom, einem Windows-Handle zu einem Geräte-Kontext und einer EmfType‑Aufzählung, die das Format des Metafile angibt. |
| [Metafile](metafile/#constructor_5)(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) | Initialisiert eine neue Instanz der `Metafile`-Klasse aus dem angegebenen Datenstrom, einem Windows-Handle zu einem Geräte-Kontext und einer EmfType‑Aufzählung, die das Format des Metafile angibt. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | Gibt die Ganzzahl zurück, die eine bitweise Kombination von [`ImageFlags`](../imageflags/) für dieses Bild darstellt. |
| override [FrameDimensionsList](../../aspose.drawing.imaging/metafile/framedimensionslist/) { get; } | Gibt ein Array von GUIDs zurück, das die Abmessungen der Frames innerhalb dieses Bildes darstellt. |
| override [Height](../../aspose.drawing.imaging/metafile/height/) { get; } | Gibt die Höhe dieses Metafile in Pixeln zurück. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | Gibt die horizontale Auflösung dieses Bildes in Pixel pro Zoll zurück. |
| override [Palette](../../aspose.drawing.imaging/metafile/palette/) { get; set; } | Liest oder legt die für dieses Bild verwendete Farbpalette fest. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | Gibt die Breite und Höhe dieses Bildes zurück. |
| override [PixelFormat](../../aspose.drawing.imaging/metafile/pixelformat/) { get; } | Gibt das Pixel-Format für dieses Bild zurück. |
| override [PropertyIdList](../../aspose.drawing.imaging/metafile/propertyidlist/) { get; } | Gibt die IDs der in diesem Bild gespeicherten Eigenschaftselemente zurück. |
| override [PropertyItems](../../aspose.drawing.imaging/metafile/propertyitems/) { get; } | Ruft alle Eigenschaftselemente (Metadatenstücke) ab, die in diesem Bild gespeichert sind. |
| override [RawFormat](../../aspose.drawing.imaging/metafile/rawformat/) { get; } | Ruft das Dateiformat dieses Bildes ab. |
| [Size](../../aspose.drawing/image/size/) { get; } | Ruft die Breite und Höhe dieses Bildes in Pixeln ab. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | Ruft ein Objekt ab oder legt es fest, das zusätzliche Daten zum Bild bereitstellt. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | Ruft die vertikale Auflösung dieses Bildes in Pixel pro Zoll ab. |
| override [Width](../../aspose.drawing.imaging/metafile/width/) { get; } | Ruft die Breite dieser Metafile in Pixeln ab. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [Clone](../../aspose.drawing/image/clone/)() | Erstellt eine exakte Kopie dieses Bildes. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | Gibt alle von diesem Bild verwendeten Ressourcen frei. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | Ruft die Grenzen des Bildes in der angegebenen Einheit ab. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | Gibt die Anzahl der Frames der angegebenen Dimension zurück. |
| [GetHenhmetafile](../../aspose.drawing.imaging/metafile/gethenhmetafile/)() | Gibt einen Windows-Handle zu einer erweiterten Metafile zurück. |
| [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/)() | Gibt den MetafileHeader zurück, der mit dieser Metafile verknüpft ist. |
| override [GetPropertyItem](../../aspose.drawing.imaging/metafile/getpropertyitem/)(int) | Ruft das angegebene Eigenschaftselement aus diesem Bild ab. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Gibt ein Miniaturbild für dieses Bild zurück. |
| [PlayRecord](../../aspose.drawing.imaging/metafile/playrecord/)(EmfPlusRecordType, int, int, byte[]) | Spielt einen einzelnen Metafile-Datensatz ab. |
| override [RemovePropertyItem](../../aspose.drawing.imaging/metafile/removepropertyitem/)(int) | Entfernt das angegebene Eigenschaftselement aus diesem Bild. |
| override [RotateFlip](../../aspose.drawing.imaging/metafile/rotateflip/)(RotateFlipType) | Diese Methode dreht, spiegelt oder dreht und spiegelt das Bild. |
| [Save](../../aspose.drawing/image/save/)(string) | Speichert dieses Bild in die angegebene Datei oder den angegebenen Stream. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageFormat) | Speichert dieses Bild in den angegebenen Stream im angegebenen Format. |
| [Save](../../aspose.drawing/image/save/)(string, ImageFormat) | Speichert dieses Bild in die angegebene Datei im angegebenen Format. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Speichert dieses Bild in den angegebenen Stream mit dem angegebenen Encoder und den Bild-Encoder-Parametern. |
| [Save](../../aspose.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Speichert dieses Bild in die angegebene Datei mit dem angegebenen Encoder und den Bild-Encoder-Parametern. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(EncoderParameters) | Fügt einen Frame zur Datei oder zum Stream hinzu, die in einem vorherigen Aufruf einer der Image.Save(...)-Methoden angegeben wurden. Verwenden Sie diese Methode, um ausgewählte Frames aus einem Mehrfach-Frame-Bild in ein anderes Mehrfach-Frame-Bild zu speichern. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(Image, EncoderParameters) | Fügt einen Frame zur Datei oder zum Stream hinzu, die in einem vorherigen Aufruf einer der Image.Save(...)-Methoden angegeben wurden. |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | Wählt den Frame aus, der durch die Dimension und den Index angegeben ist. |
| override [SetPropertyItem](../../aspose.drawing.imaging/metafile/setpropertyitem/)(PropertyItem) | Speichert ein Eigenschaftselement (ein Stück Metadaten) in diesem Bild. |
| static [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/#getmetafileheader)(Stream) | Gibt den MetafileHeader zurück, der mit dem angegebenen Metafile verknüpft ist. |
| static [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/#getmetafileheader_1)(string) | Gibt den MetafileHeader zurück, der mit dem angegebenen Metafile verknüpft ist. |

### Siehe auch

* class [Image](../../aspose.drawing/image/)
* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


