---
title: "Graphics.DrawPie"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Graphics 메서드. RectangleF 구조체와 두 개의 방사선으로 지정된 타원에 의해 정의된 파이 모양을 그립니다."
type: docs
weight: 400
url: /ko/net/aspose.drawing/graphics/drawpie/
---
## DrawPie(Pen, RectangleF, float, float) {#drawpie}

RectangleF 구조체와 두 개의 방사선으로 지정된 타원에 의해 정의된 파이 모양을 그립니다.

```csharp
public void DrawPie(Pen pen, RectangleF rect, float startAngle, float sweepAngle)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| pen | Pen | 파이 모양의 색상, 두께 및 스타일을 결정하는 Pen. |
| rect | RectangleF | 파이 모양이 정의되는 타원을 지정하는 경계 사각형을 나타내는 RectangleF 구조체. |
| startAngle | Single | x축에서 파이 모양의 첫 번째 변까지 시계 방향으로 측정한 각도(도). |
| sweepAngle | Single | startAngle 매개변수에서 파이 모양의 두 번째 변까지 시계 방향으로 측정한 각도(도). |

### See Also

* class [Pen](../../pen/)
* struct [RectangleF](../../rectanglef/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## DrawPie(Pen, float, float, float, float, float, float) {#drawpie_1}

좌표 쌍, 너비, 높이 및 두 개의 방사선으로 지정된 타원에 의해 정의된 파이 모양을 그립니다.

```csharp
public void DrawPie(Pen pen, float x, float y, float width, float height, float startAngle, 
    float sweepAngle)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| pen | Pen | 파이 모양의 색상, 두께 및 스타일을 결정하는 Pen. |
| x | Single | 타원(파이 모양이 정의되는) 을 정의하는 경계 사각형의 왼쪽 위 모서리의 x 좌표. |
| y | Single | 타원(파이 모양이 정의되는) 을 정의하는 경계 사각형의 왼쪽 위 모서리의 y 좌표. |
| 너비 | Single | 파이 모양이 정의되는 타원을 정의하는 경계 사각형의 너비. |
| 높이 | Single | 파이 모양이 정의되는 타원을 정의하는 경계 사각형의 높이. |
| startAngle | Single | x축에서 파이 모양의 첫 번째 변까지 시계 방향으로 측정한 각도(도). |
| sweepAngle | Single | startAngle 매개변수에서 파이 모양의 두 번째 변까지 시계 방향으로 측정한 각도(도). |

### See Also

* class [Pen](../../pen/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


