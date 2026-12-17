---
title: "枚举 PixelFormat"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.Imaging.PixelFormat 枚举。指定图像中每个像素的颜色数据格式。"
type: docs
weight: 810
url: /zh/net/aspose.drawing.imaging/pixelformat/
---
## PixelFormat enumeration

指定图像中每个像素的颜色数据格式。

```csharp
public enum PixelFormat
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| Indexed | `65536` | 像素数据包含颜色索引值，这意味着这些值是系统颜色表中颜色的索引，而不是单独的颜色值。 |
| Gdi | `131072` | 像素数据包含 GDI 颜色。 |
| Alpha | `262144` | 像素数据包含未预乘的 alpha 值。 |
| PAlpha | `524288` | 像素格式包含预乘的 alpha 值。 |
| Extended | `1048576` | 保留值。 |
| Canonical | `2097152` | 默认的每像素 32 位像素格式。该格式指定 24 位颜色深度和 8 位 alpha 通道。 |
| Undefined | `0` | 像素格式未定义。 |
| DontCare | `0` | 未指定像素格式。 |
| Format1bppIndexed | `196865` | 指定像素格式为每像素 1 位，并使用索引颜色。因此颜色表中有两种颜色。 |
| Format4bppIndexed | `197634` | 指定格式为每像素 4 位，索引。 |
| Format8bppIndexed | `198659` | 指定格式为每像素 8 位，索引。颜色表因此包含 256 种颜色。 |
| Format16bppGrayScale | `1052676` | 像素格式为每像素 16 位。颜色信息指定 65536 种灰度。 |
| Format16bppRgb555 | `135173` | 指定格式为每像素 16 位；每个红、绿、蓝分量各使用 5 位。剩余的位未使用。 |
| Format16bppRgb565 | `135174` | 指定格式为每像素 16 位；红色分量使用 5 位，绿色分量使用 6 位，蓝色分量使用 5 位。 |
| Format16bppArgb1555 | `397319` | 像素格式为每像素 16 位。颜色信息指定 32768 种颜色，其中红、绿、蓝各 5 位，alpha 为 1 位。 |
| Format24bppRgb | `137224` | 指定格式为每像素 24 位；红、绿、蓝分量各使用 8 位。 |
| Format32bppRgb | `139273` | 指定格式为每像素 32 位；红、绿、蓝分量各使用 8 位。剩余的 8 位未使用。 |
| Format32bppArgb | `2498570` | 指定格式为每像素 32 位；alpha、红、绿、蓝分量各使用 8 位。 |
| Format32bppPArgb | `925707` | 指定格式为每像素 32 位；alpha、红、绿、蓝分量各使用 8 位。红、绿、蓝分量根据 alpha 分量进行预乘。 |
| Format48bppRgb | `1060876` | 指定格式为每像素 48 位；红、绿、蓝分量各使用 16 位。 |
| Format64bppArgb | `3424269` | 指定该格式为每像素 64 位；每个 alpha、红色、绿色和蓝色分量各使用 16 位。 |
| Format64bppPArgb | `1851406` | 指定该格式为每像素 64 位；每个 alpha、红色、绿色和蓝色分量各使用 16 位。红色、绿色和蓝色分量根据 alpha 分量进行预乘。 |
| Max | `15` | 此枚举的最大值。 |

### 另请参阅

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


