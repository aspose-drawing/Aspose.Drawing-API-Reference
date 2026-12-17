---
title: "GraphicsPathIterator.NextSubpath"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "GraphicsPathIterator 方法。将 GraphicsPathIterator 移动到路径中的下一个子路径。下一个子路径的起始索引和结束索引包含在 out 参数中"
type: docs
weight: 100
url: /zh/net/aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/
---
## NextSubpath(out int, out int, out bool) {#nextsubpath_1}

将 [`GraphicsPathIterator`](../) 移动到路径中的下一个子路径。下一个子路径的起始索引和结束索引包含在 [out] 参数中。

```csharp
public int NextSubpath(out int startIndex, out int endIndex, out bool isClosed)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| startIndex | Int32& | [out] 接收下一个子路径的起始索引。 |
| endIndex | Int32& | [out] 接收下一个子路径的结束索引。 |
| isClosed | Boolean& | [out] 指示子路径是否闭合。 |

### 返回值

检索到的图形（子路径）中的数据点数量。若没有更多图形可检索，则返回零。

### 另请参阅

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextSubpath(GraphicsPath, out bool) {#nextsubpath}

从此 [`GraphicsPathIterator`](../) 的关联路径获取下一个图形（子路径）。

```csharp
public int NextSubpath(GraphicsPath path, out bool isClosed)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| path | GraphicsPath | 一个 [`GraphicsPath`](../../graphicspath/)，其数据点将被设置为匹配此迭代器检索到的图形（子路径）的数据点。 |
| isClosed | Boolean& | [out] 指示当前子路径是否闭合。如果图形闭合则为 true，否则为 false。 |

### 返回值

检索到的图形（子路径）中的数据点数量。若没有更多图形可检索，则返回零。

### 另请参阅

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


