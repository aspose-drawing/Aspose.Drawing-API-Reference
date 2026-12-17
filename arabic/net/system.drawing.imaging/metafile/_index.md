---
title: "الفئة Metafile"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "الفئة System.Drawing.Imaging.Metafile. تُعرّف ملف ميتا رسومي. يحتوي ملف الميتا على سجلات تصف تسلسلًا من عمليات الرسوم التي يمكن تسجيلها وإنشاؤها وتشغيلها وعرضها. هذه الفئة غير قابلة للوراثة"
type: docs
weight: 790
url: /ar/net/system.drawing.imaging/metafile/
---
## Metafile class

يعرّف ملف ميتافايل رسومي. يحتوي الميتافايل على سجلات تصف تسلسل عمليات الرسوم التي يمكن تسجيلها (إنشاؤها) وتشغيلها مرة أخرى (عرضها). هذه الفئة غير قابلة للوراثة.

```csharp
public sealed class Metafile : Image
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [Metafile](metafile/#constructor_2)(Stream) | ينشئ مثيلًا جديدًا من الفئة `Metafile` من تدفق البيانات المحدد. |
| [Metafile](metafile/#constructor_6)(string) | ينشئ مثيلًا جديدًا من الفئة `Metafile` من اسم الملف المحدد. |
| [Metafile](metafile/#constructor)(IntPtr, bool) | ينشئ مثيلًا جديدًا من الفئة `Metafile` من المقبض المحدد. |
| [Metafile](metafile/#constructor_1)(IntPtr, EmfType) | ينشئ مثيلًا جديدًا من الفئة `Metafile` من المقبض المحدد لسياق الجهاز وتعداد EmfType الذي يحدد تنسيق ملف الميتا. |
| [Metafile](metafile/#constructor_3)(Stream, IntPtr) | ينشئ مثيلًا جديدًا من الفئة `Metafile` من تدفق البيانات المحدد ومقبض Windows لسياق الجهاز. /&gt;. |
| [Metafile](metafile/#constructor_7)(string, IntPtr) | ينشئ مثيلًا جديدًا من الفئة `Metafile` من اسم الملف المحدد. |
| [Metafile](metafile/#constructor_4)(Stream, IntPtr, EmfType) | ينشئ مثيلًا جديدًا من الفئة `Metafile` من تدفق البيانات المحدد، ومقبض Windows لسياق الجهاز، وتعداد EmfType الذي يحدد تنسيق ملف الميتا. |
| [Metafile](metafile/#constructor_5)(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) | ينشئ مثيلًا جديدًا من الفئة `Metafile` من تدفق البيانات المحدد، ومقبض Windows لسياق الجهاز، وتعداد EmfType الذي يحدد تنسيق ملف الميتا. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Flags](../../system.drawing/image/flags/) { get; } | يحصل على العدد الصحيح الذي يمثل تركيبة بتية من [`ImageFlags`](../imageflags/) لهذه الصورة. |
| override [FrameDimensionsList](../../system.drawing.imaging/metafile/framedimensionslist/) { get; } | يحصل على مصفوفة من GUIDs التي تمثل أبعاد الإطارات داخل هذه الصورة. |
| override [Height](../../system.drawing.imaging/metafile/height/) { get; } | يحصل على الارتفاع، بوحدات البكسل، لهذا Metafile. |
| [HorizontalResolution](../../system.drawing/image/horizontalresolution/) { get; } | يحصل على الدقة الأفقية، بوحدات البكسل لكل بوصة، لهذه Image. |
| override [Palette](../../system.drawing.imaging/metafile/palette/) { get; set; } | يحصل أو يضبط لوحة الألوان المستخدمة لهذه Image. |
| [PhysicalDimension](../../system.drawing/image/physicaldimension/) { get; } | يحصل على العرض والارتفاع لهذه الصورة. |
| override [PixelFormat](../../system.drawing.imaging/metafile/pixelformat/) { get; } | يحصل على تنسيق البكسل لهذه Image. |
| override [PropertyIdList](../../system.drawing.imaging/metafile/propertyidlist/) { get; } | يحصل على معرفات عناصر الخصائص المخزنة في هذه Image. |
| override [PropertyItems](../../system.drawing.imaging/metafile/propertyitems/) { get; } | يحصل على جميع عناصر الخصائص (قطع من البيانات الوصفية) المخزنة في هذه Image. |
| override [RawFormat](../../system.drawing.imaging/metafile/rawformat/) { get; } | يحصل على تنسيق الملف لهذه Image. |
| [Size](../../system.drawing/image/size/) { get; } | يحصل على العرض والارتفاع، بوحدات البكسل، لهذه الصورة. |
| [Tag](../../system.drawing/image/tag/) { get; set; } | يحصل أو يضبط كائنًا يوفر بيانات إضافية حول الصورة. |
| [VerticalResolution](../../system.drawing/image/verticalresolution/) { get; } | يحصل على الدقة العمودية، بوحدات البكسل لكل بوصة، لهذه Image. |
| override [Width](../../system.drawing.imaging/metafile/width/) { get; } | يحصل على العرض، بوحدات البكسل، لهذا Metafile. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [Clone](../../system.drawing/image/clone/)() | ينشئ نسخة مطابقة تمامًا من هذه Image. |
| virtual [Dispose](../../system.drawing/image/dispose/)() | يطلق جميع الموارد المستخدمة بواسطة هذه Image. |
| [GetBounds](../../system.drawing/image/getbounds/)(ref GraphicsUnit) | يحصل على حدود الصورة بالوحدة المحددة. |
| [GetFrameCount](../../system.drawing/image/getframecount/)(FrameDimension) | يعيد عدد الإطارات للبعد المحدد. |
| [GetHenhmetafile](../../system.drawing.imaging/metafile/gethenhmetafile/)() | يعيد مقبض Windows إلى Metafile محسّن. |
| [GetMetafileHeader](../../system.drawing.imaging/metafile/getmetafileheader/)() | يعيد MetafileHeader المرتبط بهذا Metafile. |
| override [GetPropertyItem](../../system.drawing.imaging/metafile/getpropertyitem/)(int) | يحصل على عنصر الخاصية المحدد من هذه Image. |
| [GetThumbnailImage](../../system.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | يعيد صورة مصغرة لهذه Image. |
| [PlayRecord](../../system.drawing.imaging/metafile/playrecord/)(EmfPlusRecordType, int, int, byte[]) | يشغل سجل Metafile فردي. |
| override [RemovePropertyItem](../../system.drawing.imaging/metafile/removepropertyitem/)(int) | يزيل عنصر الخاصية المحدد من هذه Image. |
| override [RotateFlip](../../system.drawing.imaging/metafile/rotateflip/)(RotateFlipType) | هذه الطريقة تدور، تقلب، أو تدور وتقلب الصورة. |
| [Save](../../system.drawing/image/save/)(string) | يحفظ هذه Image إلى الملف أو الدفق المحدد. |
| [Save](../../system.drawing/image/save/)(Stream, ImageFormat) | يحفظ هذه الصورة إلى الدفق المحدد بالتنسيق المحدد. |
| [Save](../../system.drawing/image/save/)(string, ImageFormat) | يحفظ هذه الصورة إلى الملف المحدد بالتنسيق المحدد. |
| [Save](../../system.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | يحفظ هذه الصورة إلى الدفق المحدد، باستخدام المشفر المحدد ومعلمات مشفر الصورة. |
| [Save](../../system.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | يحفظ هذه الصورة إلى الملف المحدد، باستخدام المشفر المحدد ومعلمات مشفر الصورة. |
| [SaveAdd](../../system.drawing/image/saveadd/)(EncoderParameters) | يضيف إطارًا إلى الملف أو الدفق المحدد في استدعاء سابق لأحد أساليب Image.Save(...). استخدم هذه الطريقة لحفظ الإطارات المحددة من صورة متعددة الإطارات إلى صورة متعددة الإطارات أخرى. |
| [SaveAdd](../../system.drawing/image/saveadd/)(Image, EncoderParameters) | يضيف إطارًا إلى الملف أو الدفق المحدد في استدعاء سابق لأحد أساليب Image.Save(...). |
| [SelectActiveFrame](../../system.drawing/image/selectactiveframe/)(FrameDimension, int) | يختار الإطار المحدد حسب البُعد والفهرس. |
| override [SetPropertyItem](../../system.drawing.imaging/metafile/setpropertyitem/)(PropertyItem) | يخزن عنصر خاصية (قطعة من البيانات الوصفية) في هذه الصورة. |
| static [GetMetafileHeader](../../system.drawing.imaging/metafile/getmetafileheader/#getmetafileheader)(Stream) | يعيد MetafileHeader المرتبط بالملف التعريفي المحدد. |
| static [GetMetafileHeader](../../system.drawing.imaging/metafile/getmetafileheader/#getmetafileheader_1)(string) | يعيد MetafileHeader المرتبط بالملف التعريفي المحدد. |

### انظر أيضًا

* class [Image](../../system.drawing/image/)
* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


