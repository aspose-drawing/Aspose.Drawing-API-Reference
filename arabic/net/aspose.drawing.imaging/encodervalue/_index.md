---
title: "التعداد EncoderValue"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "التعداد Aspose.Drawing.Imaging.EncoderValue. يُستخدم لتحديد قيمة المعامل الممررة إلى مشفر صورة JPEG أو TIFF عند استخدام طرق EncoderParameters أو EncoderParameters."
type: docs
weight: 690
url: /ar/net/aspose.drawing.imaging/encodervalue/
---
## EncoderValue enumeration

يُستخدم لتحديد قيمة المعامل التي يتم تمريرها إلى مشفر صورة JPEG أو TIFF عند استخدام طرق EncoderParameters) أو EncoderParameters).

```csharp
public enum EncoderValue
```

### القيم

| الاسم | القيمة | الوصف |
| --- | --- | --- |
| ColorTypeCMYK | `0` | غير مستخدم في GDI+ الإصدار 1.0. |
| ColorTypeYCCK | `1` | غير مستخدم في GDI+ الإصدار 1.0. |
| CompressionLZW | `2` | يحدد مخطط ضغط LZW. يمكن تمريره إلى مشفر TIFF كمعامل ينتمي إلى فئة Compression. |
| CompressionCCITT3 | `3` | يحدد مخطط ضغط CCITT3. يمكن تمريره إلى مشفر TIFF كمعامل ينتمي إلى فئة compression. |
| CompressionCCITT4 | `4` | يحدد مخطط ضغط CCITT4. يمكن تمريره إلى مشفر TIFF كمعامل ينتمي إلى فئة compression. |
| CompressionRle | `5` | يحدد مخطط ضغط RLE. يمكن تمريره إلى مشفر TIFF كمعامل ينتمي إلى فئة compression. |
| CompressionNone | `6` | يحدد عدم وجود ضغط. يمكن تمريره إلى مشفر TIFF كمعامل ينتمي إلى فئة compression. |
| ScanMethodInterlaced | `7` | غير مستخدم في GDI+ الإصدار 1.0. |
| ScanMethodNonInterlaced | `8` | غير مستخدم في GDI+ الإصدار 1.0. |
| VersionGif87 | `9` | غير مستخدم في GDI+ الإصدار 1.0. |
| VersionGif89 | `10` | غير مستخدم في GDI+ الإصدار 1.0. |
| RenderProgressive | `11` | غير مستخدم في GDI+ الإصدار 1.0. |
| RenderNonProgressive | `12` | غير مستخدم في GDI+ الإصدار 1.0. |
| TransformRotate90 | `13` | يحدد أن الصورة يجب أن تُدوَّر باتجاه عقارب الساعة 90 درجة حول مركزها. يمكن تمريره إلى مشفر JPEG كمعامل ينتمي إلى فئة transformation. |
| TransformRotate180 | `14` | يحدد أن الصورة يجب أن تُدوَّر 180 درجة حول مركزها. يمكن تمريره إلى مشفر JPEG كمعامل ينتمي إلى فئة transformation. |
| TransformRotate270 | `15` | يحدد أن الصورة يجب أن تُدوَّر باتجاه عقارب الساعة 270 درجة حول مركزها. يمكن تمريره إلى مشفر JPEG كمعامل ينتمي إلى فئة transformation. |
| TransformFlipHorizontal | `16` | يحدد أن الصورة يجب أن تُقلب أفقيًا (حول المحور العمودي). يمكن تمريره إلى مشفر JPEG كمعامل ينتمي إلى فئة transformation. |
| TransformFlipVertical | `17` | يحدد أن الصورة يجب أن تُقلب عموديًا (حول المحور الأفقي). يمكن تمريره إلى مشفر JPEG كمعامل ينتمي إلى فئة transformation. |
| MultiFrame | `18` | يحدد أن الصورة تحتوي على أكثر من إطار (صفحة). يمكن تمريره إلى مشفر TIFF كمعامل ينتمي إلى فئة save flag. |
| LastFrame | `19` | يحدد الإطار الأخير في صورة متعددة الإطارات. يمكن تمريره إلى مشفر TIFF كمعامل ينتمي إلى فئة save flag. |
| Flush | `20` | يحدد أنه يجب إغلاق ملف أو تدفق متعدد الإطارات. يمكن تمريره إلى مشفر TIFF كمعامل ينتمي إلى فئة save flag. |
| FrameDimensionTime | `21` | غير مستخدم في GDI+ الإصدار 1.0. |
| FrameDimensionResolution | `22` | غير مستخدم في GDI+ الإصدار 1.0. |
| FrameDimensionPage | `23` | يحدد أنه يجب إضافة إطار إلى أبعاد الصفحة لصورة. يمكن تمريره إلى مشفر TIFF كمعامل ينتمي إلى فئة save flag. |

### انظر أيضًا

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


