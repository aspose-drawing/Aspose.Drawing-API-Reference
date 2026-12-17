---
title: "الفئة ImageCodecInfo"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "Aspose.Drawing.Imaging.ImageCodecInfo class. توفر فئة ImageCodecInfo الأعضاء التخزينية اللازمة والطرق لاسترجاع جميع المعلومات ذات الصلة حول مشفرات ومفككات الصور المثبتة المسماة codecs. غير قابلة للوراثة"
type: docs
weight: 720
url: /ar/net/aspose.drawing.imaging/imagecodecinfo/
---
## ImageCodecInfo class

توفر فئة ImageCodecInfo الأعضاء التخزينية الضرورية والطرق لاسترجاع جميع المعلومات ذات الصلة حول مشفّرات ومفكّكات الصور المثبتة (المعروفة باسم codecs). غير قابل للوراثة.

```csharp
public sealed class ImageCodecInfo
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Clsid](../../aspose.drawing.imaging/imagecodecinfo/clsid/) { get; set; } | يحصل أو يعيّن بنية Guid التي تحتوي على GUID يحدد codec معين. |
| [CodecName](../../aspose.drawing.imaging/imagecodecinfo/codecname/) { get; set; } | يحصل أو يعيّن سلسلة تحتوي على اسم الـ codec. |
| [FilenameExtension](../../aspose.drawing.imaging/imagecodecinfo/filenameextension/) { get; set; } | يحصل أو يعيّن سلسلة تحتوي على امتداد(ات) اسم الملف المستخدمة في الـ codec. يتم فصل الامتدادات بفواصل منقوطة. |
| [FormatDescription](../../aspose.drawing.imaging/imagecodecinfo/formatdescription/) { get; set; } | يحصل أو يعيّن سلسلة تصف تنسيق ملف الـ codec. |
| [FormatID](../../aspose.drawing.imaging/imagecodecinfo/formatid/) { get; set; } | يحصل أو يعيّن بنية Guid التي تحتوي على GUID يحدد تنسيق الـ codec. |
| [MimeType](../../aspose.drawing.imaging/imagecodecinfo/mimetype/) { get; set; } | يحصل أو يعيّن سلسلة تحتوي على نوع Multipurpose Internet Mail Extensions (MIME) للـ codec. |
| [SignatureMasks](../../aspose.drawing.imaging/imagecodecinfo/signaturemasks/) { get; set; } | يحصل أو يعيّن مصفوفة ثنائية الأبعاد من البايتات يمكن استخدامها كمرشح. |
| [SignaturePatterns](../../aspose.drawing.imaging/imagecodecinfo/signaturepatterns/) { get; set; } | يحصل أو يعيّن مصفوفة ثنائية الأبعاد من البايتات تمثل توقيع الـ codec. |
| [Version](../../aspose.drawing.imaging/imagecodecinfo/version/) { get; set; } | يحصل أو يعيّن رقم إصدار الـ codec. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| static [GetImageDecoders](../../aspose.drawing.imaging/imagecodecinfo/getimagedecoders/)() | يرجع مصفوفة من كائنات ImageCodecInfo التي تحتوي على معلومات حول مفككات الصور المدمجة في GDI+. |
| static [GetImageEncoders](../../aspose.drawing.imaging/imagecodecinfo/getimageencoders/)() | يرجع مصفوفة من كائنات ImageCodecInfo التي تحتوي على معلومات حول مشفرات الصور المدمجة في GDI+. |

### انظر أيضًا

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


