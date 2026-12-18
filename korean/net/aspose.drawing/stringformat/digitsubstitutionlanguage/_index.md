---
title: "StringFormat.DigitSubstitutionLanguage"
second_title: "Aspose.Drawing for .NET API 참조"
description: "StringFormat 속성. 로컬 숫자가 서양 숫자로 대체될 때 사용되는 언어를 가져옵니다"
type: docs
weight: 50
url: /ko/net/aspose.drawing/stringformat/digitsubstitutionlanguage/
---
## StringFormat.DigitSubstitutionLanguage property

현지 숫자를 서양 숫자로 대체할 때 사용되는 언어를 가져옵니다.

```csharp
public int DigitSubstitutionLanguage { get; }
```

### Return Value

로컬 숫자가 서양 숫자로 대체될 때 사용될 언어를 식별하는 국가 언어 지원(NLS) 언어 식별자입니다. CultureInfo 객체의 LCID 속성을 NLS 언어 식별자로 전달할 수 있습니다. 예를 들어, 문자열 "ar-EG"를 CultureInfo 생성자에 전달하여 CultureInfo 객체를 만든다고 가정합니다. 해당 CultureInfo 객체의 LCID 속성을 [`SetDigitSubstitution`](../setdigitsubstitution/) 메서드에 Traditional과 함께 전달하면, 표시 시에 아라비아-인도 숫자가 서양 숫자로 대체됩니다.

### See Also

* class [StringFormat](../)
* namespace [Aspose.Drawing](../../stringformat/)
* assembly [Aspose.Drawing.Common](../../../)


