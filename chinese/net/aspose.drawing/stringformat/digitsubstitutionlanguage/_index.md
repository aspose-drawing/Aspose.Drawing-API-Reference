---
title: "StringFormat.DigitSubstitutionLanguage"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "StringFormat 属性。获取在本地数字替换为西方数字时使用的语言"
type: docs
weight: 50
url: /zh/net/aspose.drawing/stringformat/digitsubstitutionlanguage/
---
## StringFormat.DigitSubstitutionLanguage property

获取在本地数字替换为西方数字时使用的语言。

```csharp
public int DigitSubstitutionLanguage { get; }
```

### 返回值

标识在本地数字替换为西方数字时将使用的语言的国家语言支持 (NLS) 语言标识符。您可以将 CultureInfo 对象的 LCID 属性作为 NLS 语言标识符传递。例如，假设您通过将字符串 "ar-EG" 传递给 CultureInfo 构造函数来创建一个 CultureInfo 对象。如果将该 CultureInfo 对象的 LCID 属性与 .Traditional 一起传递给 [`SetDigitSubstitution`](../setdigitsubstitution/) 方法，则在显示时会用阿拉伯-印度数字替换西方数字。

### 另请参阅

* class [StringFormat](../)
* namespace [Aspose.Drawing](../../stringformat/)
* assembly [Aspose.Drawing.Common](../../../)


