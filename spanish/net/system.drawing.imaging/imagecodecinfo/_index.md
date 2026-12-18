---
title: "Clase ImageCodecInfo"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Clase System.Drawing.Imaging.ImageCodecInfo. La clase ImageCodecInfo proporciona los miembros de almacenamiento y métodos necesarios para obtener toda la información pertinente sobre los codificadores y decodificadores de imágenes instalados, llamados códecs. No heredable"
type: docs
weight: 740
url: /es/net/system.drawing.imaging/imagecodecinfo/
---
## ImageCodecInfo class

La clase ImageCodecInfo proporciona los miembros de almacenamiento y métodos necesarios para recuperar toda la información pertinente sobre los codificadores y decodificadores de imagen instalados (llamados codecs). No heredable.

```csharp
public sealed class ImageCodecInfo
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Clsid](../../system.drawing.imaging/imagecodecinfo/clsid/) { get; set; } | Obtiene o establece una estructura Guid que contiene un GUID que identifica un códec específico. |
| [CodecName](../../system.drawing.imaging/imagecodecinfo/codecname/) { get; set; } | Obtiene o establece una cadena que contiene el nombre del códec. |
| [FilenameExtension](../../system.drawing.imaging/imagecodecinfo/filenameextension/) { get; set; } | Obtiene o establece una cadena que contiene la(s) extensión(es) de nombre de archivo usadas en el códec. Las extensiones están separadas por puntos y comas. |
| [FormatDescription](../../system.drawing.imaging/imagecodecinfo/formatdescription/) { get; set; } | Obtiene o establece una cadena que describe el formato de archivo del códec. |
| [FormatID](../../system.drawing.imaging/imagecodecinfo/formatid/) { get; set; } | Obtiene o establece una estructura Guid que contiene un GUID que identifica el formato del códec. |
| [MimeType](../../system.drawing.imaging/imagecodecinfo/mimetype/) { get; set; } | Obtiene o establece una cadena que contiene el tipo MIME (Multipurpose Internet Mail Extensions) del códec. |
| [SignatureMasks](../../system.drawing.imaging/imagecodecinfo/signaturemasks/) { get; set; } | Obtiene o establece una matriz bidimensional de bytes que puede usarse como filtro. |
| [SignaturePatterns](../../system.drawing.imaging/imagecodecinfo/signaturepatterns/) { get; set; } | Obtiene o establece una matriz bidimensional de bytes que representa la firma del códec. |
| [Version](../../system.drawing.imaging/imagecodecinfo/version/) { get; set; } | Obtiene o establece el número de versión del códec. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| static [GetImageDecoders](../../system.drawing.imaging/imagecodecinfo/getimagedecoders/)() | Devuelve una matriz de objetos ImageCodecInfo que contienen información sobre los decodificadores de imágenes incorporados en GDI+. |
| static [GetImageEncoders](../../system.drawing.imaging/imagecodecinfo/getimageencoders/)() | Devuelve una matriz de objetos ImageCodecInfo que contienen información sobre los codificadores de imágenes incorporados en GDI+. |

### Ver también

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


