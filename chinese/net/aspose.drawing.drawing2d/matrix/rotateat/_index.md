---
title: "Matrix.RotateAt"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Matrix 方法。围绕 point 参数指定的点，以顺时针方向对该矩阵应用旋转，并通过预先添加旋转来实现"
type: docs
weight: 130
url: /zh/net/aspose.drawing.drawing2d/matrix/rotateat/
---
## RotateAt(float, PointF) {#rotateat}

围绕 point 参数中指定的点，对此矩阵应用顺时针旋转，并在前面添加该旋转。

```csharp
public void RotateAt(float angle, PointF point)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 角度 | Single | 旋转的角度（范围），单位为度。 |
| point | PointF | 一个 PointF，表示旋转的中心。 |

### 另请参阅

* struct [PointF](../../../aspose.drawing/pointf/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## RotateAt(float, PointF, MatrixOrder) {#rotateat_1}

按照指定的顺序，对此矩阵围绕指定点应用顺时针旋转。

```csharp
public void RotateAt(float angle, PointF point, MatrixOrder order)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 角度 | Single | 旋转的角度，单位为度。 |
| point | PointF | 一个 PointF，表示旋转的中心。 |
| 顺序 | MatrixOrder | 一个 MatrixOrder，指定旋转应用的顺序（追加或预先）。 |

### 另请参阅

* struct [PointF](../../../aspose.drawing/pointf/)
* enum [MatrixOrder](../../matrixorder/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)


