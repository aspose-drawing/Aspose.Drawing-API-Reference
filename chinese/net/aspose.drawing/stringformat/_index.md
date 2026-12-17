---
title: "类 StringFormat"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.StringFormat 类。封装文本布局信息，如对齐、方向和制表位；显示操作，如省略号插入、国家数字替换以及 OpenType 功能。此类不可被继承。"
type: docs
weight: 1090
url: /zh/net/aspose.drawing/stringformat/
---
## StringFormat class

封装文本布局信息（如对齐、方向和制表位）、显示操作（如省略号插入和数字本地化替换）以及 OpenType 特性。此类不可被继承。

```csharp
public sealed class StringFormat : IDisposable
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [StringFormat](stringformat/#constructor)() | 初始化 `StringFormat` 类的新实例。 |
| [StringFormat](stringformat/#constructor_1)(StringFormat) | 从指定的现有 StringFormat 对象初始化 `StringFormat` 类的新实例。 |
| [StringFormat](stringformat/#constructor_2)(StringFormatFlags) | 使用指定的 StringFormatFlags 枚举初始化 `StringFormat` 类的新实例。 |
| [StringFormat](stringformat/#constructor_3)(StringFormatFlags, int) | 使用指定的 [`StringFormatFlags`](../stringformatflags/) 枚举和语言初始化 `StringFormat` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| static [GenericDefault](../../aspose.drawing/stringformat/genericdefault/) { get; } | 获取通用默认的 StringFormat 对象。 |
| static [GenericTypographic](../../aspose.drawing/stringformat/generictypographic/) { get; } | 获取通用排版的 StringFormat 对象。 |
| [Alignment](../../aspose.drawing/stringformat/alignment/) { get; set; } | 获取或设置垂直平面上的文本对齐信息。 |
| [DigitSubstitutionLanguage](../../aspose.drawing/stringformat/digitsubstitutionlanguage/) { get; } | 获取在本地数字替换为西方数字时使用的语言。 |
| [DigitSubstitutionMethod](../../aspose.drawing/stringformat/digitsubstitutionmethod/) { get; } | 获取用于数字替换的方法。 |
| [FormatFlags](../../aspose.drawing/stringformat/formatflags/) { get; set; } | 获取或设置包含格式信息的 StringFormatFlags 枚举。 |
| [HotkeyPrefix](../../aspose.drawing/stringformat/hotkeyprefix/) { get; set; } | 获取或设置此 StringFormat 对象的 HotkeyPrefix 对象。 |
| [LineAlignment](../../aspose.drawing/stringformat/linealignment/) { get; set; } | 获取或设置水平平面上的行对齐方式。 |
| [Trimming](../../aspose.drawing/stringformat/trimming/) { get; set; } | 获取或设置此 StringFormat 对象的 StringTrimming 枚举。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Clone](../../aspose.drawing/stringformat/clone/)() | 创建此 `StringFormat` 对象的精确副本。 |
| [Dispose](../../aspose.drawing/stringformat/dispose/)() | 释放此 StringFormat 对象使用的所有资源。 |
| [GetTabStops](../../aspose.drawing/stringformat/gettabstops/)(out float) | 获取此 StringFormat 对象的制表位。 |
| [SetDigitSubstitution](../../aspose.drawing/stringformat/setdigitsubstitution/)(int, StringDigitSubstitute) | 指定在本地数字替换为西方数字时使用的语言和方法。 |
| [SetMeasurableCharacterRanges](../../aspose.drawing/stringformat/setmeasurablecharacterranges/)(CharacterRange[]) | 指定一个 CharacterRange 结构数组，表示通过调用 MeasureCharacterRanges 方法测量的字符范围。 |
| [SetTabStops](../../aspose.drawing/stringformat/settabstops/)(float, float[]) | 设置此 StringFormat 对象的制表位。 |

### 另请参阅

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


