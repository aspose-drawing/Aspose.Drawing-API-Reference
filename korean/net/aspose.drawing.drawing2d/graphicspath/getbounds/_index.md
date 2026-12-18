---
title: "GraphicsPath.GetBounds"
second_title: "Aspose.Drawing for .NET API 참조"
description: "GraphicsPath 메서드. 이 GraphicsPath를 둘러싸는 사각형을 반환합니다."
type: docs
weight: 260
url: /ko/net/aspose.drawing.drawing2d/graphicspath/getbounds/
---
## GetBounds() {#getbounds}

이 GraphicsPath를 둘러싼 사각형을 반환합니다.

```csharp
public RectangleF GetBounds()
```

### Return Value

이 GraphicsPath를 둘러싸는 사각형을 나타내는 RectangleF입니다.

### See Also

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## GetBounds(Matrix) {#getbounds_1}

지정된 매트릭스로 이 경로가 변환될 때 이 GraphicsPath를 둘러싼 사각형을 반환합니다.

```csharp
public RectangleF GetBounds(Matrix matrix)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| matrix | Matrix | 경계 사각형이 계산되기 전에 이 경로에 적용될 변환을 지정하는 Matrix입니다. 이 경로는 영구적으로 변환되지 않으며, 변환은 경계 사각형을 계산하는 과정에서만 사용됩니다. |

### Return Value

이 GraphicsPath를 둘러싸는 사각형을 나타내는 RectangleF입니다.

### See Also

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## GetBounds(Matrix, Pen) {#getbounds_2}

지정된 매트릭스로 현재 경로가 변환되고 지정된 펜으로 그려질 때 이 GraphicsPath를 둘러싼 사각형을 반환합니다.

```csharp
public RectangleF GetBounds(Matrix matrix, Pen pen)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| matrix | Matrix | 경계 사각형이 계산되기 전에 이 경로에 적용될 변환을 지정하는 Matrix입니다. 이 경로는 영구적으로 변환되지 않으며, 변환은 경계 사각형을 계산하는 과정에서만 사용됩니다. |
| pen | Pen | GraphicsPath를 그리는 데 사용할 Pen입니다. |

### Return Value

이 GraphicsPath를 둘러싸는 사각형을 나타내는 RectangleF입니다.

### See Also

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [Pen](../../../aspose.drawing/pen/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


