---
title: "GraphicsPath.AddCurve"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "GraphicsPath 方法。向当前图形添加样条曲线。使用基数样条曲线，因为该曲线会经过数组中的每个点。"
type: docs
weight: 110
url: /zh/net/aspose.drawing.drawing2d/graphicspath/addcurve/
---
## AddCurve(Point[]) {#addcurve_3}

向当前图形添加一个样条曲线。使用基数样条曲线，因为该曲线会经过数组中的每个点。

```csharp
public void AddCurve(Point[] points)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| points | Point[] | 一个表示定义曲线的点的 Point 结构数组。 |

### 另请参阅

* struct [Point](../../../aspose.drawing/point/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[]) {#addcurve}

向当前图形添加一个样条曲线。使用基数样条曲线，因为该曲线会经过数组中的每个点。

```csharp
public void AddCurve(PointF[] points)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| points | PointF[] | 一个表示定义曲线的点的 PointF 结构数组。 |

### 另请参阅

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], float) {#addcurve_2}

向当前图形添加一个样条曲线。

```csharp
public void AddCurve(PointF[] points, float tension)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| points | PointF[] | 一个表示定义曲线的点的 PointF 结构数组。 |
| tension | Single | 一个指定曲线在控制点之间弯曲程度的值。大于 1 的值会产生不可预测的结果。 |

### 另请参阅

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], int, int, float) {#addcurve_1}

向当前图形添加一个样条曲线。

```csharp
public void AddCurve(PointF[] points, int offset, int numberOfSegments, float tension)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| points | PointF[] | 一个表示定义曲线的点的 PointF 结构数组。 |
| offset | Int32 | 在 *points* 数组中用作曲线第一个点的元素索引。 |
| numberOfSegments | Int32 | 用于绘制曲线的段数。段可以视为连接两个点的直线。 |
| tension | Single | 一个指定曲线在控制点之间弯曲程度的值。大于 1 的值会产生不可预测的结果。 |

### 另请参阅

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


