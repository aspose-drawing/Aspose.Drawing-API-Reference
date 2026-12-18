---
title: "Graphics.DrawArc"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Graphics 메서드. RectangleF 구조체로 지정된 타원의 일부를 나타내는 호를 그립니다."
type: docs
weight: 260
url: /ko/net/aspose.drawing/graphics/drawarc/
---
## DrawArc(Pen, RectangleF, float, float) {#drawarc}

RectangleF 구조체로 지정된 타원의 일부를 나타내는 호를 그립니다.

```csharp
public void DrawArc(Pen pen, RectangleF rect, float startAngle, float sweepAngle)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| pen | Pen | 호의 색, 너비 및 스타일을 결정하는 Pen. |
| rect | RectangleF | 타원 경계를 정의하는 RectangleF 구조체. |
| startAngle | Single | 호의 시작점까지 x축에서 시계 방향으로 측정한 각도(도). |
| sweepAngle | Single | 시작각도(startAngle) 매개변수에서 호의 끝점까지 시계 방향으로 측정된 각도(도). |

### See Also

* class [Pen](../../pen/)
* struct [RectangleF](../../rectanglef/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## DrawArc(Pen, float, float, float, float, float, float) {#drawarc_1}

좌표 쌍, 너비 및 높이로 지정된 타원의 일부를 나타내는 호를 그립니다.

```csharp
public void DrawArc(Pen pen, float x, float y, float width, float height, float startAngle, 
    float sweepAngle)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| pen | Pen | 호의 색, 너비 및 스타일을 결정하는 Pen. |
| x | Single | 타원을 정의하는 사각형의 왼쪽 위 모서리의 x 좌표. |
| y | Single | 타원을 정의하는 사각형의 왼쪽 위 모서리의 y 좌표. |
| 너비 | Single | 타원을 정의하는 사각형의 너비. |
| 높이 | Single | 타원을 정의하는 사각형의 높이. |
| startAngle | Single | 호의 시작점까지 x축에서 시계 방향으로 측정한 각도(도). |
| sweepAngle | Single | 시작각도(startAngle) 매개변수에서 호의 끝점까지 시계 방향으로 측정된 각도(도). |

### See Also

* class [Pen](../../pen/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


