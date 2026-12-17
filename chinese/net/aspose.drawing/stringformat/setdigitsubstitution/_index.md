---
title: "StringFormat.SetDigitSubstitution"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "StringFormat 方法。指定在本地数字替换为西方数字时使用的语言和方法"
type: docs
weight: 140
url: /zh/net/aspose.drawing/stringformat/setdigitsubstitution/
---
## StringFormat.SetDigitSubstitution method

指定在本地数字替换为西方数字时使用的语言和方法。

```csharp
public void SetDigitSubstitution(int language, StringDigitSubstitute substitute)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 语言 | Int32 | 一个国家语言支持 (NLS) 语言标识符，用于标识在本地数字替换为西方数字时将使用的语言。您可以将 CultureInfo 对象的 LCID 属性作为 NLS 语言标识符传递。例如，假设您通过将字符串 `\"ar-EG\"` 传递给 CultureInfo 构造函数来创建一个 CultureInfo 对象。如果您将该 CultureInfo 对象的 LCID 属性与 Traditional 一起传递给 Int32,StringDigitSubstitute) 方法，则阿拉伯-印度数字将在显示时替换为西方数字。 |
| 替换 | StringDigitSubstitute | StringDigitSubstitute 枚举的一个元素，指定数字的显示方式。 |

### 另请参阅

* enum [StringDigitSubstitute](../../stringdigitsubstitute/)
* class [StringFormat](../)
* namespace [Aspose.Drawing](../../stringformat/)
* assembly [Aspose.Drawing.Common](../../../)


