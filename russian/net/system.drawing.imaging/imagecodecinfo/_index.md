---
title: "Класс ImageCodecInfo"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Класс System.Drawing.Imaging.ImageCodecInfo. Класс ImageCodecInfo предоставляет необходимые члены хранения и методы для получения всей соответствующей информации об установленных кодеках изображений (энкодерах и декодерах). Не наследуемый"
type: docs
weight: 740
url: /ru/net/system.drawing.imaging/imagecodecinfo/
---
## ImageCodecInfo class

Класс ImageCodecInfo предоставляет необходимые члены хранения и методы для получения всей соответствующей информации об установленных кодировщиках и декодерах изображений (называемых кодеками). Не наследуется.

```csharp
public sealed class ImageCodecInfo
```

## Свойства

| Имя | Описание |
| --- | --- |
| [Clsid](../../system.drawing.imaging/imagecodecinfo/clsid/) { get; set; } | Получает или задает структуру Guid, содержащую GUID, идентифицирующий конкретный кодек. |
| [CodecName](../../system.drawing.imaging/imagecodecinfo/codecname/) { get; set; } | Получает или задает строку, содержащую название кодека. |
| [FilenameExtension](../../system.drawing.imaging/imagecodecinfo/filenameextension/) { get; set; } | Получает или задает строку, содержащую расширения имён файлов, используемые в кодеке. Расширения разделяются точкой с запятой. |
| [FormatDescription](../../system.drawing.imaging/imagecodecinfo/formatdescription/) { get; set; } | Получает или задает строку, описывающую файловый формат кодека. |
| [FormatID](../../system.drawing.imaging/imagecodecinfo/formatid/) { get; set; } | Получает или задает структуру Guid, содержащую GUID, идентифицирующий формат кодека. |
| [MimeType](../../system.drawing.imaging/imagecodecinfo/mimetype/) { get; set; } | Получает или задает строку, содержащую тип MIME (Multipurpose Internet Mail Extensions) кодека. |
| [SignatureMasks](../../system.drawing.imaging/imagecodecinfo/signaturemasks/) { get; set; } | Получает или задает двумерный массив байтов, который может использоваться как фильтр. |
| [SignaturePatterns](../../system.drawing.imaging/imagecodecinfo/signaturepatterns/) { get; set; } | Получает или задает двумерный массив байтов, представляющий сигнатуру кодека. |
| [Version](../../system.drawing.imaging/imagecodecinfo/version/) { get; set; } | Получает или задает номер версии кодека. |

## Методы

| Имя | Описание |
| --- | --- |
| static [GetImageDecoders](../../system.drawing.imaging/imagecodecinfo/getimagedecoders/)() | Возвращает массив объектов ImageCodecInfo, содержащих информацию о декодерах изображений, встроенных в GDI+. |
| static [GetImageEncoders](../../system.drawing.imaging/imagecodecinfo/getimageencoders/)() | Возвращает массив объектов ImageCodecInfo, содержащих информацию о кодировщиках изображений, встроенных в GDI+. |

### См. также

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


