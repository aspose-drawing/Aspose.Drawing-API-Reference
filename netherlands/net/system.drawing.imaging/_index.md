---
title: "System.Drawing.Imaging"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "De Imaging-namespace biedt geavanceerde GDI-afbeeldingsfunctionaliteit. Basisgrafische functionaliteit wordt geleverd door de Drawing-namespace"
type: docs
weight: 40
url: /nl/net/system.drawing.imaging/
---
De Imaging-naamruimte biedt geavanceerde GDI+ beeldverwerkingsfunctionaliteit. Basisgrafische functionaliteit wordt geleverd door de Drawing-naamruimte.

## Klassen

| Klasse | Beschrijving |
| --- | --- |
| [BitmapData](./bitmapdata/) | Specificeert de attributen van een bitmap-afbeelding. De BitmapData class wordt gebruikt door de LockBits- en UnlockBits‑methoden van de Bitmap class. Niet erfbaar. |
| [ColorMap](./colormap/) | Definieert een kaart voor het converteren van kleuren. Diverse methoden van de ImageAttributes class passen afbeeldingskleuren aan met behulp van een kleur-herkaarttabel, die een array van ColorMap‑structuren is. Niet erfbaar. |
| [ColorMatrix](./colormatrix/) | Definieert een 5 x 5 matrix die de coördinaten voor de RGBA-ruimte bevat. Diverse methoden van de ImageAttributes class passen afbeeldingskleuren aan met behulp van een kleurmatrix. Deze class kan niet worden geërfd. |
| [ColorPalette](./colorpalette/) | Definieert een array van kleuren die een kleurenpalet vormen. De kleuren zijn 32‑bit ARGB-kleuren. Niet erfbaar. |
| [Encoder](./encoder/) | Een Encoder-object omvat een wereldwijd unieke identifier (GUID) die de categorie van een afbeelding‑encoderparameter identificeert. |
| [EncoderParameter](./encoderparameter/) | Wordt gebruikt om een waarde, of een array van waarden, door te geven aan een afbeelding-encoder. |
| [EncoderParameters](./encoderparameters/) | Omvat een array van EncoderParameter-objecten. |
| [FrameDimension](./framedimension/) | Biedt eigenschappen die de frame-dimensies van een afbeelding ophalen. Niet erfbaar. |
| [ImageAttributes](./imageattributes/) | Bevat informatie over hoe bitmap- en metafile-kleuren worden gemanipuleerd tijdens het renderen. |
| [ImageCodecInfo](./imagecodecinfo/) | De ImageCodecInfo class biedt de benodigde opslagleden en methoden om alle relevante informatie over de geïnstalleerde afbeelding‑encoders en -decoders (codec genoemd) op te halen. Niet erfbaar. |
| [ImageFormat](./imageformat/) | Specificeert het bestandsformaat van de afbeelding. Niet overerfbaar. |
| [Metafile](./metafile/) | Definieert een grafische metafile. Een metafile bevat records die een reeks grafische bewerkingen beschrijven die kunnen worden opgenomen (geconstrueerd) en afgespeeld (weergegeven). Deze klasse is niet erfbaar. |
| [MetafileHeader](./metafileheader/) | Bevat attributen van een gekoppeld Metafile. Niet erfbaar. |
| [MetaHeader](./metaheader/) | Bevat informatie over een Windows-formaat (WMF) metafile. |
| [PlayRecordCallback](./playrecordcallback/) | Deze delegate wordt niet gebruikt. Voor een voorbeeld van het enumereren van de records van een metafile, zie [`EnumerateMetafile`](../system.drawing/graphics/enumeratemetafile/). |
| [PropertyItem](./propertyitem/) | Omvat een metagegevens‑eigenschap die moet worden opgenomen in een afbeeldingsbestand. Niet erfbaar. |
| [WmfPlaceableFileHeader](./wmfplaceablefileheader/) | Definieert een plaatsbare metafile. Niet overerfbaar. |
## Enumeratie

| Enumeratie | Beschrijving |
| --- | --- |
| [ColorAdjustType](./coloradjusttype/) | Specificeert welke GDI+-objecten kleuraanpassingsinformatie gebruiken. |
| [ColorChannelFlag](./colorchannelflag/) | Specificeert individuele kanalen in de CMYK (cyaan, magenta, geel, zwart) kleurenruimte. Deze enumeratie wordt gebruikt door de methoden [`SetOutputChannel`](../system.drawing.imaging/imageattributes/setoutputchannel/). |
| [ColorMatrixFlag](./colormatrixflag/) | Specificeert de typen afbeeldingen en kleuren die worden beïnvloed door de kleur- en grijstintaanpassingsinstellingen van een ImageAttributes. |
| [EmfPlusRecordType](./emfplusrecordtype/) | Specificeert de methoden die beschikbaar zijn voor gebruik met een metafile om grafische opdrachten te lezen en te schrijven. |
| [EmfType](./emftype/) | Specificeert de aard van de records die in een Enhanced Metafile (EMF)-bestand worden geplaatst. Deze enumeratie wordt gebruikt door verschillende constructors in de Metafile‑klasse. |
| [EncoderValue](./encodervalue/) | Wordt gebruikt om de parameterwaarde op te geven die wordt doorgegeven aan een JPEG- of TIFF-beeldencoder bij gebruik van de EncoderParameters‑methoden. |
| [ImageFlags](./imageflags/) | Specificeert de attributen van de pixelgegevens die in een [`Image`](../system.drawing/image/)‑object zijn opgenomen. De eigenschap Flags retourneert een lid van deze enumeratie. Deze enumeratie heeft een FlagsAttribute‑attribuut dat een bitwise‑combinatie van de ledenwaarden mogelijk maakt. |
| [ImageLockMode](./imagelockmode/) | Specificeert vlaggen die worden doorgegeven aan de flags‑parameter van de methode [`LockBits`](../system.drawing/bitmap/lockbits/). De methode [`LockBits`](../system.drawing/bitmap/lockbits/) vergrendelt een deel van een afbeelding zodat u de pixelgegevens kunt lezen of schrijven. |
| [MetafileFrameUnit](./metafileframeunit/) | Specificeert de meeteenheid voor het rechthoekige gebied dat wordt gebruikt om de grootte en positie van een metafile te bepalen. Dit wordt gespecificeerd tijdens het maken van het Metafile‑object. |
| [MetafileType](./metafiletype/) | Specificeert typen van metafiles. |
| [PixelFormat](./pixelformat/) | Specificeert het formaat van de kleurgegevens voor elke pixel in de afbeelding. |


