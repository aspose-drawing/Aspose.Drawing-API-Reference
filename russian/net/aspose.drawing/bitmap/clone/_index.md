---
title: "Bitmap.Clone"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Метод Bitmap. Создаёт копию части этого Bitmap, определённой структурой Rectangle, с указанным перечислением PixelFormat"
type: docs
weight: 100
url: /ru/net/aspose.drawing/bitmap/clone/
---
## Clone(Rectangle, PixelFormat) {#clone}

Создаёт копию части этого Bitmap, определённой структурой Rectangle, и с указанным перечислением PixelFormat.

```csharp
public Bitmap Clone(Rectangle rect, PixelFormat format)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| rect | Rectangle | Определяет часть этого Bitmap для копирования. Координаты задаются относительно этого Bitmap. |
| format | PixelFormat | Указывает перечисление PixelFormat для целевого Bitmap. |

### Возвращаемое значение

Новый Bitmap, создаваемый этим методом.

### См. также

* struct [Rectangle](../../rectangle/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Clone(RectangleF, PixelFormat) {#clone_1}

Создаёт копию части этого Bitmap, определённой с помощью указанного перечисления PixelFormat.

```csharp
public Bitmap Clone(RectangleF rect, PixelFormat format)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| rect | RectangleF | Определяет часть этого Bitmap для копирования. |
| format | PixelFormat | Указывает перечисление PixelFormat для целевого Bitmap. |

### Возвращаемое значение

Bitmap, создаваемый этим методом.

### Исключения

| исключение | условие |
| --- | --- |
| OutOfMemoryException | *rect* находится за пределами границ исходного bitmap. |
| ArgumentException | Высота или ширина *rect* равна 0. |

### См. также

* struct [RectangleF](../../rectanglef/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


