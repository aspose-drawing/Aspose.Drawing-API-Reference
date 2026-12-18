---
title: "Class Image"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Aspose.Drawing.Image class. Een abstracte basisklasse die functionaliteit biedt voor de afstammelingen van Bitmap en Metafile"
type: docs
weight: 550
url: /nl/net/aspose.drawing/image/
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
| [Flags](../../aspose.drawing/image/flags/) { get; } | Haalt het gehele getal op dat een bitwise-combinatie van [`ImageFlags`](../../aspose.drawing.imaging/imageflags/) voor deze Image vertegenwoordigt. |
| abstract [FrameDimensionsList](../../aspose.drawing/image/framedimensionslist/) { get; } | Haalt een array van GUID's op die de afmetingen van frames binnen deze Image vertegenwoordigen. |
| abstract [Height](../../aspose.drawing/image/height/) { get; } | Haalt de hoogte, in pixels, van deze Image op. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | Haalt de horizontale resolutie, in pixels per inch, van deze Image op. |
| abstract [Palette](../../aspose.drawing/image/palette/) { get; set; } | Haalt op of stelt het kleurenpalet in dat wordt gebruikt voor deze Image. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | Haalt de breedte en hoogte van deze afbeelding op. |
| abstract [PixelFormat](../../aspose.drawing/image/pixelformat/) { get; } | Haalt het pixelformaat voor deze Image op. |
| abstract [PropertyIdList](../../aspose.drawing/image/propertyidlist/) { get; } | Haalt de ID's op van de eigenschapselementen die in deze Image zijn opgeslagen. |
| abstract [PropertyItems](../../aspose.drawing/image/propertyitems/) { get; } | Haalt alle eigenschapselementen (onderdelen van metadata) op die in deze Image zijn opgeslagen. |
| abstract [RawFormat](../../aspose.drawing/image/rawformat/) { get; } | Haalt het bestandsformaat van deze Image op. |
| [Size](../../aspose.drawing/image/size/) { get; } | Haalt de breedte en hoogte, in pixels, van deze afbeelding op. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | Haalt op of stelt een object in dat extra gegevens over de afbeelding levert. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | Haalt de verticale resolutie, in pixels per inch, van deze Image op. |
| abstract [Width](../../aspose.drawing/image/width/) { get; } | Haalt de breedte, in pixels, van deze Image op. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| static [FromFile](../../aspose.drawing/image/fromfile/)(string) | Maakt een Image aan vanuit het opgegeven bestand. |
| static [FromStream](../../aspose.drawing/image/fromstream/#fromstream)(Stream) | Maakt een Image aan vanuit de opgegeven datastroom. |
| static [FromStream](../../aspose.drawing/image/fromstream/#fromstream_1)(Stream, bool) | Maakt een Image aan vanuit de opgegeven datastroom, eventueel met gebruik van ingebedde kleurbeheerinformatie in die stroom. |
| [Clone](../../aspose.drawing/image/clone/)() | Maakt een exacte kopie van deze Image. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | Vrijgeeft alle bronnen die door deze Image worden gebruikt. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | Haalt de grenzen van de afbeelding op in de opgegeven eenheid. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | Geeft het aantal frames van de opgegeven dimensie terug. |
| abstract [GetPropertyItem](../../aspose.drawing/image/getpropertyitem/)(int) | Haalt het opgegeven eigenschapselement op uit deze Image. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Geeft een miniatuur voor deze Image terug. |
| abstract [RemovePropertyItem](../../aspose.drawing/image/removepropertyitem/)(int) | Verwijdert het opgegeven eigenschapitem uit deze Image. |
| abstract [RotateFlip](../../aspose.drawing/image/rotateflip/)(RotateFlipType) | Deze methode roteert, spiegelt of roteert en spiegelt de Image. |
| [Save](../../aspose.drawing/image/save/#save_2)(string) | Slaat deze Image op in het opgegeven bestand of de stream. |
| [Save](../../aspose.drawing/image/save/#save_1)(Stream, ImageFormat) | Slaat deze image op in de opgegeven stream in het opgegeven formaat. |
| [Save](../../aspose.drawing/image/save/#save_4)(string, ImageFormat) | Slaat deze Image op in het opgegeven bestand in het opgegeven formaat. |
| [Save](../../aspose.drawing/image/save/#save)(Stream, ImageCodecInfo, EncoderParameters) | Slaat deze image op in de opgegeven stream, met de opgegeven encoder en image encoder parameters. |
| [Save](../../aspose.drawing/image/save/#save_3)(string, ImageCodecInfo, EncoderParameters) | Slaat deze Image op in het opgegeven bestand, met de opgegeven encoder en image-encoder parameters. |
| [SaveAdd](../../aspose.drawing/image/saveadd/#saveadd_1)(EncoderParameters) | Voegt een frame toe aan het bestand of de stream die in een eerdere aanroep van een van de Image.Save(...)‑methoden is opgegeven. Gebruik deze methode om geselecteerde frames van een meer‑frame‑image op te slaan in een andere meer‑frame‑image. |
| [SaveAdd](../../aspose.drawing/image/saveadd/#saveadd)(Image, EncoderParameters) | Voegt een frame toe aan het bestand of de stream die in een eerdere aanroep van een van de Image.Save(...)‑methoden is opgegeven. |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | Selecteert het frame dat is opgegeven door de dimensie en index. |
| abstract [SetPropertyItem](../../aspose.drawing/image/setpropertyitem/)(PropertyItem) | Slaat een eigenschapitem (een stuk metadata) op in deze Image. |
| static [FromHbitmap](../../aspose.drawing/image/fromhbitmap/)(IntPtr) | Maakt een Bitmap aan vanuit een handle naar een GDI‑bitmap. |
| static [GetPixelFormatSize](../../aspose.drawing/image/getpixelformatsize/)(PixelFormat) | Retourneert de kleurdiepte, in aantal bits per pixel, van het opgegeven pixelformaat. |
| static [IsAlphaPixelFormat](../../aspose.drawing/image/isalphapixelformat/)(PixelFormat) | Retourneert een waarde die aangeeft of het pixelformaat voor deze Image alfa‑informatie bevat. |

## Andere leden

| Naam | Beschrijving |
| --- | --- |
| delegate [GetThumbnailImageAbort](../../aspose.drawing/image.getthumbnailimageabort) | Biedt een callback‑methode om te bepalen wanneer de [`GetThumbnailImage`](./getthumbnailimage/)‑methode voortijdig de uitvoering moet annuleren. |

### Zie ook

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


