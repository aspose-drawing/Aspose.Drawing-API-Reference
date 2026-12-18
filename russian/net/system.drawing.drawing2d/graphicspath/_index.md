---
title: "Класс GraphicsPath"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "System.Drawing.Drawing2D.GraphicsPath класс. Представляет серию соединённых линий и кривых."
type: docs
weight: 260
url: /ru/net/system.drawing.drawing2d/graphicspath/
---
## GraphicsPath class

Представляет серию соединённых линий и кривых.

```csharp
public class GraphicsPath : IDisposable
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [GraphicsPath](graphicspath/#constructor)() | Инициализирует новый экземпляр класса GraphicsPath со значением FillMode, равным Alternate. |
| [GraphicsPath](graphicspath/#constructor_1)(FillMode) | Инициализирует новый экземпляр класса `GraphicsPath` с указанным перечислением FillMode. |
| [GraphicsPath](graphicspath/#constructor_2)(PointF[], byte[]) | Инициализирует новый экземпляр класса `GraphicsPath` с указанными [`PathPointType`](../pathpointtype/) и массивами PointF. |
| [GraphicsPath](graphicspath/#constructor_4)(Point[], byte[]) | Инициализирует новый экземпляр класса `GraphicsPath` с указанными [`PathPointType`](../pathpointtype/) и массивами Point. |
| [GraphicsPath](graphicspath/#constructor_3)(PointF[], byte[], FillMode) | Инициализирует новый экземпляр класса `GraphicsPath` с указанными PathPointType и массивами PointF, а также с указанным элементом перечисления FillMode.. |
| [GraphicsPath](graphicspath/#constructor_5)(Point[], byte[], FillMode) | Инициализирует новый экземпляр класса `GraphicsPath` с указанными PathPointType и массивами Point, а также с указанным элементом перечисления FillMode.. |

## Свойства

| Имя | Описание |
| --- | --- |
| [FillMode](../../system.drawing.drawing2d/graphicspath/fillmode/) { get; set; } | Получает или задаёт перечисление FillMode, определяющее, как заполняются внутренние области фигур в этом GraphicsPath. |
| [PathData](../../system.drawing.drawing2d/graphicspath/pathdata/) { get; } | Получает объект PathData, который инкапсулирует массивы точек и типов для этого GraphicsPath. |
| [PathPoints](../../system.drawing.drawing2d/graphicspath/pathpoints/) { get; } | Получает точки в пути. |
| [PathTypes](../../system.drawing.drawing2d/graphicspath/pathtypes/) { get; } | Получает типы соответствующих точек в массиве PathPoints. |
| [PointCount](../../system.drawing.drawing2d/graphicspath/pointcount/) { get; } | Получает количество элементов в массиве PathPoints или массиве PathTypes. |

## Методы

| Имя | Описание |
| --- | --- |
| [AddArc](../../system.drawing.drawing2d/graphicspath/addarc/#addarc_1)(RectangleF, float, float) | Добавляет эллиптическую дугу к текущей фигуре. |
| [AddArc](../../system.drawing.drawing2d/graphicspath/addarc/#addarc)(float, float, float, float, float, float) | Добавляет эллиптическую дугу к текущей фигуре. |
| [AddBezier](../../system.drawing.drawing2d/graphicspath/addbezier/#addbezier_1)(PointF, PointF, PointF, PointF) | Добавляет кубическую кривую Безье к текущей фигуре. |
| [AddBezier](../../system.drawing.drawing2d/graphicspath/addbezier/#addbezier)(float, float, float, float, float, float, float, float) | Добавляет кубическую кривую Безье к текущей фигуре. |
| [AddBeziers](../../system.drawing.drawing2d/graphicspath/addbeziers/#addbeziers)(PointF[]) | Добавляет последовательность соединённых кубических кривых Безье к текущей фигуре. |
| [AddBeziers](../../system.drawing.drawing2d/graphicspath/addbeziers/#addbeziers_1)(Point[]) | Добавляет последовательность соединённых кубических кривых Безье к текущей фигуре. |
| [AddClosedCurve](../../system.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve)(PointF[]) | Добавляет замкнутую кривую к этому пути. Используется кардинальная сплайн‑кривая, потому что кривая проходит через каждую точку в массиве. |
| [AddClosedCurve](../../system.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve_1)(PointF[], float) | Добавляет замкнутую кривую к этому пути. Используется кардинальная сплайн‑кривая, потому что кривая проходит через каждую точку в массиве. |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve)(PointF[]) | Добавляет сплайн‑кривую к текущей фигуре. Используется кардинальная сплайн‑кривая, потому что кривая проходит через каждую точку в массиве. |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve_3)(Point[]) | Добавляет сплайн‑кривую к текущей фигуре. Используется кардинальная сплайн‑кривая, потому что кривая проходит через каждую точку в массиве. |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve_2)(PointF[], float) | Добавляет сплайн‑кривую к текущей фигуре. |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve_1)(PointF[], int, int, float) | Добавляет сплайн‑кривую к текущей фигуре. |
| [AddEllipse](../../system.drawing.drawing2d/graphicspath/addellipse/#addellipse_1)(RectangleF) | Добавляет эллипс к текущему пути. |
| [AddEllipse](../../system.drawing.drawing2d/graphicspath/addellipse/#addellipse)(float, float, float, float) | Добавляет эллипс к текущему пути. |
| [AddLine](../../system.drawing.drawing2d/graphicspath/addline/#addline_1)(PointF, PointF) | Добавляет отрезок линии к этому GraphicsPath. |
| [AddLine](../../system.drawing.drawing2d/graphicspath/addline/#addline)(float, float, float, float) | Добавляет отрезок линии к этому GraphicsPath. |
| [AddLines](../../system.drawing.drawing2d/graphicspath/addlines/#addlines)(PointF[]) | Добавляет серию соединённых отрезков линий в конец этого GraphicsPath. |
| [AddLines](../../system.drawing.drawing2d/graphicspath/addlines/#addlines_1)(Point[]) | Добавляет серию соединённых отрезков линий в конец этого GraphicsPath. |
| [AddPath](../../system.drawing.drawing2d/graphicspath/addpath/)(GraphicsPath, bool) | Добавляет указанный GraphicsPath к этому пути. |
| [AddPie](../../system.drawing.drawing2d/graphicspath/addpie/#addpie_1)(Rectangle, float, float) | Добавляет контур формы сектора к этому пути. |
| [AddPie](../../system.drawing.drawing2d/graphicspath/addpie/#addpie)(float, float, float, float, float, float) | Добавляет контур формы сектора к этому пути. |
| [AddPolygon](../../system.drawing.drawing2d/graphicspath/addpolygon/#addpolygon)(PointF[]) | Добавляет многоугольник к этому пути. |
| [AddPolygon](../../system.drawing.drawing2d/graphicspath/addpolygon/#addpolygon_1)(Point[]) | Добавляет многоугольник к этому пути. |
| [AddRectangle](../../system.drawing.drawing2d/graphicspath/addrectangle/#addrectangle)(Rectangle) | Добавляет прямоугольник к этому пути. |
| [AddRectangle](../../system.drawing.drawing2d/graphicspath/addrectangle/#addrectangle_1)(RectangleF) | Добавляет прямоугольник к этому пути. |
| [AddRectangles](../../system.drawing.drawing2d/graphicspath/addrectangles/#addrectangles)(RectangleF[]) | Добавляет серию прямоугольников к этому пути. |
| [AddRectangles](../../system.drawing.drawing2d/graphicspath/addrectangles/#addrectangles_1)(Rectangle[]) | Добавляет серию прямоугольников к этому пути. |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring)(string, FontFamily, int, float, Point, StringFormat) | Добавляет строку текста к этому пути. |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring_1)(string, FontFamily, int, float, PointF, StringFormat) | Добавляет строку текста к этому пути. |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring_2)(string, FontFamily, int, float, Rectangle, StringFormat) | Добавляет строку текста к этому пути. |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring_3)(string, FontFamily, int, float, RectangleF, StringFormat) | Добавляет строку текста к этому пути. |
| [Clone](../../system.drawing.drawing2d/graphicspath/clone/)() | Создаёт копию текущего объекта пути. |
| [CloseAllFigures](../../system.drawing.drawing2d/graphicspath/closeallfigures/)() | Закрывает все открытые фигуры в этом пути и начинает новую фигуру. Каждая открытая фигура закрывается соединением линии от её конечной точки к начальной. |
| [CloseFigure](../../system.drawing.drawing2d/graphicspath/closefigure/)() | Закрывает текущую фигуру и начинает новую фигуру. Если текущая фигура содержит последовательность соединённых линий и кривых, метод замыкает контур, соединяя линию от конечной точки к начальной. |
| [Dispose](../../system.drawing.drawing2d/graphicspath/dispose/)() | Освобождает все ресурсы, используемые этим GraphicsPath. |
| [Flatten](../../system.drawing.drawing2d/graphicspath/flatten/#flatten)() | Преобразует каждую кривую в этом пути в последовательность соединённых отрезков линий. |
| [Flatten](../../system.drawing.drawing2d/graphicspath/flatten/#flatten_1)(Matrix) | Применяет указанное преобразование, а затем преобразует каждую кривую в этом GraphicsPath. |
| [Flatten](../../system.drawing.drawing2d/graphicspath/flatten/#flatten_2)(Matrix, float) | Преобразует каждую кривую в этом GraphicsPath в последовательность соединённых отрезков линий. |
| [GetBounds](../../system.drawing.drawing2d/graphicspath/getbounds/#getbounds)() | Возвращает прямоугольник, ограничивающий этот GraphicsPath. |
| [GetBounds](../../system.drawing.drawing2d/graphicspath/getbounds/#getbounds_1)(Matrix) | Возвращает прямоугольник, ограничивающий этот GraphicsPath, когда этот путь трансформируется указанной матрицей. |
| [GetBounds](../../system.drawing.drawing2d/graphicspath/getbounds/#getbounds_2)(Matrix, Pen) | Возвращает прямоугольник, ограничивающий этот GraphicsPath, когда текущий путь трансформируется указанной матрицей и рисуется указанным Pen. |
| [GetLastPoint](../../system.drawing.drawing2d/graphicspath/getlastpoint/)() | Получает последнюю точку в массиве PathPoints объекта `GraphicsPath`. |
| [IsOutlineVisible](../../system.drawing.drawing2d/graphicspath/isoutlinevisible/)(PointF, Pen) | Указывает, находится ли указанная точка внутри (под) контура этого GraphicsPath при рисовании указанным Pen. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_4)(Point) | Указывает, находится ли указанная точка внутри этого GraphicsPath. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_6)(PointF) | Указывает, находится ли указанная точка внутри этого GraphicsPath. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_2)(float, float) | Указывает, находится ли указанная точка внутри этого GraphicsPath. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible)(int, int) | Указывает, находится ли указанная точка внутри этого GraphicsPath. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_5)(Point, Graphics) | Указывает, находится ли указанная точка внутри этого GraphicsPath, используя указанный Graphics. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_7)(PointF, Graphics) | Указывает, находится ли указанная точка внутри этого GraphicsPath, используя указанный Graphics. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_3)(float, float, Graphics) | Указывает, находится ли указанная точка внутри этого GraphicsPath, используя указанный Graphics. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_1)(int, int, Graphics) | Указывает, находится ли указанная точка внутри этого GraphicsPath, используя указанный Graphics. |
| [Reset](../../system.drawing.drawing2d/graphicspath/reset/)() | Очищает массивы [`PathPoints`](./pathpoints/) и [`PathTypes`](./pathtypes/) и устанавливает [`FillMode`](../fillmode/) в значение Alternate. |
| [Reverse](../../system.drawing.drawing2d/graphicspath/reverse/)() | Изменяет порядок точек в массиве [`PathPoints`](./pathpoints/) объекта `GraphicsPath` на обратный. |
| [SetMarkers](../../system.drawing.drawing2d/graphicspath/setmarkers/)() | Устанавливает маркер на этом `GraphicsPath`. |
| [StartFigure](../../system.drawing.drawing2d/graphicspath/startfigure/)() | Начинает новую фигуру без закрытия текущей фигуры. Все последующие точки, добавляемые в путь, добавляются в эту новую фигуру. |
| [Transform](../../system.drawing.drawing2d/graphicspath/transform/)(Matrix) | Применяет матрицу преобразования к этому GraphicsPath. |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp)(PointF[], RectangleF) | Применяет трансформацию искажения, определённую прямоугольником и параллелограммом, к этому `GraphicsPath`. |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp_1)(PointF[], RectangleF, Matrix) | Применяет трансформацию искажения, определённую прямоугольником и параллелограммом, к этому `GraphicsPath`. |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp_2)(PointF[], RectangleF, Matrix, WarpMode) | Применяет трансформацию искажения, определённую прямоугольником и параллелограммом, к этому `GraphicsPath`. |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp_3)(PointF[], RectangleF, Matrix, WarpMode, float) | Применяет трансформацию искажения, определённую прямоугольником и параллелограммом, к этому `GraphicsPath`. |
| [Widen](../../system.drawing.drawing2d/graphicspath/widen/#widen)(Pen) | Добавляет дополнительный контур к пути. |
| [Widen](../../system.drawing.drawing2d/graphicspath/widen/#widen_1)(Pen, Matrix) | Добавляет дополнительный контур к GraphicsPath. |
| [Widen](../../system.drawing.drawing2d/graphicspath/widen/#widen_2)(Pen, Matrix, float) | Заменяет этот GraphicsPath кривыми, которые охватывают область, заполняемую при рисовании этого пути указанным pen. |

### См. также

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


