---
title: "PointF 구조체"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.PointF 구조체. 2차원 평면에서 점을 정의하는 부동 소수점 x와 y 좌표의 순서쌍을 나타냅니다."
type: docs
weight: 910
url: /ko/net/aspose.drawing/pointf/
---
## PointF structure

2차원 평면에서 점을 정의하는 부동 소수점 x 및 y 좌표의 순서쌍을 나타냅니다.

```csharp
public struct PointF : IEquatable<PointF>
```

## Constructors

| Name | 설명 |
| --- | --- |
| [PointF](pointf/)(float, float) | 지정된 좌표를 사용하여 PointF 구조체의 새 인스턴스를 초기화합니다. |

## Properties

| Name | 설명 |
| --- | --- |
| [IsEmpty](../../aspose.drawing/pointf/isempty/) { get; } | 이 PointF가 비어 있는지 여부를 나타내는 값을 가져옵니다. |
| [X](../../aspose.drawing/pointf/x/) { get; set; } | 이 PointF의 x 좌표를 가져오거나 설정합니다. |
| [Y](../../aspose.drawing/pointf/y/) { get; set; } | 이 PointF의 y 좌표를 가져오거나 설정합니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| static [Add](../../aspose.drawing/pointf/add/#add)(PointF, Size) | 주어진 PointF를 지정된 SizeF만큼 이동시킵니다. |
| static [Add](../../aspose.drawing/pointf/add/#add_1)(PointF, SizeF) | 주어진 PointF를 지정된 SizeF만큼 이동시킵니다. |
| static [Subtract](../../aspose.drawing/pointf/subtract/#subtract)(PointF, Size) | 주어진 [`Size`](../size/)의 음수만큼 `PointF`를 이동시킵니다. |
| static [Subtract](../../aspose.drawing/pointf/subtract/#subtract_1)(PointF, SizeF) | 주어진 [`Size`](../size/)의 음수만큼 `PointF`를 이동시킵니다. |
| override [Equals](../../aspose.drawing/pointf/equals/#equals_1)(object) | 이 PointF가 지정된 Object와 동일한 좌표를 포함하는지 여부를 지정합니다. |
| [Equals](../../aspose.drawing/pointf/equals/#equals)(PointF) | 다른 `PointF` 구조체가 이 `PointF` 구조체와 동일한 위치를 갖는지 테스트합니다. |
| override [GetHashCode](../../aspose.drawing/pointf/gethashcode/)() | 이 인스턴스에 대한 해시 코드를 반환합니다. |
| override [ToString](../../aspose.drawing/pointf/tostring/)() | 이 `PointF`의 속성을 사람이 읽을 수 있는 문자열로 변환합니다. |
| [operator +](../../aspose.drawing/pointf/op_addition/#op_addition) | 주어진 [`Size`](../size/)만큼 `PointF`를 이동시킵니다. (연산자 2개) |
| [operator ==](../../aspose.drawing/pointf/op_equality/) | 두 PointF 구조체를 비교합니다. 결과는 두 PointF 구조체의 X 및 Y 속성 값이 동일한지 여부를 지정합니다. |
| [operator !=](../../aspose.drawing/pointf/op_inequality/) | 지정된 점들의 좌표가 동일하지 않은지 여부를 결정합니다. |
| [operator -](../../aspose.drawing/pointf/op_subtraction/#op_subtraction) | 주어진 [`Size`](../size/)의 음수만큼 `PointF`를 이동시킵니다. (연산자 2개) |

## 필드

| Name | 설명 |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/pointf/empty/) | 멤버 데이터가 초기화되지 않은 상태로 PointF 클래스의 새 인스턴스를 나타냅니다. |

### See Also

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


