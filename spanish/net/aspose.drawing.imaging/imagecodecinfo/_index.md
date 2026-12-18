---
title: "Clase ImageCodecInfo"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Aspose.Drawing.Imaging.ImageCodecInfo class. La clase ImageCodecInfo proporciona los miembros de almacenamiento y métodos necesarios para obtener toda la información pertinente sobre los codificadores y decodificadores de imágenes instalados, llamados códecs. No heredable"
type: docs
weight: 720
url: /es/net/aspose.drawing.imaging/imagecodecinfo/
---
## ImageCodecInfo class

La clase ImageCodecInfo proporciona los miembros de almacenamiento y métodos necesarios para recuperar toda la información pertinente sobre los codificadores y decodificadores de imagen instalados (llamados codecs). No heredable.

```csharp
public sealed class ImageCodecInfo
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Clsid](../../aspose.drawing.imaging/imagecodecinfo/clsid/) { get; set; } | Obtiene o establece una estructura Guid que contiene un GUID que identifica un códec específico. |
| [CodecName](../../aspose.drawing.imaging/imagecodecinfo/codecname/) { get; set; } | Obtiene o establece una cadena que contiene el nombre del códec. |
| [FilenameExtension](../../aspose.drawing.imaging/imagecodecinfo/filenameextension/) { get; set; } | Obtiene o establece una cadena que contiene la(s) extensión(es) de nombre de archivo usadas en el códec. Las extensiones están separadas por puntos y comas. |
| [FormatDescription](../../aspose.drawing.imaging/imagecodecinfo/formatdescription/) { get; set; } | Obtiene o establece una cadena que describe el formato de archivo del códec. |
| [FormatID](../../aspose.drawing.imaging/imagecodecinfo/formatid/) { get; set; } | Obtiene o establece una estructura Guid que contiene un GUID que identifica el formato del códec. |
| [MimeType](../../aspose.drawing.imaging/imagecodecinfo/mimetype/) { get; set; } | Obtiene o establece una cadena que contiene el tipo MIME (Multipurpose Internet Mail Extensions) del códec. |
| [SignatureMasks](../../aspose.drawing.imaging/imagecodecinfo/signaturemasks/) { get; set; } | Obtiene o establece una matriz bidimensional de bytes que puede usarse como filtro. |
| [SignaturePatterns](../../aspose.drawing.imaging/imagecodecinfo/signaturepatterns/) { get; set; } | Obtiene o establece una matriz bidimensional de bytes que representa la firma del códec. |
| [Version](../../aspose.drawing.imaging/imagecodecinfo/version/) { get; set; } | Obtiene o establece el número de versión del códec. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| static [GetImageDecoders](../../aspose.drawing.imaging/imagecodecinfo/getimagedecoders/)() | Devuelve una matriz de objetos ImageCodecInfo que contienen información sobre los decodificadores de imágenes incorporados en GDI+. |
| static [GetImageEncoders](../../aspose.drawing.imaging/imagecodecinfo/getimageencoders/)() | Devuelve una matriz de objetos ImageCodecInfo que contienen información sobre los codificadores de imágenes incorporados en GDI+. |

### Ver también

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


