---
title: "Klass Metafile"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Aspose.Drawing.Imaging.Metafile-klass. Definierar en grafisk metafil. En metafil innehåller poster som beskriver en sekvens av grafikoperationer som kan spelas in, konstrueras och återges. Denna klass kan inte ärvas."
type: docs
weight: 770
url: /sv/net/aspose.drawing.imaging/metafile/
---
## Metafile class

Definierar en grafisk metafil. En metafil innehåller poster som beskriver en sekvens av grafikoperationer som kan spelas in (konstrueras) och återges (visas). Denna klass kan inte ärvas.

```csharp
public sealed class Metafile : Image
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [Metafile](metafile/#constructor_2)(Stream) | Initierar en ny instans av `Metafile`-klassen från den angivna datastreamen. |
| [Metafile](metafile/#constructor_6)(string) | Initierar en ny instans av `Metafile`-klassen från det angivna filnamnet. |
| [Metafile](metafile/#constructor_1)(IntPtr, bool) | Initierar en ny instans av `Metafile`-klassen från det angivna handtaget. |
| [Metafile](metafile/#constructor)(IntPtr, EmfType) | Initierar en ny instans av `Metafile`-klassen från det angivna handtaget till en enhetskontext och en EmfType‑enumeration som specificerar formatet för Metafile. |
| [Metafile](metafile/#constructor_3)(Stream, IntPtr) | Initierar en ny instans av `Metafile`-klassen från den angivna datastreamen och ett Windows-handtag till en enhetskontext. /&gt;. |
| [Metafile](metafile/#constructor_7)(string, IntPtr) | Initierar en ny instans av `Metafile`-klassen från det angivna filnamnet. |
| [Metafile](metafile/#constructor_4)(Stream, IntPtr, EmfType) | Initierar en ny instans av `Metafile`-klassen från den angivna datastreamen, ett Windows-handtag till en enhetskontext och en EmfType‑enumeration som specificerar formatet för Metafile. |
| [Metafile](metafile/#constructor_5)(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) | Initierar en ny instans av `Metafile`-klassen från den angivna datastreamen, ett Windows-handtag till en enhetskontext och en EmfType‑enumeration som specificerar formatet för Metafile. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | Hämtar heltalet som representerar en bitvis kombination av [`ImageFlags`](../imageflags/) för den här bilden. |
| override [FrameDimensionsList](../../aspose.drawing.imaging/metafile/framedimensionslist/) { get; } | Hämtar en array av GUID:er som representerar dimensionerna för ramar inom denna Image. |
| override [Height](../../aspose.drawing.imaging/metafile/height/) { get; } | Hämtar höjden, i pixlar, för denna Metafile. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | Hämtar den horisontella upplösningen, i pixlar per tum, för denna Image. |
| override [Palette](../../aspose.drawing.imaging/metafile/palette/) { get; set; } | Hämtar eller anger färgpaletten som används för denna Image. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | Hämtar bredden och höjden för denna bild. |
| override [PixelFormat](../../aspose.drawing.imaging/metafile/pixelformat/) { get; } | Hämtar pixelformatet för denna Image. |
| override [PropertyIdList](../../aspose.drawing.imaging/metafile/propertyidlist/) { get; } | Hämtar ID:n för de egenskapsobjekt som lagras i denna Image. |
| override [PropertyItems](../../aspose.drawing.imaging/metafile/propertyitems/) { get; } | Hämtar alla egenskapsobjekt (metadata) som lagras i denna Image. |
| override [RawFormat](../../aspose.drawing.imaging/metafile/rawformat/) { get; } | Hämtar filformatet för denna Image. |
| [Size](../../aspose.drawing/image/size/) { get; } | Hämtar bredden och höjden, i pixlar, för denna bild. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | Hämtar eller anger ett objekt som tillhandahåller ytterligare data om bilden. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | Hämtar den vertikala upplösningen, i pixlar per tum, för denna Image. |
| override [Width](../../aspose.drawing.imaging/metafile/width/) { get; } | Hämtar bredden, i pixlar, för denna Metafile. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Clone](../../aspose.drawing/image/clone/)() | Skapar en exakt kopia av denna `Image`. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | Frigör alla resurser som används av denna `Image`. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | Hämtar gränserna för bilden i den angivna enheten. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | Returnerar antalet ramar för den angivna dimensionen. |
| [GetHenhmetafile](../../aspose.drawing.imaging/metafile/gethenhmetafile/)() | Returnerar ett Windows-handtag till en förbättrad Metafile. |
| [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/)() | Returnerar MetafileHeader som är associerad med denna Metafile. |
| override [GetPropertyItem](../../aspose.drawing.imaging/metafile/getpropertyitem/)(int) | Hämtar det angivna egenskapsobjektet från denna `Image`. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Returnerar en miniatyr för denna `Image`. |
| [PlayRecord](../../aspose.drawing.imaging/metafile/playrecord/)(EmfPlusRecordType, int, int, byte[]) | Spelar upp en enskild metafilpost. |
| override [RemovePropertyItem](../../aspose.drawing.imaging/metafile/removepropertyitem/)(int) | Tar bort det angivna egenskapsobjektet från denna Image. |
| override [RotateFlip](../../aspose.drawing.imaging/metafile/rotateflip/)(RotateFlipType) | Denna metod roterar, vänder eller roterar och vänder Image. |
| [Save](../../aspose.drawing/image/save/)(string) | Sparar denna Image till den angivna filen eller strömmen. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageFormat) | Sparar denna bild till den angivna strömmen i det angivna formatet. |
| [Save](../../aspose.drawing/image/save/)(string, ImageFormat) | Sparar denna Image till den angivna filen i det angivna formatet. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Sparar denna bild till den angivna strömmen, med den angivna kodaren och parametrar för bildkodare. |
| [Save](../../aspose.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Sparar denna Image till den angivna filen, med den angivna kodaren och parametrar för bildkodare. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(EncoderParameters) | Lägger till en ram i den fil eller ström som angavs i ett tidigare anrop till någon av Image.Save(...)‑metoderna. Använd denna metod för att spara valda ramar från en flerramig bild till en annan flerramig bild. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(Image, EncoderParameters) | Lägger till en ram i den fil eller ström som angavs i ett tidigare anrop till någon av Image.Save(...)‑metoderna. |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | Väljer den ram som anges av dimensionen och indexet. |
| override [SetPropertyItem](../../aspose.drawing.imaging/metafile/setpropertyitem/)(PropertyItem) | Lagrar ett egenskapsobjekt (en del av metadata) i denna Image. |
| static [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/#getmetafileheader)(Stream) | Returnerar MetafileHeader som är associerad med den angivna Metafile. |
| static [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/#getmetafileheader_1)(string) | Returnerar MetafileHeader som är associerad med den angivna Metafile. |

### Se även

* class [Image](../../aspose.drawing/image/)
* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


