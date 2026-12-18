---
title: "Aspose.Drawing.Imaging"
second_title: "Aspose.Drawing для .NET Справочник API"
description: 
type: docs
weight: 3
url: /ru/net/aspose.drawing.imaging/
---


## Классы

| Класс | Описание |
| --- | --- |
| [BitmapData](./bitmapdata/) | Указывает атрибуты растрового изображения. Класс BitmapData используется методами LockBits и UnlockBits класса Bitmap. Не наследуется. |
| [ColorMap](./colormap/) | Определяет карту преобразования цветов. Несколько методов класса ImageAttributes корректируют цвета изображения, используя таблицу переопределения цветов, представляющую собой массив структур ColorMap. Не наследуется. |
| [ColorMatrix](./colormatrix/) | Определяет матрицу 5×5, содержащую координаты пространства RGBA. Несколько методов класса ImageAttributes корректируют цвета изображения, используя цветовую матрицу. Этот класс не может быть унаследован. |
| [ColorPalette](./colorpalette/) | Определяет массив цветов, составляющих цветовую палитру. Цвета представлены 32-битными ARGB-значениями. Не наследуется. |
| [Encoder](./encoder/) | Объект Encoder инкапсулирует глобальный уникальный идентификатор (GUID), определяющий категорию параметра кодировщика изображения. |
| [EncoderParameter](./encoderparameter/) | Используется для передачи значения или массива значений кодировщику изображения. |
| [EncoderParameters](./encoderparameters/) | Инкапсулирует массив объектов EncoderParameter. |
| [FrameDimension](./framedimension/) | Предоставляет свойства, получающие размеры кадра изображения. Не наследуется. |
| [ImageAttributes](./imageattributes/) | Содержит информацию о том, как цвета растровых изображений и метафайлов манипулируются при рендеринге. |
| [ImageCodecInfo](./imagecodecinfo/) | Класс ImageCodecInfo предоставляет необходимые члены хранения и методы для получения всей соответствующей информации об установленных кодировщиках и декодерах изображений (называемых кодеками). Не наследуется. |
| [ImageFormat](./imageformat/) | Указывает формат файла изображения. Не наследуется. |
| [Metafile](./metafile/) | Определяет графический метафайл. Метафайл содержит записи, описывающие последовательность графических операций, которые могут быть записаны (созданы) и воспроизведены (отображены). Этот класс не наследуется. |
| [MetafileHeader](./metafileheader/) | Содержит атрибуты связанного Metafile. Не наследуется. |
| [MetaHeader](./metaheader/) | Содержит информацию о метафайле формата Windows (WMF). |
| [PlayRecordCallback](./playrecordcallback/) | Этот делегат не используется. Для примера перечисления записей метафайла см. [`EnumerateMetafile`](../aspose.drawing/graphics/enumeratemetafile/). |
| [PropertyItem](./propertyitem/) | Инкапсулирует свойство метаданных, которое будет включено в файл изображения. Не наследуется. |
| [WmfPlaceableFileHeader](./wmfplaceablefileheader/) | Определяет размещаемый метафайл. Не наследуется. |
## Перечисление

| Перечисление | Описание |
| --- | --- |
| [ColorAdjustType](./coloradjusttype/) | Указывает, какие объекты GDI+ используют информацию о коррекции цвета. |
| [ColorChannelFlag](./colorchannelflag/) | Указывает отдельные каналы в цветовом пространстве CMYK (cyan, magenta, yellow, black). Это перечисление используется методами [`SetOutputChannel`](../aspose.drawing.imaging/imageattributes/setoutputchannel/). |
| [ColorMatrixFlag](./colormatrixflag/) | Указывает типы изображений и цветов, которые будут затронуты настройками коррекции цвета и градаций серого объекта ImageAttributes. |
| [EmfPlusRecordType](./emfplusrecordtype/) | Указывает методы, доступные для использования с метафайлом для чтения и записи графических команд. |
| [EmfType](./emftype/) | Указывает характер записей, помещаемых в файл Enhanced Metafile (EMF). Этот перечисление используется несколькими конструкторами в классе Metafile. |
| [EncoderValue](./encodervalue/) | Используется для указания значения параметра, передаваемого кодировщику изображений JPEG или TIFF при использовании методов EncoderParameters) или EncoderParameters). |
| [ImageFlags](./imageflags/) | Указывает атрибуты пиксельных данных, содержащихся в объекте [`Image`](../aspose.drawing/image/). Свойство Flags возвращает член этого перечисления. Это перечисление имеет атрибут FlagsAttribute, позволяющий выполнять побитовые комбинации его значений. |
| [ImageLockMode](./imagelockmode/) | Указывает флаги, передаваемые параметру flags метода [`LockBits`](../aspose.drawing/bitmap/lockbits/). Метод [`LockBits`](../aspose.drawing/bitmap/lockbits/) блокирует часть изображения, чтобы вы могли читать или записывать пиксельные данные. |
| [MetafileFrameUnit](./metafileframeunit/) | Указывает единицу измерения для прямоугольника, используемого для задания размеров и положения метафайла. Это указывается при создании объекта Metafile. |
| [MetafileType](./metafiletype/) | Указывает типы метафайлов. |
| [PixelFormat](./pixelformat/) | Указывает формат цветовых данных для каждого пикселя изображения. |


