---
title: "الفئة Bitmap"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "الفئة Aspose.Drawing.Bitmap. تغلف صورة نقطية تتكون من بيانات البكسل لصورة رسومية وخصائصها. الـ Bitmap هو كائن يُستخدم للعمل مع الصور المعرفة ببيانات البكسل."
type: docs
weight: 10
url: /ar/net/aspose.drawing/bitmap/
---
## Bitmap class

تغلف صورة نقطية، تتكون من بيانات البكسل لصورة رسومية وخصائصها. الـ `Bitmap` هو كائن يُستخدم للعمل مع الصور المعرفة ببيانات البكسل.

```csharp
public class Bitmap : Image
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [Bitmap](bitmap/#constructor)(Image) | ينشئ نسخة جديدة من الفئة `Bitmap` من الصورة الموجودة المحددة. |
| [Bitmap](bitmap/#constructor_6)(Stream) | ينشئ نسخة جديدة من الفئة `Bitmap` من تدفق البيانات المحدد. |
| [Bitmap](bitmap/#constructor_8)(string) | ينشئ نسخة جديدة من الفئة `Bitmap` من الملف المحدد. |
| [Bitmap](bitmap/#constructor_1)(Image, Size) | ينشئ نسخة جديدة من الفئة `Bitmap` من الصورة الموجودة المحددة، مع تعديل الحجم إلى الحجم المحدد. |
| [Bitmap](bitmap/#constructor_3)(int, int) | ينشئ نسخة جديدة من الفئة `Bitmap` بالحجم المحدد. |
| [Bitmap](bitmap/#constructor_7)(Stream, bool) | ينشئ نسخة جديدة من الفئة `Bitmap` من تدفق البيانات المحدد. |
| [Bitmap](bitmap/#constructor_9)(string, bool) | ينشئ نسخة جديدة من الفئة `Bitmap` من الملف المحدد. |
| [Bitmap](bitmap/#constructor_2)(Image, int, int) | ينشئ نسخة جديدة من الفئة `Bitmap` من الصورة الموجودة المحددة، مع تعديل الحجم إلى الحجم المحدد. |
| [Bitmap](bitmap/#constructor_4)(int, int, PixelFormat) | ينشئ نسخة جديدة من الفئة `Bitmap` بالحجم المحدد والتنسيق المحدد. |
| [Bitmap](bitmap/#constructor_5)(int, int, int, PixelFormat, int[]) | ينشئ نسخة جديدة من الفئة `Bitmap` بالحجم المحدد وبيانات البكسل. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | يحصل على العدد الصحيح الذي يمثل تركيبة بتية من [`ImageFlags`](../../aspose.drawing.imaging/imageflags/) لهذا الـ Image. |
| override [FrameDimensionsList](../../aspose.drawing/bitmap/framedimensionslist/) { get; } | يحصل على مصفوفة من GUIDs التي تمثل أبعاد الإطارات داخل هذه الصورة. |
| override [Height](../../aspose.drawing/bitmap/height/) { get; } | يحصل على ارتفاع هذا الـ Bitmap بالبكسل. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | يحصل على الدقة الأفقية، بوحدات البكسل لكل بوصة، لهذه Image. |
| override [Palette](../../aspose.drawing/bitmap/palette/) { get; set; } | يحصل أو يضبط لوحة الألوان المستخدمة لهذه Image. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | يحصل على العرض والارتفاع لهذه الصورة. |
| override [PixelFormat](../../aspose.drawing/bitmap/pixelformat/) { get; } | يحصل على تنسيق البكسل لهذه Image. |
| override [PropertyIdList](../../aspose.drawing/bitmap/propertyidlist/) { get; } | يحصل على معرفات عناصر الخصائص المخزنة في هذه Image. |
| override [PropertyItems](../../aspose.drawing/bitmap/propertyitems/) { get; } | يحصل على جميع عناصر الخصائص (قطع من البيانات الوصفية) المخزنة في هذه Image. |
| override [RawFormat](../../aspose.drawing/bitmap/rawformat/) { get; } | يحصل على تنسيق الملف لهذه Image. |
| [Size](../../aspose.drawing/image/size/) { get; } | يحصل على العرض والارتفاع، بوحدات البكسل، لهذه الصورة. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | يحصل أو يضبط كائنًا يوفر بيانات إضافية حول الصورة. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | يحصل على الدقة العمودية، بوحدات البكسل لكل بوصة، لهذه Image. |
| override [Width](../../aspose.drawing/bitmap/width/) { get; } | يحصل على عرض هذا الـ Bitmap بالبكسل. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [Clone](../../aspose.drawing/image/clone/)() | ينشئ نسخة مطابقة تمامًا من هذه Image. |
| [Clone](../../aspose.drawing/bitmap/clone/#clone)(Rectangle, PixelFormat) | ينشئ نسخة من الجزء من هذا الـ Bitmap المحدد بواسطة هيكل Rectangle ومع تعداد PixelFormat المحدد. |
| [Clone](../../aspose.drawing/bitmap/clone/#clone_1)(RectangleF, PixelFormat) | ينشئ نسخة من الجزء من هذا الـ Bitmap المحدد بتعداد PixelFormat المحدد. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | يطلق جميع الموارد المستخدمة بواسطة هذه Image. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | يحصل على حدود الصورة بالوحدة المحددة. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | يعيد عدد الإطارات للبعد المحدد. |
| [GetPixel](../../aspose.drawing/bitmap/getpixel/)(int, int) | يحصل على لون البكسل المحدد في هذا الـ Bitmap. |
| override [GetPropertyItem](../../aspose.drawing/bitmap/getpropertyitem/)(int) | يحصل على عنصر الخاصية المحدد من هذه Image. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | يعيد صورة مصغرة لهذه Image. |
| [LockBits](../../aspose.drawing/bitmap/lockbits/)(Rectangle, ImageLockMode, PixelFormat) | يقفل الـ Bitmap في ذاكرة النظام. |
| [MakeTransparent](../../aspose.drawing/bitmap/maketransparent/#maketransparent)() | يجعل اللون المحدد شفافًا لهذا الـ Bitmap. |
| [MakeTransparent](../../aspose.drawing/bitmap/maketransparent/#maketransparent_1)(Color) | يجعل اللون المحدد شفافًا لهذا الـ Bitmap. |
| [ReadArgb32Pixels](../../aspose.drawing/bitmap/readargb32pixels/)(int[]) | يقرأ بكسلات الـ bitmap بتنسيق ARGB32 إلى المصفوفة المعطاة. |
| override [RemovePropertyItem](../../aspose.drawing/bitmap/removepropertyitem/)(int) | يزيل عنصر الخاصية المحدد من هذه Image. |
| override [RotateFlip](../../aspose.drawing/bitmap/rotateflip/)(RotateFlipType) | هذه الطريقة تدور، تقلب، أو تدور وتقلب الصورة. |
| [Save](../../aspose.drawing/image/save/)(string) | يحفظ هذه Image إلى الملف أو الدفق المحدد. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageFormat) | يحفظ هذه الصورة إلى الدفق المحدد بالتنسيق المحدد. |
| [Save](../../aspose.drawing/image/save/)(string, ImageFormat) | يحفظ هذه الصورة إلى الملف المحدد بالتنسيق المحدد. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | يحفظ هذه الصورة إلى الدفق المحدد، باستخدام المشفر المحدد ومعلمات مشفر الصورة. |
| [Save](../../aspose.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | يحفظ هذه الصورة إلى الملف المحدد، باستخدام المشفر المحدد ومعلمات مشفر الصورة. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(EncoderParameters) | يضيف إطارًا إلى الملف أو الدفق المحدد في استدعاء سابق لأحد أساليب Image.Save(...). استخدم هذه الطريقة لحفظ الإطارات المحددة من صورة متعددة الإطارات إلى صورة متعددة الإطارات أخرى. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(Image, EncoderParameters) | يضيف إطارًا إلى الملف أو الدفق المحدد في استدعاء سابق لأحد أساليب Image.Save(...). |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | يختار الإطار المحدد حسب البُعد والفهرس. |
| [SetPixel](../../aspose.drawing/bitmap/setpixel/)(int, int, Color) | يضبط لون البكسل المحدد في هذا الـ Bitmap. |
| override [SetPropertyItem](../../aspose.drawing/bitmap/setpropertyitem/)(PropertyItem) | يخزن عنصر خاصية (قطعة من البيانات الوصفية) في هذه الصورة. |
| [SetResolution](../../aspose.drawing/bitmap/setresolution/)(float, float) | يضبط الدقة لهذه Bitmap. |
| [UnlockBits](../../aspose.drawing/bitmap/unlockbits/)(BitmapData) | يفك قفل هذه Bitmap من ذاكرة النظام. |
| [WriteArgb32Pixels](../../aspose.drawing/bitmap/writeargb32pixels/)(int[]) | يكتب البكسلات إلى الـ bitmap. |

### انظر أيضًا

* class [Image](../image/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


