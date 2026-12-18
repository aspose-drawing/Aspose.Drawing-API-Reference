---
title: "Класс ImageAttributes"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Класс Aspose.Drawing.Imaging.ImageAttributes. Содержит информацию о том, как цвета битмапа и метафайла изменяются во время рендеринга"
type: docs
weight: 710
url: /ru/net/aspose.drawing.imaging/imageattributes/
---
## ImageAttributes class

Содержит информацию о том, как цвета растровых изображений и метафайлов манипулируются при рендеринге.

```csharp
public sealed class ImageAttributes : IDisposable
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ImageAttributes](imageattributes/)() | Инициализирует новый экземпляр класса `ImageAttributes`. |

## Методы

| Имя | Описание |
| --- | --- |
| [ClearBrushRemapTable](../../aspose.drawing.imaging/imageattributes/clearbrushremaptable/)() | Очищает таблицу переназначения цветов кисти у этого объекта ImageAttributes. |
| [ClearColorKey](../../aspose.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey)() | Очищает цветовой ключ (диапазон прозрачности) для категории по умолчанию. |
| [ClearColorKey](../../aspose.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey_1)(ColorAdjustType) | Очищает цветовой ключ (диапазон прозрачности) для указанной категории. |
| [ClearColorMatrix](../../aspose.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix)() | Очищает матрицу коррекции цвета для категории по умолчанию. |
| [ClearColorMatrix](../../aspose.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix_1)(ColorAdjustType) | Очищает матрицу коррекции цвета для указанной категории. |
| [ClearGamma](../../aspose.drawing.imaging/imageattributes/cleargamma/#cleargamma)() | Отключает гамма‑коррекцию для категории по умолчанию. |
| [ClearGamma](../../aspose.drawing.imaging/imageattributes/cleargamma/#cleargamma_1)(ColorAdjustType) | Отключает гамма‑коррекцию для указанной категории. |
| [ClearNoOp](../../aspose.drawing.imaging/imageattributes/clearnoop/#clearnoop)() | Очищает настройку NoOp для категории по умолчанию. |
| [ClearNoOp](../../aspose.drawing.imaging/imageattributes/clearnoop/#clearnoop_1)(ColorAdjustType) | Очищает настройку NoOp для указанной категории. |
| [ClearOutputChannel](../../aspose.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel)() | Очищает настройку выходного канала CMYK (cyan-magenta-yellow-black) для категории по умолчанию. |
| [ClearOutputChannel](../../aspose.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel_1)(ColorAdjustType) | Очищает настройку выходного канала (cyan-magenta-yellow-black) для указанной категории. |
| [ClearOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile)() | Очищает настройку цветового профиля выходного канала для категории по умолчанию. |
| [ClearOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile_1)(ColorAdjustType) | Очищает настройку цветового профиля выходного канала для указанной категории. |
| [ClearRemapTable](../../aspose.drawing.imaging/imageattributes/clearremaptable/#clearremaptable)() | Очищает таблицу переназначения цветов для категории по умолчанию. |
| [ClearRemapTable](../../aspose.drawing.imaging/imageattributes/clearremaptable/#clearremaptable_1)(ColorAdjustType) | Очищает таблицу переназначения цветов для указанной категории. |
| [ClearThreshold](../../aspose.drawing.imaging/imageattributes/clearthreshold/#clearthreshold)() | Очищает значение порога для категории по умолчанию. |
| [ClearThreshold](../../aspose.drawing.imaging/imageattributes/clearthreshold/#clearthreshold_1)(ColorAdjustType) | Очищает значение порога для указанной категории. |
| [Clone](../../aspose.drawing.imaging/imageattributes/clone/)() | Создаёт точную копию этого объекта ImageAttributes. |
| [Dispose](../../aspose.drawing.imaging/imageattributes/dispose/)() | Освобождает все ресурсы, используемые этим объектом ImageAttributes. |
| [GetAdjustedPalette](../../aspose.drawing.imaging/imageattributes/getadjustedpalette/)(ColorPalette, ColorAdjustType) | Регулирует цвета в палитре в соответствии с настройками корректировки указанной категории. |
| [SetBrushRemapTable](../../aspose.drawing.imaging/imageattributes/setbrushremaptable/)(ColorMap[]) | Устанавливает таблицу переназначения цветов для категории кисти. |
| [SetColorKey](../../aspose.drawing.imaging/imageattributes/setcolorkey/#setcolorkey)(Color, Color) | Устанавливает цветовой ключ для категории по умолчанию. |
| [SetColorKey](../../aspose.drawing.imaging/imageattributes/setcolorkey/#setcolorkey_1)(Color, Color, ColorAdjustType) | Устанавливает цветовой ключ (диапазон прозрачности) для указанной категории. |
| [SetColorMatrices](../../aspose.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices)(ColorMatrix, ColorMatrix) | Устанавливает матрицу цветовой корректировки и матрицу корректировки градаций серого для категории по умолчанию. |
| [SetColorMatrices](../../aspose.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_1)(ColorMatrix, ColorMatrix, ColorMatrixFlag) | Устанавливает матрицу цветовой корректировки и матрицу корректировки градаций серого для категории по умолчанию. |
| [SetColorMatrices](../../aspose.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_2)(ColorMatrix, ColorMatrix, ColorMatrixFlag, ColorAdjustType) | Устанавливает матрицу цветовой корректировки и матрицу корректировки градаций серого для указанной категории. |
| [SetColorMatrix](../../aspose.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix)(ColorMatrix) | Устанавливает матрицу цветовой корректировки для категории по умолчанию. |
| [SetColorMatrix](../../aspose.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_1)(ColorMatrix, ColorMatrixFlag) | Устанавливает матрицу цветовой корректировки для категории по умолчанию. |
| [SetColorMatrix](../../aspose.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_2)(ColorMatrix, ColorMatrixFlag, ColorAdjustType) | Устанавливает матрицу цветовой корректировки для указанной категории. |
| [SetGamma](../../aspose.drawing.imaging/imageattributes/setgamma/#setgamma)(float) | Устанавливает значение гаммы для категории по умолчанию. |
| [SetGamma](../../aspose.drawing.imaging/imageattributes/setgamma/#setgamma_1)(float, ColorAdjustType) | Устанавливает значение гаммы для указанной категории. |
| [SetNoOp](../../aspose.drawing.imaging/imageattributes/setnoop/#setnoop)() | Отключает цветовую корректировку для категории по умолчанию. Вы можете вызвать метод [`ClearNoOp`](./clearnoop/), чтобы восстановить настройки цветовой корректировки, которые были активны до вызова метода [`SetNoOp`](./setnoop/). |
| [SetNoOp](../../aspose.drawing.imaging/imageattributes/setnoop/#setnoop_1)(ColorAdjustType) | Отключает цветовую корректировку для указанной категории. Вы можете вызвать метод [`ClearNoOp`](./clearnoop/), чтобы восстановить настройки цветовой корректировки, которые были активны до вызова метода [`SetNoOp`](./setnoop/). |
| [SetOutputChannel](../../aspose.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel)(ColorChannelFlag) | Устанавливает выходной канал CMYK (циан‑пурпур‑желтый‑чёрный) для категории по умолчанию. |
| [SetOutputChannel](../../aspose.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel_1)(ColorChannelFlag, ColorAdjustType) | Устанавливает выходной канал CMYK (циан‑пурпур‑желтый‑чёрный) для указанной категории. |
| [SetOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile)(string) | Устанавливает файл цветового профиля выходного канала для категории по умолчанию. |
| [SetOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile_1)(string, ColorAdjustType) | Устанавливает файл цветового профиля выходного канала для указанной категории. |
| [SetRemapTable](../../aspose.drawing.imaging/imageattributes/setremaptable/#setremaptable)(ColorMap[]) | Устанавливает таблицу переназначения цветов для категории по умолчанию. |
| [SetRemapTable](../../aspose.drawing.imaging/imageattributes/setremaptable/#setremaptable_1)(ColorMap[], ColorAdjustType) | Устанавливает таблицу переопределения цветов для указанной категории. |
| [SetThreshold](../../aspose.drawing.imaging/imageattributes/setthreshold/#setthreshold)(float) | Устанавливает порог (диапазон прозрачности) для категории по умолчанию. |
| [SetThreshold](../../aspose.drawing.imaging/imageattributes/setthreshold/#setthreshold_1)(float, ColorAdjustType) | Устанавливает порог (диапазон прозрачности) для указанной категории. |
| [SetWrapMode](../../aspose.drawing.imaging/imageattributes/setwrapmode/#setwrapmode)(WrapMode) | Устанавливает режим обтекания, который используется для определения того, как заполнять текстуру по поверхности формы или на границах формы. Текстура заполняет форму, когда её размер меньше размера заполняемой формы. |
| [SetWrapMode](../../aspose.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_1)(WrapMode, Color) | Устанавливает режим обтекания и цвет, используемые для определения того, как заполнять текстуру по поверхности формы или на границах формы. Текстура заполняет форму, когда её размер меньше размера заполняемой формы. |
| [SetWrapMode](../../aspose.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_2)(WrapMode, Color, bool) | Устанавливает режим обтекания и цвет, используемые для определения того, как заполнять текстуру по поверхности формы или на границах формы. Текстура заполняет форму, когда её размер меньше размера заполняемой формы. |

### См. также

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


