---
title: "구조체 Point"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.Point 구조체. 2차원 평면에서 점을 정의하는 정수 x와 y 좌표의 순서쌍을 나타냅니다"
type: docs
weight: 900
url: /ko/net/aspose.drawing/point/
---
## Point structure

2차원 평면에서 점을 정의하는 정수 x 및 y 좌표의 순서쌍을 나타냅니다.

```csharp
public struct Point : IEquatable<Point>
```

## Constructors

| Name | 설명 |
| --- | --- |
| [Point](point/#constructor_1)(int) | `Point` 구조체의 새 인스턴스를 정수 값으로 지정된 좌표를 사용하여 초기화합니다. |
| [Point](point/#constructor)(Size) | `Point` 구조체의 새 인스턴스를 [`Size`](../size/) 로부터 초기화합니다. |
| [Point](point/#constructor_2)(int, int) | 지정된 좌표를 사용하여 `Point` 구조체의 새 인스턴스를 초기화합니다. |

## Properties

| Name | 설명 |
| --- | --- |
| [IsEmpty](../../aspose.drawing/point/isempty/) { get; } | 이 Point가 비어 있는지 여부를 나타내는 값을 가져옵니다. |
| [X](../../aspose.drawing/point/x/) { get; set; } | 이 Point의 x 좌표를 가져오거나 설정합니다. |
| [Y](../../aspose.drawing/point/y/) { get; set; } | 이 Point의 y 좌표를 가져오거나 설정합니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| static [Add](../../aspose.drawing/point/add/)(Point, Size) | 지정된 Size를 지정된 Point에 추가합니다. |
| static [Ceiling](../../aspose.drawing/point/ceiling/)(PointF) | [`PointF`](../pointf/) 를 모든 좌표에 대해 올림 연산을 수행하여 `Point` 로 변환합니다. |
| static [Round](../../aspose.drawing/point/round/)(PointF) | 지정된 PointF를 가장 가까운 정수로 반올림하여 Point 객체로 변환합니다. |
| static [Subtract](../../aspose.drawing/point/subtract/)(Point, Size) | 주어진 [`Size`](../size/) 의 음수만큼 `Point` 를 이동시킵니다. |
| static [Truncate](../../aspose.drawing/point/truncate/)(PointF) | PointF를 모든 좌표에 대해 절단 연산을 수행하여 Point 로 변환합니다. |
| override [Equals](../../aspose.drawing/point/equals/#equals_1)(object) | 이 Point가 지정된 Object와 동일한 좌표를 포함하는지 여부를 지정합니다. |
| [Equals](../../aspose.drawing/point/equals/#equals)(Point) | 다른 `Point` 구조가 이 `Point` 구조와 동일한 위치를 갖는지 테스트합니다. |
| override [GetHashCode](../../aspose.drawing/point/gethashcode/)() | 이 Point에 대한 해시 코드를 반환합니다. |
| [Offset](../../aspose.drawing/point/offset/#offset)(Point) | 지정된 Point만큼 이 Point를 이동시킵니다. |
| [Offset](../../aspose.drawing/point/offset/#offset_1)(int, int) | 지정된 양만큼 이 Point를 이동시킵니다. |
| override [ToString](../../aspose.drawing/point/tostring/)() | 이 `Point`의 속성을 사람이 읽을 수 있는 문자열로 변환합니다. |
| [operator +](../../aspose.drawing/point/op_addition/) | 주어진 [`Size`](../size/) 만큼 `Point` 를 이동시킵니다. |
| [operator ==](../../aspose.drawing/point/op_equality/) | 두 Point 객체를 비교합니다. 결과는 두 Point 객체의 X 및 Y 속성 값이 동일한지 여부를 지정합니다. |
| [explicit operator](../../aspose.drawing/point/op_explicit/) | 지정된 `Point`의 좌표를 사용하여 [`Size`](../size/) 를 생성합니다. |
| [implicit operator](../../aspose.drawing/point/op_implicit/) | 지정된 Point 구조를 PointF 구조로 변환합니다. |
| [operator !=](../../aspose.drawing/point/op_inequality/) | 두 Point 객체를 비교합니다. 결과는 두 Point 객체의 X 또는 Y 속성 값이 서로 다른지 여부를 지정합니다. |
| [operator -](../../aspose.drawing/point/op_subtraction/) | 주어진 [`Size`](../size/) 의 음수만큼 `Point` 를 이동시킵니다. |

## 필드

| Name | 설명 |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/point/empty/) | X와 Y 값이 0으로 설정된 Point를 나타냅니다. |

### See Also

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


