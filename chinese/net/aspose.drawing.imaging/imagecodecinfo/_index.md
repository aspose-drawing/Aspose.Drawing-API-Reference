---
title: "类 ImageCodecInfo"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.Imaging.ImageCodecInfo 类。ImageCodecInfo 类提供必要的存储成员和方法，以检索有关已安装图像编码器和解码器（称为编解码器）的所有相关信息。不可继承"
type: docs
weight: 720
url: /zh/net/aspose.drawing.imaging/imagecodecinfo/
---
## ImageCodecInfo class

ImageCodecInfo 类提供必要的存储成员和方法，以检索有关已安装图像编码器和解码器（称为编解码器）的所有相关信息。不可继承。

```csharp
public sealed class ImageCodecInfo
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [Clsid](../../aspose.drawing.imaging/imagecodecinfo/clsid/) { get; set; } | 获取或设置一个 Guid 结构，其中包含标识特定编解码器的 GUID。 |
| [CodecName](../../aspose.drawing.imaging/imagecodecinfo/codecname/) { get; set; } | 获取或设置一个包含编解码器名称的字符串。 |
| [FilenameExtension](../../aspose.drawing.imaging/imagecodecinfo/filenameextension/) { get; set; } | 获取或设置一个包含编解码器使用的文件扩展名的字符串。扩展名之间用分号分隔。 |
| [FormatDescription](../../aspose.drawing.imaging/imagecodecinfo/formatdescription/) { get; set; } | 获取或设置一个描述编解码器文件格式的字符串。 |
| [FormatID](../../aspose.drawing.imaging/imagecodecinfo/formatid/) { get; set; } | 获取或设置一个 Guid 结构，其中包含标识编解码器格式的 GUID。 |
| [MimeType](../../aspose.drawing.imaging/imagecodecinfo/mimetype/) { get; set; } | 获取或设置一个包含编解码器多用途互联网邮件扩展类型（MIME）的字符串。 |
| [SignatureMasks](../../aspose.drawing.imaging/imagecodecinfo/signaturemasks/) { get; set; } | 获取或设置一个可用作过滤器的二维字节数组。 |
| [SignaturePatterns](../../aspose.drawing.imaging/imagecodecinfo/signaturepatterns/) { get; set; } | 获取或设置一个表示编解码器签名的二维字节数组。 |
| [Version](../../aspose.drawing.imaging/imagecodecinfo/version/) { get; set; } | 获取或设置编解码器的版本号。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [GetImageDecoders](../../aspose.drawing.imaging/imagecodecinfo/getimagedecoders/)() | 返回一个 ImageCodecInfo 对象数组，其中包含关于 GDI+ 内置图像解码器的信息。 |
| static [GetImageEncoders](../../aspose.drawing.imaging/imagecodecinfo/getimageencoders/)() | 返回一个 ImageCodecInfo 对象数组，其中包含关于 GDI+ 内置图像编码器的信息。 |

### 另请参阅

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


