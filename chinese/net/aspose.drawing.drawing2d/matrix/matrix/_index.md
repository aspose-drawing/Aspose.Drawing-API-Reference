---
title: "Matrix.Matrix"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Matrix 构造函数。将 Matrix 类的新实例初始化为单位矩阵。"
type: docs
weight: 10
url: /zh/net/aspose.drawing.drawing2d/matrix/matrix/
---
## Matrix() {#constructor}

将 Matrix 类的新实例初始化为单位矩阵。

```csharp
public Matrix()
```

### 另请参阅

* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(float, float, float, float, float, float) {#constructor_3}

使用指定的元素初始化 Matrix 类的新实例。

```csharp
public Matrix(float m11, float m12, float m21, float m22, float dx, float dy)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| m11 | Single | 新 Matrix 第一行第一列的值。 |
| m12 | Single | 新 Matrix 第一行第二列的值。 |
| m21 | Single | 新 Matrix 第二行第一列的值。 |
| m22 | Single | 新 Matrix 第二行第二列的值。 |
| dx | Single | 新 Matrix 第三行第一列的值。 |
| dy | Single | 新 Matrix 第三行第二列的值。 |

### 另请参阅

* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(Rectangle, Point[]) {#constructor_1}

将 [`Matrix`](../) 类的新实例初始化为由指定矩形和点数组定义的几何变换。

```csharp
public Matrix(Rectangle rect, Point[] plgpts)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| rect | Rectangle | 表示待变换矩形的 Rectangle 结构体。 |
| plgpts | Point[] | 一个包含三个 Point 结构的数组，表示要将矩形的左上、右上和左下角变换到的平行四边形的三个点。平行四边形的右下角由前三个角推断得到。 |

### 另请参阅

* struct [Rectangle](../../../aspose.drawing/rectangle/)
* struct [Point](../../../aspose.drawing/point/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(RectangleF, PointF[]) {#constructor_2}

将 [`Matrix`](../) 类的新实例初始化为由指定矩形和点数组定义的几何变换。

```csharp
public Matrix(RectangleF rect, PointF[] plgpts)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| rect | RectangleF | 表示待变换矩形的 RectangleF 结构体。 |
| plgpts | PointF[] | 一个包含三个 PointF 结构的数组，表示要将矩形的左上、右上和左下角变换到的平行四边形的三个点。平行四边形的右下角由前三个角推断得到。 |

### 另请参阅

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* struct [PointF](../../../aspose.drawing/pointf/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)


