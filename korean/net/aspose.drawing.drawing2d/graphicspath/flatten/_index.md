---
title: "GraphicsPath.Flatten"
second_title: "Aspose.Drawing for .NET API 참조"
description: "GraphicsPath 메서드. 이 경로의 각 곡선을 연결된 선분 시퀀스로 변환합니다"
type: docs
weight: 250
url: /ko/net/aspose.drawing.drawing2d/graphicspath/flatten/
---
## Flatten() {#flatten}

이 경로의 각 곡선을 연결된 선분들의 시퀀스로 변환합니다.

```csharp
public void Flatten()
```

### See Also

* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix) {#flatten_1}

지정된 변환을 적용한 다음 이 GraphicsPath의 각 곡선을 연결된 선분 시퀀스로 변환합니다.

```csharp
public void Flatten(Matrix matrix)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| matrix | Matrix | 평탄화하기 전에 이 GraphicsPath를 변환할 매트릭스. |

### See Also

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix, float) {#flatten_2}

이 GraphicsPath의 각 곡선을 연결된 선분들의 시퀀스로 변환합니다.

```csharp
public void Flatten(Matrix matrix, float flatness)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| matrix | Matrix | 평탄화하기 전에 이 GraphicsPath를 변환할 매트릭스. |
| flatness | Single | 곡선과 평탄화된 근사치 사이의 허용 가능한 최대 오차를 지정합니다. 기본값은 0.25입니다. 평탄도 값을 낮추면 근사치에서 선분 수가 증가합니다. |

### See Also

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


