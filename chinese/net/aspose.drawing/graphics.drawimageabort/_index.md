---
title: "委托 Graphics.DrawImageAbort"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "提供一个回调方法，用于决定何时提前取消 DrawImage 方法的执行并停止绘制图像"
type: docs
weight: 510
url: /zh/net/aspose.drawing/graphics.drawimageabort/
---
## Graphics.DrawImageAbort delegate

提供一个回调方法，用于决定何时提前取消 [`DrawImage`](../graphics/drawimage/) 方法的执行并停止绘制图像。

```csharp
public delegate bool DrawImageAbort(IntPtr callbackdata);
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callbackdata | IntPtr | 内部指针，指定回调方法的数据。并非所有 [`DrawImage`](../graphics/drawimage/) 重载都会传递此参数。您可以通过检查其值是否为 Zero 来判断是否缺失。 |

### 返回值

如果该方法决定提前停止 [`DrawImage`](../graphics/drawimage/) 方法的执行，则返回 true；否则返回 false，以指示 [`DrawImage`](../graphics/drawimage/) 方法应继续执行。

### 另请参阅

* class [Graphics](../graphics/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


