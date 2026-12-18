---
title: "GraphicsPath.AddClosedCurve"
second_title: "Aspose.Drawing for .NET API 참조"
description: "GraphicsPath 메서드. 이 경로에 닫힌 곡선을 추가합니다. 곡선이 배열의 각 점을 통과하기 때문에 카디널 스플라인 곡선을 사용합니다."
type: docs
weight: 100
url: /ko/net/aspose.drawing.drawing2d/graphicspath/addclosedcurve/
---
## AddClosedCurve(PointF[]) {#addclosedcurve}

이 경로에 닫힌 곡선을 추가합니다. 곡선이 배열의 각 점을 통과하기 때문에 카디널 스플라인 곡선을 사용합니다.

```csharp
public void AddClosedCurve(PointF[] points)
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

## AddClosedCurve(PointF[], float) {#addclosedcurve_1}

이 경로에 닫힌 곡선을 추가합니다. 곡선이 배열의 각 점을 통과하기 때문에 카디널 스플라인 곡선을 사용합니다.

```csharp
public void AddClosedCurve(PointF[] points, float tension)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| points | PointF[] | 곡선을 정의하는 점들을 나타내는 PointF 구조체 배열입니다. |
| tension | Single | 0부터 1까지의 값으로, 점 사이에서 곡선이 휘어지는 정도를 지정합니다. 0은 가장 작은 곡선(가장 날카로운 모서리)이며, 1은 가장 부드러운 곡선입니다. |

### See Also

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


