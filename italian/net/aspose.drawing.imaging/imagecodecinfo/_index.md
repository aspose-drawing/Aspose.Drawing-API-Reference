---
title: "Classe ImageCodecInfo"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Aspose.Drawing.Imaging.ImageCodecInfo class. La classe ImageCodecInfo fornisce i membri di archiviazione necessari e i metodi per recuperare tutte le informazioni pertinenti sugli encoder e decoder di immagini installati, chiamati codec. Non ereditabile"
type: docs
weight: 720
url: /it/net/aspose.drawing.imaging/imagecodecinfo/
---
## ImageCodecInfo class

La classe ImageCodecInfo fornisce i membri di archiviazione necessari e i metodi per recuperare tutte le informazioni pertinenti sugli encoder e decoder di immagine installati (chiamati codec). Non ereditabile.

```csharp
public sealed class ImageCodecInfo
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Clsid](../../aspose.drawing.imaging/imagecodecinfo/clsid/) { get; set; } | Ottiene o imposta una struttura Guid che contiene un GUID che identifica un codec specifico. |
| [CodecName](../../aspose.drawing.imaging/imagecodecinfo/codecname/) { get; set; } | Ottiene o imposta una stringa che contiene il nome del codec. |
| [FilenameExtension](../../aspose.drawing.imaging/imagecodecinfo/filenameextension/) { get; set; } | Ottiene o imposta una stringa che contiene le estensioni del nome file utilizzate nel codec. Le estensioni sono separate da punti e virgola. |
| [FormatDescription](../../aspose.drawing.imaging/imagecodecinfo/formatdescription/) { get; set; } | Ottiene o imposta una stringa che descrive il formato file del codec. |
| [FormatID](../../aspose.drawing.imaging/imagecodecinfo/formatid/) { get; set; } | Ottiene o imposta una struttura Guid che contiene un GUID che identifica il formato del codec. |
| [MimeType](../../aspose.drawing.imaging/imagecodecinfo/mimetype/) { get; set; } | Ottiene o imposta una stringa che contiene il tipo MIME (Multipurpose Internet Mail Extensions) del codec. |
| [SignatureMasks](../../aspose.drawing.imaging/imagecodecinfo/signaturemasks/) { get; set; } | Ottiene o imposta un array bidimensionale di byte che può essere usato come filtro. |
| [SignaturePatterns](../../aspose.drawing.imaging/imagecodecinfo/signaturepatterns/) { get; set; } | Ottiene o imposta un array bidimensionale di byte che rappresenta la firma del codec. |
| [Version](../../aspose.drawing.imaging/imagecodecinfo/version/) { get; set; } | Ottiene o imposta il numero di versione del codec. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| static [GetImageDecoders](../../aspose.drawing.imaging/imagecodecinfo/getimagedecoders/)() | Restituisce un array di oggetti ImageCodecInfo che contengono informazioni sui decoder di immagini incorporati in GDI+. |
| static [GetImageEncoders](../../aspose.drawing.imaging/imagecodecinfo/getimageencoders/)() | Restituisce un array di oggetti ImageCodecInfo che contengono informazioni sugli encoder di immagini incorporati in GDI+. |

### Vedi anche

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


