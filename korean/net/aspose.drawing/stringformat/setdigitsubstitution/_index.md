---
title: "StringFormat.SetDigitSubstitution"
second_title: "Aspose.Drawing for .NET API 참조"
description: "StringFormat 메서드. 로컬 숫자를 서양 숫자로 대체할 때 사용할 언어와 방법을 지정합니다."
type: docs
weight: 140
url: /ko/net/aspose.drawing/stringformat/setdigitsubstitution/
---
## StringFormat.SetDigitSubstitution method

현지 숫자를 서양 숫자로 대체할 때 사용할 언어와 방법을 지정합니다.

```csharp
public void SetDigitSubstitution(int language, StringDigitSubstitute substitute)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| 언어 | Int32 | 국가 언어 지원(NLS) 언어 식별자입니다. 지역 숫자를 서양 숫자로 대체할 때 사용할 언어를 식별합니다. CultureInfo 객체의 LCID 속성을 NLS 언어 식별자로 전달할 수 있습니다. 예를 들어, 문자열 `"ar-EG"`을 CultureInfo 생성자에 전달하여 CultureInfo 객체를 만든다고 가정합니다. 해당 CultureInfo 객체의 LCID 속성을 Traditional과 함께 Int32,StringDigitSubstitute) 메서드에 전달하면, 표시 시에 아라비아-인도 숫자가 서양 숫자로 대체됩니다. |
| substitute | StringDigitSubstitute | StringDigitSubstitute 열거형의 요소로, 숫자가 표시되는 방식을 지정합니다. |

### See Also

* enum [StringDigitSubstitute](../../stringdigitsubstitute/)
* class [StringFormat](../)
* namespace [Aspose.Drawing](../../stringformat/)
* assembly [Aspose.Drawing.Common](../../../)


