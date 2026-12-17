---
title: "类 Icon"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.Icon 类。表示 Windows 图标，它是一种用于表示对象的小位图图像。图标可以视为透明位图，尽管其大小由系统决定。"
type: docs
weight: 540
url: /zh/net/aspose.drawing/icon/
---
## Icon class

表示 Windows 图标，它是用于表示对象的小位图图像。图标可以被视为透明位图，尽管它们的大小由系统决定。

```csharp
public sealed class Icon : ICloneable, IDisposable, ISerializable
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Icon](icon/#constructor_2)(Stream) | 从指定的数据流初始化 `Icon` 类的新实例。 |
| [Icon](icon/#constructor_5)(string) | 从指定的文件名初始化 `Icon` 类的新实例。 |
| [Icon](icon/#constructor)(Icon, Size) | 初始化 `Icon` 类的新实例，并尝试查找与请求大小匹配的图标版本。 |
| [Icon](icon/#constructor_3)(Stream, Size) | 从指定的流中初始化具有指定大小的 `Icon` 类的新实例。 |
| [Icon](icon/#constructor_6)(string, Size) | 从指定文件中初始化具有指定大小的 `Icon` 类的新实例。 |
| [Icon](icon/#constructor_8)(Type, string) | 从指定程序集中的资源初始化 `Icon` 类的新实例。 |
| [Icon](icon/#constructor_1)(Icon, int, int) | 初始化 `Icon` 类的新实例，并尝试查找与请求大小匹配的图标版本。 |
| [Icon](icon/#constructor_4)(Stream, int, int) | 从指定的数据流并使用指定的宽度和高度初始化 `Icon` 类的新实例。 |
| [Icon](icon/#constructor_7)(string, int, int) | 从指定文件中使用指定的宽度和高度初始化 `Icon` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Handle](../../aspose.drawing/icon/handle/) { get; } | 获取此 Icon 的句柄。这不是句柄的副本；请勿释放它。 |
| [Height](../../aspose.drawing/icon/height/) { get; } | 获取此 Icon 的高度。 |
| [Size](../../aspose.drawing/icon/size/) { get; } | 获取此 Icon 的大小。 |
| [Width](../../aspose.drawing/icon/width/) { get; } | 获取此 Icon 的宽度。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [ExtractAssociatedIcon](../../aspose.drawing/icon/extractassociatedicon/)(string) | 返回包含在指定文件中的图像的图标表示。 |
| static [FromHandle](../../aspose.drawing/icon/fromhandle/)(IntPtr) | 从指定的 Windows 图标句柄 (HICON) 创建 GDI+ Icon。 |
| [Clone](../../aspose.drawing/icon/clone/)() | 克隆此 Icon，创建重复的图像。 |
| [Dispose](../../aspose.drawing/icon/dispose/)() | 执行与释放、释放或重置非托管资源相关的应用程序定义任务。 |
| [Save](../../aspose.drawing/icon/save/)(Stream) | 将此 Icon 保存到指定的输出流。 |
| [ToBitmap](../../aspose.drawing/icon/tobitmap/)() | 将此 Icon 转换为 GDI+ 位图。 |
| override [ToString](../../aspose.drawing/icon/tostring/)() | 获取描述此 Icon 的可读字符串。 |

### 另请参阅

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


