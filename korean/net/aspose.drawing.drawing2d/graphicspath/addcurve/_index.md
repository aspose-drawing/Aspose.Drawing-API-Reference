---
title: "GraphicsPath.AddCurve"
second_title: "Aspose.Drawing for .NET API 참조"
description: "GraphicsPath 메서드. 현재 도형에 스플라인 곡선을 추가합니다. 곡선이 배열의 각 점을 통과하기 때문에 카디널 스플라인 곡선을 사용합니다."
type: docs
weight: 110
url: /ko/net/aspose.drawing.drawing2d/graphicspath/addcurve/
---
## AddCurve(Point[]) {#addcurve_3}

현재 도형에 스플라인 곡선을 추가합니다. 곡선이 배열의 각 점을 통과하도록 카디널 스플라인 곡선을 사용합니다.

```csharp
public void AddCurve(Point[] points)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| points | Point[] | 곡선을 정의하는 점들을 나타내는 Point 구조체 배열입니다. |

### See Also

* struct [Point](../../../aspose.drawing/point/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[]) {#addcurve}

현재 도형에 스플라인 곡선을 추가합니다. 곡선이 배열의 각 점을 통과하도록 카디널 스플라인 곡선을 사용합니다.

```csharp
public void AddCurve(PointF[] points)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| points | PointF[] | 곡선을 정의하는 점들을 나타내는 PointF 구조체 배열입니다. |

### See Also

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], float) {#addcurve_2}

현재 도형에 스플라인 곡선을 추가합니다.

```csharp
public void AddCurve(PointF[] points, float tension)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| points | PointF[] | 곡선을 정의하는 점들을 나타내는 PointF 구조체 배열입니다. |
| tension | Single | 제어점 사이에서 곡선이 휘어지는 정도를 지정하는 값입니다. 1보다 큰 값은 예측할 수 없는 결과를 초래합니다. |

### See Also

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], int, int, float) {#addcurve_1}

현재 도형에 스플라인 곡선을 추가합니다.

```csharp
public void AddCurve(PointF[] points, int offset, int numberOfSegments, float tension)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| points | PointF[] | 곡선을 정의하는 점들을 나타내는 PointF 구조체 배열입니다. |
| offset | Int32 | *points* 배열에서 곡선의 첫 번째 점으로 사용되는 요소의 인덱스입니다. |
| numberOfSegments | Int32 | 곡선을 그리는 데 사용되는 세그먼트 수입니다. 세그먼트는 두 점을 연결하는 선으로 생각할 수 있습니다. |
| tension | Single | 제어점 사이에서 곡선이 휘어지는 정도를 지정하는 값입니다. 1보다 큰 값은 예측할 수 없는 결과를 초래합니다. |

### See Also

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


