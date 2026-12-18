---
title: "GraphicsPathIterator.NextSubpath"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Метод GraphicsPathIterator. Перемещает GraphicsPathIterator к следующему подпути в пути. Начальный и конечный индексы следующего подпути находятся в параметрах out"
type: docs
weight: 100
url: /ru/net/aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/
---
## NextSubpath(out int, out int, out bool) {#nextsubpath_1}

Перемещает [`GraphicsPathIterator`](../) к следующему подпути в пути. Начальный и конечный индексы следующего подпути находятся в параметрах [out].

```csharp
public int NextSubpath(out int startIndex, out int endIndex, out bool isClosed)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| startIndex | Int32& | [out] Принимает начальный индекс следующего подпути. |
| endIndex | Int32& | [out] Принимает конечный индекс следующего подпути. |
| isClosed | Boolean& | [out] Указывает, закрыт ли подпуть. |

### Возвращаемое значение

Количество точек данных в полученной фигуре (подпуть). Если больше нет фигур для получения, возвращается ноль.

### См. также

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextSubpath(GraphicsPath, out bool) {#nextsubpath}

Получает следующую фигуру (подпуть) из связанного пути этого [`GraphicsPathIterator`](../).

```csharp
public int NextSubpath(GraphicsPath path, out bool isClosed)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| path | GraphicsPath | Объект [`GraphicsPath`](../../graphicspath/), у которого точки данных должны быть установлены в соответствии с точками данных полученной фигуры (подпути) для этого итератора. |
| isClosed | Boolean& | [out] Указывает, закрыт ли текущий подпуть. Значение истинно, если фигура закрыта, иначе ложно. |

### Возвращаемое значение

Количество точек данных в полученной фигуре (подпуть). Если больше нет фигур для получения, возвращается ноль.

### См. также

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


