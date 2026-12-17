---
title: "Aspose.Drawing.Imaging"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: 
type: docs
weight: 3
url: /de/net/aspose.drawing.imaging/
---


## Klassen

| Klasse | Beschreibung |
| --- | --- |
| [BitmapData](./bitmapdata/) | Gibt die Attribute eines Bitmap-Bildes an. Die Klasse BitmapData wird von den Methoden LockBits und UnlockBits der Klasse Bitmap verwendet. Nicht vererbbar. |
| [ColorMap](./colormap/) | Definiert eine Zuordnung zum Konvertieren von Farben. Mehrere Methoden der Klasse ImageAttributes passen Bildfarben mithilfe einer Farbzuordnungstabelle an, die ein Array von ColorMap-Strukturen ist. Nicht vererbbar. |
| [ColorMatrix](./colormatrix/) | Definiert eine 5 × 5-Matrix, die die Koordinaten für den RGBA‑Raum enthält. Mehrere Methoden der Klasse ImageAttributes passen Bildfarben mithilfe einer Farbmatrix an. Diese Klasse kann nicht vererbt werden. |
| [ColorPalette](./colorpalette/) | Definiert ein Array von Farben, das eine Farbpalette bildet. Die Farben sind 32‑Bit‑ARGB‑Farben. Nicht vererbbar. |
| [Encoder](./encoder/) | Ein Encoder‑Objekt kapselt einen global eindeutigen Bezeichner (GUID), der die Kategorie eines Bild‑Encoder‑Parameters identifiziert. |
| [EncoderParameter](./encoderparameter/) | Wird verwendet, um einen Wert oder ein Array von Werten an einen Bild‑Encoder zu übergeben. |
| [EncoderParameters](./encoderparameters/) | Kapselt ein Array von EncoderParameter‑Objekten. |
| [FrameDimension](./framedimension/) | Stellt Eigenschaften bereit, die die Bildrahmendimensionen abrufen. Nicht vererbbar. |
| [ImageAttributes](./imageattributes/) | Enthält Informationen darüber, wie Bitmap- und Metadatei‑Farben während des Renderns manipuliert werden. |
| [ImageCodecInfo](./imagecodecinfo/) | Die Klasse ImageCodecInfo stellt die erforderlichen Speicher­elemente und Methoden bereit, um alle relevanten Informationen über die installierten Bild‑Encoder und -Decoder (sogenannte Codecs) abzurufen. Nicht vererbbar. |
| [ImageFormat](./imageformat/) | Gibt das Dateiformat des Bildes an. Nicht vererbbar. |
| [Metafile](./metafile/) | Definiert eine grafische Metadatei. Eine Metadatei enthält Datensätze, die eine Sequenz von Grafikoperationen beschreiben, die aufgezeichnet (erstellt) und wiedergegeben (angezeigt) werden können. Diese Klasse ist nicht vererbbar. |
| [MetafileHeader](./metafileheader/) | Enthält Attribute einer zugehörigen Metadatei. Nicht vererbbar. |
| [MetaHeader](./metaheader/) | Enthält Informationen über eine Metadatei im Windows-Format (WMF). |
| [PlayRecordCallback](./playrecordcallback/) | Dieser Delegat wird nicht verwendet. Ein Beispiel für das Aufzählen der Datensätze einer Metadatei finden Sie unter [`EnumerateMetafile`](../aspose.drawing/graphics/enumeratemetafile/). |
| [PropertyItem](./propertyitem/) | Kapselt eine Metadaten‑Eigenschaft, die in einer Bilddatei enthalten sein soll. Nicht vererbbar. |
| [WmfPlaceableFileHeader](./wmfplaceablefileheader/) | Definiert eine platzierbare Metadatei. Nicht vererbbar. |
## Aufzählung

| Aufzählung | Beschreibung |
| --- | --- |
| [ColorAdjustType](./coloradjusttype/) | Gibt an, welche GDI+-Objekte Farb‑anpassungsinformationen verwenden. |
| [ColorChannelFlag](./colorchannelflag/) | Gibt einzelne Kanäle im CMYK‑Farbraum (Cyan, Magenta, Gelb, Schwarz) an. Diese Aufzählung wird von den Methoden [`SetOutputChannel`](../aspose.drawing.imaging/imageattributes/setoutputchannel/) verwendet. |
| [ColorMatrixFlag](./colormatrixflag/) | Gibt die Bild- und Farbtypen an, die von den Farb‑ und Graustufen‑Anpassungseinstellungen einer ImageAttributes betroffen sind. |
| [EmfPlusRecordType](./emfplusrecordtype/) | Gibt die Methoden an, die für die Verwendung mit einer Metadatei zum Lesen und Schreiben von Grafikbefehlen verfügbar sind. |
| [EmfType](./emftype/) | Gibt die Art der Datensätze an, die in einer Enhanced‑Metafile‑(EMF‑)Datei abgelegt werden. Diese Aufzählung wird von mehreren Konstruktoren der Klasse Metafile verwendet. |
| [EncoderValue](./encodervalue/) | Wird verwendet, um den Parameterwert anzugeben, der an einen JPEG- oder TIFF-Bildencoder übergeben wird, wenn die Methoden EncoderParameters) oder EncoderParameters) verwendet werden. |
| [ImageFlags](./imageflags/) | Gibt die Attribute der Pixeldaten an, die in einem [`Image`](../aspose.drawing/image/)‑Objekt enthalten sind. Die Eigenschaft Flags gibt ein Mitglied dieser Aufzählung zurück. Diese Aufzählung hat ein FlagsAttribute‑Attribut, das eine bitweise Kombination ihrer Mitgliederwerte ermöglicht. |
| [ImageLockMode](./imagelockmode/) | Gibt Flags an, die an den Parameter flags der Methode [`LockBits`](../aspose.drawing/bitmap/lockbits/) übergeben werden. Die Methode [`LockBits`](../aspose.drawing/bitmap/lockbits/) sperrt einen Bildbereich, sodass Sie die Pixeldaten lesen oder schreiben können. |
| [MetafileFrameUnit](./metafileframeunit/) | Gibt die Maßeinheit für das Rechteck an, das zum Skalieren und Positionieren einer Metadatei verwendet wird. Dies wird während der Erstellung des Metafile‑Objekts festgelegt. |
| [MetafileType](./metafiletype/) | Gibt die Typen von Metadateien an. |
| [PixelFormat](./pixelformat/) | Gibt das Format der Farbdaten für jedes Pixel im Bild an. |


