---
title: "GraphicsPathIterator.NextMarker"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Метод GraphicsPathIterator. Перемещает GraphicsPathIterator к следующему маркеру в пути и возвращает начальные и конечные индексы через выходные параметры."
type: docs
weight: 80
url: /ru/net/aspose.drawing.drawing2d/graphicspathiterator/nextmarker/
---
## NextMarker(out int, out int) {#nextmarker_1}

Перемещает [`GraphicsPathIterator`](../) к следующему маркеру в пути и возвращает начальные и конечные индексы через параметры [out].

```csharp
public int NextMarker(out int startIndex, out int endIndex)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| startIndex | Int32& | [out] Целочисленная ссылка, передаваемая в этот параметр, получает индекс точки, начинающей подпуть. |
| endIndex | Int32& | [out] Целочисленная ссылка, передаваемая в этот параметр, получает индекс точки, завершающей подпуть, к которому указывает startIndex. |

### Возвращаемое значение

Количество точек между этим маркером и следующим.

### См. также

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextMarker(GraphicsPath) {#nextmarker}

У этого объекта [`GraphicsPathIterator`](../) есть связанный объект [`GraphicsPath`](../../graphicspath/). Этот метод перемещает связанный [`GraphicsPath`](../../graphicspath/) к следующему маркеру в его пути и копирует все точки, находящиеся между текущим маркером и следующим маркером (или концом пути), во второй объект [`GraphicsPath`](../../graphicspath/), переданный в параметр.

```csharp
public int NextMarker(GraphicsPath path)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| path | GraphicsPath | Объект [`GraphicsPath`](../../graphicspath/), в который будут скопированы точки. |

### Возвращаемое значение

Количество точек между этим маркером и следующим.

### См. также

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


