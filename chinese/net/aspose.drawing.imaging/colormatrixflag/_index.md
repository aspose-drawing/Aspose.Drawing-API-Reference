---
title: "枚举 ColorMatrixFlag"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.Imaging.ColorMatrixFlag 枚举。指定将受到 ImageAttributes 的颜色和灰度调整设置影响的图像和颜色类型。"
type: docs
weight: 620
url: /zh/net/aspose.drawing.imaging/colormatrixflag/
---
## ColorMatrixFlag enumeration

指定将受到 ImageAttributes 的颜色和灰度调整设置影响的图像和颜色类型。

```csharp
public enum ColorMatrixFlag
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| Default | `0` | 所有颜色值，包括灰色阴影，都通过相同的颜色校正矩阵进行调整。 |
| SkipGrays | `1` | 所有颜色都会被调整，但灰色阴影不会被调整。灰色阴影是指红、绿、蓝分量值相同的任何颜色。 |
| AltGrays | `2` | 仅调整灰色阴影。 |

### 另请参阅

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


