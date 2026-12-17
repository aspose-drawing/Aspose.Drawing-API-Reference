---
title: "枚举 CopyPixelOperation"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.CopyPixelOperation 枚举。确定在复制像素操作中，源颜色如何与目标颜色合并以产生最终颜色。"
type: docs
weight: 90
url: /zh/net/aspose.drawing/copypixeloperation/
---
## CopyPixelOperation enumeration

确定在复制像素操作中，源颜色如何与目标颜色组合以产生最终颜色。

```csharp
public enum CopyPixelOperation
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| NoMirrorBitmap | `-2147483648` | 位图未被镜像。 |
| Blackness | `66` | 目标区域使用物理调色板中索引 0 关联的颜色填充。（默认物理调色板的此颜色为黑色。） |
| NotSourceErase | `1114278` | 源颜色和目标颜色使用布尔 `OR` 运算符组合，然后对结果颜色进行取反。 |
| NotSourceCopy | `3342344` | 已取反的源区域被复制到目标。 |
| SourceErase | `4457256` | 目标区域的已取反颜色使用布尔 `AND` 运算符与源区域的颜色组合。 |
| DestinationInvert | `5570569` | 目标区域被取反。 |
| PatInvert | `5898313` | 目标设备上下文中当前选中的 brush 颜色使用布尔 `XOR` 运算符与目标颜色组合。 |
| SourceInvert | `6684742` | 源区域和目标区域的颜色使用布尔 `XOR` 运算符组合。 |
| SourceAnd | `8913094` | 源区域和目标区域的颜色使用布尔 `AND` 运算符组合。 |
| MergePaint | `12255782` | 已取反的源区域颜色使用布尔 `OR` 运算符合并到目标区域的颜色中。 |
| MergeCopy | `12583114` | 源区域的颜色使用布尔 `AND` 运算符与目标设备上下文中选定的 brush 颜色合并。 |
| SourceCopy | `13369376` | 源区域直接复制到目标区域。 |
| SourcePaint | `15597702` | 源区域和目标区域的颜色使用布尔 `OR` 运算符组合。 |
| PatCopy | `15728673` | 目标设备上下文中当前选中的 brush 被复制到目标位图。 |
| PatPaint | `16452105` | 在目标设备上下文中当前选中的画笔颜色使用布尔 `OR` 运算符与反转源区域的颜色相结合。此操作的结果再使用布尔 `OR` 运算符与目标区域的颜色相结合。 |
| Whiteness | `16711778` | 目标区域使用物理调色板中索引 1 对应的颜色进行填充。（默认物理调色板的此颜色为白色。） |
| CaptureBlt | `1073741824` | 叠加在您的窗口之上的窗口会包含在生成的图像中。默认情况下，图像仅包含您的窗口。请注意，这通常不能用于打印设备上下文。 |

### 另请参阅

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


