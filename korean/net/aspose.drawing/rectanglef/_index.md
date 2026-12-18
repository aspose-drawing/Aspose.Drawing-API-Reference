---
title: "구조체 RectangleF"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.RectangleF 구조체. 사각형의 위치와 크기를 나타내는 네 개의 부동소수점 숫자를 저장합니다. 보다 고급 영역 기능을 사용하려면 Region 객체를 사용하십시오."
type: docs
weight: 1010
url: /ko/net/aspose.drawing/rectanglef/
---
## RectangleF structure

사각형의 위치와 크기를 나타내는 네 개의 부동 소수점 숫자를 저장합니다. 보다 고급 영역 기능을 사용하려면 Region 객체를 사용하십시오.

```csharp
public struct RectangleF : IEquatable<RectangleF>
```

## Constructors

| Name | 설명 |
| --- | --- |
| [RectangleF](rectanglef/#constructor)(PointF, SizeF) | 지정된 위치와 크기로 RectangleF 구조체의 새 인스턴스를 초기화합니다. |
| [RectangleF](rectanglef/#constructor_1)(float, float, float, float) | 지정된 위치와 크기로 RectangleF 구조체의 새 인스턴스를 초기화합니다. |

## Properties

| Name | 설명 |
| --- | --- |
| [Bottom](../../aspose.drawing/rectanglef/bottom/) { get; } | 이 RectangleF 구조체의 Y와 Height를 합한 y좌표를 가져옵니다. |
| [Height](../../aspose.drawing/rectanglef/height/) { get; set; } | 이 RectangleF 구조체의 높이를 가져오거나 설정합니다. |
| [IsEmpty](../../aspose.drawing/rectanglef/isempty/) { get; } | 이 RectangleF의 Width 또는 Height 속성이 0인지 여부를 나타내는 값을 가져옵니다. |
| [Left](../../aspose.drawing/rectanglef/left/) { get; } | 이 RectangleF 구조체의 왼쪽 가장자리 x좌표를 가져옵니다. |
| [Location](../../aspose.drawing/rectanglef/location/) { get; set; } | 이 RectangleF 구조체의 좌상단 모서리 좌표를 가져오거나 설정합니다. |
| [Right](../../aspose.drawing/rectanglef/right/) { get; } | 이 RectangleF 구조체의 X와 Width를 합한 x좌표를 가져옵니다. |
| [Size](../../aspose.drawing/rectanglef/size/) { get; set; } | 이 RectangleF의 크기를 가져오거나 설정합니다. |
| [Top](../../aspose.drawing/rectanglef/top/) { get; } | 이 RectangleF 구조체의 상단 가장자리 y좌표를 가져옵니다. |
| [Width](../../aspose.drawing/rectanglef/width/) { get; set; } | 이 RectangleF 구조체의 너비를 가져오거나 설정합니다. |
| [X](../../aspose.drawing/rectanglef/x/) { get; set; } | 이 RectangleF 구조체의 좌상단 모서리 x좌표를 가져오거나 설정합니다. |
| [Y](../../aspose.drawing/rectanglef/y/) { get; set; } | 이 RectangleF 구조체의 좌상단 모서리 x좌표를 가져오거나 설정합니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| static [FromLTRB](../../aspose.drawing/rectanglef/fromltrb/)(float, float, float, float) | 지정된 위치에 좌상단 모서리와 우하단 모서리를 갖는 RectangleF 구조체를 생성합니다. |
| static [Inflate](../../aspose.drawing/rectanglef/inflate/)(RectangleF, float, float) | 지정된 RectangleF 구조체의 확대된 복사본을 생성하여 반환합니다. 복사본은 지정된 양만큼 확대됩니다. 원본 사각형은 변경되지 않습니다. |
| static [Intersect](../../aspose.drawing/rectanglef/intersect/)(RectangleF, RectangleF) | 두 사각형의 교차점을 나타내는 RectangleF 구조체를 반환합니다. 교차점이 없으면 빈 RectangleF가 반환됩니다. |
| static [Union](../../aspose.drawing/rectanglef/union/)(RectangleF, RectangleF) | 두 사각형을 합친 영역을 모두 포함할 수 있는 가장 작은 세 번째 사각형을 생성합니다. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains)(PointF) | 지정된 점이 이 RectangleF 구조체 내에 포함되는지 확인합니다. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains_1)(RectangleF) | *rect* 로 표시된 사각형 영역이 이 RectangleF 구조체에 완전히 포함되는지 확인합니다. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains_2)(float, float) | 지정된 점이 이 RectangleF 구조체 내에 포함되는지 확인합니다. |
| override [Equals](../../aspose.drawing/rectanglef/equals/#equals_1)(object) | 지정된 Object가 이 인스턴스와 같은지 여부를 확인합니다. |
| [Equals](../../aspose.drawing/rectanglef/equals/#equals)(RectangleF) | 다른 `RectangleF` 구조가 이 `RectangleF` 구조와 동일한 위치와 크기를 가지고 있는지 테스트합니다. |
| override [GetHashCode](../../aspose.drawing/rectanglef/gethashcode/)() | 이 인스턴스에 대한 해시 코드를 반환합니다. |
| [Inflate](../../aspose.drawing/rectanglef/inflate/#inflate)(SizeF) | 지정된 양만큼 이 RectangleF를 확대합니다. |
| [Inflate](../../aspose.drawing/rectanglef/inflate/#inflate_1)(float, float) | 지정된 양만큼 이 RectangleF 구조를 확대합니다. |
| [Intersect](../../aspose.drawing/rectanglef/intersect/)(RectangleF) | 이 RectangleF 구조를 자체와 지정된 RectangleF 구조의 교차 영역으로 교체합니다. |
| [IntersectsWith](../../aspose.drawing/rectanglef/intersectswith/)(RectangleF) | 이 사각형이 *rect*와 교차하는지 확인합니다. |
| [Offset](../../aspose.drawing/rectanglef/offset/#offset)(PointF) | 지정된 양만큼 이 사각형의 위치를 조정합니다. |
| [Offset](../../aspose.drawing/rectanglef/offset/#offset_1)(float, float) | 지정된 양만큼 이 사각형의 위치를 조정합니다. |
| override [ToString](../../aspose.drawing/rectanglef/tostring/)() | 이 [`Rectangle`](../rectangle/)의 속성을 사람이 읽을 수 있는 문자열로 변환합니다. |
| [operator ==](../../aspose.drawing/rectanglef/op_equality/) | 두 RectangleF 구조가 동일한 위치와 크기를 가지고 있는지 테스트합니다. |
| [implicit operator](../../aspose.drawing/rectanglef/op_implicit/) | 지정된 Rectangle 구조를 RectangleF 구조로 변환합니다. |
| [operator !=](../../aspose.drawing/rectanglef/op_inequality/) | 두 RectangleF 구조가 위치 또는 크기가 다른지 테스트합니다. |

## 필드

| Name | 설명 |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectanglef/empty/) | 멤버가 초기화되지 않은 RectangleF 클래스의 인스턴스를 나타냅니다. |

### See Also

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


