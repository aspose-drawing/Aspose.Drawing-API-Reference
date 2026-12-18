---
title: "Klass Bitmap"
second_title: "Aspose.Drawing för .NET API-referens"
description: "System.Drawing.Bitmap-klass. Inkapslar en bitmap som består av pixeldata för en grafikbild och dess attribut. En Bitmap är ett objekt som används för att arbeta med bilder definierade av pixeldata."
type: docs
weight: 40
url: /sv/net/system.drawing/bitmap/
---
## Bitmap class

Inkapslar en bitmap, som består av pixeldata för en grafikbild och dess attribut. En `Bitmap` är ett objekt som används för att arbeta med bilder definierade av pixeldata.

```csharp
public class Bitmap : Image
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [Bitmap](bitmap/#constructor_3)(Image) | Initierar en ny instans av `Bitmap`-klassen från den angivna befintliga bilden. |
| [Bitmap](bitmap/#constructor_6)(Stream) | Initierar en ny instans av `Bitmap`-klassen från den angivna datastreamen. |
| [Bitmap](bitmap/#constructor_8)(string) | Initierar en ny instans av `Bitmap`-klassen från den angivna filen. |
| [Bitmap](bitmap/#constructor_5)(Image, Size) | Initierar en ny instans av `Bitmap`-klassen från den angivna befintliga bilden, skalad till den angivna storleken. |
| [Bitmap](bitmap/#constructor)(int, int) | Initierar en ny instans av `Bitmap`-klassen med den angivna storleken. |
| [Bitmap](bitmap/#constructor_7)(Stream, bool) | Initierar en ny instans av `Bitmap`-klassen från den angivna datastreamen. |
| [Bitmap](bitmap/#constructor_9)(string, bool) | Initierar en ny instans av `Bitmap`-klassen från den angivna filen. |
| [Bitmap](bitmap/#constructor_4)(Image, int, int) | Initierar en ny instans av `Bitmap`-klassen från den angivna befintliga bilden, skalad till den angivna storleken. |
| [Bitmap](bitmap/#constructor_2)(int, int, PixelFormat) | Initierar en ny instans av `Bitmap`-klassen med den angivna storleken och formatet. |
| [Bitmap](bitmap/#constructor_1)(int, int, int, PixelFormat, int[]) | Initierar en ny instans av `Bitmap`-klassen med den angivna storleken och pixeldata. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Flags](../../system.drawing/image/flags/) { get; } | Hämtar heltalet som representerar en bitvis kombination av [`ImageFlags`](../../system.drawing.imaging/imageflags/) för denna Image. |
| override [FrameDimensionsList](../../system.drawing/bitmap/framedimensionslist/) { get; } | Hämtar en array av GUID:er som representerar dimensionerna för ramar inom denna Image. |
| override [Height](../../system.drawing/bitmap/height/) { get; } | Hämtar höjden, i pixlar, för denna Bitmap. |
| [HorizontalResolution](../../system.drawing/image/horizontalresolution/) { get; } | Hämtar den horisontella upplösningen, i pixlar per tum, för denna Image. |
| override [Palette](../../system.drawing/bitmap/palette/) { get; set; } | Hämtar eller anger färgpaletten som används för denna Image. |
| [PhysicalDimension](../../system.drawing/image/physicaldimension/) { get; } | Hämtar bredden och höjden för denna bild. |
| override [PixelFormat](../../system.drawing/bitmap/pixelformat/) { get; } | Hämtar pixelformatet för denna Image. |
| override [PropertyIdList](../../system.drawing/bitmap/propertyidlist/) { get; } | Hämtar ID:n för de egenskapsobjekt som lagras i denna Image. |
| override [PropertyItems](../../system.drawing/bitmap/propertyitems/) { get; } | Hämtar alla egenskapsobjekt (metadata) som lagras i denna Image. |
| override [RawFormat](../../system.drawing/bitmap/rawformat/) { get; } | Hämtar filformatet för denna Image. |
| [Size](../../system.drawing/image/size/) { get; } | Hämtar bredden och höjden, i pixlar, för denna bild. |
| [Tag](../../system.drawing/image/tag/) { get; set; } | Hämtar eller anger ett objekt som tillhandahåller ytterligare data om bilden. |
| [VerticalResolution](../../system.drawing/image/verticalresolution/) { get; } | Hämtar den vertikala upplösningen, i pixlar per tum, för denna Image. |
| override [Width](../../system.drawing/bitmap/width/) { get; } | Hämtar bredden, i pixlar, för denna Bitmap. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Clone](../../system.drawing/image/clone/)() | Skapar en exakt kopia av denna `Image`. |
| [Clone](../../system.drawing/bitmap/clone/#clone)(Rectangle, PixelFormat) | Skapar en kopia av den del av denna Bitmap som definieras av Rectangle-strukturen och med en angiven PixelFormat-enumeration. |
| [Clone](../../system.drawing/bitmap/clone/#clone_1)(RectangleF, PixelFormat) | Skapar en kopia av den del av denna Bitmap som definieras med en angiven PixelFormat-enumeration. |
| virtual [Dispose](../../system.drawing/image/dispose/)() | Frigör alla resurser som används av denna `Image`. |
| [GetBounds](../../system.drawing/image/getbounds/)(ref GraphicsUnit) | Hämtar gränserna för bilden i den angivna enheten. |
| [GetFrameCount](../../system.drawing/image/getframecount/)(FrameDimension) | Returnerar antalet ramar för den angivna dimensionen. |
| [GetPixel](../../system.drawing/bitmap/getpixel/)(int, int) | Hämtar färgen på den angivna pixeln i denna Bitmap. |
| override [GetPropertyItem](../../system.drawing/bitmap/getpropertyitem/)(int) | Hämtar det angivna egenskapsobjektet från denna `Image`. |
| [GetThumbnailImage](../../system.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Returnerar en miniatyr för denna `Image`. |
| [LockBits](../../system.drawing/bitmap/lockbits/)(Rectangle, ImageLockMode, PixelFormat) | Låser en Bitmap i systemminnet. |
| [MakeTransparent](../../system.drawing/bitmap/maketransparent/#maketransparent)() | Gör den angivna färgen transparent för denna Bitmap. |
| [MakeTransparent](../../system.drawing/bitmap/maketransparent/#maketransparent_1)(Color) | Gör den angivna färgen transparent för denna Bitmap. |
| [ReadArgb32Pixels](../../system.drawing/bitmap/readargb32pixels/)(int[]) | Läser bitmap-pixlar i ARGB32-format till given array. |
| override [RemovePropertyItem](../../system.drawing/bitmap/removepropertyitem/)(int) | Tar bort det angivna egenskapsobjektet från denna Image. |
| override [RotateFlip](../../system.drawing/bitmap/rotateflip/)(RotateFlipType) | Denna metod roterar, vänder eller roterar och vänder Image. |
| [Save](../../system.drawing/image/save/)(string) | Sparar denna Image till den angivna filen eller strömmen. |
| [Save](../../system.drawing/image/save/)(Stream, ImageFormat) | Sparar denna bild till den angivna strömmen i det angivna formatet. |
| [Save](../../system.drawing/image/save/)(string, ImageFormat) | Sparar denna Image till den angivna filen i det angivna formatet. |
| [Save](../../system.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Sparar denna bild till den angivna strömmen, med den angivna kodaren och parametrar för bildkodare. |
| [Save](../../system.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Sparar denna Image till den angivna filen, med den angivna kodaren och parametrar för bildkodare. |
| [SaveAdd](../../system.drawing/image/saveadd/)(EncoderParameters) | Lägger till en ram i den fil eller ström som angavs i ett tidigare anrop till någon av Image.Save(...)‑metoderna. Använd denna metod för att spara valda ramar från en flerramig bild till en annan flerramig bild. |
| [SaveAdd](../../system.drawing/image/saveadd/)(Image, EncoderParameters) | Lägger till en ram i den fil eller ström som angavs i ett tidigare anrop till någon av Image.Save(...)‑metoderna. |
| [SelectActiveFrame](../../system.drawing/image/selectactiveframe/)(FrameDimension, int) | Väljer den ram som anges av dimensionen och indexet. |
| [SetPixel](../../system.drawing/bitmap/setpixel/)(int, int, Color) | Ställer in färgen på den angivna pixeln i denna Bitmap. |
| override [SetPropertyItem](../../system.drawing/bitmap/setpropertyitem/)(PropertyItem) | Lagrar ett egenskapsobjekt (en del av metadata) i denna Image. |
| [SetResolution](../../system.drawing/bitmap/setresolution/)(float, float) | Ställer in upplösningen för denna Bitmap. |
| [UnlockBits](../../system.drawing/bitmap/unlockbits/)(BitmapData) | Låser upp denna Bitmap från systemminnet. |
| [WriteArgb32Pixels](../../system.drawing/bitmap/writeargb32pixels/)(int[]) | Skriver pixlar till bitmapen. |

### Se även

* class [Image](../image/)
* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


