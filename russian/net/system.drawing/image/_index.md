---
title: "Класс Image"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Класс System.Drawing.Image. Абстрактный базовый класс, предоставляющий функциональность для наследуемых классов Bitmap и Metafile."
type: docs
weight: 570
url: /ru/net/system.drawing/image/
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
| [Flags](../../system.drawing/image/flags/) { get; } | Возвращает целое число, представляющее побитовое сочетание [`ImageFlags`](../../system.drawing.imaging/imageflags/) для этого Image. |
| abstract [FrameDimensionsList](../../system.drawing/image/framedimensionslist/) { get; } | Возвращает массив GUID, представляющих размеры кадров в этом Image. |
| abstract [Height](../../system.drawing/image/height/) { get; } | Возвращает высоту этого Image в пикселях. |
| [HorizontalResolution](../../system.drawing/image/horizontalresolution/) { get; } | Возвращает горизонтальное разрешение этого Image в пикселях на дюйм. |
| abstract [Palette](../../system.drawing/image/palette/) { get; set; } | Получает или задает цветовую палитру, используемую для этого Image. |
| [PhysicalDimension](../../system.drawing/image/physicaldimension/) { get; } | Возвращает ширину и высоту этого изображения. |
| abstract [PixelFormat](../../system.drawing/image/pixelformat/) { get; } | Возвращает формат пикселей для этого Image. |
| abstract [PropertyIdList](../../system.drawing/image/propertyidlist/) { get; } | Возвращает идентификаторы элементов свойств, хранящихся в этом Image. |
| abstract [PropertyItems](../../system.drawing/image/propertyitems/) { get; } | Возвращает все элементы свойств (части метаданных), хранящиеся в этом Image. |
| abstract [RawFormat](../../system.drawing/image/rawformat/) { get; } | Возвращает формат файла этого Image. |
| [Size](../../system.drawing/image/size/) { get; } | Возвращает ширину и высоту этого изображения в пикселях. |
| [Tag](../../system.drawing/image/tag/) { get; set; } | Получает или задает объект, предоставляющий дополнительные данные об изображении. |
| [VerticalResolution](../../system.drawing/image/verticalresolution/) { get; } | Возвращает вертикальное разрешение этого Image в пикселях на дюйм. |
| abstract [Width](../../system.drawing/image/width/) { get; } | Возвращает ширину этого Image в пикселях. |

## Методы

| Имя | Описание |
| --- | --- |
| static [FromFile](../../system.drawing/image/fromfile/)(string) | Создаёт Image из указанного файла. |
| static [FromStream](../../system.drawing/image/fromstream/#fromstream)(Stream) | Создаёт Image из указанного потока данных. |
| static [FromStream](../../system.drawing/image/fromstream/#fromstream_1)(Stream, bool) | Создаёт Image из указанного потока данных, при необходимости используя встроенную информацию о управлении цветом в этом потоке. |
| [Clone](../../system.drawing/image/clone/)() | Создаёт точную копию этого Image. |
| virtual [Dispose](../../system.drawing/image/dispose/)() | Освобождает все ресурсы, используемые этим Image. |
| [GetBounds](../../system.drawing/image/getbounds/)(ref GraphicsUnit) | Получает границы изображения в указанной единице измерения. |
| [GetFrameCount](../../system.drawing/image/getframecount/)(FrameDimension) | Возвращает количество кадров указанного измерения. |
| abstract [GetPropertyItem](../../system.drawing/image/getpropertyitem/)(int) | Получает указанный элемент свойства из этого Image. |
| [GetThumbnailImage](../../system.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Возвращает миниатюру для этого Image. |
| abstract [RemovePropertyItem](../../system.drawing/image/removepropertyitem/)(int) | Удаляет указанный элемент свойства из этого Image. |
| abstract [RotateFlip](../../system.drawing/image/rotateflip/)(RotateFlipType) | Этот метод вращает, отражает или вращает и отражает Image. |
| [Save](../../system.drawing/image/save/#save_2)(string) | Сохраняет этот Image в указанный файл или поток. |
| [Save](../../system.drawing/image/save/#save_1)(Stream, ImageFormat) | Сохраняет это изображение в указанный поток в указанном формате. |
| [Save](../../system.drawing/image/save/#save_4)(string, ImageFormat) | Сохраняет этот Image в указанный файл в указанном формате. |
| [Save](../../system.drawing/image/save/#save)(Stream, ImageCodecInfo, EncoderParameters) | Сохраняет это изображение в указанный поток с указанным кодировщиком и параметрами кодировщика изображения. |
| [Save](../../system.drawing/image/save/#save_3)(string, ImageCodecInfo, EncoderParameters) | Сохраняет этот Image в указанный файл с указанным кодировщиком и параметрами кодировщика изображения. |
| [SaveAdd](../../system.drawing/image/saveadd/#saveadd_1)(EncoderParameters) | Добавляет кадр в файл или поток, указанные в предыдущем вызове одного из методов Image.Save(...). Используйте этот метод для сохранения выбранных кадров из многокадрового изображения в другое многокадровое изображение. |
| [SaveAdd](../../system.drawing/image/saveadd/#saveadd)(Image, EncoderParameters) | Добавляет кадр в файл или поток, указанные в предыдущем вызове одного из методов Image.Save(...). |
| [SelectActiveFrame](../../system.drawing/image/selectactiveframe/)(FrameDimension, int) | Выбирает кадр, указанный по измерению и индексу. |
| abstract [SetPropertyItem](../../system.drawing/image/setpropertyitem/)(PropertyItem) | Сохраняет элемент свойства (часть метаданных) в этом Image. |
| static [FromHbitmap](../../system.drawing/image/fromhbitmap/)(IntPtr) | Создаёт объект Bitmap из дескриптора GDI bitmap. |
| static [GetPixelFormatSize](../../system.drawing/image/getpixelformatsize/)(PixelFormat) | Возвращает глубину цвета, в количестве бит на пиксель, указанного формата пикселей. |
| static [IsAlphaPixelFormat](../../system.drawing/image/isalphapixelformat/)(PixelFormat) | Возвращает значение, указывающее, содержит ли формат пикселей этого Image альфа‑информацию. |

## Другие члены

| Имя | Описание |
| --- | --- |
| delegate [GetThumbnailImageAbort](../../system.drawing/image.getthumbnailimageabort) | Предоставляет метод обратного вызова для определения того, когда метод [`GetThumbnailImage`](./getthumbnailimage/) должен преждевременно отменить выполнение. |

### См. также

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


