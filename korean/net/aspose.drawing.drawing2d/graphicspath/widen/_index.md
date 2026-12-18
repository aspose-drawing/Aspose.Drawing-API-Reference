---
title: "GraphicsPath.Widen"
second_title: "Aspose.Drawing for .NET API 참조"
description: "GraphicsPath 메서드. 경로에 추가 외곽선을 추가합니다."
type: docs
weight: 360
url: /ko/net/aspose.drawing.drawing2d/graphicspath/widen/
---
## Widen(Pen) {#widen}

경로에 추가 외곽선을 추가합니다.

```csharp
public void Widen(Pen pen)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| pen | Pen | 이 메서드가 생성하는 새 외곽선과 경로의 원래 외곽선 사이의 너비를 지정하는 Pen입니다. |

### 예외

| 예외 | 조건 |
| --- | --- |
| NotImplementedException | 메서드가 구현되지 않았습니다. |

### See Also

* class [Pen](../../../aspose.drawing/pen/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix) {#widen_1}

GraphicsPath에 추가 외곽선을 추가합니다.

```csharp
public void Widen(Pen pen, Matrix matrix)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| pen | Pen | 이 메서드가 생성하는 새 외곽선과 경로의 원래 외곽선 사이의 너비를 지정하는 Pen입니다. |
| matrix | Matrix | 확장하기 전에 경로에 적용할 변환을 지정하는 Matrix입니다. |

### See Also

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix, float) {#widen_2}

이 GraphicsPath를 지정된 펜으로 그릴 때 채워지는 영역을 둘러싸는 곡선으로 교체합니다.

```csharp
public void Widen(Pen pen, Matrix matrix, float flatness)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| pen | Pen | 이 메서드가 생성하는 새 외곽선과 경로의 원래 외곽선 사이의 너비를 지정하는 Pen입니다. |
| matrix | Matrix | 확장하기 전에 경로에 적용할 변환을 지정하는 Matrix입니다. |
| flatness | Single | 곡선의 flatness를 지정하는 값입니다. |

## 비고

MS System.Drawing 구현은 Widen() 내부에서 Flatten()을 호출하거나 동일한 알고리즘을 사용합니다. Aspose.Drawing 구현은 곡선을 선분으로 변환하지 않고 Skia 알고리즘을 사용합니다. `flatness` 매개변수를 무시합니다.

### See Also

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


