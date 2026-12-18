---
title: "Klasse Bitmap"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Aspose.Drawing.Bitmap class. Omvat een bitmap die bestaat uit de pixelgegevens voor een grafische afbeelding en de bijbehorende attributen. Een Bitmap is een object dat wordt gebruikt om te werken met afbeeldingen die zijn gedefinieerd door pixelgegevens"
type: docs
weight: 10
url: /nl/net/aspose.drawing/bitmap/
---
## Bitmap class

Omvat een bitmap, die bestaat uit de pixelgegevens voor een grafische afbeelding en de bijbehorende attributen. Een `Bitmap` is een object dat wordt gebruikt om te werken met afbeeldingen die zijn gedefinieerd door pixelgegevens.

```csharp
public class Bitmap : Image
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Bitmap](bitmap/#constructor)(Image) | Initialiseert een nieuwe instantie van de `Bitmap`-klasse vanuit de opgegeven bestaande afbeelding. |
| [Bitmap](bitmap/#constructor_6)(Stream) | Initialiseert een nieuwe instantie van de `Bitmap`-klasse vanuit de opgegeven gegevensstroom. |
| [Bitmap](bitmap/#constructor_8)(string) | Initialiseert een nieuwe instantie van de `Bitmap`-klasse vanuit het opgegeven bestand. |
| [Bitmap](bitmap/#constructor_1)(Image, Size) | Initialiseert een nieuw exemplaar van de `Bitmap` class van de opgegeven bestaande afbeelding, geschaald naar de opgegeven grootte. |
| [Bitmap](bitmap/#constructor_3)(int, int) | Initialiseert een nieuw exemplaar van de `Bitmap` class met de opgegeven grootte. |
| [Bitmap](bitmap/#constructor_7)(Stream, bool) | Initialiseert een nieuwe instantie van de `Bitmap`-klasse vanuit de opgegeven gegevensstroom. |
| [Bitmap](bitmap/#constructor_9)(string, bool) | Initialiseert een nieuwe instantie van de `Bitmap`-klasse vanuit het opgegeven bestand. |
| [Bitmap](bitmap/#constructor_2)(Image, int, int) | Initialiseert een nieuw exemplaar van de `Bitmap` class van de opgegeven bestaande afbeelding, geschaald naar de opgegeven grootte. |
| [Bitmap](bitmap/#constructor_4)(int, int, PixelFormat) | Initialiseert een nieuw exemplaar van de `Bitmap` class met de opgegeven grootte en indeling. |
| [Bitmap](bitmap/#constructor_5)(int, int, int, PixelFormat, int[]) | Initialiseert een nieuw exemplaar van de `Bitmap` class met de opgegeven grootte en pixelgegevens. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | Haalt het gehele getal op dat een bitwise-combinatie van [`ImageFlags`](../../aspose.drawing.imaging/imageflags/) voor deze Image vertegenwoordigt. |
| override [FrameDimensionsList](../../aspose.drawing/bitmap/framedimensionslist/) { get; } | Haalt een array van GUID's op die de afmetingen van frames binnen deze Image vertegenwoordigen. |
| override [Height](../../aspose.drawing/bitmap/height/) { get; } | Haalt de hoogte, in pixels, van deze Bitmap op. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | Haalt de horizontale resolutie, in pixels per inch, van deze Image op. |
| override [Palette](../../aspose.drawing/bitmap/palette/) { get; set; } | Haalt op of stelt het kleurenpalet in dat wordt gebruikt voor deze Image. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | Haalt de breedte en hoogte van deze afbeelding op. |
| override [PixelFormat](../../aspose.drawing/bitmap/pixelformat/) { get; } | Haalt het pixelformaat voor deze Image op. |
| override [PropertyIdList](../../aspose.drawing/bitmap/propertyidlist/) { get; } | Haalt de ID's op van de eigenschapselementen die in deze Image zijn opgeslagen. |
| override [PropertyItems](../../aspose.drawing/bitmap/propertyitems/) { get; } | Haalt alle eigenschapselementen (onderdelen van metadata) op die in deze Image zijn opgeslagen. |
| override [RawFormat](../../aspose.drawing/bitmap/rawformat/) { get; } | Haalt het bestandsformaat van deze Image op. |
| [Size](../../aspose.drawing/image/size/) { get; } | Haalt de breedte en hoogte, in pixels, van deze afbeelding op. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | Haalt op of stelt een object in dat extra gegevens over de afbeelding levert. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | Haalt de verticale resolutie, in pixels per inch, van deze Image op. |
| override [Width](../../aspose.drawing/bitmap/width/) { get; } | Haalt de breedte, in pixels, van deze Bitmap op. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [Clone](../../aspose.drawing/image/clone/)() | Maakt een exacte kopie van deze Image. |
| [Clone](../../aspose.drawing/bitmap/clone/#clone)(Rectangle, PixelFormat) | Maakt een kopie van het gedeelte van deze Bitmap gedefinieerd door de Rectangle-structuur en met een opgegeven PixelFormat-enumeratie. |
| [Clone](../../aspose.drawing/bitmap/clone/#clone_1)(RectangleF, PixelFormat) | Maakt een kopie van het gedeelte van deze Bitmap gedefinieerd met een opgegeven PixelFormat-enumeratie. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | Vrijgeeft alle bronnen die door deze Image worden gebruikt. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | Haalt de grenzen van de afbeelding op in de opgegeven eenheid. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | Geeft het aantal frames van de opgegeven dimensie terug. |
| [GetPixel](../../aspose.drawing/bitmap/getpixel/)(int, int) | Haalt de kleur van de opgegeven pixel in deze Bitmap op. |
| override [GetPropertyItem](../../aspose.drawing/bitmap/getpropertyitem/)(int) | Haalt het opgegeven eigenschapselement op uit deze Image. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Geeft een miniatuur voor deze Image terug. |
| [LockBits](../../aspose.drawing/bitmap/lockbits/)(Rectangle, ImageLockMode, PixelFormat) | Vergrendelt een Bitmap in het systeemgeheugen. |
| [MakeTransparent](../../aspose.drawing/bitmap/maketransparent/#maketransparent)() | Maakt de opgegeven kleur transparant voor deze Bitmap. |
| [MakeTransparent](../../aspose.drawing/bitmap/maketransparent/#maketransparent_1)(Color) | Maakt de opgegeven kleur transparant voor deze Bitmap. |
| [ReadArgb32Pixels](../../aspose.drawing/bitmap/readargb32pixels/)(int[]) | Leest bitmappixels in ARGB32-indeling in een gegeven array. |
| override [RemovePropertyItem](../../aspose.drawing/bitmap/removepropertyitem/)(int) | Verwijdert het opgegeven eigenschapitem uit deze Image. |
| override [RotateFlip](../../aspose.drawing/bitmap/rotateflip/)(RotateFlipType) | Deze methode roteert, spiegelt of roteert en spiegelt de Image. |
| [Save](../../aspose.drawing/image/save/)(string) | Slaat deze Image op in het opgegeven bestand of de stream. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageFormat) | Slaat deze image op in de opgegeven stream in het opgegeven formaat. |
| [Save](../../aspose.drawing/image/save/)(string, ImageFormat) | Slaat deze Image op in het opgegeven bestand in het opgegeven formaat. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Slaat deze image op in de opgegeven stream, met de opgegeven encoder en image encoder parameters. |
| [Save](../../aspose.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Slaat deze Image op in het opgegeven bestand, met de opgegeven encoder en image-encoder parameters. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(EncoderParameters) | Voegt een frame toe aan het bestand of de stream die in een eerdere aanroep van een van de Image.Save(...)‑methoden is opgegeven. Gebruik deze methode om geselecteerde frames van een meer‑frame‑image op te slaan in een andere meer‑frame‑image. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(Image, EncoderParameters) | Voegt een frame toe aan het bestand of de stream die in een eerdere aanroep van een van de Image.Save(...)‑methoden is opgegeven. |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | Selecteert het frame dat is opgegeven door de dimensie en index. |
| [SetPixel](../../aspose.drawing/bitmap/setpixel/)(int, int, Color) | Stelt de kleur van de opgegeven pixel in deze Bitmap in. |
| override [SetPropertyItem](../../aspose.drawing/bitmap/setpropertyitem/)(PropertyItem) | Slaat een eigenschapitem (een stuk metadata) op in deze Image. |
| [SetResolution](../../aspose.drawing/bitmap/setresolution/)(float, float) | Stelt de resolutie voor deze Bitmap in. |
| [UnlockBits](../../aspose.drawing/bitmap/unlockbits/)(BitmapData) | Ontgrendelt deze Bitmap uit het systeemgeheugen. |
| [WriteArgb32Pixels](../../aspose.drawing/bitmap/writeargb32pixels/)(int[]) | Schrijft pixels naar de bitmap. |

### Zie ook

* class [Image](../image/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


