---
title: "클래스 StringFormat"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.StringFormat 클래스. 정렬 방향, 탭 정지와 같은 텍스트 레이아웃 정보를 캡슐화하고, 생략 부호 삽입, 국가별 숫자 대체, OpenType 기능과 같은 표시 조작을 제공합니다. 이 클래스는 상속할 수 없습니다."
type: docs
weight: 1090
url: /ko/net/aspose.drawing/stringformat/
---
## StringFormat class

텍스트 레이아웃 정보(정렬, 방향 및 탭 정지와 같은)와 표시 조작(생략 부호 삽입 및 국가별 숫자 대체와 같은) 및 OpenType 기능을 캡슐화합니다. 이 클래스는 상속될 수 없습니다.

```csharp
public sealed class StringFormat : IDisposable
```

## Constructors

| Name | 설명 |
| --- | --- |
| [StringFormat](stringformat/#constructor)() | 새 `StringFormat` 클래스의 인스턴스를 초기화합니다. |
| [StringFormat](stringformat/#constructor_1)(StringFormat) | 지정된 기존 StringFormat 객체에서 새 `StringFormat` 클래스의 인스턴스를 초기화합니다. |
| [StringFormat](stringformat/#constructor_2)(StringFormatFlags) | 지정된 StringFormatFlags 열거형을 사용하여 새 `StringFormat` 클래스의 인스턴스를 초기화합니다. |
| [StringFormat](stringformat/#constructor_3)(StringFormatFlags, int) | 지정된 [`StringFormatFlags`](../stringformatflags/) 열거형 및 언어를 사용하여 새 `StringFormat` 클래스의 인스턴스를 초기화합니다. |

## Properties

| Name | 설명 |
| --- | --- |
| static [GenericDefault](../../aspose.drawing/stringformat/genericdefault/) { get; } | 일반 기본 StringFormat 객체를 가져옵니다. |
| static [GenericTypographic](../../aspose.drawing/stringformat/generictypographic/) { get; } | 일반 타이포그래피 StringFormat 객체를 가져옵니다. |
| [Alignment](../../aspose.drawing/stringformat/alignment/) { get; set; } | 수직 평면에서 텍스트 정렬 정보를 가져오거나 설정합니다. |
| [DigitSubstitutionLanguage](../../aspose.drawing/stringformat/digitsubstitutionlanguage/) { get; } | 현지 숫자를 서양 숫자로 대체할 때 사용되는 언어를 가져옵니다. |
| [DigitSubstitutionMethod](../../aspose.drawing/stringformat/digitsubstitutionmethod/) { get; } | 숫자 대체에 사용할 방법을 가져옵니다. |
| [FormatFlags](../../aspose.drawing/stringformat/formatflags/) { get; set; } | 서식 정보를 포함하는 StringFormatFlags 열거형을 가져오거나 설정합니다. |
| [HotkeyPrefix](../../aspose.drawing/stringformat/hotkeyprefix/) { get; set; } | 이 StringFormat 객체에 대한 HotkeyPrefix 객체를 가져오거나 설정합니다. |
| [LineAlignment](../../aspose.drawing/stringformat/linealignment/) { get; set; } | 수평 평면에서 줄 정렬을 가져오거나 설정합니다. |
| [Trimming](../../aspose.drawing/stringformat/trimming/) { get; set; } | 이 StringFormat 객체에 대한 StringTrimming 열거형을 가져오거나 설정합니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| [Clone](../../aspose.drawing/stringformat/clone/)() | 이 `StringFormat` 객체의 정확한 복사본을 생성합니다. |
| [Dispose](../../aspose.drawing/stringformat/dispose/)() | 이 StringFormat 객체가 사용한 모든 리소스를 해제합니다. |
| [GetTabStops](../../aspose.drawing/stringformat/gettabstops/)(out float) | 이 StringFormat 객체의 탭 정지를 가져옵니다. |
| [SetDigitSubstitution](../../aspose.drawing/stringformat/setdigitsubstitution/)(int, StringDigitSubstitute) | 현지 숫자를 서양 숫자로 대체할 때 사용할 언어와 방법을 지정합니다. |
| [SetMeasurableCharacterRanges](../../aspose.drawing/stringformat/setmeasurablecharacterranges/)(CharacterRange[]) | MeasureCharacterRanges 메서드 호출로 측정된 문자 범위를 나타내는 CharacterRange 구조체 배열을 지정합니다. |
| [SetTabStops](../../aspose.drawing/stringformat/settabstops/)(float, float[]) | 이 StringFormat 객체에 대한 탭 정지를 설정합니다. |

### See Also

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


