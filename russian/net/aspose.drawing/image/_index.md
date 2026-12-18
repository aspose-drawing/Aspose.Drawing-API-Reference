---
title: "Класс Image"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Класс Aspose.Drawing.Image. Абстрактный базовый класс, предоставляющий функциональность для наследуемых классов Bitmap и Metafile."
type: docs
weight: 550
url: /ru/net/aspose.drawing/image/
---
## Image class

Абстрактный базовый класс, предоставляющий функциональность для наследников классов Bitmap и Metafile.

```csharp
public abstract class Image : IDisposable
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Image](image/)() | Инициализирует новый экземпляр класса `Image`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | Возвращает целое число, представляющее побитовое сочетание [`ImageFlags`](../../aspose.drawing.imaging/imageflags/) для этого Image. |
| abstract [FrameDimensionsList](../../aspose.drawing/image/framedimensionslist/) { get; } | Возвращает массив GUID, представляющих размеры кадров в этом Image. |
| abstract [Height](../../aspose.drawing/image/height/) { get; } | Возвращает высоту этого Image в пикселях. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | Возвращает горизонтальное разрешение этого Image в пикселях на дюйм. |
| abstract [Palette](../../aspose.drawing/image/palette/) { get; set; } | Получает или задает цветовую палитру, используемую для этого Image. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | Возвращает ширину и высоту этого изображения. |
| abstract [PixelFormat](../../aspose.drawing/image/pixelformat/) { get; } | Возвращает формат пикселей для этого Image. |
| abstract [PropertyIdList](../../aspose.drawing/image/propertyidlist/) { get; } | Возвращает идентификаторы элементов свойств, хранящихся в этом Image. |
| abstract [PropertyItems](../../aspose.drawing/image/propertyitems/) { get; } | Возвращает все элементы свойств (части метаданных), хранящиеся в этом Image. |
| abstract [RawFormat](../../aspose.drawing/image/rawformat/) { get; } | Возвращает формат файла этого Image. |
| [Size](../../aspose.drawing/image/size/) { get; } | Возвращает ширину и высоту этого изображения в пикселях. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | Получает или задает объект, предоставляющий дополнительные данные об изображении. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | Возвращает вертикальное разрешение этого Image в пикселях на дюйм. |
| abstract [Width](../../aspose.drawing/image/width/) { get; } | Возвращает ширину этого Image в пикселях. |

## Методы

| Имя | Описание |
| --- | --- |
| static [FromFile](../../aspose.drawing/image/fromfile/)(string) | Создаёт Image из указанного файла. |
| static [FromStream](../../aspose.drawing/image/fromstream/#fromstream)(Stream) | Создаёт Image из указанного потока данных. |
| static [FromStream](../../aspose.drawing/image/fromstream/#fromstream_1)(Stream, bool) | Создаёт Image из указанного потока данных, при необходимости используя встроенную информацию о управлении цветом в этом потоке. |
| [Clone](../../aspose.drawing/image/clone/)() | Создаёт точную копию этого Image. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | Освобождает все ресурсы, используемые этим Image. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | Получает границы изображения в указанной единице измерения. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | Возвращает количество кадров указанного измерения. |
| abstract [GetPropertyItem](../../aspose.drawing/image/getpropertyitem/)(int) | Получает указанный элемент свойства из этого Image. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Возвращает миниатюру для этого Image. |
| abstract [RemovePropertyItem](../../aspose.drawing/image/removepropertyitem/)(int) | Удаляет указанный элемент свойства из этого Image. |
| abstract [RotateFlip](../../aspose.drawing/image/rotateflip/)(RotateFlipType) | Этот метод вращает, отражает или вращает и отражает Image. |
| [Save](../../aspose.drawing/image/save/#save_2)(string) | Сохраняет этот Image в указанный файл или поток. |
| [Save](../../aspose.drawing/image/save/#save_1)(Stream, ImageFormat) | Сохраняет это изображение в указанный поток в указанном формате. |
| [Save](../../aspose.drawing/image/save/#save_4)(string, ImageFormat) | Сохраняет этот Image в указанный файл в указанном формате. |
| [Save](../../aspose.drawing/image/save/#save)(Stream, ImageCodecInfo, EncoderParameters) | Сохраняет это изображение в указанный поток с указанным кодировщиком и параметрами кодировщика изображения. |
| [Save](../../aspose.drawing/image/save/#save_3)(string, ImageCodecInfo, EncoderParameters) | Сохраняет этот Image в указанный файл с указанным кодировщиком и параметрами кодировщика изображения. |
| [SaveAdd](../../aspose.drawing/image/saveadd/#saveadd_1)(EncoderParameters) | Добавляет кадр в файл или поток, указанные в предыдущем вызове одного из методов Image.Save(...). Используйте этот метод для сохранения выбранных кадров из многокадрового изображения в другое многокадровое изображение. |
| [SaveAdd](../../aspose.drawing/image/saveadd/#saveadd)(Image, EncoderParameters) | Добавляет кадр в файл или поток, указанные в предыдущем вызове одного из методов Image.Save(...). |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | Выбирает кадр, указанный по измерению и индексу. |
| abstract [SetPropertyItem](../../aspose.drawing/image/setpropertyitem/)(PropertyItem) | Сохраняет элемент свойства (часть метаданных) в этом Image. |
| static [FromHbitmap](../../aspose.drawing/image/fromhbitmap/)(IntPtr) | Создаёт объект Bitmap из дескриптора GDI bitmap. |
| static [GetPixelFormatSize](../../aspose.drawing/image/getpixelformatsize/)(PixelFormat) | Возвращает глубину цвета, в количестве бит на пиксель, указанного формата пикселей. |
| static [IsAlphaPixelFormat](../../aspose.drawing/image/isalphapixelformat/)(PixelFormat) | Возвращает значение, указывающее, содержит ли формат пикселей этого Image альфа‑информацию. |

## Другие члены

| Имя | Описание |
| --- | --- |
| delegate [GetThumbnailImageAbort](../../aspose.drawing/image.getthumbnailimageabort) | Предоставляет метод обратного вызова для определения того, когда метод [`GetThumbnailImage`](./getthumbnailimage/) должен преждевременно отменить выполнение. |

### См. также

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


