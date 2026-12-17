---
title: "枚举 ImageFlags"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.Imaging.ImageFlags 枚举。指定 Image 对象中包含的像素数据的属性。Flags 属性返回此枚举的成员。此枚举具有 FlagsAttribute 特性，允许对其成员值进行按位组合。"
type: docs
weight: 730
url: /zh/net/aspose.drawing.imaging/imageflags/
---
## ImageFlags enumeration

指定 [`Image`](../../aspose.drawing/image/) 对象中包含的像素数据的属性。Flags 属性返回此枚举的成员。此枚举具有 FlagsAttribute 特性，允许对其成员值进行按位组合。

```csharp
[Flags]
public enum ImageFlags
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `0` | 没有格式信息 |
| Scalable | `1` | 像素数据是可伸缩的。 |
| HasAlpha | `2` | 像素数据包含 alpha 信息。 |
| HasTranslucent | `4` | 指定像素数据的 alpha 值不为 0（透明）和 255（不透明）。 |
| PartiallyScalable | `8` | 像素数据部分可伸缩，但存在一些限制。 |
| ColorSpaceRgb | `10` | 像素数据使用 RGB 颜色空间。 |
| ColorSpaceCmyk | `20` | 像素数据使用 CMYK 颜色空间。 |
| ColorSpaceGray | `40` | 像素数据为灰度。 |
| ColorSpaceYcbcr | `80` | 指定图像使用 YCBCR 颜色空间存储。 |
| ColorSpaceYcck | `100` | 指定图像使用 YCCK 颜色空间存储。 |
| HasRealDpi | `1000` | 指定图像中存储每英寸点数信息。 |
| HasRealPixelSize | `2000` | 指定图像中存储像素大小信息。 |
| ReadOnly | `10000` | 像素数据为只读。 |
| Caching | `20000` | 像素数据可以缓存以加快访问速度。 |

### 另请参阅

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


