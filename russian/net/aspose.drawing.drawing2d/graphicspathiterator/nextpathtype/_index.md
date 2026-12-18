---
title: "GraphicsPathIterator.NextPathType"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Метод GraphicsPathIterator. Получает начальный индекс и конечный индекс следующей группы точек данных, все из которых имеют одинаковый тип"
type: docs
weight: 90
url: /ru/net/aspose.drawing.drawing2d/graphicspathiterator/nextpathtype/
---
## GraphicsPathIterator.NextPathType method

Получает начальный и конечный индексы следующей группы точек данных, все из которых имеют один тип.

```csharp
public int NextPathType(out byte pathType, out int startIndex, out int endIndex)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| pathType | Byte& | [out] Принимает тип точки, общий для всех точек в группе. Возможные типы можно получить из перечисления PathPointType. |
| startIndex | Int32& | [out] Принимает начальный индекс группы точек. |
| endIndex | Int32& | [out] Принимает конечный индекс группы точек. |

### Возвращаемое значение

Этот метод возвращает количество точек данных в группе. Если в пути больше нет групп, метод возвращает 0.

### См. также

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


