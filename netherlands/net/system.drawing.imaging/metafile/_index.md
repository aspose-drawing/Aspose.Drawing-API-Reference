---
title: "Class Metafile"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "System.Drawing.Imaging.Metafile class. Definieert een grafische metafile. Een metafile bevat records die een reeks grafische bewerkingen beschrijven die kunnen worden opgenomen, geconstrueerd en afgespeeld of weergegeven. Deze class is niet erfbaar"
type: docs
weight: 790
url: /nl/net/system.drawing.imaging/metafile/
---
## Metafile class

Definieert een grafische metafile. Een metafile bevat records die een reeks grafische bewerkingen beschrijven die kunnen worden opgenomen (geconstrueerd) en afgespeeld (weergegeven). Deze klasse is niet erfbaar.

```csharp
public sealed class Metafile : Image
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Metafile](metafile/#constructor_2)(Stream) | Initialiseert een nieuw exemplaar van de `Metafile` class vanuit de opgegeven gegevensstroom. |
| [Metafile](metafile/#constructor_6)(string) | Initialiseert een nieuw exemplaar van de `Metafile` class vanuit de opgegeven bestandsnaam. |
| [Metafile](metafile/#constructor)(IntPtr, bool) | Initialiseert een nieuw exemplaar van de `Metafile` class vanuit de opgegeven handle. |
| [Metafile](metafile/#constructor_1)(IntPtr, EmfType) | Initialiseert een nieuw exemplaar van de `Metafile` class vanuit de opgegeven handle naar een apparaatcontext en een EmfType‑enumeratie die het formaat van de Metafile specificeert. |
| [Metafile](metafile/#constructor_3)(Stream, IntPtr) | Initialiseert een nieuw exemplaar van de `Metafile` class vanuit de opgegeven gegevensstroom en een Windows‑handle naar een apparaatcontext. /&gt;. |
| [Metafile](metafile/#constructor_7)(string, IntPtr) | Initialiseert een nieuw exemplaar van de `Metafile` class vanuit de opgegeven bestandsnaam. |
| [Metafile](metafile/#constructor_4)(Stream, IntPtr, EmfType) | Initialiseert een nieuw exemplaar van de `Metafile` class vanuit de opgegeven gegevensstroom, een Windows‑handle naar een apparaatcontext, en een EmfType‑enumeratie die het formaat van de Metafile specificeert. |
| [Metafile](metafile/#constructor_5)(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) | Initialiseert een nieuw exemplaar van de `Metafile` class vanuit de opgegeven gegevensstroom, een Windows‑handle naar een apparaatcontext, en een EmfType‑enumeratie die het formaat van de Metafile specificeert. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Flags](../../system.drawing/image/flags/) { get; } | Haalt het geheel getal op dat een bitwise‑combinatie van [`ImageFlags`](../imageflags/) voor deze afbeelding vertegenwoordigt. |
| override [FrameDimensionsList](../../system.drawing.imaging/metafile/framedimensionslist/) { get; } | Haalt een array van GUID's op die de afmetingen van frames binnen deze Image vertegenwoordigen. |
| override [Height](../../system.drawing.imaging/metafile/height/) { get; } | Haalt de hoogte, in pixels, van deze Metafile op. |
| [HorizontalResolution](../../system.drawing/image/horizontalresolution/) { get; } | Haalt de horizontale resolutie, in pixels per inch, van deze Image op. |
| override [Palette](../../system.drawing.imaging/metafile/palette/) { get; set; } | Haalt op of stelt het kleurenpalet in dat wordt gebruikt voor deze Image. |
| [PhysicalDimension](../../system.drawing/image/physicaldimension/) { get; } | Haalt de breedte en hoogte van deze afbeelding op. |
| override [PixelFormat](../../system.drawing.imaging/metafile/pixelformat/) { get; } | Haalt het pixelformaat voor deze Image op. |
| override [PropertyIdList](../../system.drawing.imaging/metafile/propertyidlist/) { get; } | Haalt de ID's op van de eigenschapselementen die in deze Image zijn opgeslagen. |
| override [PropertyItems](../../system.drawing.imaging/metafile/propertyitems/) { get; } | Haalt alle eigenschapselementen (onderdelen van metadata) op die in deze Image zijn opgeslagen. |
| override [RawFormat](../../system.drawing.imaging/metafile/rawformat/) { get; } | Haalt het bestandsformaat van deze Image op. |
| [Size](../../system.drawing/image/size/) { get; } | Haalt de breedte en hoogte, in pixels, van deze afbeelding op. |
| [Tag](../../system.drawing/image/tag/) { get; set; } | Haalt op of stelt een object in dat extra gegevens over de afbeelding levert. |
| [VerticalResolution](../../system.drawing/image/verticalresolution/) { get; } | Haalt de verticale resolutie, in pixels per inch, van deze Image op. |
| override [Width](../../system.drawing.imaging/metafile/width/) { get; } | Haalt de breedte, in pixels, van deze Metafile op. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [Clone](../../system.drawing/image/clone/)() | Maakt een exacte kopie van deze Image. |
| virtual [Dispose](../../system.drawing/image/dispose/)() | Vrijgeeft alle bronnen die door deze Image worden gebruikt. |
| [GetBounds](../../system.drawing/image/getbounds/)(ref GraphicsUnit) | Haalt de grenzen van de afbeelding op in de opgegeven eenheid. |
| [GetFrameCount](../../system.drawing/image/getframecount/)(FrameDimension) | Geeft het aantal frames van de opgegeven dimensie terug. |
| [GetHenhmetafile](../../system.drawing.imaging/metafile/gethenhmetafile/)() | Retourneert een Windows‑handle naar een enhanced Metafile. |
| [GetMetafileHeader](../../system.drawing.imaging/metafile/getmetafileheader/)() | Retourneert de MetafileHeader die bij deze Metafile hoort. |
| override [GetPropertyItem](../../system.drawing.imaging/metafile/getpropertyitem/)(int) | Haalt het opgegeven eigenschapselement op uit deze Image. |
| [GetThumbnailImage](../../system.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Geeft een miniatuur voor deze Image terug. |
| [PlayRecord](../../system.drawing.imaging/metafile/playrecord/)(EmfPlusRecordType, int, int, byte[]) | Speelt een individueel metafile‑record af. |
| override [RemovePropertyItem](../../system.drawing.imaging/metafile/removepropertyitem/)(int) | Verwijdert het opgegeven eigenschapitem uit deze Image. |
| override [RotateFlip](../../system.drawing.imaging/metafile/rotateflip/)(RotateFlipType) | Deze methode roteert, spiegelt of roteert en spiegelt de Image. |
| [Save](../../system.drawing/image/save/)(string) | Slaat deze Image op in het opgegeven bestand of de stream. |
| [Save](../../system.drawing/image/save/)(Stream, ImageFormat) | Slaat deze image op in de opgegeven stream in het opgegeven formaat. |
| [Save](../../system.drawing/image/save/)(string, ImageFormat) | Slaat deze Image op in het opgegeven bestand in het opgegeven formaat. |
| [Save](../../system.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Slaat deze image op in de opgegeven stream, met de opgegeven encoder en image encoder parameters. |
| [Save](../../system.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Slaat deze Image op in het opgegeven bestand, met de opgegeven encoder en image-encoder parameters. |
| [SaveAdd](../../system.drawing/image/saveadd/)(EncoderParameters) | Voegt een frame toe aan het bestand of de stream die in een eerdere aanroep van een van de Image.Save(...)‑methoden is opgegeven. Gebruik deze methode om geselecteerde frames van een meer‑frame‑image op te slaan in een andere meer‑frame‑image. |
| [SaveAdd](../../system.drawing/image/saveadd/)(Image, EncoderParameters) | Voegt een frame toe aan het bestand of de stream die in een eerdere aanroep van een van de Image.Save(...)‑methoden is opgegeven. |
| [SelectActiveFrame](../../system.drawing/image/selectactiveframe/)(FrameDimension, int) | Selecteert het frame dat is opgegeven door de dimensie en index. |
| override [SetPropertyItem](../../system.drawing.imaging/metafile/setpropertyitem/)(PropertyItem) | Slaat een eigenschapitem (een stuk metadata) op in deze Image. |
| static [GetMetafileHeader](../../system.drawing.imaging/metafile/getmetafileheader/#getmetafileheader)(Stream) | Retourneert de MetafileHeader die bij de opgegeven Metafile hoort. |
| static [GetMetafileHeader](../../system.drawing.imaging/metafile/getmetafileheader/#getmetafileheader_1)(string) | Retourneert de MetafileHeader die bij de opgegeven Metafile hoort. |

### Zie ook

* class [Image](../../system.drawing/image/)
* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


