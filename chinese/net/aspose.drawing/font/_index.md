---
title: "类 Font"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.Font 类。定义文本的特定格式，包括字体、大小和样式属性。此类不可被继承。"
type: docs
weight: 470
url: /zh/net/aspose.drawing/font/
---
## Font class

定义文本的特定格式，包括字体、大小和样式属性。此类不可被继承。

```csharp
public sealed class Font : IDisposable
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Font](font/#constructor)(Font, FontStyle) | 使用指定的现有 Font 和 FontStyle 枚举初始化 `Font` 类的新实例。 |
| [Font](font/#constructor_1)(FontFamily, float) | 初始化 `Font` 类的新实例。 |
| [Font](font/#constructor_7)(string, float) | 使用指定大小初始化 `Font` 类的新实例。 |
| [Font](font/#constructor_2)(FontFamily, float, FontStyle) | 使用指定的大小和样式初始化 `Font` 类的新实例。 |
| [Font](font/#constructor_6)(FontFamily, float, GraphicsUnit) | 使用指定的大小和单位初始化 `Font` 类的新实例。将样式设置为 Regular。 |
| [Font](font/#constructor_8)(string, float, FontStyle) | 使用指定的大小和样式初始化 `Font` 类的新实例。 |
| [Font](font/#constructor_12)(string, float, GraphicsUnit) | 使用指定的大小和单位初始化 `Font` 类的新实例。样式设置为 Regular。 |
| [Font](font/#constructor_3)(FontFamily, float, FontStyle, GraphicsUnit) | 使用指定的大小、样式和单位初始化 `Font` 类的新实例。 |
| [Font](font/#constructor_9)(string, float, FontStyle, GraphicsUnit) | 使用指定的大小、样式和单位初始化 `Font` 类的新实例。 |
| [Font](font/#constructor_4)(FontFamily, float, FontStyle, GraphicsUnit, byte) | 使用指定的大小、样式、单位和字符集初始化 `Font` 类的新实例.. |
| [Font](font/#constructor_10)(string, float, FontStyle, GraphicsUnit, byte) | 使用指定的大小、样式、单位和字符集初始化 `Font` 类的新实例。 |
| [Font](font/#constructor_5)(FontFamily, float, FontStyle, GraphicsUnit, byte, bool) | 使用指定的大小、样式、单位和字符集初始化 `Font` 类的新实例.. |
| [Font](font/#constructor_11)(string, float, FontStyle, GraphicsUnit, byte, bool) | 使用指定的大小、样式、单位和字符集初始化 `Font` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Bold](../../aspose.drawing/font/bold/) { get; } | 获取一个值，指示此 Font 是否为粗体。 |
| [FontFamily](../../aspose.drawing/font/fontfamily/) { get; } | 获取与此 Font 关联的 FontFamily。 |
| [GdiCharSet](../../aspose.drawing/font/gdicharset/) { get; } | 获取一个字节值，指定此 Font 使用的 GDI 字符集。 |
| [GdiVerticalFont](../../aspose.drawing/font/gdiverticalfont/) { get; } | 获取一个值，指示此 Font 是否派生自 GDI 垂直字体.. |
| [Height](../../aspose.drawing/font/height/) { get; } | 获取此字体的行间距。 |
| [IsSystemFont](../../aspose.drawing/font/issystemfont/) { get; } | 获取一个值，指示该字体是否是 SystemFonts 的成员。 |
| [Italic](../../aspose.drawing/font/italic/) { get; } | 获取一个值，指示此 Font 是否为斜体。 |
| [Name](../../aspose.drawing/font/name/) { get; } | 获取此 Font 的字体名称。 |
| [OriginalFontName](../../aspose.drawing/font/originalfontname/) { get; } | 获取最初指定的字体名称。 |
| [Size](../../aspose.drawing/font/size/) { get; } | 获取此 Font 的 em 大小，使用 Unit 属性指定的单位进行测量。 |
| [SizeInPoints](../../aspose.drawing/font/sizeinpoints/) { get; } | 获取此 Font 的 em 大小（以点为单位）。 |
| [Strikeout](../../aspose.drawing/font/strikeout/) { get; } | 获取一个值，指示此 Font 是否指定在字体上绘制水平线。 |
| [Style](../../aspose.drawing/font/style/) { get; } | 获取此 Font 的样式信息。 |
| [SystemFontName](../../aspose.drawing/font/systemfontname/) { get; } | 如果 IsSystemFont 属性返回 true，则获取系统字体的名称。 |
| [Underline](../../aspose.drawing/font/underline/) { get; } | 获取一个值，指示此 Font 是否带下划线。 |
| [Unit](../../aspose.drawing/font/unit/) { get; } | 获取此 Font 的度量单位。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Clone](../../aspose.drawing/font/clone/)() | 创建此 Font 的精确副本。 |
| [Dispose](../../aspose.drawing/font/dispose/)() | 释放此 Font 使用的所有资源。 |
| override [Equals](../../aspose.drawing/font/equals/)(object) | 指示指定的对象是否为 Font，并且其 FontFamily、GdiVerticalFont、GdiCharSet、Style、Size 和 Unit 属性值是否与此 Font 相同。 |
| override [GetHashCode](../../aspose.drawing/font/gethashcode/)() | 获取此 Font 的哈希码。 |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight)() | 返回此字体的行间距（以像素为单位）。 |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight_2)(float) | 返回此 Font 在使用指定垂直分辨率的设备上绘制时的高度（像素）。 |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight_1)(Graphics) | 返回此字体在指定 Graphics 的当前单位中的行间距。 |
| override [ToString](../../aspose.drawing/font/tostring/)() | 返回此 Font 的可读字符串表示形式。 |

### 另请参阅

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


