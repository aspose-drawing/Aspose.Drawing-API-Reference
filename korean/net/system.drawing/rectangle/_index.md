---
title: "구조체 Rectangle"
second_title: "Aspose.Drawing for .NET API 참조"
description: "System.Drawing.Rectangle 구조체. 사각형의 위치와 크기를 나타내는 네 개의 정수를 저장합니다."
type: docs
weight: 1000
url: /ko/net/system.drawing/rectangle/
---
## Rectangle structure

사각형의 위치와 크기를 나타내는 네 개의 정수를 저장합니다.

```csharp
public struct Rectangle : IEquatable<Rectangle>
```

## Constructors

| Name | 설명 |
| --- | --- |
| [Rectangle](rectangle/#constructor_1)(Point, Size) | 지정된 위치와 크기로 `Rectangle` 구조체의 새 인스턴스를 초기화합니다. |
| [Rectangle](rectangle/#constructor)(int, int, int, int) | 지정된 위치와 크기로 Rectangle 구조체의 새 인스턴스를 초기화합니다. |

## Properties

| Name | 설명 |
| --- | --- |
| [Bottom](../../system.drawing/rectangle/bottom/) { get; } | 이 Rectangle 구조체의 Y와 Height 속성 값을 합한 y 좌표를 가져옵니다. |
| [Height](../../system.drawing/rectangle/height/) { get; set; } | 이 Rectangle 구조체의 높이를 가져오거나 설정합니다. |
| [IsEmpty](../../system.drawing/rectangle/isempty/) { get; } | 이 `Rectangle`의 모든 숫자 속성이 0인지를 나타내는 값을 가져옵니다. |
| [Left](../../system.drawing/rectangle/left/) { get; } | 이 Rectangle 구조체의 왼쪽 가장자리 x 좌표를 가져옵니다. |
| [Location](../../system.drawing/rectangle/location/) { get; set; } | 이 Rectangle 구조체의 왼쪽 위 모서리 좌표를 가져오거나 설정합니다. |
| [Right](../../system.drawing/rectangle/right/) { get; } | 이 Rectangle 구조체의 X와 Width 속성 값을 합한 x 좌표를 가져옵니다. |
| [Size](../../system.drawing/rectangle/size/) { get; set; } | 이 Rectangle의 크기를 가져오거나 설정합니다. |
| [Top](../../system.drawing/rectangle/top/) { get; } | 이 Rectangle 구조의 상단 가장자리의 y좌표를 가져옵니다. |
| [Width](../../system.drawing/rectangle/width/) { get; set; } | 이 Rectangle 구조의 너비를 가져오거나 설정합니다. |
| [X](../../system.drawing/rectangle/x/) { get; set; } | 이 Rectangle 구조의 왼쪽 위 모서리의 x좌표를 가져오거나 설정합니다. |
| [Y](../../system.drawing/rectangle/y/) { get; set; } | 이 Rectangle 구조의 왼쪽 위 모서리의 y좌표를 가져오거나 설정합니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| static [Ceiling](../../system.drawing/rectangle/ceiling/)(RectangleF) | 지정된 RectangleF 구조를 Rectangle 구조로 변환합니다. 이때 RectangleF 값들을 다음 큰 정수값으로 반올림합니다. |
| static [FromLTRB](../../system.drawing/rectangle/fromltrb/)(int, int, int, int) | 지정된 가장자리 위치를 사용하여 Rectangle 구조를 생성합니다. |
| static [Inflate](../../system.drawing/rectangle/inflate/)(Rectangle, int, int) | 지정된 양만큼 확대된 `Rectangle`을 생성합니다. |
| static [Intersect](../../system.drawing/rectangle/intersect/)(Rectangle, Rectangle) | 두 개의 다른 Rectangle 구조의 교차점을 나타내는 세 번째 Rectangle 구조를 반환합니다. 교차점이 없으면 빈 Rectangle이 반환됩니다. |
| static [Round](../../system.drawing/rectangle/round/)(RectangleF) | 지정된 RectangleF를 Rectangle로 변환합니다. 이때 RectangleF 값들을 가장 가까운 정수값으로 반올림합니다. |
| static [Truncate](../../system.drawing/rectangle/truncate/)(RectangleF) | 지정된 RectangleF를 Rectangle로 변환합니다. 이때 RectangleF 값들을 잘라내어 정수값으로 만듭니다. |
| static [Union](../../system.drawing/rectangle/union/)(Rectangle, Rectangle) | 두 개의 Rectangle 구조의 합집합을 포함하는 Rectangle 구조를 가져옵니다. |
| [Contains](../../system.drawing/rectangle/contains/#contains_1)(Point) | 지정된 점이 이 Rectangle 구조 내에 포함되는지 확인합니다. |
| [Contains](../../system.drawing/rectangle/contains/#contains_2)(Rectangle) | 이 `Rectangle`이 나타내는 직사각형 영역 내에 *rect*가 나타내는 직사각형 영역이 완전히 포함되는지 확인합니다. |
| [Contains](../../system.drawing/rectangle/contains/#contains)(int, int) | 지정된 점이 이 Rectangle 구조 내에 포함되는지 확인합니다. |
| override [Equals](../../system.drawing/rectangle/equals/#equals_1)(object) | obj가 이 Rectangle 구조와 동일한 위치와 크기를 가진 Rectangle 구조인지 테스트합니다. |
| [Equals](../../system.drawing/rectangle/equals/#equals)(Rectangle) | other `Rectangle` 구조가 이 `Rectangle` 구조와 동일한 위치와 크기를 가지고 있는지 테스트합니다. |
| override [GetHashCode](../../system.drawing/rectangle/gethashcode/)() | 이 Rectangle 구조의 해시 코드를 반환합니다. 해시 코드 사용에 대한 정보는 GetHashCode를 참조하십시오. |
| [Inflate](../../system.drawing/rectangle/inflate/#inflate_1)(Size) | 이 Rectangle를 지정된 양만큼 확대합니다. |
| [Inflate](../../system.drawing/rectangle/inflate/#inflate)(int, int) | 이 Rectangle를 지정된 양만큼 확대합니다. |
| [Intersect](../../system.drawing/rectangle/intersect/)(Rectangle) | 이 Rectangle를 자체와 지정된 Rectangle의 교차점으로 교체합니다. |
| [IntersectsWith](../../system.drawing/rectangle/intersectswith/)(Rectangle) | 이 사각형이 *rect*와 교차하는지 확인합니다. |
| [Offset](../../system.drawing/rectangle/offset/#offset_1)(Point) | 지정된 양만큼 이 사각형의 위치를 조정합니다. |
| [Offset](../../system.drawing/rectangle/offset/#offset)(int, int) | 지정된 양만큼 이 사각형의 위치를 조정합니다. |
| override [ToString](../../system.drawing/rectangle/tostring/)() | 이 `Rectangle`의 속성을 사람이 읽을 수 있는 문자열로 변환합니다. |
| [operator ==](../../system.drawing/rectangle/op_equality/) | 두 Rectangle 구조가 동일한 위치와 크기를 가지고 있는지 테스트합니다. |
| [operator !=](../../system.drawing/rectangle/op_inequality/) | 두 Rectangle 구조가 위치나 크기에서 다른지 테스트합니다. |

## 필드

| Name | 설명 |
| --- | --- |
| static readonly [Empty](../../system.drawing/rectangle/empty/) | 속성이 초기화되지 않은 Rectangle 구조를 나타냅니다. |

### See Also

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


