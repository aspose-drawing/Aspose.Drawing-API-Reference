---
title: "구조체 Size"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.Size 구조체. 일반적으로 직사각형의 너비와 높이를 나타내는 정수 쌍을 저장합니다."
type: docs
weight: 1040
url: /ko/net/aspose.drawing/size/
---
## Size structure

보통 사각형의 너비와 높이를 나타내는 정수 순서쌍을 저장합니다.

```csharp
public struct Size : IEquatable<Size>
```

## Constructors

| Name | 설명 |
| --- | --- |
| [Size](size/#constructor)(Point) | 지정된 Point에서 `Size` 구조체의 새 인스턴스를 초기화합니다. |
| [Size](size/#constructor_1)(int, int) | 지정된 차원에서 `Size` 구조체의 새 인스턴스를 초기화합니다. |

## Properties

| Name | 설명 |
| --- | --- |
| [Height](../../aspose.drawing/size/height/) { get; set; } | 이 Size의 수직 구성 요소를 가져오거나 설정합니다. |
| [IsEmpty](../../aspose.drawing/size/isempty/) { get; } | 이 Size의 너비와 높이가 0인지 여부를 나타내는 값을 가져옵니다. |
| [Width](../../aspose.drawing/size/width/) { get; set; } | 이 Size의 수평 구성 요소를 가져오거나 설정합니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| static [Add](../../aspose.drawing/size/add/)(Size, Size) | 한 Size 구조체의 너비와 높이를 다른 Size 구조체의 너비와 높이에 더합니다. |
| static [Ceiling](../../aspose.drawing/size/ceiling/)(SizeF) | 지정된 SizeF 구조체를 Size 구조체로 변환합니다. 이때 SizeF 구조체의 값을 올림하여 다음 높은 정수 값으로 만듭니다. |
| static [Round](../../aspose.drawing/size/round/)(SizeF) | 지정된 SizeF 구조체를 Size 구조체로 변환합니다. 이때 SizeF 구조체의 값을 가장 가까운 정수 값으로 반올림합니다. |
| static [Subtract](../../aspose.drawing/size/subtract/)(Size, Size) | 한 Size 구조체의 너비와 높이를 다른 Size 구조체의 너비와 높이에서 빼습니다. |
| static [Truncate](../../aspose.drawing/size/truncate/)(SizeF) | 지정된 SizeF 구조체를 Size 구조체로 변환합니다. 이때 SizeF 구조체의 값을 내림하여 다음 낮은 정수 값으로 만듭니다. |
| override [Equals](../../aspose.drawing/size/equals/#equals_1)(object) | 지정된 객체가 이 Size와 동일한 차원을 가진 Size인지 테스트합니다. |
| [Equals](../../aspose.drawing/size/equals/#equals)(Size) | `Size` 구조체가 이 `Size` 구조체와 같은 크기인지 테스트합니다. |
| override [GetHashCode](../../aspose.drawing/size/gethashcode/)() | 이 Size 구조체에 대한 해시 코드를 반환합니다. |
| override [ToString](../../aspose.drawing/size/tostring/)() | 이 `Size`의 속성을 사람이 읽을 수 있는 문자열로 변환합니다. |
| [operator +](../../aspose.drawing/size/op_addition/) | 한 Size 구조체의 너비와 높이를 다른 Size 구조체의 너비와 높이에 더합니다. |
| [operator /](../../aspose.drawing/size/op_division/#op_division) | `Size`를 Int32로 나누어 `Size`를 생성합니다. (연산자 2개) |
| [operator ==](../../aspose.drawing/size/op_equality/) | 두 Size 구조체가 같은지 테스트합니다. |
| [explicit operator](../../aspose.drawing/size/op_explicit/) | 지정된 Size를 Point로 변환합니다. |
| [implicit operator](../../aspose.drawing/size/op_implicit/) | 지정된 Size를 SizeF로 변환합니다. |
| [operator !=](../../aspose.drawing/size/op_inequality/) | 두 Size 구조체가 다른지 테스트합니다. |
| [operator *](../../aspose.drawing/size/op_multiply/#op_multiply_1) | `Size`를 Int32와 곱하여 `Size`를 생성합니다. (연산자 4개) |
| [operator -](../../aspose.drawing/size/op_subtraction/) | 한 Size 구조체의 너비와 높이를 다른 Size 구조체의 너비와 높이에서 빼습니다. |

## 필드

| Name | 설명 |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/size/empty/) | 높이와 너비 값이 0인 Size 구조체를 가져옵니다. |

### See Also

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


