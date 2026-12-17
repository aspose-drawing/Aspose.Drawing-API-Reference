---
title: "类 ImageCodecInfo"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "System.Drawing.Imaging.ImageCodecInfo 类。ImageCodecInfo 类提供必要的存储成员和方法，以检索有关已安装的图像编码器和解码器（称为编解码器）的所有相关信息。不可继承"
type: docs
weight: 740
url: /zh/net/system.drawing.imaging/imagecodecinfo/
---
## ImageCodecInfo class

ImageCodecInfo 类提供必要的存储成员和方法，以检索有关已安装图像编码器和解码器（称为编解码器）的所有相关信息。不可继承。

```csharp
public sealed class ImageCodecInfo
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [Clsid](../../system.drawing.imaging/imagecodecinfo/clsid/) { get; set; } | 获取或设置一个 Guid 结构，其中包含标识特定编解码器的 GUID。 |
| [CodecName](../../system.drawing.imaging/imagecodecinfo/codecname/) { get; set; } | 获取或设置一个包含编解码器名称的字符串。 |
| [FilenameExtension](../../system.drawing.imaging/imagecodecinfo/filenameextension/) { get; set; } | 获取或设置一个包含编解码器使用的文件扩展名的字符串。扩展名之间用分号分隔。 |
| [FormatDescription](../../system.drawing.imaging/imagecodecinfo/formatdescription/) { get; set; } | 获取或设置一个描述编解码器文件格式的字符串。 |
| [FormatID](../../system.drawing.imaging/imagecodecinfo/formatid/) { get; set; } | 获取或设置一个 Guid 结构，其中包含标识编解码器格式的 GUID。 |
| [MimeType](../../system.drawing.imaging/imagecodecinfo/mimetype/) { get; set; } | 获取或设置一个包含编解码器多用途互联网邮件扩展类型（MIME）的字符串。 |
| [SignatureMasks](../../system.drawing.imaging/imagecodecinfo/signaturemasks/) { get; set; } | 获取或设置一个可用作过滤器的二维字节数组。 |
| [SignaturePatterns](../../system.drawing.imaging/imagecodecinfo/signaturepatterns/) { get; set; } | 获取或设置一个表示编解码器签名的二维字节数组。 |
| [Version](../../system.drawing.imaging/imagecodecinfo/version/) { get; set; } | 获取或设置编解码器的版本号。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [GetImageDecoders](../../system.drawing.imaging/imagecodecinfo/getimagedecoders/)() | 返回一个 ImageCodecInfo 对象数组，其中包含关于 GDI+ 内置图像解码器的信息。 |
| static [GetImageEncoders](../../system.drawing.imaging/imagecodecinfo/getimageencoders/)() | 返回一个 ImageCodecInfo 对象数组，其中包含关于 GDI+ 内置图像编码器的信息。 |

### 另请参阅

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


