---
title: "Klasse ImageCodecInfo"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "System.Drawing.Imaging.ImageCodecInfo class. De ImageCodecInfo‑klasse biedt de benodigde opslagleden en methoden om alle relevante informatie over de geïnstalleerde beeld‑encoders en -decoders, codecs genoemd, op te halen. Niet erfbaar"
type: docs
weight: 740
url: /nl/net/system.drawing.imaging/imagecodecinfo/
---
## ImageCodecInfo class

De ImageCodecInfo class biedt de benodigde opslagleden en methoden om alle relevante informatie over de geïnstalleerde afbeelding‑encoders en -decoders (codec genoemd) op te halen. Niet erfbaar.

```csharp
public sealed class ImageCodecInfo
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Clsid](../../system.drawing.imaging/imagecodecinfo/clsid/) { get; set; } | Haalt een Guid‑structuur op of stelt deze in die een GUID bevat die een specifieke codec identificeert. |
| [CodecName](../../system.drawing.imaging/imagecodecinfo/codecname/) { get; set; } | Haalt op of stelt een string in die de naam van het codec bevat. |
| [FilenameExtension](../../system.drawing.imaging/imagecodecinfo/filenameextension/) { get; set; } | Haalt de tekenreeks op of stelt deze in die de bestandsextensie(s) bevat die in de codec worden gebruikt. De extensies worden gescheiden door puntkomma's. |
| [FormatDescription](../../system.drawing.imaging/imagecodecinfo/formatdescription/) { get; set; } | Haalt op of stelt een string in die het bestandsformaat van het codec beschrijft. |
| [FormatID](../../system.drawing.imaging/imagecodecinfo/formatid/) { get; set; } | Haalt een Guid‑structuur op of stelt deze in die een GUID bevat die het formaat van de codec identificeert. |
| [MimeType](../../system.drawing.imaging/imagecodecinfo/mimetype/) { get; set; } | Haalt op of stelt een string in die het Multipurpose Internet Mail Extensions (MIME)-type van het codec bevat. |
| [SignatureMasks](../../system.drawing.imaging/imagecodecinfo/signaturemasks/) { get; set; } | Haalt op of stelt een tweedimensionale byte-array in die als filter kan worden gebruikt. |
| [SignaturePatterns](../../system.drawing.imaging/imagecodecinfo/signaturepatterns/) { get; set; } | Haalt op of stelt een tweedimensionale byte-array in die de handtekening van het codec weergeeft. |
| [Version](../../system.drawing.imaging/imagecodecinfo/version/) { get; set; } | Haalt op of stelt het versienummer van het codec in. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| static [GetImageDecoders](../../system.drawing.imaging/imagecodecinfo/getimagedecoders/)() | Retourneert een array van ImageCodecInfo‑objecten die informatie bevatten over de in GDI+ ingebouwde beeld‑decoders. |
| static [GetImageEncoders](../../system.drawing.imaging/imagecodecinfo/getimageencoders/)() | Retourneert een array van ImageCodecInfo‑objecten die informatie bevatten over de in GDI+ ingebouwde beeld‑encoders. |

### Zie ook

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


