---
title: "类 FontFamily"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.FontFamily 类。定义一组具有相似基本设计和某些样式变体的字体族。此类不可被继承。"
type: docs
weight: 480
url: /zh/net/aspose.drawing/fontfamily/
---
## FontFamily class

定义一组具有相似基本设计和某些样式变体的字体。此类不可被继承。

```csharp
public sealed class FontFamily : IDisposable
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [FontFamily](fontfamily/#constructor)(string) | 使用指定的名称初始化 `FontFamily` 类的新实例。 |
| [FontFamily](fontfamily/#constructor_1)(string, FontCollection) | 初始化 `FontFamily` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| static [GenericMonospace](../../aspose.drawing/fontfamily/genericmonospace/) { get; } | 获取通用等宽 FontFamily。 |
| static [GenericSansSerif](../../aspose.drawing/fontfamily/genericsansserif/) { get; } | 获取通用无衬线 FontFamily 对象。 |
| static [GenericSerif](../../aspose.drawing/fontfamily/genericserif/) { get; } | 获取通用衬线 FontFamily。 |
| [Name](../../aspose.drawing/fontfamily/name/) { get; } | 获取此 FontFamily 的名称。 |
| static [Families](../../aspose.drawing/fontfamily/families/) { get; } | 获取一个数组，其中包含与当前图形上下文关联的所有 FontFamily 对象。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Dispose](../../aspose.drawing/fontfamily/dispose/)() | 释放此 FontFamily 使用的所有资源。 |
| override [Equals](../../aspose.drawing/fontfamily/equals/)(object) | 指示指定的对象是否为 FontFamily 且与此 FontFamily 相同。 |
| [GetCellAscent](../../aspose.drawing/fontfamily/getcellascent/)(FontStyle) | 返回指定样式的 FontFamily 的单元上升高度（以设计单位计）。 |
| [GetCellDescent](../../aspose.drawing/fontfamily/getcelldescent/)(FontStyle) | 返回指定样式的 FontFamily 的单元下降高度（以设计单位计）。 |
| [GetEmHeight](../../aspose.drawing/fontfamily/getemheight/)(FontStyle) | 获取指定样式的 EM 方块的高度（以字体设计单位计）。 |
| override [GetHashCode](../../aspose.drawing/fontfamily/gethashcode/)() | 获取此 FontFamily 的哈希码。 |
| [GetLineSpacing](../../aspose.drawing/fontfamily/getlinespacing/)(FontStyle) | 返回指定样式的 FontFamily 的行间距（以设计单位计）。行间距是两行连续文本基线之间的垂直距离。 |
| [GetName](../../aspose.drawing/fontfamily/getname/)(int) | 返回此 FontFamily 在指定语言中的名称。 |
| [IsStyleAvailable](../../aspose.drawing/fontfamily/isstyleavailable/)(FontStyle) | 指示指定的 FontStyle 枚举是否可用。 |

### 另请参阅

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


