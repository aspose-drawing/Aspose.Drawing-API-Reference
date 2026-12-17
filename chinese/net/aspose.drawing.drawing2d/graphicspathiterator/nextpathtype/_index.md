---
title: "GraphicsPathIterator.NextPathType"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "GraphicsPathIterator 方法。获取下一组所有点具有相同类型的数据点的起始索引和结束索引"
type: docs
weight: 90
url: /zh/net/aspose.drawing.drawing2d/graphicspathiterator/nextpathtype/
---
## GraphicsPathIterator.NextPathType method

获取下一组具有相同类型的数据点的起始索引和结束索引。

```csharp
public int NextPathType(out byte pathType, out int startIndex, out int endIndex)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| pathType | Byte& | [out] 接收组中所有点共享的点类型。可从 PathPointType 枚举中检索可能的类型。 |
| startIndex | Int32& | [out] 接收该点组的起始索引。 |
| endIndex | Int32& | [out] 接收该点组的结束索引。 |

### 返回值

此方法返回组中数据点的数量。如果路径中没有更多组，则此方法返回 0。

### 另请参阅

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


