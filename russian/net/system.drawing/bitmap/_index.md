---
title: "Класс Bitmap"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Класс System.Drawing.Bitmap. Инкапсулирует растровое изображение, состоящее из пиксельных данных графического изображения и его атрибутов. Bitmap — объект, используемый для работы с изображениями, определёнными пиксельными данными."
type: docs
weight: 40
url: /ru/net/system.drawing/bitmap/
---
## Bitmap class

Инкапсулирует растровое изображение, которое состоит из пиксельных данных графического изображения и его атрибутов. `Bitmap` — объект, используемый для работы с изображениями, определёнными пиксельными данными.

```csharp
public class Bitmap : Image
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Bitmap](bitmap/#constructor_3)(Image) | Инициализирует новый экземпляр класса `Bitmap` из указанного существующего изображения. |
| [Bitmap](bitmap/#constructor_6)(Stream) | Инициализирует новый экземпляр класса `Bitmap` из указанного потока данных. |
| [Bitmap](bitmap/#constructor_8)(string) | Инициализирует новый экземпляр класса `Bitmap` из указанного файла. |
| [Bitmap](bitmap/#constructor_5)(Image, Size) | Инициализирует новый экземпляр класса `Bitmap` из указанного существующего изображения, масштабированного до указанного размера. |
| [Bitmap](bitmap/#constructor)(int, int) | Инициализирует новый экземпляр класса `Bitmap` с указанным размером. |
| [Bitmap](bitmap/#constructor_7)(Stream, bool) | Инициализирует новый экземпляр класса `Bitmap` из указанного потока данных. |
| [Bitmap](bitmap/#constructor_9)(string, bool) | Инициализирует новый экземпляр класса `Bitmap` из указанного файла. |
| [Bitmap](bitmap/#constructor_4)(Image, int, int) | Инициализирует новый экземпляр класса `Bitmap` из указанного существующего изображения, масштабированного до указанного размера. |
| [Bitmap](bitmap/#constructor_2)(int, int, PixelFormat) | Инициализирует новый экземпляр класса `Bitmap` с указанным размером и форматом. |
| [Bitmap](bitmap/#constructor_1)(int, int, int, PixelFormat, int[]) | Инициализирует новый экземпляр класса `Bitmap` с указанным размером и пиксельными данными. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Flags](../../system.drawing/image/flags/) { get; } | Возвращает целое число, представляющее побитовое сочетание [`ImageFlags`](../../system.drawing.imaging/imageflags/) для этого Image. |
| override [FrameDimensionsList](../../system.drawing/bitmap/framedimensionslist/) { get; } | Возвращает массив GUID, представляющих размеры кадров в этом Image. |
| override [Height](../../system.drawing/bitmap/height/) { get; } | Возвращает высоту этого Bitmap в пикселях. |
| [HorizontalResolution](../../system.drawing/image/horizontalresolution/) { get; } | Возвращает горизонтальное разрешение этого Image в пикселях на дюйм. |
| override [Palette](../../system.drawing/bitmap/palette/) { get; set; } | Получает или задает цветовую палитру, используемую для этого Image. |
| [PhysicalDimension](../../system.drawing/image/physicaldimension/) { get; } | Возвращает ширину и высоту этого изображения. |
| override [PixelFormat](../../system.drawing/bitmap/pixelformat/) { get; } | Возвращает формат пикселей для этого Image. |
| override [PropertyIdList](../../system.drawing/bitmap/propertyidlist/) { get; } | Возвращает идентификаторы элементов свойств, хранящихся в этом Image. |
| override [PropertyItems](../../system.drawing/bitmap/propertyitems/) { get; } | Возвращает все элементы свойств (части метаданных), хранящиеся в этом Image. |
| override [RawFormat](../../system.drawing/bitmap/rawformat/) { get; } | Возвращает формат файла этого Image. |
| [Size](../../system.drawing/image/size/) { get; } | Возвращает ширину и высоту этого изображения в пикселях. |
| [Tag](../../system.drawing/image/tag/) { get; set; } | Получает или задает объект, предоставляющий дополнительные данные об изображении. |
| [VerticalResolution](../../system.drawing/image/verticalresolution/) { get; } | Возвращает вертикальное разрешение этого Image в пикселях на дюйм. |
| override [Width](../../system.drawing/bitmap/width/) { get; } | Возвращает ширину этого Bitmap в пикселях. |

## Методы

| Имя | Описание |
| --- | --- |
| [Clone](../../system.drawing/image/clone/)() | Создаёт точную копию этого Image. |
| [Clone](../../system.drawing/bitmap/clone/#clone)(Rectangle, PixelFormat) | Создаёт копию части этого Bitmap, определённой структурой Rectangle, и с указанным перечислением PixelFormat. |
| [Clone](../../system.drawing/bitmap/clone/#clone_1)(RectangleF, PixelFormat) | Создаёт копию части этого Bitmap, определённой с помощью указанного перечисления PixelFormat. |
| virtual [Dispose](../../system.drawing/image/dispose/)() | Освобождает все ресурсы, используемые этим Image. |
| [GetBounds](../../system.drawing/image/getbounds/)(ref GraphicsUnit) | Получает границы изображения в указанной единице измерения. |
| [GetFrameCount](../../system.drawing/image/getframecount/)(FrameDimension) | Возвращает количество кадров указанного измерения. |
| [GetPixel](../../system.drawing/bitmap/getpixel/)(int, int) | Возвращает цвет указанного пикселя в этом Bitmap. |
| override [GetPropertyItem](../../system.drawing/bitmap/getpropertyitem/)(int) | Получает указанный элемент свойства из этого Image. |
| [GetThumbnailImage](../../system.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Возвращает миниатюру для этого Image. |
| [LockBits](../../system.drawing/bitmap/lockbits/)(Rectangle, ImageLockMode, PixelFormat) | Блокирует Bitmap в системной памяти. |
| [MakeTransparent](../../system.drawing/bitmap/maketransparent/#maketransparent)() | Делает указанный цвет прозрачным для этого Bitmap. |
| [MakeTransparent](../../system.drawing/bitmap/maketransparent/#maketransparent_1)(Color) | Делает указанный цвет прозрачным для этого Bitmap. |
| [ReadArgb32Pixels](../../system.drawing/bitmap/readargb32pixels/)(int[]) | Считывает пиксели bitmap в формате ARGB32 в заданный массив. |
| override [RemovePropertyItem](../../system.drawing/bitmap/removepropertyitem/)(int) | Удаляет указанный элемент свойства из этого Image. |
| override [RotateFlip](../../system.drawing/bitmap/rotateflip/)(RotateFlipType) | Этот метод вращает, отражает или вращает и отражает Image. |
| [Save](../../system.drawing/image/save/)(string) | Сохраняет этот Image в указанный файл или поток. |
| [Save](../../system.drawing/image/save/)(Stream, ImageFormat) | Сохраняет это изображение в указанный поток в указанном формате. |
| [Save](../../system.drawing/image/save/)(string, ImageFormat) | Сохраняет этот Image в указанный файл в указанном формате. |
| [Save](../../system.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Сохраняет это изображение в указанный поток с указанным кодировщиком и параметрами кодировщика изображения. |
| [Save](../../system.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Сохраняет этот Image в указанный файл с указанным кодировщиком и параметрами кодировщика изображения. |
| [SaveAdd](../../system.drawing/image/saveadd/)(EncoderParameters) | Добавляет кадр в файл или поток, указанные в предыдущем вызове одного из методов Image.Save(...). Используйте этот метод для сохранения выбранных кадров из многокадрового изображения в другое многокадровое изображение. |
| [SaveAdd](../../system.drawing/image/saveadd/)(Image, EncoderParameters) | Добавляет кадр в файл или поток, указанные в предыдущем вызове одного из методов Image.Save(...). |
| [SelectActiveFrame](../../system.drawing/image/selectactiveframe/)(FrameDimension, int) | Выбирает кадр, указанный по измерению и индексу. |
| [SetPixel](../../system.drawing/bitmap/setpixel/)(int, int, Color) | Устанавливает цвет указанного пикселя в этом Bitmap. |
| override [SetPropertyItem](../../system.drawing/bitmap/setpropertyitem/)(PropertyItem) | Сохраняет элемент свойства (часть метаданных) в этом Image. |
| [SetResolution](../../system.drawing/bitmap/setresolution/)(float, float) | Устанавливает разрешение для этого Bitmap. |
| [UnlockBits](../../system.drawing/bitmap/unlockbits/)(BitmapData) | Разблокирует этот Bitmap из системной памяти. |
| [WriteArgb32Pixels](../../system.drawing/bitmap/writeargb32pixels/)(int[]) | Записывает пиксели в bitmap. |

### См. также

* class [Image](../image/)
* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


