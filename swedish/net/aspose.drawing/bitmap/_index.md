---
title: "Klass Bitmap"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Klassen Aspose.Drawing.Bitmap. Inkapslar en bitmap som består av pixeldata för en grafisk bild och dess attribut. En Bitmap är ett objekt som används för att arbeta med bilder definierade av pixeldata."
type: docs
weight: 10
url: /sv/net/aspose.drawing/bitmap/
---
## Bitmap class

Inkapslar en bitmap, som består av pixeldata för en grafikbild och dess attribut. En `Bitmap` är ett objekt som används för att arbeta med bilder definierade av pixeldata.

```csharp
public class Bitmap : Image
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [Bitmap](bitmap/#constructor)(Image) | Initierar en ny instans av `Bitmap`-klassen från den angivna befintliga bilden. |
| [Bitmap](bitmap/#constructor_6)(Stream) | Initierar en ny instans av `Bitmap`-klassen från den angivna datastreamen. |
| [Bitmap](bitmap/#constructor_8)(string) | Initierar en ny instans av `Bitmap`-klassen från den angivna filen. |
| [Bitmap](bitmap/#constructor_1)(Image, Size) | Initierar en ny instans av `Bitmap`-klassen från den angivna befintliga bilden, skalad till den angivna storleken. |
| [Bitmap](bitmap/#constructor_3)(int, int) | Initierar en ny instans av `Bitmap`-klassen med den angivna storleken. |
| [Bitmap](bitmap/#constructor_7)(Stream, bool) | Initierar en ny instans av `Bitmap`-klassen från den angivna datastreamen. |
| [Bitmap](bitmap/#constructor_9)(string, bool) | Initierar en ny instans av `Bitmap`-klassen från den angivna filen. |
| [Bitmap](bitmap/#constructor_2)(Image, int, int) | Initierar en ny instans av `Bitmap`-klassen från den angivna befintliga bilden, skalad till den angivna storleken. |
| [Bitmap](bitmap/#constructor_4)(int, int, PixelFormat) | Initierar en ny instans av `Bitmap`-klassen med den angivna storleken och formatet. |
| [Bitmap](bitmap/#constructor_5)(int, int, int, PixelFormat, int[]) | Initierar en ny instans av `Bitmap`-klassen med den angivna storleken och pixeldata. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | Hämtar heltalet som representerar en bitvis kombination av [`ImageFlags`](../../aspose.drawing.imaging/imageflags/) för denna Image. |
| override [FrameDimensionsList](../../aspose.drawing/bitmap/framedimensionslist/) { get; } | Hämtar en array av GUID:er som representerar dimensionerna för ramar inom denna Image. |
| override [Height](../../aspose.drawing/bitmap/height/) { get; } | Hämtar höjden, i pixlar, för denna Bitmap. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | Hämtar den horisontella upplösningen, i pixlar per tum, för denna Image. |
| override [Palette](../../aspose.drawing/bitmap/palette/) { get; set; } | Hämtar eller anger färgpaletten som används för denna Image. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | Hämtar bredden och höjden för denna bild. |
| override [PixelFormat](../../aspose.drawing/bitmap/pixelformat/) { get; } | Hämtar pixelformatet för denna Image. |
| override [PropertyIdList](../../aspose.drawing/bitmap/propertyidlist/) { get; } | Hämtar ID:n för de egenskapsobjekt som lagras i denna Image. |
| override [PropertyItems](../../aspose.drawing/bitmap/propertyitems/) { get; } | Hämtar alla egenskapsobjekt (metadata) som lagras i denna Image. |
| override [RawFormat](../../aspose.drawing/bitmap/rawformat/) { get; } | Hämtar filformatet för denna Image. |
| [Size](../../aspose.drawing/image/size/) { get; } | Hämtar bredden och höjden, i pixlar, för denna bild. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | Hämtar eller anger ett objekt som tillhandahåller ytterligare data om bilden. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | Hämtar den vertikala upplösningen, i pixlar per tum, för denna Image. |
| override [Width](../../aspose.drawing/bitmap/width/) { get; } | Hämtar bredden, i pixlar, för denna Bitmap. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Clone](../../aspose.drawing/image/clone/)() | Skapar en exakt kopia av denna `Image`. |
| [Clone](../../aspose.drawing/bitmap/clone/#clone)(Rectangle, PixelFormat) | Skapar en kopia av den del av denna Bitmap som definieras av Rectangle-strukturen och med en angiven PixelFormat-enumeration. |
| [Clone](../../aspose.drawing/bitmap/clone/#clone_1)(RectangleF, PixelFormat) | Skapar en kopia av den del av denna Bitmap som definieras med en angiven PixelFormat-enumeration. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | Frigör alla resurser som används av denna `Image`. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | Hämtar gränserna för bilden i den angivna enheten. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | Returnerar antalet ramar för den angivna dimensionen. |
| [GetPixel](../../aspose.drawing/bitmap/getpixel/)(int, int) | Hämtar färgen på den angivna pixeln i denna Bitmap. |
| override [GetPropertyItem](../../aspose.drawing/bitmap/getpropertyitem/)(int) | Hämtar det angivna egenskapsobjektet från denna `Image`. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Returnerar en miniatyr för denna `Image`. |
| [LockBits](../../aspose.drawing/bitmap/lockbits/)(Rectangle, ImageLockMode, PixelFormat) | Låser en Bitmap i systemminnet. |
| [MakeTransparent](../../aspose.drawing/bitmap/maketransparent/#maketransparent)() | Gör den angivna färgen transparent för denna Bitmap. |
| [MakeTransparent](../../aspose.drawing/bitmap/maketransparent/#maketransparent_1)(Color) | Gör den angivna färgen transparent för denna Bitmap. |
| [ReadArgb32Pixels](../../aspose.drawing/bitmap/readargb32pixels/)(int[]) | Läser bitmap-pixlar i ARGB32-format till given array. |
| override [RemovePropertyItem](../../aspose.drawing/bitmap/removepropertyitem/)(int) | Tar bort det angivna egenskapsobjektet från denna Image. |
| override [RotateFlip](../../aspose.drawing/bitmap/rotateflip/)(RotateFlipType) | Denna metod roterar, vänder eller roterar och vänder Image. |
| [Save](../../aspose.drawing/image/save/)(string) | Sparar denna Image till den angivna filen eller strömmen. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageFormat) | Sparar denna bild till den angivna strömmen i det angivna formatet. |
| [Save](../../aspose.drawing/image/save/)(string, ImageFormat) | Sparar denna Image till den angivna filen i det angivna formatet. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Sparar denna bild till den angivna strömmen, med den angivna kodaren och parametrar för bildkodare. |
| [Save](../../aspose.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Sparar denna Image till den angivna filen, med den angivna kodaren och parametrar för bildkodare. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(EncoderParameters) | Lägger till en ram i den fil eller ström som angavs i ett tidigare anrop till någon av Image.Save(...)‑metoderna. Använd denna metod för att spara valda ramar från en flerramig bild till en annan flerramig bild. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(Image, EncoderParameters) | Lägger till en ram i den fil eller ström som angavs i ett tidigare anrop till någon av Image.Save(...)‑metoderna. |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | Väljer den ram som anges av dimensionen och indexet. |
| [SetPixel](../../aspose.drawing/bitmap/setpixel/)(int, int, Color) | Ställer in färgen på den angivna pixeln i denna Bitmap. |
| override [SetPropertyItem](../../aspose.drawing/bitmap/setpropertyitem/)(PropertyItem) | Lagrar ett egenskapsobjekt (en del av metadata) i denna Image. |
| [SetResolution](../../aspose.drawing/bitmap/setresolution/)(float, float) | Ställer in upplösningen för denna Bitmap. |
| [UnlockBits](../../aspose.drawing/bitmap/unlockbits/)(BitmapData) | Låser upp denna Bitmap från systemminnet. |
| [WriteArgb32Pixels](../../aspose.drawing/bitmap/writeargb32pixels/)(int[]) | Skriver pixlar till bitmapen. |

### Se även

* class [Image](../image/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


