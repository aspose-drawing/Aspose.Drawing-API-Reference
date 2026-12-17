---
title: "GraphicsPathIterator.CopyData"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "GraphicsPathIterator 方法。将关联的 GraphicsPath 的 GraphicsPath.PathPoints 属性和 GraphicsPath.PathTypes 属性数组复制到两个指定的数组中。"
type: docs
weight: 40
url: /zh/net/aspose.drawing.drawing2d/graphicspathiterator/copydata/
---
## GraphicsPathIterator.CopyData method

将关联的 [`GraphicsPath`](../../graphicspath/) 的 GraphicsPath.PathPoints 属性和 GraphicsPath.PathTypes 属性数组复制到两个指定的数组中。

```csharp
public int CopyData(ref PointF[] points, ref byte[] types, int startIndex, int endIndex)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| points | PointF[]& | 返回时，包含一个表示路径中点的 System.Drawing.PointF 结构数组。 |
| 类型 | Byte[]& | 返回时，包含一个表示路径中点类型的字节数组。 |
| startIndex | Int32 | 指定数组的起始索引。 |
| endIndex | Int32 | 指定数组的结束索引。 |

### 返回值

已复制的点数。

### 另请参阅

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


