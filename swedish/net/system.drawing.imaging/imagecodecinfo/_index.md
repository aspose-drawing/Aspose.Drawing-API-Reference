---
title: "Klass ImageCodecInfo"
second_title: "Aspose.Drawing för .NET API-referens"
description: "System.Drawing.Imaging.ImageCodecInfo klass. ImageCodecInfo‑klassen tillhandahåller de nödvändiga lagringsmedlemmarna och metoderna för att hämta all relevant information om de installerade bildkodarna och avkodarna som kallas codecs. Ej ärvbar."
type: docs
weight: 740
url: /sv/net/system.drawing.imaging/imagecodecinfo/
---
## ImageCodecInfo class

Klassen ImageCodecInfo tillhandahåller de nödvändiga lagringsmedlemmarna och metoderna för att hämta all relevant information om de installerade bildkodarna och avkodarna (kallas codecs). Inte ärvbar.

```csharp
public sealed class ImageCodecInfo
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Clsid](../../system.drawing.imaging/imagecodecinfo/clsid/) { get; set; } | Hämtar eller anger en Guid-struktur som innehåller ett GUID som identifierar en specifik codec. |
| [CodecName](../../system.drawing.imaging/imagecodecinfo/codecname/) { get; set; } | Hämtar eller anger en sträng som innehåller codecens namn. |
| [FilenameExtension](../../system.drawing.imaging/imagecodecinfo/filenameextension/) { get; set; } | Hämtar eller anger en sträng som innehåller filnamnstillägget eller tilläggen som används i codecet. Tilläggen separeras med semikolon. |
| [FormatDescription](../../system.drawing.imaging/imagecodecinfo/formatdescription/) { get; set; } | Hämtar eller anger en sträng som beskriver codecens filformat. |
| [FormatID](../../system.drawing.imaging/imagecodecinfo/formatid/) { get; set; } | Hämtar eller anger en Guid-struktur som innehåller ett GUID som identifierar codecens format. |
| [MimeType](../../system.drawing.imaging/imagecodecinfo/mimetype/) { get; set; } | Hämtar eller anger en sträng som innehåller codecens Multipurpose Internet Mail Extensions (MIME)-typ. |
| [SignatureMasks](../../system.drawing.imaging/imagecodecinfo/signaturemasks/) { get; set; } | Hämtar eller anger en tvådimensionell byte-array som kan användas som ett filter. |
| [SignaturePatterns](../../system.drawing.imaging/imagecodecinfo/signaturepatterns/) { get; set; } | Hämtar eller anger en tvådimensionell byte-array som representerar codecens signatur. |
| [Version](../../system.drawing.imaging/imagecodecinfo/version/) { get; set; } | Hämtar eller anger codecens versionsnummer. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [GetImageDecoders](../../system.drawing.imaging/imagecodecinfo/getimagedecoders/)() | Returnerar en matris av ImageCodecInfo-objekt som innehåller information om bildavkodare som är inbyggda i GDI+. |
| static [GetImageEncoders](../../system.drawing.imaging/imagecodecinfo/getimageencoders/)() | Returnerar en matris av ImageCodecInfo-objekt som innehåller information om bildkodare som är inbyggda i GDI+. |

### Se även

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


