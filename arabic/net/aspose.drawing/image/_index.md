---
title: "الفئة Image"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "الفئة Aspose.Drawing.Image. فئة أساسية مجردة توفر وظائف لفئات Bitmap و Metafile المشتقة"
type: docs
weight: 550
url: /ar/net/aspose.drawing/image/
---
## Image class

فئة أساسية مجردة توفر وظائف لفئات Bitmap و Metafile المشتقة.

```csharp
public abstract class Image : IDisposable
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [Image](image/)() | ينشئ مثيلًا جديدًا للفئة `Image`. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | يحصل على العدد الصحيح الذي يمثل تركيبة بتية من [`ImageFlags`](../../aspose.drawing.imaging/imageflags/) لهذا الـ Image. |
| abstract [FrameDimensionsList](../../aspose.drawing/image/framedimensionslist/) { get; } | يحصل على مصفوفة من GUIDs التي تمثل أبعاد الإطارات داخل هذه الصورة. |
| abstract [Height](../../aspose.drawing/image/height/) { get; } | يحصل على الارتفاع، بوحدات البكسل، لهذا الـ Image. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | يحصل على الدقة الأفقية، بوحدات البكسل لكل بوصة، لهذه Image. |
| abstract [Palette](../../aspose.drawing/image/palette/) { get; set; } | يحصل أو يضبط لوحة الألوان المستخدمة لهذه Image. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | يحصل على العرض والارتفاع لهذه الصورة. |
| abstract [PixelFormat](../../aspose.drawing/image/pixelformat/) { get; } | يحصل على تنسيق البكسل لهذه Image. |
| abstract [PropertyIdList](../../aspose.drawing/image/propertyidlist/) { get; } | يحصل على معرفات عناصر الخصائص المخزنة في هذه Image. |
| abstract [PropertyItems](../../aspose.drawing/image/propertyitems/) { get; } | يحصل على جميع عناصر الخصائص (قطع من البيانات الوصفية) المخزنة في هذه Image. |
| abstract [RawFormat](../../aspose.drawing/image/rawformat/) { get; } | يحصل على تنسيق الملف لهذه Image. |
| [Size](../../aspose.drawing/image/size/) { get; } | يحصل على العرض والارتفاع، بوحدات البكسل، لهذه الصورة. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | يحصل أو يضبط كائنًا يوفر بيانات إضافية حول الصورة. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | يحصل على الدقة العمودية، بوحدات البكسل لكل بوصة، لهذه Image. |
| abstract [Width](../../aspose.drawing/image/width/) { get; } | يحصل على العرض، بوحدات البكسل، لهذا الـ Image. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| static [FromFile](../../aspose.drawing/image/fromfile/)(string) | ينشئ صورة من الملف المحدد. |
| static [FromStream](../../aspose.drawing/image/fromstream/#fromstream)(Stream) | ينشئ صورة من تدفق البيانات المحدد. |
| static [FromStream](../../aspose.drawing/image/fromstream/#fromstream_1)(Stream, bool) | ينشئ صورة من تدفق البيانات المحدد، مع إمكانية استخدام معلومات إدارة الألوان المدمجة في ذلك التدفق. |
| [Clone](../../aspose.drawing/image/clone/)() | ينشئ نسخة مطابقة تمامًا من هذه Image. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | يطلق جميع الموارد المستخدمة بواسطة هذه Image. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | يحصل على حدود الصورة بالوحدة المحددة. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | يعيد عدد الإطارات للبعد المحدد. |
| abstract [GetPropertyItem](../../aspose.drawing/image/getpropertyitem/)(int) | يحصل على عنصر الخاصية المحدد من هذه Image. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | يعيد صورة مصغرة لهذه Image. |
| abstract [RemovePropertyItem](../../aspose.drawing/image/removepropertyitem/)(int) | يزيل عنصر الخاصية المحدد من هذه Image. |
| abstract [RotateFlip](../../aspose.drawing/image/rotateflip/)(RotateFlipType) | هذه الطريقة تدور، تقلب، أو تدور وتقلب الصورة. |
| [Save](../../aspose.drawing/image/save/#save_2)(string) | يحفظ هذه Image إلى الملف أو الدفق المحدد. |
| [Save](../../aspose.drawing/image/save/#save_1)(Stream, ImageFormat) | يحفظ هذه الصورة إلى الدفق المحدد بالتنسيق المحدد. |
| [Save](../../aspose.drawing/image/save/#save_4)(string, ImageFormat) | يحفظ هذه الصورة إلى الملف المحدد بالتنسيق المحدد. |
| [Save](../../aspose.drawing/image/save/#save)(Stream, ImageCodecInfo, EncoderParameters) | يحفظ هذه الصورة إلى الدفق المحدد، باستخدام المشفر المحدد ومعلمات مشفر الصورة. |
| [Save](../../aspose.drawing/image/save/#save_3)(string, ImageCodecInfo, EncoderParameters) | يحفظ هذه الصورة إلى الملف المحدد، باستخدام المشفر المحدد ومعلمات مشفر الصورة. |
| [SaveAdd](../../aspose.drawing/image/saveadd/#saveadd_1)(EncoderParameters) | يضيف إطارًا إلى الملف أو الدفق المحدد في استدعاء سابق لأحد أساليب Image.Save(...). استخدم هذه الطريقة لحفظ الإطارات المحددة من صورة متعددة الإطارات إلى صورة متعددة الإطارات أخرى. |
| [SaveAdd](../../aspose.drawing/image/saveadd/#saveadd)(Image, EncoderParameters) | يضيف إطارًا إلى الملف أو الدفق المحدد في استدعاء سابق لأحد أساليب Image.Save(...). |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | يختار الإطار المحدد حسب البُعد والفهرس. |
| abstract [SetPropertyItem](../../aspose.drawing/image/setpropertyitem/)(PropertyItem) | يخزن عنصر خاصية (قطعة من البيانات الوصفية) في هذه الصورة. |
| static [FromHbitmap](../../aspose.drawing/image/fromhbitmap/)(IntPtr) | ينشئ كائن Bitmap من مقبض إلى bitmap في GDI. |
| static [GetPixelFormatSize](../../aspose.drawing/image/getpixelformatsize/)(PixelFormat) | يعيد عمق اللون، بعدد البتات لكل بكسل، لتنسيق البكسل المحدد. |
| static [IsAlphaPixelFormat](../../aspose.drawing/image/isalphapixelformat/)(PixelFormat) | يعيد قيمة تشير إلى ما إذا كان تنسيق البكسل لهذا الـ Image يحتوي على معلومات ألفا. |

## الأعضاء الأخرى

| الاسم | الوصف |
| --- | --- |
| delegate [GetThumbnailImageAbort](../../aspose.drawing/image.getthumbnailimageabort) | يوفر طريقة رد نداء لتحديد متى يجب أن تلغي طريقة [`GetThumbnailImage`](./getthumbnailimage/) التنفيذ مبكرًا. |

### انظر أيضًا

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


