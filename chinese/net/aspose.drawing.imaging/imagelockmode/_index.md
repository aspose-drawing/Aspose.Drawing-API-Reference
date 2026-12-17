---
title: "枚举 ImageLockMode"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.Imaging.ImageLockMode 枚举。指定传递给 LockBits 方法的 flags 参数的标志。LockBits 方法锁定图像的一部分，以便您可以读取或写入像素数据。"
type: docs
weight: 750
url: /zh/net/aspose.drawing.imaging/imagelockmode/
---
## ImageLockMode enumeration

指定传递给 [`LockBits`](../../aspose.drawing/bitmap/lockbits/) 方法的 flags 参数的标志。[`LockBits`](../../aspose.drawing/bitmap/lockbits/) 方法锁定图像的一部分，以便您可以读取或写入像素数据。

```csharp
public enum ImageLockMode
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| ReadOnly | `1` | 指定图像的一部分被锁定用于读取。 |
| WriteOnly | `2` | 指定图像的一部分被锁定用于写入。 |
| ReadWrite | `3` | 指定图像的一部分被锁定用于读取或写入。 |
| UserInputBuffer | `4` | 指定用于读取或写入像素数据的缓冲区由用户分配。如果设置了此标志，[`LockBits`](../../aspose.drawing/bitmap/lockbits/) 方法的 *flags* 参数用作输入参数（也可能用作输出参数）。如果清除此标志，则 *flags* 参数仅用作输出参数。 |

### 另请参阅

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


