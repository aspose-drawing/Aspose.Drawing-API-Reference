---
title: "Class Image"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "System.Drawing.Image-klasse. Een abstracte basisklasse die functionaliteit biedt voor de afgeleide klassen Bitmap en Metafile"
type: docs
weight: 570
url: /nl/net/system.drawing/image/
---
## Image class

Een abstracte basisklasse die functionaliteit biedt voor de afgeleide klassen Bitmap en Metafile.

```csharp
public abstract class Image : IDisposable
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Image](image/)() | Initialiseert een nieuw exemplaar van de `Image`-klasse. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Flags](../../system.drawing/image/flags/) { get; } | Haalt het gehele getal op dat een bitwise-combinatie van [`ImageFlags`](../../system.drawing.imaging/imageflags/) voor deze Image vertegenwoordigt. |
| abstract [FrameDimensionsList](../../system.drawing/image/framedimensionslist/) { get; } | Haalt een array van GUID's op die de afmetingen van frames binnen deze Image vertegenwoordigen. |
| abstract [Height](../../system.drawing/image/height/) { get; } | Haalt de hoogte, in pixels, van deze Image op. |
| [HorizontalResolution](../../system.drawing/image/horizontalresolution/) { get; } | Haalt de horizontale resolutie, in pixels per inch, van deze Image op. |
| abstract [Palette](../../system.drawing/image/palette/) { get; set; } | Haalt op of stelt het kleurenpalet in dat wordt gebruikt voor deze Image. |
| [PhysicalDimension](../../system.drawing/image/physicaldimension/) { get; } | Haalt de breedte en hoogte van deze afbeelding op. |
| abstract [PixelFormat](../../system.drawing/image/pixelformat/) { get; } | Haalt het pixelformaat voor deze Image op. |
| abstract [PropertyIdList](../../system.drawing/image/propertyidlist/) { get; } | Haalt de ID's op van de eigenschapselementen die in deze Image zijn opgeslagen. |
| abstract [PropertyItems](../../system.drawing/image/propertyitems/) { get; } | Haalt alle eigenschapselementen (onderdelen van metadata) op die in deze Image zijn opgeslagen. |
| abstract [RawFormat](../../system.drawing/image/rawformat/) { get; } | Haalt het bestandsformaat van deze Image op. |
| [Size](../../system.drawing/image/size/) { get; } | Haalt de breedte en hoogte, in pixels, van deze afbeelding op. |
| [Tag](../../system.drawing/image/tag/) { get; set; } | Haalt op of stelt een object in dat extra gegevens over de afbeelding levert. |
| [VerticalResolution](../../system.drawing/image/verticalresolution/) { get; } | Haalt de verticale resolutie, in pixels per inch, van deze Image op. |
| abstract [Width](../../system.drawing/image/width/) { get; } | Haalt de breedte, in pixels, van deze Image op. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| static [FromFile](../../system.drawing/image/fromfile/)(string) | Maakt een Image aan vanuit het opgegeven bestand. |
| static [FromStream](../../system.drawing/image/fromstream/#fromstream)(Stream) | Maakt een Image aan vanuit de opgegeven datastroom. |
| static [FromStream](../../system.drawing/image/fromstream/#fromstream_1)(Stream, bool) | Maakt een Image aan vanuit de opgegeven datastroom, eventueel met gebruik van ingebedde kleurbeheerinformatie in die stroom. |
| [Clone](../../system.drawing/image/clone/)() | Maakt een exacte kopie van deze Image. |
| virtual [Dispose](../../system.drawing/image/dispose/)() | Vrijgeeft alle bronnen die door deze Image worden gebruikt. |
| [GetBounds](../../system.drawing/image/getbounds/)(ref GraphicsUnit) | Haalt de grenzen van de afbeelding op in de opgegeven eenheid. |
| [GetFrameCount](../../system.drawing/image/getframecount/)(FrameDimension) | Geeft het aantal frames van de opgegeven dimensie terug. |
| abstract [GetPropertyItem](../../system.drawing/image/getpropertyitem/)(int) | Haalt het opgegeven eigenschapselement op uit deze Image. |
| [GetThumbnailImage](../../system.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Geeft een miniatuur voor deze Image terug. |
| abstract [RemovePropertyItem](../../system.drawing/image/removepropertyitem/)(int) | Verwijdert het opgegeven eigenschapitem uit deze Image. |
| abstract [RotateFlip](../../system.drawing/image/rotateflip/)(RotateFlipType) | Deze methode roteert, spiegelt of roteert en spiegelt de Image. |
| [Save](../../system.drawing/image/save/#save_2)(string) | Slaat deze Image op in het opgegeven bestand of de stream. |
| [Save](../../system.drawing/image/save/#save_1)(Stream, ImageFormat) | Slaat deze image op in de opgegeven stream in het opgegeven formaat. |
| [Save](../../system.drawing/image/save/#save_4)(string, ImageFormat) | Slaat deze Image op in het opgegeven bestand in het opgegeven formaat. |
| [Save](../../system.drawing/image/save/#save)(Stream, ImageCodecInfo, EncoderParameters) | Slaat deze image op in de opgegeven stream, met de opgegeven encoder en image encoder parameters. |
| [Save](../../system.drawing/image/save/#save_3)(string, ImageCodecInfo, EncoderParameters) | Slaat deze Image op in het opgegeven bestand, met de opgegeven encoder en image-encoder parameters. |
| [SaveAdd](../../system.drawing/image/saveadd/#saveadd_1)(EncoderParameters) | Voegt een frame toe aan het bestand of de stream die in een eerdere aanroep van een van de Image.Save(...)‑methoden is opgegeven. Gebruik deze methode om geselecteerde frames van een meer‑frame‑image op te slaan in een andere meer‑frame‑image. |
| [SaveAdd](../../system.drawing/image/saveadd/#saveadd)(Image, EncoderParameters) | Voegt een frame toe aan het bestand of de stream die in een eerdere aanroep van een van de Image.Save(...)‑methoden is opgegeven. |
| [SelectActiveFrame](../../system.drawing/image/selectactiveframe/)(FrameDimension, int) | Selecteert het frame dat is opgegeven door de dimensie en index. |
| abstract [SetPropertyItem](../../system.drawing/image/setpropertyitem/)(PropertyItem) | Slaat een eigenschapitem (een stuk metadata) op in deze Image. |
| static [FromHbitmap](../../system.drawing/image/fromhbitmap/)(IntPtr) | Maakt een Bitmap aan vanuit een handle naar een GDI‑bitmap. |
| static [GetPixelFormatSize](../../system.drawing/image/getpixelformatsize/)(PixelFormat) | Retourneert de kleurdiepte, in aantal bits per pixel, van het opgegeven pixelformaat. |
| static [IsAlphaPixelFormat](../../system.drawing/image/isalphapixelformat/)(PixelFormat) | Retourneert een waarde die aangeeft of het pixelformaat voor deze Image alfa‑informatie bevat. |

## Andere leden

| Naam | Beschrijving |
| --- | --- |
| delegate [GetThumbnailImageAbort](../../system.drawing/image.getthumbnailimageabort) | Biedt een callback‑methode om te bepalen wanneer de [`GetThumbnailImage`](./getthumbnailimage/)‑methode voortijdig de uitvoering moet annuleren. |

### Zie ook

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


