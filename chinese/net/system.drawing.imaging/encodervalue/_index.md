---
title: "枚举 EncoderValue"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "System.Drawing.Imaging.EncoderValue 枚举。用于在使用 EncoderParameters 或 EncoderParameters 方法时指定传递给 JPEG 或 TIFF 图像编码器的参数值。"
type: docs
weight: 710
url: /zh/net/system.drawing.imaging/encodervalue/
---
## EncoderValue enumeration

用于在使用 EncoderParameters 方法时指定传递给 JPEG 或 TIFF 图像编码器的参数值。

```csharp
public enum EncoderValue
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| ColorTypeCMYK | `0` | 在 GDI+ 1.0 版中未使用。 |
| ColorTypeYCCK | `1` | 在 GDI+ 1.0 版中未使用。 |
| CompressionLZW | `2` | 指定 LZW 压缩方案。可以作为属于压缩类别的参数传递给 TIFF 编码器。 |
| CompressionCCITT3 | `3` | 指定 CCITT3 压缩方案。可以作为属于压缩类别的参数传递给 TIFF 编码器。 |
| CompressionCCITT4 | `4` | 指定 CCITT4 压缩方案。可以作为属于压缩类别的参数传递给 TIFF 编码器。 |
| CompressionRle | `5` | 指定 RLE 压缩方案。可以作为属于压缩类别的参数传递给 TIFF 编码器。 |
| CompressionNone | `6` | 指定无压缩。可以作为属于压缩类别的参数传递给 TIFF 编码器。 |
| ScanMethodInterlaced | `7` | 在 GDI+ 1.0 版中未使用。 |
| ScanMethodNonInterlaced | `8` | 在 GDI+ 1.0 版中未使用。 |
| VersionGif87 | `9` | 在 GDI+ 1.0 版中未使用。 |
| VersionGif89 | `10` | 在 GDI+ 1.0 版中未使用。 |
| RenderProgressive | `11` | 在 GDI+ 1.0 版中未使用。 |
| RenderNonProgressive | `12` | 在 GDI+ 1.0 版中未使用。 |
| TransformRotate90 | `13` | 指定图像应围绕中心顺时针旋转 90 度。可以作为属于变换类别的参数传递给 JPEG 编码器。 |
| TransformRotate180 | `14` | 指定图像应围绕中心旋转 180 度。可以作为属于变换类别的参数传递给 JPEG 编码器。 |
| TransformRotate270 | `15` | 指定图像应围绕中心顺时针旋转 270 度。可以作为属于变换类别的参数传递给 JPEG 编码器。 |
| TransformFlipHorizontal | `16` | 指定图像应水平翻转（关于垂直轴）。可以作为属于变换类别的参数传递给 JPEG 编码器。 |
| TransformFlipVertical | `17` | 指定图像应垂直翻转（关于水平轴）。可以作为属于变换类别的参数传递给 JPEG 编码器。 |
| MultiFrame | `18` | 指定图像具有多个帧（页面）。可以作为属于保存标志类别的参数传递给 TIFF 编码器。 |
| LastFrame | `19` | 指定多帧图像中的最后一帧。可以作为属于保存标志类别的参数传递给 TIFF 编码器。 |
| Flush | `20` | 指定应关闭多帧文件或流。可以作为属于保存标志类别的参数传递给 TIFF 编码器。 |
| FrameDimensionTime | `21` | 在 GDI+ 1.0 版中未使用。 |
| FrameDimensionResolution | `22` | 在 GDI+ 1.0 版中未使用。 |
| FrameDimensionPage | `23` | 指定要向图像的页面尺寸添加帧。可以作为属于保存标志类别的参数传递给 TIFF 编码器。 |

### 另请参阅

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


