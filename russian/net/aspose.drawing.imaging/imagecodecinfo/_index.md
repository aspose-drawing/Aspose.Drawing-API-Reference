---
title: "Класс ImageCodecInfo"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Класс Aspose.Drawing.Imaging.ImageCodecInfo. Класс ImageCodecInfo предоставляет необходимые члены хранения и методы для получения всей соответствующей информации об установленных кодерах и декодерах изображений, называемых кодеками. Не наследуемый"
type: docs
weight: 720
url: /ru/net/aspose.drawing.imaging/imagecodecinfo/
---
## ImageCodecInfo class

Класс ImageCodecInfo предоставляет необходимые члены хранения и методы для получения всей соответствующей информации об установленных кодировщиках и декодерах изображений (называемых кодеками). Не наследуется.

```csharp
public sealed class ImageCodecInfo
```

## Свойства

| Имя | Описание |
| --- | --- |
| [Clsid](../../aspose.drawing.imaging/imagecodecinfo/clsid/) { get; set; } | Получает или задает структуру Guid, содержащую GUID, идентифицирующий конкретный кодек. |
| [CodecName](../../aspose.drawing.imaging/imagecodecinfo/codecname/) { get; set; } | Получает или задает строку, содержащую название кодека. |
| [FilenameExtension](../../aspose.drawing.imaging/imagecodecinfo/filenameextension/) { get; set; } | Получает или задает строку, содержащую расширения имён файлов, используемые в кодеке. Расширения разделяются точкой с запятой. |
| [FormatDescription](../../aspose.drawing.imaging/imagecodecinfo/formatdescription/) { get; set; } | Получает или задает строку, описывающую файловый формат кодека. |
| [FormatID](../../aspose.drawing.imaging/imagecodecinfo/formatid/) { get; set; } | Получает или задает структуру Guid, содержащую GUID, идентифицирующий формат кодека. |
| [MimeType](../../aspose.drawing.imaging/imagecodecinfo/mimetype/) { get; set; } | Получает или задает строку, содержащую тип MIME (Multipurpose Internet Mail Extensions) кодека. |
| [SignatureMasks](../../aspose.drawing.imaging/imagecodecinfo/signaturemasks/) { get; set; } | Получает или задает двумерный массив байтов, который может использоваться как фильтр. |
| [SignaturePatterns](../../aspose.drawing.imaging/imagecodecinfo/signaturepatterns/) { get; set; } | Получает или задает двумерный массив байтов, представляющий сигнатуру кодека. |
| [Version](../../aspose.drawing.imaging/imagecodecinfo/version/) { get; set; } | Получает или задает номер версии кодека. |

## Методы

| Имя | Описание |
| --- | --- |
| static [GetImageDecoders](../../aspose.drawing.imaging/imagecodecinfo/getimagedecoders/)() | Возвращает массив объектов ImageCodecInfo, содержащих информацию о декодерах изображений, встроенных в GDI+. |
| static [GetImageEncoders](../../aspose.drawing.imaging/imagecodecinfo/getimageencoders/)() | Возвращает массив объектов ImageCodecInfo, содержащих информацию о кодировщиках изображений, встроенных в GDI+. |

### См. также

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


