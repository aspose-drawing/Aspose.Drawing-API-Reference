---
title: "类 GraphicsPathIterator"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.Drawing2D.GraphicsPathIterator 类。提供遍历 GraphicsPath 中子路径并测试每个子路径中形状类型的能力。此类不可被继承。"
type: docs
weight: 240
url: /zh/net/aspose.drawing.drawing2d/graphicspathiterator/
---
## GraphicsPathIterator class

提供遍历 GraphicsPath 中子路径并测试每个子路径中包含的形状类型的能力。此类不可被继承。

```csharp
public sealed class GraphicsPathIterator : IDisposable
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [GraphicsPathIterator](graphicspathiterator/)(GraphicsPath) | 初始化 `GraphicsPathIterator` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Count](../../aspose.drawing.drawing2d/graphicspathiterator/count/) { get; } | 获取路径中的点数。 |
| [SubpathCount](../../aspose.drawing.drawing2d/graphicspathiterator/subpathcount/) { get; } | 获取路径中的子路径数量。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [CopyData](../../aspose.drawing.drawing2d/graphicspathiterator/copydata/)(ref PointF[], ref byte[], int, int) | 将关联的 [`GraphicsPath`](../graphicspath/) 的 GraphicsPath.PathPoints 属性和 GraphicsPath.PathTypes 属性数组复制到两个指定的数组中。 |
| [Dispose](../../aspose.drawing.drawing2d/graphicspathiterator/dispose/)() | 执行与释放、释放或重置非托管资源相关的应用程序定义任务。 |
| [Enumerate](../../aspose.drawing.drawing2d/graphicspathiterator/enumerate/)(ref PointF[], ref byte[]) | 将关联的 [`GraphicsPath`](../graphicspath/) 的 GraphicsPath.PathPoints 属性和 GraphicsPath.PathTypes 属性数组复制到两个指定的数组中。 |
| [HasCurve](../../aspose.drawing.drawing2d/graphicspathiterator/hascurve/)() | 指示与此 `GraphicsPathIterator` 关联的路径是否包含曲线。 |
| [NextMarker](../../aspose.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker)(GraphicsPath) | 此 `GraphicsPathIterator` 对象关联有一个 [`GraphicsPath`](../graphicspath/) 对象。此方法将关联的 [`GraphicsPath`](../graphicspath/) 增加到其路径中的下一个标记，并将当前标记与下一个标记（或路径结束）之间的所有点复制到传入的第二个 [`GraphicsPath`](../graphicspath/) 对象中。 |
| [NextMarker](../../aspose.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker_1)(out int, out int) | 将 `GraphicsPathIterator` 增加到路径中的下一个标记，并通过 [out] 参数返回起始和结束索引。 |
| [NextPathType](../../aspose.drawing.drawing2d/graphicspathiterator/nextpathtype/)(out byte, out int, out int) | 获取下一组具有相同类型的数据点的起始索引和结束索引。 |
| [NextSubpath](../../aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath)(GraphicsPath, out bool) | 从此 `GraphicsPathIterator` 的关联路径中获取下一个图形（子路径）。 |
| [NextSubpath](../../aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath_1)(out int, out int, out bool) | 将 `GraphicsPathIterator` 移动到路径中的下一个子路径。下一个子路径的起始索引和结束索引包含在 [out] 参数中。 |
| [Rewind](../../aspose.drawing.drawing2d/graphicspathiterator/rewind/)() | 将此 `GraphicsPathIterator` 回退到其关联路径的起始位置。 |

### 另请参阅

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


