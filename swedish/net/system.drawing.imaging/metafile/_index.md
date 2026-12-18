---
title: "Klass Metafile"
second_title: "Aspose.Drawing för .NET API-referens"
description: "System.Drawing.Imaging.Metafile-klass. Definierar en grafisk metafil. En metafil innehåller poster som beskriver en sekvens av grafikoperationer som kan spelas in, konstrueras och återges. Denna klass är inte ärvbar."
type: docs
weight: 790
url: /sv/net/system.drawing.imaging/metafile/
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
| [Metafile](metafile/#constructor)(IntPtr, bool) | Initierar en ny instans av `Metafile`-klassen från det angivna handtaget. |
| [Metafile](metafile/#constructor_1)(IntPtr, EmfType) | Initierar en ny instans av `Metafile`-klassen från det angivna handtaget till en enhetskontext och en EmfType‑enumeration som specificerar formatet för Metafile. |
| [Metafile](metafile/#constructor_3)(Stream, IntPtr) | Initierar en ny instans av `Metafile`-klassen från den angivna datastreamen och ett Windows-handtag till en enhetskontext. /&gt;. |
| [Metafile](metafile/#constructor_7)(string, IntPtr) | Initierar en ny instans av `Metafile`-klassen från det angivna filnamnet. |
| [Metafile](metafile/#constructor_4)(Stream, IntPtr, EmfType) | Initierar en ny instans av `Metafile`-klassen från den angivna datastreamen, ett Windows-handtag till en enhetskontext och en EmfType‑enumeration som specificerar formatet för Metafile. |
| [Metafile](metafile/#constructor_5)(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) | Initierar en ny instans av `Metafile`-klassen från den angivna datastreamen, ett Windows-handtag till en enhetskontext och en EmfType‑enumeration som specificerar formatet för Metafile. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Flags](../../system.drawing/image/flags/) { get; } | Hämtar heltalet som representerar en bitvis kombination av [`ImageFlags`](../imageflags/) för den här bilden. |
| override [FrameDimensionsList](../../system.drawing.imaging/metafile/framedimensionslist/) { get; } | Hämtar en array av GUID:er som representerar dimensionerna för ramar inom denna Image. |
| override [Height](../../system.drawing.imaging/metafile/height/) { get; } | Hämtar höjden, i pixlar, för denna Metafile. |
| [HorizontalResolution](../../system.drawing/image/horizontalresolution/) { get; } | Hämtar den horisontella upplösningen, i pixlar per tum, för denna Image. |
| override [Palette](../../system.drawing.imaging/metafile/palette/) { get; set; } | Hämtar eller anger färgpaletten som används för denna Image. |
| [PhysicalDimension](../../system.drawing/image/physicaldimension/) { get; } | Hämtar bredden och höjden för denna bild. |
| override [PixelFormat](../../system.drawing.imaging/metafile/pixelformat/) { get; } | Hämtar pixelformatet för denna Image. |
| override [PropertyIdList](../../system.drawing.imaging/metafile/propertyidlist/) { get; } | Hämtar ID:n för de egenskapsobjekt som lagras i denna Image. |
| override [PropertyItems](../../system.drawing.imaging/metafile/propertyitems/) { get; } | Hämtar alla egenskapsobjekt (metadata) som lagras i denna Image. |
| override [RawFormat](../../system.drawing.imaging/metafile/rawformat/) { get; } | Hämtar filformatet för denna Image. |
| [Size](../../system.drawing/image/size/) { get; } | Hämtar bredden och höjden, i pixlar, för denna bild. |
| [Tag](../../system.drawing/image/tag/) { get; set; } | Hämtar eller anger ett objekt som tillhandahåller ytterligare data om bilden. |
| [VerticalResolution](../../system.drawing/image/verticalresolution/) { get; } | Hämtar den vertikala upplösningen, i pixlar per tum, för denna Image. |
| override [Width](../../system.drawing.imaging/metafile/width/) { get; } | Hämtar bredden, i pixlar, för denna Metafile. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Clone](../../system.drawing/image/clone/)() | Skapar en exakt kopia av denna `Image`. |
| virtual [Dispose](../../system.drawing/image/dispose/)() | Frigör alla resurser som används av denna `Image`. |
| [GetBounds](../../system.drawing/image/getbounds/)(ref GraphicsUnit) | Hämtar gränserna för bilden i den angivna enheten. |
| [GetFrameCount](../../system.drawing/image/getframecount/)(FrameDimension) | Returnerar antalet ramar för den angivna dimensionen. |
| [GetHenhmetafile](../../system.drawing.imaging/metafile/gethenhmetafile/)() | Returnerar ett Windows-handtag till en förbättrad Metafile. |
| [GetMetafileHeader](../../system.drawing.imaging/metafile/getmetafileheader/)() | Returnerar MetafileHeader som är associerad med denna Metafile. |
| override [GetPropertyItem](../../system.drawing.imaging/metafile/getpropertyitem/)(int) | Hämtar det angivna egenskapsobjektet från denna `Image`. |
| [GetThumbnailImage](../../system.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Returnerar en miniatyr för denna `Image`. |
| [PlayRecord](../../system.drawing.imaging/metafile/playrecord/)(EmfPlusRecordType, int, int, byte[]) | Spelar upp en enskild metafilpost. |
| override [RemovePropertyItem](../../system.drawing.imaging/metafile/removepropertyitem/)(int) | Tar bort det angivna egenskapsobjektet från denna Image. |
| override [RotateFlip](../../system.drawing.imaging/metafile/rotateflip/)(RotateFlipType) | Denna metod roterar, vänder eller roterar och vänder Image. |
| [Save](../../system.drawing/image/save/)(string) | Sparar denna Image till den angivna filen eller strömmen. |
| [Save](../../system.drawing/image/save/)(Stream, ImageFormat) | Sparar denna bild till den angivna strömmen i det angivna formatet. |
| [Save](../../system.drawing/image/save/)(string, ImageFormat) | Sparar denna Image till den angivna filen i det angivna formatet. |
| [Save](../../system.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Sparar denna bild till den angivna strömmen, med den angivna kodaren och parametrar för bildkodare. |
| [Save](../../system.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Sparar denna Image till den angivna filen, med den angivna kodaren och parametrar för bildkodare. |
| [SaveAdd](../../system.drawing/image/saveadd/)(EncoderParameters) | Lägger till en ram i den fil eller ström som angavs i ett tidigare anrop till någon av Image.Save(...)‑metoderna. Använd denna metod för att spara valda ramar från en flerramig bild till en annan flerramig bild. |
| [SaveAdd](../../system.drawing/image/saveadd/)(Image, EncoderParameters) | Lägger till en ram i den fil eller ström som angavs i ett tidigare anrop till någon av Image.Save(...)‑metoderna. |
| [SelectActiveFrame](../../system.drawing/image/selectactiveframe/)(FrameDimension, int) | Väljer den ram som anges av dimensionen och indexet. |
| override [SetPropertyItem](../../system.drawing.imaging/metafile/setpropertyitem/)(PropertyItem) | Lagrar ett egenskapsobjekt (en del av metadata) i denna Image. |
| static [GetMetafileHeader](../../system.drawing.imaging/metafile/getmetafileheader/#getmetafileheader)(Stream) | Returnerar MetafileHeader som är associerad med den angivna Metafile. |
| static [GetMetafileHeader](../../system.drawing.imaging/metafile/getmetafileheader/#getmetafileheader_1)(string) | Returnerar MetafileHeader som är associerad med den angivna Metafile. |

### Se även

* class [Image](../../system.drawing/image/)
* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


