---
title: "GraphicsPathIterator.NextMarker"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "GraphicsPathIterator 方法。将 GraphicsPathIterator 增加到路径中的下一个标记，并通过 out 参数返回起始和结束索引。"
type: docs
weight: 80
url: /zh/net/aspose.drawing.drawing2d/graphicspathiterator/nextmarker/
---
## NextMarker(out int, out int) {#nextmarker_1}

将 [`GraphicsPathIterator`](../) 增加到路径中的下一个标记，并通过 [out] 参数返回起始和结束索引。

```csharp
public int NextMarker(out int startIndex, out int endIndex)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| startIndex | Int32& | [out] 传入此参数的整数引用接收子路径起始点的索引。 |
| endIndex | Int32& | [out] 传入此参数的整数引用接收 startIndex 所指向的子路径结束点的索引。 |

### 返回值

此标记与下一个标记之间的点数。

### 另请参阅

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextMarker(GraphicsPath) {#nextmarker}

此 [`GraphicsPathIterator`](../) 对象关联有一个 [`GraphicsPath`](../../graphicspath/) 对象。此方法将关联的 [`GraphicsPath`](../../graphicspath/) 增加到其路径中的下一个标记，并将当前标记与下一个标记（或路径结束）之间的所有点复制到传入的第二个 [`GraphicsPath`](../../graphicspath/) 对象中。

```csharp
public int NextMarker(GraphicsPath path)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| path | GraphicsPath | 将要复制点的 [`GraphicsPath`](../../graphicspath/) 对象。 |

### 返回值

此标记与下一个标记之间的点数。

### 另请参阅

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


