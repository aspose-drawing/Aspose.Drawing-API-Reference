---
title: "Classe ImageCodecInfo"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Classe Aspose.Drawing.Imaging.ImageCodecInfo. La classe ImageCodecInfo fournit les membres de stockage nécessaires et les méthodes pour récupérer toutes les informations pertinentes sur les encodeurs et décodeurs d'images installés appelés codecs. Non héritable."
type: docs
weight: 720
url: /fr/net/aspose.drawing.imaging/imagecodecinfo/
---
## ImageCodecInfo class

La classe ImageCodecInfo fournit les membres de stockage nécessaires et les méthodes pour récupérer toutes les informations pertinentes sur les encodeurs et décodeurs d'image installés (appelés codecs). Non héritable.

```csharp
public sealed class ImageCodecInfo
```

## Propriétés

| Nom | Description |
| --- | --- |
| [Clsid](../../aspose.drawing.imaging/imagecodecinfo/clsid/) { get; set; } | Obtient ou définit une structure Guid qui contient un GUID identifiant un codec spécifique. |
| [CodecName](../../aspose.drawing.imaging/imagecodecinfo/codecname/) { get; set; } | Obtient ou définit une chaîne contenant le nom du codec. |
| [FilenameExtension](../../aspose.drawing.imaging/imagecodecinfo/filenameextension/) { get; set; } | Obtient ou définit une chaîne contenant les extensions de nom de fichier utilisées par le codec. Les extensions sont séparées par des points-virgules. |
| [FormatDescription](../../aspose.drawing.imaging/imagecodecinfo/formatdescription/) { get; set; } | Obtient ou définit une chaîne décrivant le format de fichier du codec. |
| [FormatID](../../aspose.drawing.imaging/imagecodecinfo/formatid/) { get; set; } | Obtient ou définit une structure Guid contenant un GUID qui identifie le format du codec. |
| [MimeType](../../aspose.drawing.imaging/imagecodecinfo/mimetype/) { get; set; } | Obtient ou définit une chaîne contenant le type MIME (Multipurpose Internet Mail Extensions) du codec. |
| [SignatureMasks](../../aspose.drawing.imaging/imagecodecinfo/signaturemasks/) { get; set; } | Obtient ou définit un tableau à deux dimensions d'octets pouvant être utilisé comme filtre. |
| [SignaturePatterns](../../aspose.drawing.imaging/imagecodecinfo/signaturepatterns/) { get; set; } | Obtient ou définit un tableau à deux dimensions d'octets représentant la signature du codec. |
| [Version](../../aspose.drawing.imaging/imagecodecinfo/version/) { get; set; } | Obtient ou définit le numéro de version du codec. |

## Méthodes

| Nom | Description |
| --- | --- |
| static [GetImageDecoders](../../aspose.drawing.imaging/imagecodecinfo/getimagedecoders/)() | Renvoie un tableau d'objets ImageCodecInfo contenant des informations sur les décodeurs d'images intégrés à GDI+. |
| static [GetImageEncoders](../../aspose.drawing.imaging/imagecodecinfo/getimageencoders/)() | Renvoie un tableau d'objets ImageCodecInfo contenant des informations sur les encodeurs d'images intégrés à GDI+. |

### Voir aussi

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


