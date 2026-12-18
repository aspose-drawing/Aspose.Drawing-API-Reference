---
title: "GraphicsPath.Warp"
second_title: "Aspose.Drawing for .NET API 참조"
description: "GraphicsPath 메서드. 사각형과 평행사변형으로 정의된 워프 변환을 이 GraphicsPath에 적용합니다."
type: docs
weight: 350
url: /ko/net/aspose.drawing.drawing2d/graphicspath/warp/
---
## Warp(PointF[], RectangleF) {#warp}

사각형과 평행사변형으로 정의된 워프 변환을 이 [`GraphicsPath`](../)에 적용합니다.

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| destPoints | PointF[] | *srcRect* 로 정의된 사각형이 변환되는 평행사변형을 정의하는 PointF 구조체 배열입니다. 배열은 세 개 또는 네 개의 요소를 포함할 수 있습니다. 배열에 세 개의 요소가 포함된 경우, 평행사변형의 오른쪽 아래 모서는 첫 번째 세 점에 의해 암시됩니다. |
| srcRect | RectangleF | *destPoints* 로 정의된 평행사변형으로 변환되는 사각형을 나타내는 RectangleF. |

### See Also

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix) {#warp_1}

사각형과 평행사변형으로 정의된 워프 변환을 이 [`GraphicsPath`](../)에 적용합니다.

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| destPoints | PointF[] | *srcRect* 로 정의된 사각형이 변환되는 평행사변형을 정의하는 PointF 구조체 배열입니다. 배열은 세 개 또는 네 개의 요소를 포함할 수 있습니다. 배열에 세 개의 요소가 포함된 경우, 평행사변형의 오른쪽 아래 모서는 첫 번째 세 점에 의해 암시됩니다. |
| srcRect | RectangleF | *destPoints* 로 정의된 평행사변형으로 변환되는 사각형을 나타내는 RectangleF. |
| matrix | Matrix | 경로에 적용할 기하학적 변환을 지정하는 [`Matrix`](../../matrix/)입니다. |

### See Also

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix, WarpMode) {#warp_2}

사각형과 평행사변형으로 정의된 워프 변환을 이 [`GraphicsPath`](../)에 적용합니다.

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix, WarpMode warpMode)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| destPoints | PointF[] | *srcRect* 로 정의된 사각형이 변환되는 평행사변형을 정의하는 PointF 구조체 배열입니다. 배열은 세 개 또는 네 개의 요소를 포함할 수 있습니다. 배열에 세 개의 요소가 포함된 경우, 평행사변형의 오른쪽 아래 모서는 첫 번째 세 점에 의해 암시됩니다. |
| srcRect | RectangleF | *destPoints* 로 정의된 평행사변형으로 변환되는 사각형을 나타내는 RectangleF. |
| matrix | Matrix | 경로에 적용할 기하학적 변환을 지정하는 [`Matrix`](../../matrix/)입니다. |
| warpMode | WarpMode | 이 워프 작업이 원근법 또는 이중선형 모드를 사용하는지 지정하는 [`WarpMode`](../../warpmode/) 열거형입니다. |

### See Also

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* enum [WarpMode](../../warpmode/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix, WarpMode, float) {#warp_3}

사각형과 평행사변형으로 정의된 워프 변환을 이 [`GraphicsPath`](../)에 적용합니다.

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix, WarpMode warpMode, 
    float flatness)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| destPoints | PointF[] | *srcRect* 로 정의된 사각형이 변환되는 평행사변형을 정의하는 PointF 구조체 배열입니다. 배열은 세 개 또는 네 개의 요소를 포함할 수 있습니다. 배열에 세 개의 요소가 포함된 경우, 평행사변형의 오른쪽 아래 모서는 첫 번째 세 점에 의해 암시됩니다. |
| srcRect | RectangleF | *destPoints* 로 정의된 평행사변형으로 변환되는 사각형을 나타내는 RectangleF. |
| matrix | Matrix | 경로에 적용할 기하학적 변환을 지정하는 [`Matrix`](../../matrix/)입니다. |
| warpMode | WarpMode | 이 워프 작업이 원근법 또는 이중선형 모드를 사용하는지 지정하는 [`WarpMode`](../../warpmode/) 열거형입니다. |
| flatness | Single | 0부터 1까지의 값으로, 결과 경로가 얼마나 평평한지를 지정합니다. 자세한 내용은 Flatten 메서드를 참조하십시오. |

### See Also

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* enum [WarpMode](../../warpmode/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


