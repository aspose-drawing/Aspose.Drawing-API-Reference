---
title: "Klass Image"
second_title: "Aspose.Drawing för .NET API-referens"
description: "System.Drawing.Image class. En abstrakt basklass som tillhandahåller funktionalitet för de av Bitmap och Metafile härledda klasserna"
type: docs
weight: 570
url: /sv/net/system.drawing/image/
---
## Image class

En abstrakt basklass som tillhandahåller funktionalitet för de Bitmap- och Metafile-ärvda klasserna.

```csharp
public abstract class Image : IDisposable
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [Image](image/)() | Initierar en ny instans av `Image`-klassen. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Flags](../../system.drawing/image/flags/) { get; } | Hämtar heltalet som representerar en bitvis kombination av [`ImageFlags`](../../system.drawing.imaging/imageflags/) för denna Image. |
| abstract [FrameDimensionsList](../../system.drawing/image/framedimensionslist/) { get; } | Hämtar en array av GUID:er som representerar dimensionerna för ramar inom denna Image. |
| abstract [Height](../../system.drawing/image/height/) { get; } | Hämtar höjden, i pixlar, för denna Image. |
| [HorizontalResolution](../../system.drawing/image/horizontalresolution/) { get; } | Hämtar den horisontella upplösningen, i pixlar per tum, för denna Image. |
| abstract [Palette](../../system.drawing/image/palette/) { get; set; } | Hämtar eller anger färgpaletten som används för denna Image. |
| [PhysicalDimension](../../system.drawing/image/physicaldimension/) { get; } | Hämtar bredden och höjden för denna bild. |
| abstract [PixelFormat](../../system.drawing/image/pixelformat/) { get; } | Hämtar pixelformatet för denna Image. |
| abstract [PropertyIdList](../../system.drawing/image/propertyidlist/) { get; } | Hämtar ID:n för de egenskapsobjekt som lagras i denna Image. |
| abstract [PropertyItems](../../system.drawing/image/propertyitems/) { get; } | Hämtar alla egenskapsobjekt (metadata) som lagras i denna Image. |
| abstract [RawFormat](../../system.drawing/image/rawformat/) { get; } | Hämtar filformatet för denna Image. |
| [Size](../../system.drawing/image/size/) { get; } | Hämtar bredden och höjden, i pixlar, för denna bild. |
| [Tag](../../system.drawing/image/tag/) { get; set; } | Hämtar eller anger ett objekt som tillhandahåller ytterligare data om bilden. |
| [VerticalResolution](../../system.drawing/image/verticalresolution/) { get; } | Hämtar den vertikala upplösningen, i pixlar per tum, för denna Image. |
| abstract [Width](../../system.drawing/image/width/) { get; } | Hämtar bredden, i pixlar, för denna Image. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [FromFile](../../system.drawing/image/fromfile/)(string) | Skapar en `Image` från den angivna filen. |
| static [FromStream](../../system.drawing/image/fromstream/#fromstream)(Stream) | Skapar en `Image` från den angivna datastreamen. |
| static [FromStream](../../system.drawing/image/fromstream/#fromstream_1)(Stream, bool) | Skapar en `Image` från den angivna datastreamen, eventuellt med inbäddad färghanteringsinformation i den streamen. |
| [Clone](../../system.drawing/image/clone/)() | Skapar en exakt kopia av denna `Image`. |
| virtual [Dispose](../../system.drawing/image/dispose/)() | Frigör alla resurser som används av denna `Image`. |
| [GetBounds](../../system.drawing/image/getbounds/)(ref GraphicsUnit) | Hämtar gränserna för bilden i den angivna enheten. |
| [GetFrameCount](../../system.drawing/image/getframecount/)(FrameDimension) | Returnerar antalet ramar för den angivna dimensionen. |
| abstract [GetPropertyItem](../../system.drawing/image/getpropertyitem/)(int) | Hämtar det angivna egenskapsobjektet från denna `Image`. |
| [GetThumbnailImage](../../system.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Returnerar en miniatyr för denna `Image`. |
| abstract [RemovePropertyItem](../../system.drawing/image/removepropertyitem/)(int) | Tar bort det angivna egenskapsobjektet från denna Image. |
| abstract [RotateFlip](../../system.drawing/image/rotateflip/)(RotateFlipType) | Denna metod roterar, vänder eller roterar och vänder Image. |
| [Save](../../system.drawing/image/save/#save_2)(string) | Sparar denna Image till den angivna filen eller strömmen. |
| [Save](../../system.drawing/image/save/#save_1)(Stream, ImageFormat) | Sparar denna bild till den angivna strömmen i det angivna formatet. |
| [Save](../../system.drawing/image/save/#save_4)(string, ImageFormat) | Sparar denna Image till den angivna filen i det angivna formatet. |
| [Save](../../system.drawing/image/save/#save)(Stream, ImageCodecInfo, EncoderParameters) | Sparar denna bild till den angivna strömmen, med den angivna kodaren och parametrar för bildkodare. |
| [Save](../../system.drawing/image/save/#save_3)(string, ImageCodecInfo, EncoderParameters) | Sparar denna Image till den angivna filen, med den angivna kodaren och parametrar för bildkodare. |
| [SaveAdd](../../system.drawing/image/saveadd/#saveadd_1)(EncoderParameters) | Lägger till en ram i den fil eller ström som angavs i ett tidigare anrop till någon av Image.Save(...)‑metoderna. Använd denna metod för att spara valda ramar från en flerramig bild till en annan flerramig bild. |
| [SaveAdd](../../system.drawing/image/saveadd/#saveadd)(Image, EncoderParameters) | Lägger till en ram i den fil eller ström som angavs i ett tidigare anrop till någon av Image.Save(...)‑metoderna. |
| [SelectActiveFrame](../../system.drawing/image/selectactiveframe/)(FrameDimension, int) | Väljer den ram som anges av dimensionen och indexet. |
| abstract [SetPropertyItem](../../system.drawing/image/setpropertyitem/)(PropertyItem) | Lagrar ett egenskapsobjekt (en del av metadata) i denna Image. |
| static [FromHbitmap](../../system.drawing/image/fromhbitmap/)(IntPtr) | Skapar en Bitmap från en handtag till en GDI-bitmap. |
| static [GetPixelFormatSize](../../system.drawing/image/getpixelformatsize/)(PixelFormat) | Returnerar färgdjupet, i antal bitar per pixel, för det angivna pixelformatet. |
| static [IsAlphaPixelFormat](../../system.drawing/image/isalphapixelformat/)(PixelFormat) | Returnerar ett värde som indikerar om pixelformatet för denna Image innehåller alfainformation. |

## Övriga medlemmar

| Namn | Beskrivning |
| --- | --- |
| delegate [GetThumbnailImageAbort](../../system.drawing/image.getthumbnailimageabort) | Tillhandahåller en återuppringningsmetod för att bestämma när [`GetThumbnailImage`](./getthumbnailimage/)‑metoden bör avbryta körningen i förtid. |

### Se även

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


