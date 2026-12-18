---
title: "Aspose.Drawing.Imaging"
second_title: "Aspose.Drawing för .NET API-referens"
description: 
type: docs
weight: 3
url: /sv/net/aspose.drawing.imaging/
---


## Klasser

| Klass | Beskrivning |
| --- | --- |
| [BitmapData](./bitmapdata/) | Specificerar attributen för en bitmap‑bild. Klassen BitmapData används av metoderna LockBits och UnlockBits i Bitmap‑klassen. Inte ärvbar. |
| [ColorMap](./colormap/) | Definierar en karta för färgkonvertering. Flera metoder i klassen ImageAttributes justerar bildfärger genom att använda en färg‑omkartningstabell, som är en array av ColorMap‑strukturer. Inte ärvbar. |
| [ColorMatrix](./colormatrix/) | Definierar en 5 × 5‑matris som innehåller koordinaterna för RGBA‑rymden. Flera metoder i klassen ImageAttributes justerar bildfärger genom att använda en färgmatris. Denna klass kan inte ärvas. |
| [ColorPalette](./colorpalette/) | Definierar en array av färger som utgör en färgpalett. Färgerna är 32‑bitars ARGB‑färger. Inte ärvbar. |
| [Encoder](./encoder/) | Ett Encoder‑objekt kapslar in en globalt unik identifierare (GUID) som identifierar kategorin för en bildkodarparameter. |
| [EncoderParameter](./encoderparameter/) | Används för att skicka ett värde, eller en array av värden, till en bildkodare. |
| [EncoderParameters](./encoderparameters/) | Kapslar in en array av EncoderParameter‑objekt. |
| [FrameDimension](./framedimension/) | Tillhandahåller egenskaper som hämtar bildramens dimensioner. Ej ärvd. |
| [ImageAttributes](./imageattributes/) | Innehåller information om hur bitmap- och metafilfärger manipuleras under rendering. |
| [ImageCodecInfo](./imagecodecinfo/) | Klassen ImageCodecInfo tillhandahåller de nödvändiga lagringsmedlemmarna och metoderna för att hämta all relevant information om de installerade bildkodarna och avkodarna (kallas codecs). Inte ärvbar. |
| [ImageFormat](./imageformat/) | Anger bildens filformat. Inte ärftligt. |
| [Metafile](./metafile/) | Definierar en grafisk metafil. En metafil innehåller poster som beskriver en sekvens av grafikoperationer som kan spelas in (konstrueras) och återges (visas). Denna klass kan inte ärvas. |
| [MetafileHeader](./metafileheader/) | Innehåller attribut för en associerad Metafile. Inte ärvbar. |
| [MetaHeader](./metaheader/) | Innehåller information om en Windows-format (WMF) metafil. |
| [PlayRecordCallback](./playrecordcallback/) | Denna delegerade metod används inte. För ett exempel på hur man enumererar posterna i en metafil, se [`EnumerateMetafile`](../aspose.drawing/graphics/enumeratemetafile/). |
| [PropertyItem](./propertyitem/) | Inkapslar en metadataegenskap som ska inkluderas i en bildfil. Inte ärvd. |
| [WmfPlaceableFileHeader](./wmfplaceablefileheader/) | Definierar en placerbar metafil. Inte ärftlig. |
## Uppräkning

| Uppräkning | Beskrivning |
| --- | --- |
| [ColorAdjustType](./coloradjusttype/) | Anger vilka GDI+-objekt som använder färgjusteringsinformation. |
| [ColorChannelFlag](./colorchannelflag/) | Anger enskilda kanaler i CMYK‑färgrymden (cyan, magenta, gul, svart). Denna uppräkning används av metoderna [`SetOutputChannel`](../aspose.drawing.imaging/imageattributes/setoutputchannel/). |
| [ColorMatrixFlag](./colormatrixflag/) | Anger typerna av bilder och färger som kommer att påverkas av färg- och gråskalajusteringarna i en ImageAttributes. |
| [EmfPlusRecordType](./emfplusrecordtype/) | Anger de metoder som är tillgängliga för användning med en metafil för att läsa och skriva grafiska kommandon. |
| [EmfType](./emftype/) | Anger vilken typ av poster som placeras i en Enhanced Metafile (EMF)-fil. Denna uppräkning används av flera konstruktorer i Metafile-klassen. |
| [EncoderValue](./encodervalue/) | Används för att ange parametervärdet som skickas till en JPEG- eller TIFF-bildkodare när man använder metoderna EncoderParameters. |
| [ImageFlags](./imageflags/) | Anger attributen för pixeldata som finns i ett [`Image`](../aspose.drawing/image/)‑objekt. Egenskapen Flags returnerar en medlem av denna uppräkning. Denna uppräkning har ett FlagsAttribute‑attribut som möjliggör en bitvis kombination av dess medlemsvärden. |
| [ImageLockMode](./imagelockmode/) | Anger flaggor som skickas till flagg‑parametern för metoden [`LockBits`](../aspose.drawing/bitmap/lockbits/). Metoden [`LockBits`](../aspose.drawing/bitmap/lockbits/) låser en del av en bild så att du kan läsa eller skriva pixeldata. |
| [MetafileFrameUnit](./metafileframeunit/) | Anger måttenheten för den rektangel som används för att dimensionera och placera en metafil. Detta anges under skapandet av Metafile‑objektet. |
| [MetafileType](./metafiletype/) | Anger typer av metafiler. |
| [PixelFormat](./pixelformat/) | Anger formatet för färgdata för varje pixel i bilden. |


