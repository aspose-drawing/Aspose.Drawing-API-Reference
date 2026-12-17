---
title: "类 CustomLineCap"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "System.Drawing.Drawing2D.CustomLineCap 类。封装自定义用户定义的线帽"
type: docs
weight: 200
url: /zh/net/system.drawing.drawing2d/customlinecap/
---
## CustomLineCap class

封装自定义用户定义的线帽。

```csharp
public class CustomLineCap : ICloneable, IDisposable
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [CustomLineCap](customlinecap/#constructor)(GraphicsPath, GraphicsPath) | 使用指定的轮廓和填充初始化 `CustomLineCap` 类的新实例。 |
| [CustomLineCap](customlinecap/#constructor_1)(GraphicsPath, GraphicsPath, LineCap) | 使用指定的轮廓和填充，从指定的现有 LineCap 枚举初始化 `CustomLineCap` 类的新实例。 |
| [CustomLineCap](customlinecap/#constructor_2)(GraphicsPath, GraphicsPath, LineCap, float) | 使用指定的轮廓、填充和内嵌，从指定的现有 LineCap 枚举初始化 `CustomLineCap` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [BaseCap](../../system.drawing.drawing2d/customlinecap/basecap/) { get; set; } | 获取或设置此 CustomLineCap 所基于的 LineCap 枚举。 |
| [BaseInset](../../system.drawing.drawing2d/customlinecap/baseinset/) { get; set; } | 获取或设置帽子与线之间的距离。 |
| [StrokeJoin](../../system.drawing.drawing2d/customlinecap/strokejoin/) { get; set; } | 获取或设置决定组成此 CustomLineCap 对象的线段如何连接的 LineJoin 枚举。 |
| [WidthScale](../../system.drawing.drawing2d/customlinecap/widthscale/) { get; set; } | 获取或设置相对于 Pen 对象宽度对该 CustomLineCap 类对象进行缩放的量。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Clone](../../system.drawing.drawing2d/customlinecap/clone/)() | 创建此 CustomLineCap 的精确副本。 |
| [Dispose](../../system.drawing.drawing2d/customlinecap/dispose/)() | 释放此 CustomLineCap 对象使用的所有资源。 |
| [GetStrokeCaps](../../system.drawing.drawing2d/customlinecap/getstrokecaps/)(out LineCap, out LineCap) | 获取用于开始和结束构成此自定义帽子的线段的帽子。 |
| [SetStrokeCaps](../../system.drawing.drawing2d/customlinecap/setstrokecaps/)(LineCap, LineCap) | 设置用于开始和结束构成此自定义帽子的线段的帽子。 |

### 另请参阅

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


