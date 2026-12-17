---
title: "الفئة Image"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "System.Drawing.Image class. فئة أساسية مجردة توفر وظائف لفئات Bitmap و Metafile المشتقة"
type: docs
weight: 570
url: /ar/net/system.drawing/image/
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
| [Flags](../../system.drawing/image/flags/) { get; } | يحصل على العدد الصحيح الذي يمثل تركيبة بتية من [`ImageFlags`](../../system.drawing.imaging/imageflags/) لهذا Image. |
| abstract [FrameDimensionsList](../../system.drawing/image/framedimensionslist/) { get; } | يحصل على مصفوفة من GUIDs التي تمثل أبعاد الإطارات داخل هذه الصورة. |
| abstract [Height](../../system.drawing/image/height/) { get; } | يحصل على الارتفاع، بوحدات البكسل، لهذا الـ Image. |
| [HorizontalResolution](../../system.drawing/image/horizontalresolution/) { get; } | يحصل على الدقة الأفقية، بوحدات البكسل لكل بوصة، لهذه Image. |
| abstract [Palette](../../system.drawing/image/palette/) { get; set; } | يحصل أو يضبط لوحة الألوان المستخدمة لهذه Image. |
| [PhysicalDimension](../../system.drawing/image/physicaldimension/) { get; } | يحصل على العرض والارتفاع لهذه الصورة. |
| abstract [PixelFormat](../../system.drawing/image/pixelformat/) { get; } | يحصل على تنسيق البكسل لهذه Image. |
| abstract [PropertyIdList](../../system.drawing/image/propertyidlist/) { get; } | يحصل على معرفات عناصر الخصائص المخزنة في هذه Image. |
| abstract [PropertyItems](../../system.drawing/image/propertyitems/) { get; } | يحصل على جميع عناصر الخصائص (قطع من البيانات الوصفية) المخزنة في هذه Image. |
| abstract [RawFormat](../../system.drawing/image/rawformat/) { get; } | يحصل على تنسيق الملف لهذه Image. |
| [Size](../../system.drawing/image/size/) { get; } | يحصل على العرض والارتفاع، بوحدات البكسل، لهذه الصورة. |
| [Tag](../../system.drawing/image/tag/) { get; set; } | يحصل أو يضبط كائنًا يوفر بيانات إضافية حول الصورة. |
| [VerticalResolution](../../system.drawing/image/verticalresolution/) { get; } | يحصل على الدقة العمودية، بوحدات البكسل لكل بوصة، لهذه Image. |
| abstract [Width](../../system.drawing/image/width/) { get; } | يحصل على العرض، بوحدات البكسل، لهذا الـ Image. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| static [FromFile](../../system.drawing/image/fromfile/)(string) | ينشئ صورة من الملف المحدد. |
| static [FromStream](../../system.drawing/image/fromstream/#fromstream)(Stream) | ينشئ صورة من تدفق البيانات المحدد. |
| static [FromStream](../../system.drawing/image/fromstream/#fromstream_1)(Stream, bool) | ينشئ صورة من تدفق البيانات المحدد، مع إمكانية استخدام معلومات إدارة الألوان المدمجة في ذلك التدفق. |
| [Clone](../../system.drawing/image/clone/)() | ينشئ نسخة مطابقة تمامًا من هذه Image. |
| virtual [Dispose](../../system.drawing/image/dispose/)() | يطلق جميع الموارد المستخدمة بواسطة هذه Image. |
| [GetBounds](../../system.drawing/image/getbounds/)(ref GraphicsUnit) | يحصل على حدود الصورة بالوحدة المحددة. |
| [GetFrameCount](../../system.drawing/image/getframecount/)(FrameDimension) | يعيد عدد الإطارات للبعد المحدد. |
| abstract [GetPropertyItem](../../system.drawing/image/getpropertyitem/)(int) | يحصل على عنصر الخاصية المحدد من هذه Image. |
| [GetThumbnailImage](../../system.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | يعيد صورة مصغرة لهذه Image. |
| abstract [RemovePropertyItem](../../system.drawing/image/removepropertyitem/)(int) | يزيل عنصر الخاصية المحدد من هذه Image. |
| abstract [RotateFlip](../../system.drawing/image/rotateflip/)(RotateFlipType) | هذه الطريقة تدور، تقلب، أو تدور وتقلب الصورة. |
| [Save](../../system.drawing/image/save/#save_2)(string) | يحفظ هذه Image إلى الملف أو الدفق المحدد. |
| [Save](../../system.drawing/image/save/#save_1)(Stream, ImageFormat) | يحفظ هذه الصورة إلى الدفق المحدد بالتنسيق المحدد. |
| [Save](../../system.drawing/image/save/#save_4)(string, ImageFormat) | يحفظ هذه الصورة إلى الملف المحدد بالتنسيق المحدد. |
| [Save](../../system.drawing/image/save/#save)(Stream, ImageCodecInfo, EncoderParameters) | يحفظ هذه الصورة إلى الدفق المحدد، باستخدام المشفر المحدد ومعلمات مشفر الصورة. |
| [Save](../../system.drawing/image/save/#save_3)(string, ImageCodecInfo, EncoderParameters) | يحفظ هذه الصورة إلى الملف المحدد، باستخدام المشفر المحدد ومعلمات مشفر الصورة. |
| [SaveAdd](../../system.drawing/image/saveadd/#saveadd_1)(EncoderParameters) | يضيف إطارًا إلى الملف أو الدفق المحدد في استدعاء سابق لأحد أساليب Image.Save(...). استخدم هذه الطريقة لحفظ الإطارات المحددة من صورة متعددة الإطارات إلى صورة متعددة الإطارات أخرى. |
| [SaveAdd](../../system.drawing/image/saveadd/#saveadd)(Image, EncoderParameters) | يضيف إطارًا إلى الملف أو الدفق المحدد في استدعاء سابق لأحد أساليب Image.Save(...). |
| [SelectActiveFrame](../../system.drawing/image/selectactiveframe/)(FrameDimension, int) | يختار الإطار المحدد حسب البُعد والفهرس. |
| abstract [SetPropertyItem](../../system.drawing/image/setpropertyitem/)(PropertyItem) | يخزن عنصر خاصية (قطعة من البيانات الوصفية) في هذه الصورة. |
| static [FromHbitmap](../../system.drawing/image/fromhbitmap/)(IntPtr) | ينشئ كائن Bitmap من مقبض إلى bitmap في GDI. |
| static [GetPixelFormatSize](../../system.drawing/image/getpixelformatsize/)(PixelFormat) | يعيد عمق اللون، بعدد البتات لكل بكسل، لتنسيق البكسل المحدد. |
| static [IsAlphaPixelFormat](../../system.drawing/image/isalphapixelformat/)(PixelFormat) | يعيد قيمة تشير إلى ما إذا كان تنسيق البكسل لهذا الـ Image يحتوي على معلومات ألفا. |

## الأعضاء الأخرى

| الاسم | الوصف |
| --- | --- |
| delegate [GetThumbnailImageAbort](../../system.drawing/image.getthumbnailimageabort) | يوفر طريقة رد نداء لتحديد متى يجب أن تلغي طريقة [`GetThumbnailImage`](./getthumbnailimage/) التنفيذ مبكرًا. |

### انظر أيضًا

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


