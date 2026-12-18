---
title: "Класс GraphicsPathIterator"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Класс System.Drawing.Drawing2D.GraphicsPathIterator. Предоставляет возможность перебора подпутей в GraphicsPath и проверки типов фигур, содержащихся в каждой подпуте. Этот класс не может быть унаследован."
type: docs
weight: 270
url: /ru/net/system.drawing.drawing2d/graphicspathiterator/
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
| [Count](../../system.drawing.drawing2d/graphicspathiterator/count/) { get; } | Получает количество точек в пути. |
| [SubpathCount](../../system.drawing.drawing2d/graphicspathiterator/subpathcount/) { get; } | Получает количество подпутей в пути. |

## Методы

| Имя | Описание |
| --- | --- |
| [CopyData](../../system.drawing.drawing2d/graphicspathiterator/copydata/)(ref PointF[], ref byte[], int, int) | Копирует массивы свойств GraphicsPath.PathPoints и GraphicsPath.PathTypes связанного [`GraphicsPath`](../graphicspath/) в два указанных массива. |
| [Dispose](../../system.drawing.drawing2d/graphicspathiterator/dispose/)() | Выполняет определяемые приложением задачи, связанные с освобождением, выпуском или сбросом неуправляемых ресурсов. |
| [Enumerate](../../system.drawing.drawing2d/graphicspathiterator/enumerate/)(ref PointF[], ref byte[]) | Копирует массивы свойств GraphicsPath.PathPoints и GraphicsPath.PathTypes связанного [`GraphicsPath`](../graphicspath/) в два указанных массива. |
| [HasCurve](../../system.drawing.drawing2d/graphicspathiterator/hascurve/)() | Указывает, содержит ли путь, связанный с этим `GraphicsPathIterator`, кривую. |
| [NextMarker](../../system.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker_1)(GraphicsPath) | Этот объект `GraphicsPathIterator` имеет связанный объект [`GraphicsPath`](../graphicspath/). Этот метод перемещает связанный [`GraphicsPath`](../graphicspath/) к следующему маркеру в его пути и копирует все точки, находящиеся между текущим маркером и следующим маркером (или концом пути), во второй объект [`GraphicsPath`](../graphicspath/), переданный в параметр. |
| [NextMarker](../../system.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker)(out int, out int) | Перемещает `GraphicsPathIterator` к следующему маркеру в пути и возвращает начальный и конечный индексы через параметры [out]. |
| [NextPathType](../../system.drawing.drawing2d/graphicspathiterator/nextpathtype/)(out byte, out int, out int) | Получает начальный и конечный индексы следующей группы точек данных, все из которых имеют один тип. |
| [NextSubpath](../../system.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath_1)(GraphicsPath, out bool) | Получает следующую фигуру (подпуть) из связанного пути этого `GraphicsPathIterator`. |
| [NextSubpath](../../system.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath)(out int, out int, out bool) | Перемещает `GraphicsPathIterator` к следующему подпуту в пути. Начальный и конечный индексы следующего подпутя находятся в параметрах [out]. |
| [Rewind](../../system.drawing.drawing2d/graphicspathiterator/rewind/)() | Перематывает этот `GraphicsPathIterator` к началу его связанного пути. |

### См. также

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


