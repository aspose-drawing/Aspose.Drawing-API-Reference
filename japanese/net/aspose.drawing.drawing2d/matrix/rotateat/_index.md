---
title: "Matrix.RotateAt"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Matrix メソッド。point パラメータで指定された点を中心に、回転を前置してこの Matrix に時計回りの回転を適用します"
type: docs
weight: 130
url: /ja/net/aspose.drawing.drawing2d/matrix/rotateat/
---
## RotateAt(float, PointF) {#rotateat}

point パラメーターで指定された点を中心に時計回りの回転をこの Matrix に適用し、回転を前置します。

```csharp
public void RotateAt(float angle, PointF point)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| angle | Single | 回転の角度（範囲）、単位は度です。 |
| 点 | PointF | 回転の中心を表す PointF。 |

### 参照

* struct [PointF](../../../aspose.drawing/pointf/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## RotateAt(float, PointF, MatrixOrder) {#rotateat_1}

指定された順序で、指定された点を中心に時計回りの回転をこの Matrix に適用します。

```csharp
public void RotateAt(float angle, PointF point, MatrixOrder order)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| angle | Single | 回転の角度、単位は度です。 |
| 点 | PointF | 回転の中心を表す PointF。 |
| order | MatrixOrder | 回転が適用される順序（追加または前置）を指定する MatrixOrder。 |

### 参照

* struct [PointF](../../../aspose.drawing/pointf/)
* enum [MatrixOrder](../../matrixorder/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)


