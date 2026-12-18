---
title: "Класс Graphics"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Класс Aspose.Drawing.Graphics. Инкапсулирует поверхность рисования."
type: docs
weight: 500
url: /ru/net/aspose.drawing/graphics/
---
## Graphics class

Инкапсулирует поверхность рисования.

```csharp
public class Graphics : IDisposable
```

## Свойства

| Имя | Описание |
| --- | --- |
| [Clip](../../aspose.drawing/graphics/clip/) { get; set; } | Получает или задает объект Region, ограничивающий область рисования данного Graphics. |
| [ClipBounds](../../aspose.drawing/graphics/clipbounds/) { get; } | Получает структуру [`RectangleF`](../rectanglef/), которая ограничивает область отсечения данного `Graphics`. |
| [CompositingMode](../../aspose.drawing/graphics/compositingmode/) { get; set; } | Получает или задает значение, определяющее, как составные изображения отрисовываются в этом Graphics. |
| [CompositingQuality](../../aspose.drawing/graphics/compositingquality/) { get; set; } | Получает или задает качество рендеринга составных изображений, отрисованных в этом Graphics. |
| [DpiX](../../aspose.drawing/graphics/dpix/) { get; } | Получает горизонтальное разрешение этого Graphics. |
| [DpiY](../../aspose.drawing/graphics/dpiy/) { get; } | Получает вертикальное разрешение этого Graphics. |
| [InterpolationMode](../../aspose.drawing/graphics/interpolationmode/) { get; set; } | Получает или задает режим интерполяции, связанный с этим Graphics. |
| [IsClipEmpty](../../aspose.drawing/graphics/isclipempty/) { get; } | Получает значение, указывающее, пуста ли область отсечения этого Graphics. |
| [IsVisibleClipEmpty](../../aspose.drawing/graphics/isvisibleclipempty/) { get; } | Получает значение, указывающее, пуста ли видимая область отсечения этого Graphics. |
| [PageScale](../../aspose.drawing/graphics/pagescale/) { get; set; } | Получает или задает масштабирование между мировыми единицами и единицами страницы для этого Graphics. |
| [PageUnit](../../aspose.drawing/graphics/pageunit/) { get; set; } | Получает или задает единицу измерения, используемую для координат страницы в этом Graphics. |
| [PixelOffsetMode](../../aspose.drawing/graphics/pixeloffsetmode/) { get; set; } | Получает или задает значение, определяющее, как пиксели смещаются при рендеринге этого Graphics. |
| [RenderingOrigin](../../aspose.drawing/graphics/renderingorigin/) { get; set; } | Получает или задает точку начала рендеринга этого Graphics для дизеринга и для штриховых кистей. |
| [SmoothingMode](../../aspose.drawing/graphics/smoothingmode/) { get; set; } | Получает или задает качество рендеринга для этого Graphics. |
| [TextContrast](../../aspose.drawing/graphics/textcontrast/) { get; set; } | Получает или задает значение гамма‑коррекции для рендеринга текста. |
| [TextRenderingHint](../../aspose.drawing/graphics/textrenderinghint/) { get; set; } | Получает или задает режим рендеринга текста, связанного с этим Graphics. |
| [Transform](../../aspose.drawing/graphics/transform/) { get; set; } | Получает или задает копию геометрического мирового преобразования для этого Graphics. |
| [VisibleClipBounds](../../aspose.drawing/graphics/visibleclipbounds/) { get; } | Получает ограничивающий прямоугольник видимой области отсечения этого Graphics. |

## Методы

| Имя | Описание |
| --- | --- |
| static [FromHwnd](../../aspose.drawing/graphics/fromhwnd/)(IntPtr) | Создает новый Graphics из указанного дескриптора окна. |
| static [FromImage](../../aspose.drawing/graphics/fromimage/)(Image) | Создает новый Graphics из указанного Image. |
| [AddMetafileComment](../../aspose.drawing/graphics/addmetafilecomment/)(byte[]) | Добавляет комментарий к текущему Metafile. |
| [BeginContainer](../../aspose.drawing/graphics/begincontainer/#begincontainer)() | Сохраняет графический контейнер с текущим состоянием этого Graphics и открывает и использует новый графический контейнер. |
| [BeginContainer](../../aspose.drawing/graphics/begincontainer/#begincontainer_1)(Rectangle, Rectangle, GraphicsUnit) | Сохраняет графический контейнер с текущим состоянием этого Graphics и открывает и использует новый графический контейнер с указанным масштабным преобразованием. |
| [BeginContainer](../../aspose.drawing/graphics/begincontainer/#begincontainer_2)(RectangleF, RectangleF, GraphicsUnit) | Сохраняет графический контейнер с текущим состоянием этого Graphics и открывает и использует новый графический контейнер с указанным масштабным преобразованием. |
| [Clear](../../aspose.drawing/graphics/clear/)(Color) | Очищает всю поверхность рисования и заполняет её указанным цветом фона. |
| [CopyFromScreen](../../aspose.drawing/graphics/copyfromscreen/#copyfromscreen)(Point, Point, Size) | Выполняет побитовый перенос цветовых данных, соответствующих прямоугольнику пикселей, с экрана на поверхность рисования Graphics. |
| [CopyFromScreen](../../aspose.drawing/graphics/copyfromscreen/#copyfromscreen_1)(Point, Point, Size, CopyPixelOperation) | Выполняет побитовый перенос цветовых данных, соответствующих прямоугольнику пикселей, с экрана на поверхность рисования Graphics. |
| [CopyFromScreen](../../aspose.drawing/graphics/copyfromscreen/#copyfromscreen_2)(int, int, int, int, Size, CopyPixelOperation) | Выполняет побитовый перенос цветовых данных, соответствующих прямоугольнику пикселей, с экрана на поверхность рисования Graphics. |
| [Dispose](../../aspose.drawing/graphics/dispose/)() | Освобождает все ресурсы, используемые этим Graphics. |
| [DrawArc](../../aspose.drawing/graphics/drawarc/#drawarc)(Pen, RectangleF, float, float) | Рисует дугу, представляющую часть эллипса, заданную структурой RectangleF. |
| [DrawArc](../../aspose.drawing/graphics/drawarc/#drawarc_1)(Pen, float, float, float, float, float, float) | Рисует дугу, представляющую часть эллипса, заданную парой координат, шириной и высотой. |
| [DrawBezier](../../aspose.drawing/graphics/drawbezier/#drawbezier)(Pen, PointF, PointF, PointF, PointF) | Рисует сплайн Безье, определённый четырьмя структурами PointF. |
| [DrawBezier](../../aspose.drawing/graphics/drawbezier/#drawbezier_1)(Pen, float, float, float, float, float, float, float, float) | Рисует сплайн Безье, определённый четырьмя упорядоченными парами координат, представляющими точки. |
| [DrawBeziers](../../aspose.drawing/graphics/drawbeziers/#drawbeziers)(Pen, PointF[]) | Рисует серию сплайнов Безье из массива структур Point. |
| [DrawBeziers](../../aspose.drawing/graphics/drawbeziers/#drawbeziers_1)(Pen, Point[]) | Рисует серию сплайнов Безье из массива структур PointF. |
| [DrawClosedCurve](../../aspose.drawing/graphics/drawclosedcurve/#drawclosedcurve)(Pen, PointF[]) | Рисует замкнутый кардинальный сплайн, определённый массивом структур PointF. |
| [DrawClosedCurve](../../aspose.drawing/graphics/drawclosedcurve/#drawclosedcurve_2)(Pen, Point[]) | Рисует замкнутый кардинальный сплайн, определённый массивом структур Point. |
| [DrawClosedCurve](../../aspose.drawing/graphics/drawclosedcurve/#drawclosedcurve_1)(Pen, PointF[], float, FillMode) | Рисует замкнутый кардинальный сплайн, определённый массивом структур PointF, используя указанное натяжение. |
| [DrawClosedCurve](../../aspose.drawing/graphics/drawclosedcurve/#drawclosedcurve_3)(Pen, Point[], float, FillMode) | Рисует замкнутый кардинальный сплайн, определённый массивом структур Point, используя указанное натяжение. |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve)(Pen, PointF[]) | Рисует кардинальный сплайн через указанный массив структур PointF. |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_4)(Pen, Point[]) | Рисует кардинальный сплайн через указанный массив структур Point. |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_3)(Pen, PointF[], float) | Рисует кардинальный сплайн через указанный массив структур PointF, используя заданное натяжение. |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_6)(Pen, Point[], float) | Рисует кардинальный сплайн через указанный массив структур Point, используя заданное натяжение. |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_1)(Pen, PointF[], int, int) | Рисует кардинальный сплайн через указанный массив структур PointF, используя заданное натяжение. Рисование начинается со смещения от начала массива. |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_2)(Pen, PointF[], int, int, float) | Рисует кардинальный сплайн через указанный массив структур PointF, используя заданное натяжение. Рисование начинается со смещения от начала массива. |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_5)(Pen, Point[], int, int, float) | Рисует кардинальный сплайн через указанный массив структур Point, используя заданное натяжение. Рисование начинается со смещения от начала массива. |
| [DrawEllipse](../../aspose.drawing/graphics/drawellipse/#drawellipse)(Pen, RectangleF) | Рисует эллипс, определённый ограничивающим RectangleF. |
| [DrawEllipse](../../aspose.drawing/graphics/drawellipse/#drawellipse_1)(Pen, float, float, float, float) | Рисует эллипс, определённый ограничивающим прямоугольником, заданным парой координат, высотой и шириной. |
| [DrawIcon](../../aspose.drawing/graphics/drawicon/#drawicon)(Icon, Rectangle) | Рисует изображение, представленное указанным Icon, в области, заданной структурой Rectangle. |
| [DrawIcon](../../aspose.drawing/graphics/drawicon/#drawicon_1)(Icon, int, int) | Рисует изображение, представленное указанным Icon, в указанных координатах. |
| [DrawIconUnstretched](../../aspose.drawing/graphics/drawiconunstretched/)(Icon, Rectangle) | Рисует изображение, представленное указанным Icon, без масштабирования изображения. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage)(Image, Point) | Рисует указанное Image, используя его оригинальный физический размер, в указанном месте. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_1)(Image, PointF) | Рисует указанное Image, используя его оригинальный физический размер, в указанном месте. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_2)(Image, PointF[]) | Рисует указанное Image в указанном месте и с указанной формой и размером. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_5)(Image, Point[]) | Рисует указанное Е:Image в указанном месте и с указанной формой и размером. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_8)(Image, Rectangle) | Рисует указанное Image в указанном месте и с указанным размером. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_14)(Image, RectangleF) | Рисует указанное Image в указанном месте и с указанным размером. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_19)(Image, float, float) | Рисует указанное Image, используя его оригинальный физический размер, в указанном месте. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_16)(Image, int, int) | Рисует указанное изображение, используя его оригинальный физический размер, в месте, заданном парой координат. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_3)(Image, PointF[], RectangleF, GraphicsUnit) | Рисует указанную часть указанного Image в указанном месте и с указанным размером. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_6)(Image, Point[], Rectangle, GraphicsUnit) | Рисует указанную часть указанного Image в указанном месте и с указанным размером. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_9)(Image, Rectangle, Rectangle, GraphicsUnit) | Рисует указанную часть указанного Image в указанном месте и с указанным размером. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_15)(Image, RectangleF, RectangleF, GraphicsUnit) | Рисует указанную часть указанного Image в указанном месте и с указанным размером. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_21)(Image, float, float, float, float) | Рисует указанное Image, используя его оригинальный физический размер, в указанном месте и с указанным размером. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_20)(Image, float, float, RectangleF, GraphicsUnit) | Рисует часть изображения в указанном месте. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_18)(Image, int, int, int, int) | Рисует указанное Image в указанном месте и с указанным размером. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_17)(Image, int, int, Rectangle, GraphicsUnit) | Рисует часть изображения в указанном месте. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_4)(Image, PointF[], RectangleF, GraphicsUnit, ImageAttributes) | Рисует указанную часть указанного Image в указанном месте и с указанным размером. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_7)(Image, Point[], Rectangle, GraphicsUnit, ImageAttributes) | Рисует указанную часть указанного Image в указанном месте и с указанным размером. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_12)(Image, Rectangle, float, float, float, float, GraphicsUnit) | Рисует указанную часть указанного Image в указанном месте и с указанным размером. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_10)(Image, Rectangle, int, int, int, int, GraphicsUnit) | Рисует указанную часть указанного Image в указанном месте и с указанным размером. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_13)(Image, Rectangle, float, float, float, float, GraphicsUnit, ImageAttributes) | Рисует указанную часть указанного Image в указанном месте и с указанным размером. |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_11)(Image, Rectangle, int, int, int, int, GraphicsUnit, ImageAttributes) | Рисует указанную часть указанного Image в указанном месте и с указанным размером. |
| [DrawImageUnscaled](../../aspose.drawing/graphics/drawimageunscaled/#drawimageunscaled)(Image, Point) | Рисует указанное изображение, используя его оригинальный физический размер, в указанном месте. |
| [DrawImageUnscaled](../../aspose.drawing/graphics/drawimageunscaled/#drawimageunscaled_1)(Image, Rectangle) | Рисует указанное изображение, используя его оригинальный физический размер, в указанном месте. |
| [DrawImageUnscaled](../../aspose.drawing/graphics/drawimageunscaled/#drawimageunscaled_2)(Image, int, int) | Рисует указанное изображение, используя его оригинальный физический размер, в месте, заданном парой координат. |
| [DrawImageUnscaled](../../aspose.drawing/graphics/drawimageunscaled/#drawimageunscaled_3)(Image, int, int, int, int) | Рисует указанное изображение, используя его оригинальный физический размер, в месте, заданном парой координат. |
| [DrawImageUnscaledAndClipped](../../aspose.drawing/graphics/drawimageunscaledandclipped/)(Image, Rectangle) | Рисует указанное изображение без масштабирования и обрезает его при необходимости, чтобы поместить в указанный прямоугольник. |
| [DrawLine](../../aspose.drawing/graphics/drawline/#drawline)(Pen, Point, Point) | Рисует линию, соединяющую две структуры Point. |
| [DrawLine](../../aspose.drawing/graphics/drawline/#drawline_1)(Pen, PointF, PointF) | Рисует линию, соединяющую две структуры PointF. |
| [DrawLine](../../aspose.drawing/graphics/drawline/#drawline_3)(Pen, float, float, float, float) | Рисует линию, соединяющую две точки, указанные парами координат. |
| [DrawLine](../../aspose.drawing/graphics/drawline/#drawline_2)(Pen, int, int, int, int) | Рисует линию, соединяющую две точки, указанные парами координат. |
| [DrawLines](../../aspose.drawing/graphics/drawlines/#drawlines)(Pen, PointF[]) | Рисует серию отрезков, соединяющих массив структур PointF. |
| [DrawLines](../../aspose.drawing/graphics/drawlines/#drawlines_1)(Pen, Point[]) | Рисует серию отрезков, соединяющих массив структур Point. |
| [DrawPath](../../aspose.drawing/graphics/drawpath/)(Pen, GraphicsPath) | Рисует объект GraphicsPath. |
| [DrawPie](../../aspose.drawing/graphics/drawpie/#drawpie)(Pen, RectangleF, float, float) | Рисует сектор, определённый эллипсом, заданным структурой RectangleF, и двумя радиальными линиями. |
| [DrawPie](../../aspose.drawing/graphics/drawpie/#drawpie_1)(Pen, float, float, float, float, float, float) | Рисует сектор, определённый эллипсом, заданным парой координат, шириной, высотой и двумя радиальными линиями. |
| [DrawPolygon](../../aspose.drawing/graphics/drawpolygon/#drawpolygon)(Pen, PointF[]) | Рисует многоугольник, определённый массивом структур PointF. |
| [DrawPolygon](../../aspose.drawing/graphics/drawpolygon/#drawpolygon_1)(Pen, Point[]) | Рисует многоугольник, определённый массивом структур Point. |
| [DrawRectangle](../../aspose.drawing/graphics/drawrectangle/#drawrectangle)(Pen, Rectangle) | Рисует прямоугольник, заданный структурой Rectangle. |
| [DrawRectangle](../../aspose.drawing/graphics/drawrectangle/#drawrectangle_2)(Pen, float, float, float, float) | Рисует прямоугольник, заданный парой координат, шириной и высотой. |
| [DrawRectangle](../../aspose.drawing/graphics/drawrectangle/#drawrectangle_1)(Pen, int, int, int, int) | Рисует прямоугольник, заданный парой координат, шириной и высотой. |
| [DrawRectangles](../../aspose.drawing/graphics/drawrectangles/#drawrectangles)(Pen, RectangleF[]) | Рисует серию прямоугольников, заданных структурами RectangleF. |
| [DrawRectangles](../../aspose.drawing/graphics/drawrectangles/#drawrectangles_1)(Pen, Rectangle[]) | Рисует серию прямоугольников, заданных структурами Rectangle. |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring)(string, Font, Brush, PointF) | Рисует указанный текст в указанном месте с использованием указанных объектов Brush и Font. |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring_2)(string, Font, Brush, RectangleF) | Рисует указанный текст в указанном прямоугольнике с использованием указанных объектов Brush и Font, применяя атрибуты форматирования указанного StringFormat. |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring_4)(string, Font, Brush, float, float) | Рисует указанный текст в указанном месте с использованием указанных объектов Brush и Font. |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring_1)(string, Font, Brush, PointF, StringFormat) | Рисует указанный текст в указанном месте с использованием указанных объектов Brush и Font, применяя атрибуты форматирования указанного StringFormat. |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring_3)(string, Font, Brush, RectangleF, StringFormat) | Рисует указанный текст в указанном прямоугольнике с использованием указанных объектов Brush и Font, применяя атрибуты форматирования указанного StringFormat. |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring_5)(string, Font, Brush, float, float, StringFormat) | Рисует указанный текст в указанном месте с использованием указанных объектов Brush и Font, применяя атрибуты форматирования указанного StringFormat. |
| [EndContainer](../../aspose.drawing/graphics/endcontainer/)(GraphicsContainer) | Закрывает текущий графический контейнер и восстанавливает состояние этого Graphics до состояния, сохранённого вызовом метода BeginContainer. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_3)(Metafile, Point, EnumerateMetafileProc) | Отправляет записи из указанного [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанной точке. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_9)(Metafile, PointF, EnumerateMetafileProc) | Отправляет записи из указанного [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанной точке. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_15)(Metafile, PointF[], EnumerateMetafileProc) | Отправляет записи из указанного [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанном параллелограмме. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_21)(Metafile, Point[], EnumerateMetafileProc) | Отправляет записи из указанного [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанном параллелограмме. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_27)(Metafile, Rectangle, EnumerateMetafileProc) | Отправляет записи указанного [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанном прямоугольнике. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_33)(Metafile, RectangleF, EnumerateMetafileProc) | Отправляет записи указанного [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанном прямоугольнике. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_4)(Metafile, Point, EnumerateMetafileProc, IntPtr) | Отправляет записи из указанного [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанной точке. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_10)(Metafile, PointF, EnumerateMetafileProc, IntPtr) | Отправляет записи из указанного [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанной точке. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_16)(Metafile, PointF[], EnumerateMetafileProc, IntPtr) | Отправляет записи из указанного [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанном параллелограмме. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_22)(Metafile, Point[], EnumerateMetafileProc, IntPtr) | Отправляет записи из указанного [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанном параллелограмме. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_28)(Metafile, Rectangle, EnumerateMetafileProc, IntPtr) | Отправляет записи указанного [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанном прямоугольнике. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_34)(Metafile, RectangleF, EnumerateMetafileProc, IntPtr) | Отправляет записи указанного [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанном прямоугольнике. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_5)(Metafile, Point, EnumerateMetafileProc, IntPtr, ImageAttributes) | Отправляет записи из указанного [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанной точке с использованием указанных атрибутов изображения. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc) | Отправляет записи из выбранного прямоугольника [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанной точке. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_11)(Metafile, PointF, EnumerateMetafileProc, IntPtr, ImageAttributes) | Отправляет записи из указанного [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанной точке с использованием указанных атрибутов изображения. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_6)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc) | Отправляет записи из выбранного прямоугольника [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанной точке. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_17)(Metafile, PointF[], EnumerateMetafileProc, IntPtr, ImageAttributes) | Отправляет записи из указанного [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанном параллелограмме с использованием указанных атрибутов изображения. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_12)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc) | Отправляет записи из выбранного прямоугольника из S[`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанном параллелограмме. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_23)(Metafile, Point[], EnumerateMetafileProc, IntPtr, ImageAttributes) | Отправляет записи из указанного [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанном параллелограмме с использованием указанных атрибутов изображения. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_18)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc) | Отправляет записи из выбранного прямоугольника [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанном параллелограмме. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_29)(Metafile, Rectangle, EnumerateMetafileProc, IntPtr, ImageAttributes) | Отправляет записи указанного [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанном прямоугольнике с использованием указанных атрибутов изображения. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_24)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc) | Отправляет записи выбранного прямоугольника из [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанном прямоугольнике. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_35)(Metafile, RectangleF, EnumerateMetafileProc, IntPtr, ImageAttributes) | Отправляет записи указанного [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанном прямоугольнике с использованием указанных атрибутов изображения. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_30)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc) | Отправляет записи выбранного прямоугольника из [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанном прямоугольнике. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_1)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | Отправляет записи из выбранного прямоугольника [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанной точке. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_7)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | Отправляет записи из выбранного прямоугольника [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанной точке. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_13)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | Отправляет записи из выбранного прямоугольника [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанном параллелограмме. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_19)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | Отправляет записи из выбранного прямоугольника [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанном параллелограмме. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_25)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | Отправляет записи выбранного прямоугольника из [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанном прямоугольнике. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_31)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | Отправляет записи выбранного прямоугольника из [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанном прямоугольнике. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_2)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | Отправляет записи из выбранного прямоугольника [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанной точке с использованием указанных атрибутов изображения. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_8)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | Отправляет записи из выбранного прямоугольника [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанной точке с использованием указанных атрибутов изображения. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_14)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | Отправляет записи из выбранного прямоугольника [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанном параллелограмме с использованием указанных атрибутов изображения. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_20)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | Отправляет записи из выбранного прямоугольника [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанном параллелограмме с использованием указанных атрибутов изображения. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_26)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | Отправляет записи выбранного прямоугольника из [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанном прямоугольнике с использованием указанных атрибутов изображения. |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_32)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | Отправляет записи выбранного прямоугольника из [`Metafile`](../../aspose.drawing.imaging/metafile/), по одной, в метод обратного вызова для отображения в указанном прямоугольнике с использованием указанных атрибутов изображения. |
| [ExcludeClip](../../aspose.drawing/graphics/excludeclip/#excludeclip)(Rectangle) | Обновляет область отсечения этого Graphics, исключая область, указанную прямоугольником. |
| [ExcludeClip](../../aspose.drawing/graphics/excludeclip/#excludeclip_1)(Region) | Обновляет область отсечения этого Graphics, исключая область, указанную объектом Region. |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve)(Brush, PointF[]) | Заполняет внутреннюю часть замкнутой кардинальной сплайн-кривой, определённой массивом структур PointF. |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve_3)(Brush, Point[]) | Заполняет внутреннюю часть замкнутой кардинальной сплайн-кривой, определённой массивом структур Point. |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve_1)(Brush, PointF[], FillMode) | Заполняет внутреннюю часть замкнутой кардинальной сплайн-кривой, определённой массивом структур PointF, используя указанный режим заполнения. |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve_4)(Brush, Point[], FillMode) | Заполняет внутреннюю часть замкнутой кардинальной сплайн-кривой, определённой массивом структур Point, используя указанный режим заполнения. |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve_2)(Brush, PointF[], FillMode, float) | Заполняет внутреннюю часть замкнутой кардинальной сплайн-кривой, определённой массивом структур PointF, используя указанный режим заполнения и натяжение. |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve_5)(Brush, Point[], FillMode, float) | Заполняет внутреннюю часть замкнутой кардинальной сплайн-кривой, определённой массивом структур Point, используя указанный режим заполнения. |
| [FillEllipse](../../aspose.drawing/graphics/fillellipse/#fillellipse)(Brush, RectangleF) | Заполняет внутреннюю часть эллипса, определённого ограничивающим прямоугольником, заданным структурой RectangleF. |
| [FillEllipse](../../aspose.drawing/graphics/fillellipse/#fillellipse_1)(Brush, float, float, float, float) | Заполняет внутреннюю часть эллипса, определённого ограничивающим прямоугольником, заданным парой координат, шириной и высотой. |
| [FillPath](../../aspose.drawing/graphics/fillpath/)(Brush, GraphicsPath) | Заполняет внутреннюю часть объекта GraphicsPath. |
| [FillPie](../../aspose.drawing/graphics/fillpie/#fillpie)(Brush, Rectangle, float, float) | Заполняет внутреннюю часть сектора пирога, определённого эллипсом, заданным структурой Rectangle, и двумя радиальными линиями. |
| [FillPie](../../aspose.drawing/graphics/fillpie/#fillpie_2)(Brush, float, float, float, float, float, float) | Заполняет внутреннюю часть сектора пирога, определённого эллипсом, заданным парой координат, шириной, высотой и двумя радиальными линиями. |
| [FillPie](../../aspose.drawing/graphics/fillpie/#fillpie_1)(Brush, int, int, int, int, int, int) | Заполняет внутреннюю часть сектора пирога, определённого эллипсом, заданным парой координат, шириной, высотой и двумя радиальными линиями. |
| [FillPolygon](../../aspose.drawing/graphics/fillpolygon/#fillpolygon)(Brush, PointF[]) | Заполняет внутреннюю часть многоугольника, определённого массивом точек, заданных структурами PointF. |
| [FillPolygon](../../aspose.drawing/graphics/fillpolygon/#fillpolygon_2)(Brush, Point[]) | Заполняет внутреннюю часть многоугольника, определённого массивом точек, заданных структурами Point. |
| [FillPolygon](../../aspose.drawing/graphics/fillpolygon/#fillpolygon_1)(Brush, PointF[], FillMode) | Заполняет внутреннюю часть многоугольника, определённого массивом точек, заданных структурами PointF, используя указанный режим заполнения. |
| [FillPolygon](../../aspose.drawing/graphics/fillpolygon/#fillpolygon_3)(Brush, Point[], FillMode) | Заполняет внутреннюю часть многоугольника, определённого массивом точек, заданных структурами Point, используя указанный режим заполнения. |
| [FillRectangle](../../aspose.drawing/graphics/fillrectangle/#fillrectangle)(Brush, RectangleF) | Заполняет внутреннюю часть прямоугольника, заданного структурой RectangleF. |
| [FillRectangle](../../aspose.drawing/graphics/fillrectangle/#fillrectangle_1)(Brush, float, float, float, float) | Заполняет внутреннюю часть прямоугольника, заданного парой координат, шириной и высотой. |
| [FillRectangles](../../aspose.drawing/graphics/fillrectangles/#fillrectangles)(Brush, RectangleF[]) | Заполняет внутренние части серии прямоугольников, заданных структурами RectangleF. |
| [FillRectangles](../../aspose.drawing/graphics/fillrectangles/#fillrectangles_1)(Brush, Rectangle[]) | Заполняет внутренние части серии прямоугольников, заданных структурами Rectangle. |
| [FillRegion](../../aspose.drawing/graphics/fillregion/)(Brush, Region) | Заполняет внутреннюю часть объекта Region. |
| [Flush](../../aspose.drawing/graphics/flush/#flush)() | Принудительно выполняет все отложенные графические операции и сразу возвращается, не ожидая завершения операций. |
| [Flush](../../aspose.drawing/graphics/flush/#flush_1)(FlushIntention) | Принудительно выполняет все ожидающие графические операции методом ожидания или без ожидания, как указано, возвращаясь до завершения операций. |
| [GetHdc](../../aspose.drawing/graphics/gethdc/)() | Получает дескриптор контекста устройства, связанного с этим `Graphics`. |
| [GetNearestColor](../../aspose.drawing/graphics/getnearestcolor/)(Color) | Получает ближайший цвет к указанной структуре Color. |
| [IntersectClip](../../aspose.drawing/graphics/intersectclip/#intersectclip)(Rectangle) | Обновляет область отсечения этого `Graphics`, устанавливая её пересечение текущей области отсечения и указанной структуры Rectangle. |
| [IntersectClip](../../aspose.drawing/graphics/intersectclip/#intersectclip_1)(RectangleF) | Обновляет область отсечения этого `Graphics`, устанавливая её пересечение текущей области отсечения и указанной структуры RectangleF. |
| [IntersectClip](../../aspose.drawing/graphics/intersectclip/#intersectclip_2)(Region) | Обновляет область отсечения этого `Graphics`, устанавливая её пересечение текущей области отсечения и указанного объекта Region. |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible)(Point) | Указывает, содержится ли указанная структура Point в видимой области отсечения этого `Graphics`. |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_1)(PointF) | Указывает, содержится ли указанная структура PointF в видимой области отсечения этого `Graphics`. |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_2)(Rectangle) | Указывает, содержится ли прямоугольник, заданный структурой Rectangle, в видимой области отсечения этого `Graphics`. |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_3)(RectangleF) | Указывает, содержится ли прямоугольник, заданный структурой RectangleF, в видимой области отсечения этого `Graphics`. |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_6)(float, float) | Указывает, содержится ли точка, заданная парой координат, в видимой области отсечения этого `Graphics`. |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_4)(int, int) | Указывает, содержится ли точка, заданная парой координат, в видимой области отсечения этого `Graphics`. |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_7)(float, float, float, float) | Указывает, содержится ли прямоугольник, заданный парой координат, шириной и высотой, в видимой области отсечения этого `Graphics`. |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_5)(int, int, int, int) | Указывает, содержится ли прямоугольник, заданный парой координат, шириной и высотой, в видимой области отсечения этого `Graphics`. |
| [MeasureCharacterRanges](../../aspose.drawing/graphics/measurecharacterranges/)(string, Font, RectangleF, StringFormat) | Получает массив объектов Region, каждый из которых ограничивает диапазон позиций символов в указанной строке. |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring)(string, Font) | Измеряет указанную строку при отрисовке с указанным шрифтом Font. |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_5)(string, Font, int) | Измеряет указанную строку при отрисовке с указанным шрифтом Font. |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_2)(string, Font, SizeF) | Измеряет указанную строку при отрисовке с указанным шрифтом Font. |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_6)(string, Font, int, StringFormat) | Измеряет указанную строку при отрисовке с указанным шрифтом Font и форматировании с указанным объектом StringFormat. |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_1)(string, Font, PointF, StringFormat) | Измеряет указанную строку при отрисовке с указанным шрифтом Font и форматировании с указанным объектом StringFormat. |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_3)(string, Font, SizeF, StringFormat) | Измеряет указанную строку при отрисовке с указанным шрифтом Font и форматировании с указанным объектом StringFormat. |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_4)(string, Font, SizeF, StringFormat, out int, out int) | Измеряет указанную строку при отрисовке с указанным шрифтом Font и форматировании с указанным объектом StringFormat. |
| [MultiplyTransform](../../aspose.drawing/graphics/multiplytransform/#multiplytransform)(Matrix) | Умножает мировое преобразование этого `Graphics` на указанный объект Matrix. |
| [MultiplyTransform](../../aspose.drawing/graphics/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Умножает мировое преобразование этого `Graphics` на указанный объект Matrix в указанном порядке. |
| [ReleaseHdc](../../aspose.drawing/graphics/releasehdc/#releasehdc)() | Освобождает дескриптор контекста устройства, полученный предыдущим вызовом метода GetHdc этого `Graphics`. |
| [ReleaseHdc](../../aspose.drawing/graphics/releasehdc/#releasehdc_1)(IntPtr) | Освобождает дескриптор контекста устройства, полученный предыдущим вызовом метода GetHdc этого `Graphics`. |
| [ResetClip](../../aspose.drawing/graphics/resetclip/)() | Сбрасывает область отсечения этого `Graphics` в бесконечную область. |
| [ResetTransform](../../aspose.drawing/graphics/resettransform/)() | Сбрасывает матрицу мирового преобразования этого `Graphics` в единичную матрицу. |
| [Restore](../../aspose.drawing/graphics/restore/)(GraphicsState) | Восстанавливает состояние этого `Graphics` до состояния, представленного [`GraphicsState`](../../aspose.drawing.drawing2d/graphicsstate/). |
| [RotateTransform](../../aspose.drawing/graphics/rotatetransform/#rotatetransform)(float) | Применяет указанное вращение к матрице преобразования этого `Graphics`. |
| [RotateTransform](../../aspose.drawing/graphics/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Применяет указанное вращение к матрице преобразования этого `Graphics` в указанном порядке. |
| [Save](../../aspose.drawing/graphics/save/)() | Сохраняет текущее состояние этого `Graphics` и идентифицирует сохранённое состояние с помощью [`GraphicsState`](../../aspose.drawing.drawing2d/graphicsstate/). |
| [ScaleTransform](../../aspose.drawing/graphics/scaletransform/#scaletransform)(float, float) | Применяет указанную операцию масштабирования к матрице преобразования этого `Graphics`, предварительно добавляя её к матрице преобразования объекта. |
| [ScaleTransform](../../aspose.drawing/graphics/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Применяет указанную операцию масштабирования к матрице преобразования этого Graphics в указанном порядке. |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_2)(Graphics) | Устанавливает область отсечения этого `Graphics` в значение свойства Clip указанного `Graphics` |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip)(GraphicsPath) | Устанавливает область отсечения этого `Graphics` в указанный [`GraphicsPath`](../../aspose.drawing.drawing2d/graphicspath/). |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_4)(Rectangle) | Устанавливает область отсечения этого `Graphics` в результат указанной операции, объединяющей текущую область отсечения и прямоугольник, указанный структурой [`Rectangle`](../rectangle/). |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_6)(RectangleF) | Устанавливает область отсечения этого `Graphics` в результат указанной операции, объединяющей текущую область отсечения и прямоугольник, указанный структурой [`RectangleF`](../rectanglef/). |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_3)(Graphics, CombineMode) | Устанавливает область отсечения этого `Graphics` в результат указанной комбинирующей операции текущей области отсечения и свойства Clip указанного `Graphics`. |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_1)(GraphicsPath, CombineMode) | Устанавливает область отсечения этого `Graphics` в результат указанной операции, объединяющей текущую область отсечения и указанный [`GraphicsPath`](../../aspose.drawing.drawing2d/graphicspath/). |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_5)(Rectangle, CombineMode) | Устанавливает область отсечения этого `Graphics` в результат указанной операции, объединяющей текущую область отсечения и прямоугольник, указанный структурой [`Rectangle`](../rectangle/). |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_7)(RectangleF, CombineMode) | Устанавливает область отсечения этого `Graphics` в результат указанной операции, объединяющей текущую область отсечения и прямоугольник, указанный структурой [`RectangleF`](../rectanglef/). |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_8)(Region, CombineMode) | Устанавливает область отсечения этого Graphics в результат указанной операции, объединяющей текущую область отсечения и указанную Region. |
| [TransformPoints](../../aspose.drawing/graphics/transformpoints/#transformpoints)(CoordinateSpace, CoordinateSpace, PointF[]) | Преобразует массив точек из одного координатного пространства в другое, используя текущие мировые и страницные преобразования этого Graphics. |
| [TransformPoints](../../aspose.drawing/graphics/transformpoints/#transformpoints_1)(CoordinateSpace, CoordinateSpace, Point[]) | Преобразует массив точек из одного координатного пространства в другое, используя текущие мировые и страницные преобразования этого Graphics. |
| [TranslateClip](../../aspose.drawing/graphics/translateclip/#translateclip_1)(float, float) | Смещает область отсечения этого Graphics на указанные величины по горизонтали и вертикали. |
| [TranslateClip](../../aspose.drawing/graphics/translateclip/#translateclip)(int, int) | Смещает область отсечения этого Graphics на указанные величины по горизонтали и вертикали. |
| [TranslateTransform](../../aspose.drawing/graphics/translatetransform/#translatetransform)(float, float) | Изменяет начало координат, предварительно добавляя указанное смещение к матрице преобразования этого Graphics. |
| [TranslateTransform](../../aspose.drawing/graphics/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Изменяет начало координат, применяя указанное смещение к матрице преобразования этого Graphics в указанном порядке. |

## Другие члены

| Имя | Описание |
| --- | --- |
| delegate [DrawImageAbort](../../aspose.drawing/graphics.drawimageabort) | Предоставляет метод обратного вызова для определения, когда метод [`DrawImage`](./drawimage/) должен преждевременно отменить выполнение и прекратить отрисовку изображения. |
| delegate [EnumerateMetafileProc](../../aspose.drawing/graphics.enumeratemetafileproc) | Предоставляет метод обратного вызова для метода [`EnumerateMetafile`](./enumeratemetafile/). |

### См. также

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


