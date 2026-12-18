---
title: "Klass ImageCodecInfo"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Aspose.Drawing.Imaging.ImageCodecInfo class. ImageCodecInfo-klassen tillhandahåller de nödvändiga lagringsmedlemmarna och metoderna för att hämta all relevant information om de installerade bildkodarna och avkodarna som kallas codecs. Inte ärftlig"
type: docs
weight: 720
url: /sv/net/aspose.drawing.imaging/imagecodecinfo/
---
## ImageCodecInfo class

Klassen ImageCodecInfo tillhandahåller de nödvändiga lagringsmedlemmarna och metoderna för att hämta all relevant information om de installerade bildkodarna och avkodarna (kallas codecs). Inte ärvbar.

```csharp
public sealed class ImageCodecInfo
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Clsid](../../aspose.drawing.imaging/imagecodecinfo/clsid/) { get; set; } | Hämtar eller anger en Guid-struktur som innehåller ett GUID som identifierar en specifik codec. |
| [CodecName](../../aspose.drawing.imaging/imagecodecinfo/codecname/) { get; set; } | Hämtar eller anger en sträng som innehåller codecens namn. |
| [FilenameExtension](../../aspose.drawing.imaging/imagecodecinfo/filenameextension/) { get; set; } | Hämtar eller anger en sträng som innehåller filnamnstillägget eller tilläggen som används i codecet. Tilläggen separeras med semikolon. |
| [FormatDescription](../../aspose.drawing.imaging/imagecodecinfo/formatdescription/) { get; set; } | Hämtar eller anger en sträng som beskriver codecens filformat. |
| [FormatID](../../aspose.drawing.imaging/imagecodecinfo/formatid/) { get; set; } | Hämtar eller anger en Guid-struktur som innehåller ett GUID som identifierar codecens format. |
| [MimeType](../../aspose.drawing.imaging/imagecodecinfo/mimetype/) { get; set; } | Hämtar eller anger en sträng som innehåller codecens Multipurpose Internet Mail Extensions (MIME)-typ. |
| [SignatureMasks](../../aspose.drawing.imaging/imagecodecinfo/signaturemasks/) { get; set; } | Hämtar eller anger en tvådimensionell byte-array som kan användas som ett filter. |
| [SignaturePatterns](../../aspose.drawing.imaging/imagecodecinfo/signaturepatterns/) { get; set; } | Hämtar eller anger en tvådimensionell byte-array som representerar codecens signatur. |
| [Version](../../aspose.drawing.imaging/imagecodecinfo/version/) { get; set; } | Hämtar eller anger codecens versionsnummer. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [GetImageDecoders](../../aspose.drawing.imaging/imagecodecinfo/getimagedecoders/)() | Returnerar en matris av ImageCodecInfo-objekt som innehåller information om bildavkodare som är inbyggda i GDI+. |
| static [GetImageEncoders](../../aspose.drawing.imaging/imagecodecinfo/getimageencoders/)() | Returnerar en matris av ImageCodecInfo-objekt som innehåller information om bildkodare som är inbyggda i GDI+. |

### Se även

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


