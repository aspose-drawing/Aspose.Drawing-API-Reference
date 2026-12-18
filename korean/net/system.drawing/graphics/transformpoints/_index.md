---
title: "Graphics.TransformPoints"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Graphics 메서드. 이 Graphics의 현재 월드 및 페이지 변환을 사용하여 한 좌표 공간에서 다른 좌표 공간으로 포인트 배열을 변환합니다."
type: docs
weight: 720
url: /ko/net/system.drawing/graphics/transformpoints/
---
## TransformPoints(CoordinateSpace, CoordinateSpace, PointF[]) {#transformpoints}

이 Graphics의 현재 세계 및 페이지 변환을 사용하여 점 배열을 한 좌표 공간에서 다른 좌표 공간으로 변환합니다.

```csharp
public void TransformPoints(CoordinateSpace destSpace, CoordinateSpace srcSpace, PointF[] pts)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| destSpace | CoordinateSpace | 목적지 좌표 공간을 지정하는 [`CoordinateSpace`](../../../system.drawing.drawing2d/coordinatespace/) 열거형의 멤버. |
| srcSpace | CoordinateSpace | 소스 좌표 공간을 지정하는 [`CoordinateSpace`](../../../system.drawing.drawing2d/coordinatespace/) 열거형의 멤버. |
| pts | PointF[] | 변환할 포인트를 나타내는 PointF 구조체 배열. |

### See Also

* enum [CoordinateSpace](../../../system.drawing.drawing2d/coordinatespace/)
* struct [PointF](../../pointf/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## TransformPoints(CoordinateSpace, CoordinateSpace, Point[]) {#transformpoints_1}

이 Graphics의 현재 세계 및 페이지 변환을 사용하여 점 배열을 한 좌표 공간에서 다른 좌표 공간으로 변환합니다.

```csharp
public void TransformPoints(CoordinateSpace destSpace, CoordinateSpace srcSpace, Point[] pts)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| destSpace | CoordinateSpace | 목적지 좌표 공간을 지정하는 [`CoordinateSpace`](../../../system.drawing.drawing2d/coordinatespace/) 열거형의 멤버. |
| srcSpace | CoordinateSpace | 소스 좌표 공간을 지정하는 [`CoordinateSpace`](../../../system.drawing.drawing2d/coordinatespace/) 열거형의 멤버. |
| pts | Point[] | 변환할 포인트를 나타내는 Point 구조체 배열. |

### See Also

* enum [CoordinateSpace](../../../system.drawing.drawing2d/coordinatespace/)
* struct [Point](../../point/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)


