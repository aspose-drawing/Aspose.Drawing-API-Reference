---
title: "Klasse Bitmap"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "System.Drawing.Bitmap-klasse. Omvat een bitmap die bestaat uit de pixelgegevens voor een grafische afbeelding en de bijbehorende attributen. Een Bitmap is een object dat wordt gebruikt om te werken met afbeeldingen die zijn gedefinieerd door pixelgegevens."
type: docs
weight: 40
url: /nl/net/system.drawing/bitmap/
---
## Bitmap class

Omvat een bitmap, die bestaat uit de pixelgegevens voor een grafische afbeelding en de bijbehorende attributen. Een `Bitmap` is een object dat wordt gebruikt om te werken met afbeeldingen die zijn gedefinieerd door pixelgegevens.

```csharp
public class Bitmap : Image
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Bitmap](bitmap/#constructor_3)(Image) | Initialiseert een nieuwe instantie van de `Bitmap`-klasse vanuit de opgegeven bestaande afbeelding. |
| [Bitmap](bitmap/#constructor_6)(Stream) | Initialiseert een nieuwe instantie van de `Bitmap`-klasse vanuit de opgegeven gegevensstroom. |
| [Bitmap](bitmap/#constructor_8)(string) | Initialiseert een nieuwe instantie van de `Bitmap`-klasse vanuit het opgegeven bestand. |
| [Bitmap](bitmap/#constructor_5)(Image, Size) | Initialiseert een nieuw exemplaar van de `Bitmap` class van de opgegeven bestaande afbeelding, geschaald naar de opgegeven grootte. |
| [Bitmap](bitmap/#constructor)(int, int) | Initialiseert een nieuw exemplaar van de `Bitmap` class met de opgegeven grootte. |
| [Bitmap](bitmap/#constructor_7)(Stream, bool) | Initialiseert een nieuwe instantie van de `Bitmap`-klasse vanuit de opgegeven gegevensstroom. |
| [Bitmap](bitmap/#constructor_9)(string, bool) | Initialiseert een nieuwe instantie van de `Bitmap`-klasse vanuit het opgegeven bestand. |
| [Bitmap](bitmap/#constructor_4)(Image, int, int) | Initialiseert een nieuw exemplaar van de `Bitmap` class van de opgegeven bestaande afbeelding, geschaald naar de opgegeven grootte. |
| [Bitmap](bitmap/#constructor_2)(int, int, PixelFormat) | Initialiseert een nieuw exemplaar van de `Bitmap` class met de opgegeven grootte en indeling. |
| [Bitmap](bitmap/#constructor_1)(int, int, int, PixelFormat, int[]) | Initialiseert een nieuw exemplaar van de `Bitmap` class met de opgegeven grootte en pixelgegevens. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Flags](../../system.drawing/image/flags/) { get; } | Haalt het gehele getal op dat een bitwise-combinatie van [`ImageFlags`](../../system.drawing.imaging/imageflags/) voor deze Image vertegenwoordigt. |
| override [FrameDimensionsList](../../system.drawing/bitmap/framedimensionslist/) { get; } | Haalt een array van GUID's op die de afmetingen van frames binnen deze Image vertegenwoordigen. |
| override [Height](../../system.drawing/bitmap/height/) { get; } | Haalt de hoogte, in pixels, van deze Bitmap op. |
| [HorizontalResolution](../../system.drawing/image/horizontalresolution/) { get; } | Haalt de horizontale resolutie, in pixels per inch, van deze Image op. |
| override [Palette](../../system.drawing/bitmap/palette/) { get; set; } | Haalt op of stelt het kleurenpalet in dat wordt gebruikt voor deze Image. |
| [PhysicalDimension](../../system.drawing/image/physicaldimension/) { get; } | Haalt de breedte en hoogte van deze afbeelding op. |
| override [PixelFormat](../../system.drawing/bitmap/pixelformat/) { get; } | Haalt het pixelformaat voor deze Image op. |
| override [PropertyIdList](../../system.drawing/bitmap/propertyidlist/) { get; } | Haalt de ID's op van de eigenschapselementen die in deze Image zijn opgeslagen. |
| override [PropertyItems](../../system.drawing/bitmap/propertyitems/) { get; } | Haalt alle eigenschapselementen (onderdelen van metadata) op die in deze Image zijn opgeslagen. |
| override [RawFormat](../../system.drawing/bitmap/rawformat/) { get; } | Haalt het bestandsformaat van deze Image op. |
| [Size](../../system.drawing/image/size/) { get; } | Haalt de breedte en hoogte, in pixels, van deze afbeelding op. |
| [Tag](../../system.drawing/image/tag/) { get; set; } | Haalt op of stelt een object in dat extra gegevens over de afbeelding levert. |
| [VerticalResolution](../../system.drawing/image/verticalresolution/) { get; } | Haalt de verticale resolutie, in pixels per inch, van deze Image op. |
| override [Width](../../system.drawing/bitmap/width/) { get; } | Haalt de breedte, in pixels, van deze Bitmap op. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [Clone](../../system.drawing/image/clone/)() | Maakt een exacte kopie van deze Image. |
| [Clone](../../system.drawing/bitmap/clone/#clone)(Rectangle, PixelFormat) | Maakt een kopie van het gedeelte van deze Bitmap gedefinieerd door de Rectangle-structuur en met een opgegeven PixelFormat-enumeratie. |
| [Clone](../../system.drawing/bitmap/clone/#clone_1)(RectangleF, PixelFormat) | Maakt een kopie van het gedeelte van deze Bitmap gedefinieerd met een opgegeven PixelFormat-enumeratie. |
| virtual [Dispose](../../system.drawing/image/dispose/)() | Vrijgeeft alle bronnen die door deze Image worden gebruikt. |
| [GetBounds](../../system.drawing/image/getbounds/)(ref GraphicsUnit) | Haalt de grenzen van de afbeelding op in de opgegeven eenheid. |
| [GetFrameCount](../../system.drawing/image/getframecount/)(FrameDimension) | Geeft het aantal frames van de opgegeven dimensie terug. |
| [GetPixel](../../system.drawing/bitmap/getpixel/)(int, int) | Haalt de kleur van de opgegeven pixel in deze Bitmap op. |
| override [GetPropertyItem](../../system.drawing/bitmap/getpropertyitem/)(int) | Haalt het opgegeven eigenschapselement op uit deze Image. |
| [GetThumbnailImage](../../system.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Geeft een miniatuur voor deze Image terug. |
| [LockBits](../../system.drawing/bitmap/lockbits/)(Rectangle, ImageLockMode, PixelFormat) | Vergrendelt een Bitmap in het systeemgeheugen. |
| [MakeTransparent](../../system.drawing/bitmap/maketransparent/#maketransparent)() | Maakt de opgegeven kleur transparant voor deze Bitmap. |
| [MakeTransparent](../../system.drawing/bitmap/maketransparent/#maketransparent_1)(Color) | Maakt de opgegeven kleur transparant voor deze Bitmap. |
| [ReadArgb32Pixels](../../system.drawing/bitmap/readargb32pixels/)(int[]) | Leest bitmappixels in ARGB32-indeling in een gegeven array. |
| override [RemovePropertyItem](../../system.drawing/bitmap/removepropertyitem/)(int) | Verwijdert het opgegeven eigenschapitem uit deze Image. |
| override [RotateFlip](../../system.drawing/bitmap/rotateflip/)(RotateFlipType) | Deze methode roteert, spiegelt of roteert en spiegelt de Image. |
| [Save](../../system.drawing/image/save/)(string) | Slaat deze Image op in het opgegeven bestand of de stream. |
| [Save](../../system.drawing/image/save/)(Stream, ImageFormat) | Slaat deze image op in de opgegeven stream in het opgegeven formaat. |
| [Save](../../system.drawing/image/save/)(string, ImageFormat) | Slaat deze Image op in het opgegeven bestand in het opgegeven formaat. |
| [Save](../../system.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Slaat deze image op in de opgegeven stream, met de opgegeven encoder en image encoder parameters. |
| [Save](../../system.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Slaat deze Image op in het opgegeven bestand, met de opgegeven encoder en image-encoder parameters. |
| [SaveAdd](../../system.drawing/image/saveadd/)(EncoderParameters) | Voegt een frame toe aan het bestand of de stream die in een eerdere aanroep van een van de Image.Save(...)‑methoden is opgegeven. Gebruik deze methode om geselecteerde frames van een meer‑frame‑image op te slaan in een andere meer‑frame‑image. |
| [SaveAdd](../../system.drawing/image/saveadd/)(Image, EncoderParameters) | Voegt een frame toe aan het bestand of de stream die in een eerdere aanroep van een van de Image.Save(...)‑methoden is opgegeven. |
| [SelectActiveFrame](../../system.drawing/image/selectactiveframe/)(FrameDimension, int) | Selecteert het frame dat is opgegeven door de dimensie en index. |
| [SetPixel](../../system.drawing/bitmap/setpixel/)(int, int, Color) | Stelt de kleur van de opgegeven pixel in deze Bitmap in. |
| override [SetPropertyItem](../../system.drawing/bitmap/setpropertyitem/)(PropertyItem) | Slaat een eigenschapitem (een stuk metadata) op in deze Image. |
| [SetResolution](../../system.drawing/bitmap/setresolution/)(float, float) | Stelt de resolutie voor deze Bitmap in. |
| [UnlockBits](../../system.drawing/bitmap/unlockbits/)(BitmapData) | Ontgrendelt deze Bitmap uit het systeemgeheugen. |
| [WriteArgb32Pixels](../../system.drawing/bitmap/writeargb32pixels/)(int[]) | Schrijft pixels naar de bitmap. |

### Zie ook

* class [Image](../image/)
* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


