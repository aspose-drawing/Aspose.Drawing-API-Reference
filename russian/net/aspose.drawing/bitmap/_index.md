---
title: "Класс Bitmap"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Класс Aspose.Drawing.Bitmap. Инкапсулирует растровое изображение, состоящее из пиксельных данных графического изображения и его атрибутов. Bitmap — объект, используемый для работы с изображениями, определёнными пиксельными данными."
type: docs
weight: 10
url: /ru/net/aspose.drawing/bitmap/
---
## Bitmap class

Инкапсулирует растровое изображение, которое состоит из пиксельных данных графического изображения и его атрибутов. `Bitmap` — объект, используемый для работы с изображениями, определёнными пиксельными данными.

```csharp
public class Bitmap : Image
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Bitmap](bitmap/#constructor)(Image) | Инициализирует новый экземпляр класса `Bitmap` из указанного существующего изображения. |
| [Bitmap](bitmap/#constructor_6)(Stream) | Инициализирует новый экземпляр класса `Bitmap` из указанного потока данных. |
| [Bitmap](bitmap/#constructor_8)(string) | Инициализирует новый экземпляр класса `Bitmap` из указанного файла. |
| [Bitmap](bitmap/#constructor_1)(Image, Size) | Инициализирует новый экземпляр класса `Bitmap` из указанного существующего изображения, масштабированного до указанного размера. |
| [Bitmap](bitmap/#constructor_3)(int, int) | Инициализирует новый экземпляр класса `Bitmap` с указанным размером. |
| [Bitmap](bitmap/#constructor_7)(Stream, bool) | Инициализирует новый экземпляр класса `Bitmap` из указанного потока данных. |
| [Bitmap](bitmap/#constructor_9)(string, bool) | Инициализирует новый экземпляр класса `Bitmap` из указанного файла. |
| [Bitmap](bitmap/#constructor_2)(Image, int, int) | Инициализирует новый экземпляр класса `Bitmap` из указанного существующего изображения, масштабированного до указанного размера. |
| [Bitmap](bitmap/#constructor_4)(int, int, PixelFormat) | Инициализирует новый экземпляр класса `Bitmap` с указанным размером и форматом. |
| [Bitmap](bitmap/#constructor_5)(int, int, int, PixelFormat, int[]) | Инициализирует новый экземпляр класса `Bitmap` с указанным размером и пиксельными данными. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | Возвращает целое число, представляющее побитовое сочетание [`ImageFlags`](../../aspose.drawing.imaging/imageflags/) для этого Image. |
| override [FrameDimensionsList](../../aspose.drawing/bitmap/framedimensionslist/) { get; } | Возвращает массив GUID, представляющих размеры кадров в этом Image. |
| override [Height](../../aspose.drawing/bitmap/height/) { get; } | Возвращает высоту этого Bitmap в пикселях. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | Возвращает горизонтальное разрешение этого Image в пикселях на дюйм. |
| override [Palette](../../aspose.drawing/bitmap/palette/) { get; set; } | Получает или задает цветовую палитру, используемую для этого Image. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | Возвращает ширину и высоту этого изображения. |
| override [PixelFormat](../../aspose.drawing/bitmap/pixelformat/) { get; } | Возвращает формат пикселей для этого Image. |
| override [PropertyIdList](../../aspose.drawing/bitmap/propertyidlist/) { get; } | Возвращает идентификаторы элементов свойств, хранящихся в этом Image. |
| override [PropertyItems](../../aspose.drawing/bitmap/propertyitems/) { get; } | Возвращает все элементы свойств (части метаданных), хранящиеся в этом Image. |
| override [RawFormat](../../aspose.drawing/bitmap/rawformat/) { get; } | Возвращает формат файла этого Image. |
| [Size](../../aspose.drawing/image/size/) { get; } | Возвращает ширину и высоту этого изображения в пикселях. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | Получает или задает объект, предоставляющий дополнительные данные об изображении. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | Возвращает вертикальное разрешение этого Image в пикселях на дюйм. |
| override [Width](../../aspose.drawing/bitmap/width/) { get; } | Возвращает ширину этого Bitmap в пикселях. |

## Методы

| Имя | Описание |
| --- | --- |
| [Clone](../../aspose.drawing/image/clone/)() | Создаёт точную копию этого Image. |
| [Clone](../../aspose.drawing/bitmap/clone/#clone)(Rectangle, PixelFormat) | Создаёт копию части этого Bitmap, определённой структурой Rectangle, и с указанным перечислением PixelFormat. |
| [Clone](../../aspose.drawing/bitmap/clone/#clone_1)(RectangleF, PixelFormat) | Создаёт копию части этого Bitmap, определённой с помощью указанного перечисления PixelFormat. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | Освобождает все ресурсы, используемые этим Image. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | Получает границы изображения в указанной единице измерения. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | Возвращает количество кадров указанного измерения. |
| [GetPixel](../../aspose.drawing/bitmap/getpixel/)(int, int) | Возвращает цвет указанного пикселя в этом Bitmap. |
| override [GetPropertyItem](../../aspose.drawing/bitmap/getpropertyitem/)(int) | Получает указанный элемент свойства из этого Image. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Возвращает миниатюру для этого Image. |
| [LockBits](../../aspose.drawing/bitmap/lockbits/)(Rectangle, ImageLockMode, PixelFormat) | Блокирует Bitmap в системной памяти. |
| [MakeTransparent](../../aspose.drawing/bitmap/maketransparent/#maketransparent)() | Делает указанный цвет прозрачным для этого Bitmap. |
| [MakeTransparent](../../aspose.drawing/bitmap/maketransparent/#maketransparent_1)(Color) | Делает указанный цвет прозрачным для этого Bitmap. |
| [ReadArgb32Pixels](../../aspose.drawing/bitmap/readargb32pixels/)(int[]) | Считывает пиксели bitmap в формате ARGB32 в заданный массив. |
| override [RemovePropertyItem](../../aspose.drawing/bitmap/removepropertyitem/)(int) | Удаляет указанный элемент свойства из этого Image. |
| override [RotateFlip](../../aspose.drawing/bitmap/rotateflip/)(RotateFlipType) | Этот метод вращает, отражает или вращает и отражает Image. |
| [Save](../../aspose.drawing/image/save/)(string) | Сохраняет этот Image в указанный файл или поток. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageFormat) | Сохраняет это изображение в указанный поток в указанном формате. |
| [Save](../../aspose.drawing/image/save/)(string, ImageFormat) | Сохраняет этот Image в указанный файл в указанном формате. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Сохраняет это изображение в указанный поток с указанным кодировщиком и параметрами кодировщика изображения. |
| [Save](../../aspose.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Сохраняет этот Image в указанный файл с указанным кодировщиком и параметрами кодировщика изображения. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(EncoderParameters) | Добавляет кадр в файл или поток, указанные в предыдущем вызове одного из методов Image.Save(...). Используйте этот метод для сохранения выбранных кадров из многокадрового изображения в другое многокадровое изображение. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(Image, EncoderParameters) | Добавляет кадр в файл или поток, указанные в предыдущем вызове одного из методов Image.Save(...). |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | Выбирает кадр, указанный по измерению и индексу. |
| [SetPixel](../../aspose.drawing/bitmap/setpixel/)(int, int, Color) | Устанавливает цвет указанного пикселя в этом Bitmap. |
| override [SetPropertyItem](../../aspose.drawing/bitmap/setpropertyitem/)(PropertyItem) | Сохраняет элемент свойства (часть метаданных) в этом Image. |
| [SetResolution](../../aspose.drawing/bitmap/setresolution/)(float, float) | Устанавливает разрешение для этого Bitmap. |
| [UnlockBits](../../aspose.drawing/bitmap/unlockbits/)(BitmapData) | Разблокирует этот Bitmap из системной памяти. |
| [WriteArgb32Pixels](../../aspose.drawing/bitmap/writeargb32pixels/)(int[]) | Записывает пиксели в bitmap. |

### См. также

* class [Image](../image/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


