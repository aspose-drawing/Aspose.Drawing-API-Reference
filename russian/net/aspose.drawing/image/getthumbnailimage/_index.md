---
title: "Image.GetThumbnailImage"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Метод Image. Возвращает миниатюру для этого Image"
type: docs
weight: 230
url: /ru/net/aspose.drawing/image/getthumbnailimage/
---
## Image.GetThumbnailImage method

Возвращает миниатюру для этого Image.

```csharp
public Image GetThumbnailImage(int thumbWidth, int thumbHeight, GetThumbnailImageAbort callback, 
    IntPtr callbackData)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| thumbWidth | Int32 | Ширина в пикселях запрашиваемого изображения миниатюры. |
| thumbHeight | Int32 | Высота в пикселях запрашиваемого изображения миниатюры. |
| callback | GetThumbnailImageAbort | Делегат [`GetThumbnailImageAbort`](../../image.getthumbnailimageabort/). Примечание: вы должны создать делегат и передать ссылку на делегат в параметр *callback*, но делегат не используется. |
| callbackData | IntPtr | Должно быть нулем. |

### Возвращаемое значение

Объект Image, представляющий миниатюру.

### См. также

* delegate [GetThumbnailImageAbort](../../image.getthumbnailimageabort/)
* class [Image](../)
* namespace [Aspose.Drawing](../../image/)
* assembly [Aspose.Drawing.Common](../../../)


