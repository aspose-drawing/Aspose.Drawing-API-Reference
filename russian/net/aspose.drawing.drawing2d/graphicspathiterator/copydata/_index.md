---
title: "GraphicsPathIterator.CopyData"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Метод GraphicsPathIterator. Копирует массивы свойства GraphicsPath.PathPoints и свойства GraphicsPath.PathTypes связанного GraphicsPath в два указанных массива."
type: docs
weight: 40
url: /ru/net/aspose.drawing.drawing2d/graphicspathiterator/copydata/
---
## GraphicsPathIterator.CopyData method

Копирует массивы свойства GraphicsPath.PathPoints и свойства GraphicsPath.PathTypes связанного [`GraphicsPath`](../../graphicspath/) в два указанных массива.

```csharp
public int CopyData(ref PointF[] points, ref byte[] types, int startIndex, int endIndex)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| точки | PointF[]& | По возврату содержит массив структур System.Drawing.PointF, представляющих точки в пути. |
| типы | Byte[]& | По возврату содержит массив байтов, представляющих типы точек в пути. |
| startIndex | Int32 | Указывает начальный индекс массивов. |
| endIndex | Int32 | Указывает конечный индекс массивов. |

### Возвращаемое значение

Количество скопированных точек.

### См. также

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


