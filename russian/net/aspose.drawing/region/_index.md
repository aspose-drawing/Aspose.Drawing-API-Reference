---
title: "Класс Region"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Класс Aspose.Drawing.Region. Описывает внутреннюю часть графической фигуры, состоящей из прямоугольников и путей. Этот класс не может быть наследован."
type: docs
weight: 1020
url: /ru/net/aspose.drawing/region/
---
## Region class

Описывает внутреннюю часть графической фигуры, состоящей из прямоугольников и путей. Этот класс не может быть наследован.

```csharp
public sealed class Region : IDisposable
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Region](region/#constructor)() | Инициализирует новый экземпляр класса `Region`. |
| [Region](region/#constructor_1)(GraphicsPath) | Инициализирует новый экземпляр класса `Region` с указанным GraphicsPath. |
| [Region](region/#constructor_3)(Rectangle) | Инициализирует новый экземпляр класса `Region` из указанной структуры Rectangle. |
| [Region](region/#constructor_4)(RectangleF) | Инициализирует новый экземпляр класса `Region` из указанной структуры RectangleF. |
| [Region](region/#constructor_2)(RegionData) | Инициализирует новый экземпляр класса `Region` из указанных данных. |

## Методы

| Имя | Описание |
| --- | --- |
| [Clone](../../aspose.drawing/region/clone/)() | Создаёт точную копию этого Region. |
| [Complement](../../aspose.drawing/region/complement/#complement)(GraphicsPath) | Обновляет этот Region, чтобы он содержал часть указанного GraphicsPath, не пересекающуюся с этим Region. |
| [Complement](../../aspose.drawing/region/complement/#complement_1)(Rectangle) | Обновляет этот Region, чтобы он содержал часть указанной структуры Rectangle, не пересекающуюся с этим Region. |
| [Complement](../../aspose.drawing/region/complement/#complement_2)(RectangleF) | Обновляет этот Region, чтобы он содержал часть указанной структуры RectangleF, не пересекающуюся с этим Region. |
| [Complement](../../aspose.drawing/region/complement/#complement_3)(Region) | Обновляет этот Region, чтобы он содержал часть указанного Region, не пересекающуюся с этим Region. |
| [Dispose](../../aspose.drawing/region/dispose/)() | Освобождает все ресурсы, используемые этим Region. |
| [Equals](../../aspose.drawing/region/equals/#equals)(Region, Graphics) | Проверяет, идентичен ли указанный Region этому Region на указанной поверхности рисования. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude)(GraphicsPath) | Обновляет этот Region, чтобы он содержал только часть его внутренней области, не пересекающуюся с указанным GraphicsPath. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_1)(Rectangle) | Обновляет эту Region, чтобы она содержала только ту часть её внутренней области, которая не пересекается с указанной структурой Rectangle. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_2)(RectangleF) | Обновляет эту Region, чтобы она содержала только ту часть её внутренней области, которая не пересекается с указанной структурой RectangleF. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_3)(Region) | Обновляет эту Region, чтобы она содержала только ту часть её внутренней области, которая не пересекается с указанной Region. |
| [GetBounds](../../aspose.drawing/region/getbounds/)(Graphics) | Получает структуру RectangleF, представляющую прямоугольник, ограничивающий эту Region на поверхности рисования объекта Graphics. |
| [GetRegionData](../../aspose.drawing/region/getregiondata/)() | Возвращает объект RegionData, представляющий информацию, описывающую эту Region. |
| [GetRegionScans](../../aspose.drawing/region/getregionscans/)(Matrix) | Возвращает массив структур RectangleF, приближающих эту Region после применения указанного матричного преобразования. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect)(GraphicsPath) | Обновляет эту Region до пересечения её с указанным GraphicsPath. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_1)(Rectangle) | Обновляет эту Region до пересечения её с указанной структурой Rectangle. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_2)(RectangleF) | Обновляет эту Region до пересечения её с указанной структурой RectangleF. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_3)(Region) | Обновляет эту Region до пересечения её с указанной Region. |
| [IsEmpty](../../aspose.drawing/region/isempty/)(Graphics) | Проверяет, имеет ли эта Region пустую внутреннюю область на указанной поверхности рисования. |
| [IsInfinite](../../aspose.drawing/region/isinfinite/)(Graphics) | Проверяет, имеет ли эта Region бесконечную внутреннюю область на указанной поверхности рисования. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible)(Point) | Проверяет, содержится ли указанная структура Point в этой Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_2)(PointF) | Проверяет, содержится ли указанная структура PointF в этой Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_4)(Rectangle) | Проверяет, содержится ли какая-либо часть указанной структуры Rectangle в этой Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_6)(RectangleF) | Проверяет, содержится ли какая-либо часть указанной структуры RectangleF в этой Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_11)(float, float) | Проверяет, содержится ли указанная точка в этой Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_1)(Point, Graphics) | Проверяет, содержится ли указанная структура Point в этой Region при отрисовке с использованием указанного Graphics. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_3)(PointF, Graphics) | Проверяет, содержится ли указанная структура PointF в этой Region при отрисовке с использованием указанного Graphics. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_5)(Rectangle, Graphics) | Проверяет, содержится ли какая-либо часть указанной структуры Rectangle в этой Region при отрисовке с использованием указанного Graphics. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_7)(RectangleF, Graphics) | Проверяет, содержится ли какая-либо часть указанной структуры RectangleF в этой Region при отрисовке с использованием указанного Graphics. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_12)(float, float, Graphics) | Проверяет, содержится ли указанная точка в этой Region при отрисовке с использованием указанного Graphics. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_8)(int, int, Graphics) | Проверяет, содержится ли указанная точка в этом объекте Region при отрисовке с использованием указанного объекта Graphics. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_13)(float, float, float, float) | Проверяет, содержится ли какая-либо часть указанного прямоугольника в этой Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_9)(int, int, int, int) | Проверяет, содержится ли какая-либо часть указанного прямоугольника в этой Region. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_14)(float, float, float, float, Graphics) | Проверяет, содержится ли какая-либо часть указанного прямоугольника в этой Region при отрисовке с использованием указанного Graphics. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_10)(int, int, int, int, Graphics) | Проверяет, содержится ли какая-либо часть указанного прямоугольника в этой Region при отрисовке с использованием указанного Graphics. |
| [MakeEmpty](../../aspose.drawing/region/makeempty/)() | Инициализирует этот Region пустым внутренним пространством. |
| [MakeInfinite](../../aspose.drawing/region/makeinfinite/)() | Инициализирует этот объект Region бесконечным внутренним пространством. |
| [Transform](../../aspose.drawing/region/transform/)(Matrix) | Трансформирует этот Region с помощью указанной матрицы. |
| [Translate](../../aspose.drawing/region/translate/#translate_1)(float, float) | Смещает координаты этого Region на указанную величину. |
| [Translate](../../aspose.drawing/region/translate/#translate)(int, int) | Смещает координаты этого Region на указанную величину. |
| [Union](../../aspose.drawing/region/union/#union)(GraphicsPath) | Обновляет этот Region до объединения его с указанным GraphicsPath. |
| [Union](../../aspose.drawing/region/union/#union_1)(Rectangle) | Обновляет этот Region до объединения его с указанной структурой Rectangle. |
| [Union](../../aspose.drawing/region/union/#union_2)(RectangleF) | Обновляет этот Region до объединения его с указанной структурой RectangleF. |
| [Union](../../aspose.drawing/region/union/#union_3)(Region) | Обновляет этот Region до объединения его с указанным Region. |
| [Xor](../../aspose.drawing/region/xor/#xor)(GraphicsPath) | Обновляет этот Region до объединения за вычетом пересечения его с указанным GraphicsPath. |
| [Xor](../../aspose.drawing/region/xor/#xor_1)(Rectangle) | Обновляет этот Region до объединения за вычетом пересечения его с указанной структурой Rectangle. |
| [Xor](../../aspose.drawing/region/xor/#xor_2)(RectangleF) | Обновляет этот Region до объединения за вычетом пересечения его с указанной структурой RectangleF. |
| [Xor](../../aspose.drawing/region/xor/#xor_3)(Region) | Обновляет этот Region до объединения за вычетом пересечения его с указанным Region. |

### См. также

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


