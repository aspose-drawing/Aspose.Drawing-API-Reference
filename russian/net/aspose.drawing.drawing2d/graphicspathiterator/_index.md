---
title: "Класс GraphicsPathIterator"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Класс Aspose.Drawing.Drawing2D.GraphicsPathIterator. Предоставляет возможность перебрать подпути в GraphicsPath и проверить типы фигур, содержащихся в каждом подпути. Этот класс не может быть наследован"
type: docs
weight: 240
url: /ru/net/aspose.drawing.drawing2d/graphicspathiterator/
---
## GraphicsPathIterator class

Обеспечивает возможность перебора подпутей в объекте GraphicsPath и проверки типов фигур, содержащихся в каждой подпуте. Этот класс не может быть наследован.

```csharp
public sealed class GraphicsPathIterator : IDisposable
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [GraphicsPathIterator](graphicspathiterator/)(GraphicsPath) | Инициализирует новый экземпляр класса `GraphicsPathIterator`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Count](../../aspose.drawing.drawing2d/graphicspathiterator/count/) { get; } | Получает количество точек в пути. |
| [SubpathCount](../../aspose.drawing.drawing2d/graphicspathiterator/subpathcount/) { get; } | Получает количество подпутей в пути. |

## Методы

| Имя | Описание |
| --- | --- |
| [CopyData](../../aspose.drawing.drawing2d/graphicspathiterator/copydata/)(ref PointF[], ref byte[], int, int) | Копирует массивы свойств GraphicsPath.PathPoints и GraphicsPath.PathTypes связанного [`GraphicsPath`](../graphicspath/) в два указанных массива. |
| [Dispose](../../aspose.drawing.drawing2d/graphicspathiterator/dispose/)() | Выполняет определяемые приложением задачи, связанные с освобождением, выпуском или сбросом неуправляемых ресурсов. |
| [Enumerate](../../aspose.drawing.drawing2d/graphicspathiterator/enumerate/)(ref PointF[], ref byte[]) | Копирует массивы свойств GraphicsPath.PathPoints и GraphicsPath.PathTypes связанного [`GraphicsPath`](../graphicspath/) в два указанных массива. |
| [HasCurve](../../aspose.drawing.drawing2d/graphicspathiterator/hascurve/)() | Указывает, содержит ли путь, связанный с этим `GraphicsPathIterator`, кривую. |
| [NextMarker](../../aspose.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker)(GraphicsPath) | Этот объект `GraphicsPathIterator` имеет связанный объект [`GraphicsPath`](../graphicspath/). Этот метод перемещает связанный [`GraphicsPath`](../graphicspath/) к следующему маркеру в его пути и копирует все точки, находящиеся между текущим маркером и следующим маркером (или концом пути), во второй объект [`GraphicsPath`](../graphicspath/), переданный в параметр. |
| [NextMarker](../../aspose.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker_1)(out int, out int) | Перемещает `GraphicsPathIterator` к следующему маркеру в пути и возвращает начальный и конечный индексы через параметры [out]. |
| [NextPathType](../../aspose.drawing.drawing2d/graphicspathiterator/nextpathtype/)(out byte, out int, out int) | Получает начальный и конечный индексы следующей группы точек данных, все из которых имеют один тип. |
| [NextSubpath](../../aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath)(GraphicsPath, out bool) | Получает следующую фигуру (подпуть) из связанного пути этого `GraphicsPathIterator`. |
| [NextSubpath](../../aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath_1)(out int, out int, out bool) | Перемещает `GraphicsPathIterator` к следующему подпуту в пути. Начальный и конечный индексы следующего подпутя находятся в параметрах [out]. |
| [Rewind](../../aspose.drawing.drawing2d/graphicspathiterator/rewind/)() | Перематывает этот `GraphicsPathIterator` к началу его связанного пути. |

### См. также

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


