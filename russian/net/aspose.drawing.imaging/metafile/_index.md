---
title: "Класс Metafile"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Класс Aspose.Drawing.Imaging.Metafile. Определяет графический метафайл. Метафайл содержит записи, описывающие последовательность графических операций, которые могут быть записаны, построены и воспроизведены. Этот класс не наследуемый"
type: docs
weight: 770
url: /ru/net/aspose.drawing.imaging/metafile/
---
## Metafile class

Определяет графический метафайл. Метафайл содержит записи, описывающие последовательность графических операций, которые могут быть записаны (созданы) и воспроизведены (отображены). Этот класс не наследуется.

```csharp
public sealed class Metafile : Image
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Metafile](metafile/#constructor_2)(Stream) | Инициализирует новый экземпляр класса `Metafile` из указанного потока данных. |
| [Metafile](metafile/#constructor_6)(string) | Инициализирует новый экземпляр класса `Metafile` из указанного имени файла. |
| [Metafile](metafile/#constructor_1)(IntPtr, bool) | Инициализирует новый экземпляр класса `Metafile` из указанного дескриптора. |
| [Metafile](metafile/#constructor)(IntPtr, EmfType) | Инициализирует новый экземпляр класса `Metafile` из указанного дескриптора контекста устройства и перечисления EmfType, которое определяет формат метафайла. |
| [Metafile](metafile/#constructor_3)(Stream, IntPtr) | Инициализирует новый экземпляр класса `Metafile` из указанного потока данных и Windows-дескриптора контекста устройства. /&gt;. |
| [Metafile](metafile/#constructor_7)(string, IntPtr) | Инициализирует новый экземпляр класса `Metafile` из указанного имени файла. |
| [Metafile](metafile/#constructor_4)(Stream, IntPtr, EmfType) | Инициализирует новый экземпляр класса `Metafile` из указанного потока данных, Windows-дескриптора контекста устройства и перечисления EmfType, которое определяет формат метафайла. |
| [Metafile](metafile/#constructor_5)(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) | Инициализирует новый экземпляр класса `Metafile` из указанного потока данных, Windows-дескриптора контекста устройства и перечисления EmfType, которое определяет формат метафайла. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | Получает целое число, представляющее побитовую комбинацию [`ImageFlags`](../imageflags/) для этого изображения. |
| override [FrameDimensionsList](../../aspose.drawing.imaging/metafile/framedimensionslist/) { get; } | Возвращает массив GUID, представляющих размеры кадров в этом Image. |
| override [Height](../../aspose.drawing.imaging/metafile/height/) { get; } | Получает высоту в пикселях этого Metafile. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | Возвращает горизонтальное разрешение этого Image в пикселях на дюйм. |
| override [Palette](../../aspose.drawing.imaging/metafile/palette/) { get; set; } | Получает или задает цветовую палитру, используемую для этого Image. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | Возвращает ширину и высоту этого изображения. |
| override [PixelFormat](../../aspose.drawing.imaging/metafile/pixelformat/) { get; } | Возвращает формат пикселей для этого Image. |
| override [PropertyIdList](../../aspose.drawing.imaging/metafile/propertyidlist/) { get; } | Возвращает идентификаторы элементов свойств, хранящихся в этом Image. |
| override [PropertyItems](../../aspose.drawing.imaging/metafile/propertyitems/) { get; } | Возвращает все элементы свойств (части метаданных), хранящиеся в этом Image. |
| override [RawFormat](../../aspose.drawing.imaging/metafile/rawformat/) { get; } | Возвращает формат файла этого Image. |
| [Size](../../aspose.drawing/image/size/) { get; } | Возвращает ширину и высоту этого изображения в пикселях. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | Получает или задает объект, предоставляющий дополнительные данные об изображении. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | Возвращает вертикальное разрешение этого Image в пикселях на дюйм. |
| override [Width](../../aspose.drawing.imaging/metafile/width/) { get; } | Получает ширину в пикселях этого Metafile. |

## Методы

| Имя | Описание |
| --- | --- |
| [Clone](../../aspose.drawing/image/clone/)() | Создаёт точную копию этого Image. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | Освобождает все ресурсы, используемые этим Image. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | Получает границы изображения в указанной единице измерения. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | Возвращает количество кадров указанного измерения. |
| [GetHenhmetafile](../../aspose.drawing.imaging/metafile/gethenhmetafile/)() | Возвращает Windows-дескриптор улучшенного Metafile. |
| [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/)() | Возвращает MetafileHeader, связанный с этим Metafile. |
| override [GetPropertyItem](../../aspose.drawing.imaging/metafile/getpropertyitem/)(int) | Получает указанный элемент свойства из этого Image. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Возвращает миниатюру для этого Image. |
| [PlayRecord](../../aspose.drawing.imaging/metafile/playrecord/)(EmfPlusRecordType, int, int, byte[]) | Воспроизводит отдельную запись метафайла. |
| override [RemovePropertyItem](../../aspose.drawing.imaging/metafile/removepropertyitem/)(int) | Удаляет указанный элемент свойства из этого Image. |
| override [RotateFlip](../../aspose.drawing.imaging/metafile/rotateflip/)(RotateFlipType) | Этот метод вращает, отражает или вращает и отражает Image. |
| [Save](../../aspose.drawing/image/save/)(string) | Сохраняет этот Image в указанный файл или поток. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageFormat) | Сохраняет это изображение в указанный поток в указанном формате. |
| [Save](../../aspose.drawing/image/save/)(string, ImageFormat) | Сохраняет этот Image в указанный файл в указанном формате. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Сохраняет это изображение в указанный поток с указанным кодировщиком и параметрами кодировщика изображения. |
| [Save](../../aspose.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Сохраняет этот Image в указанный файл с указанным кодировщиком и параметрами кодировщика изображения. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(EncoderParameters) | Добавляет кадр в файл или поток, указанные в предыдущем вызове одного из методов Image.Save(...). Используйте этот метод для сохранения выбранных кадров из многокадрового изображения в другое многокадровое изображение. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(Image, EncoderParameters) | Добавляет кадр в файл или поток, указанные в предыдущем вызове одного из методов Image.Save(...). |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | Выбирает кадр, указанный по измерению и индексу. |
| override [SetPropertyItem](../../aspose.drawing.imaging/metafile/setpropertyitem/)(PropertyItem) | Сохраняет элемент свойства (часть метаданных) в этом Image. |
| static [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/#getmetafileheader)(Stream) | Возвращает MetafileHeader, связанный с указанным Metafile. |
| static [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/#getmetafileheader_1)(string) | Возвращает MetafileHeader, связанный с указанным Metafile. |

### См. также

* class [Image](../../aspose.drawing/image/)
* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


