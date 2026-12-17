---
title: "الفئة Bitmap"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "فئة System.Drawing.Bitmap. تُغلف صورة نقطية تتكوّن من بيانات البكسل لصورة رسومية وخصائصها. الـ Bitmap هو كائن يُستخدم للعمل مع الصور المعرفة ببيانات البكسل"
type: docs
weight: 40
url: /ar/net/system.drawing/bitmap/
---
## Bitmap class

تغلف صورة نقطية، تتكون من بيانات البكسل لصورة رسومية وخصائصها. الـ `Bitmap` هو كائن يُستخدم للعمل مع الصور المعرفة ببيانات البكسل.

```csharp
public class Bitmap : Image
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [Bitmap](bitmap/#constructor_3)(Image) | ينشئ نسخة جديدة من الفئة `Bitmap` من الصورة الموجودة المحددة. |
| [Bitmap](bitmap/#constructor_6)(Stream) | ينشئ نسخة جديدة من الفئة `Bitmap` من تدفق البيانات المحدد. |
| [Bitmap](bitmap/#constructor_8)(string) | ينشئ نسخة جديدة من الفئة `Bitmap` من الملف المحدد. |
| [Bitmap](bitmap/#constructor_5)(Image, Size) | ينشئ نسخة جديدة من الفئة `Bitmap` من الصورة الموجودة المحددة، مع تعديل الحجم إلى الحجم المحدد. |
| [Bitmap](bitmap/#constructor)(int, int) | ينشئ نسخة جديدة من الفئة `Bitmap` بالحجم المحدد. |
| [Bitmap](bitmap/#constructor_7)(Stream, bool) | ينشئ نسخة جديدة من الفئة `Bitmap` من تدفق البيانات المحدد. |
| [Bitmap](bitmap/#constructor_9)(string, bool) | ينشئ نسخة جديدة من الفئة `Bitmap` من الملف المحدد. |
| [Bitmap](bitmap/#constructor_4)(Image, int, int) | ينشئ نسخة جديدة من الفئة `Bitmap` من الصورة الموجودة المحددة، مع تعديل الحجم إلى الحجم المحدد. |
| [Bitmap](bitmap/#constructor_2)(int, int, PixelFormat) | ينشئ نسخة جديدة من الفئة `Bitmap` بالحجم المحدد والتنسيق المحدد. |
| [Bitmap](bitmap/#constructor_1)(int, int, int, PixelFormat, int[]) | ينشئ نسخة جديدة من الفئة `Bitmap` بالحجم المحدد وبيانات البكسل. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Flags](../../system.drawing/image/flags/) { get; } | يحصل على العدد الصحيح الذي يمثل تركيبة بتية من [`ImageFlags`](../../system.drawing.imaging/imageflags/) لهذا Image. |
| override [FrameDimensionsList](../../system.drawing/bitmap/framedimensionslist/) { get; } | يحصل على مصفوفة من GUIDs التي تمثل أبعاد الإطارات داخل هذه الصورة. |
| override [Height](../../system.drawing/bitmap/height/) { get; } | يحصل على ارتفاع هذا الـ Bitmap بالبكسل. |
| [HorizontalResolution](../../system.drawing/image/horizontalresolution/) { get; } | يحصل على الدقة الأفقية، بوحدات البكسل لكل بوصة، لهذه Image. |
| override [Palette](../../system.drawing/bitmap/palette/) { get; set; } | يحصل أو يضبط لوحة الألوان المستخدمة لهذه Image. |
| [PhysicalDimension](../../system.drawing/image/physicaldimension/) { get; } | يحصل على العرض والارتفاع لهذه الصورة. |
| override [PixelFormat](../../system.drawing/bitmap/pixelformat/) { get; } | يحصل على تنسيق البكسل لهذه Image. |
| override [PropertyIdList](../../system.drawing/bitmap/propertyidlist/) { get; } | يحصل على معرفات عناصر الخصائص المخزنة في هذه Image. |
| override [PropertyItems](../../system.drawing/bitmap/propertyitems/) { get; } | يحصل على جميع عناصر الخصائص (قطع من البيانات الوصفية) المخزنة في هذه Image. |
| override [RawFormat](../../system.drawing/bitmap/rawformat/) { get; } | يحصل على تنسيق الملف لهذه Image. |
| [Size](../../system.drawing/image/size/) { get; } | يحصل على العرض والارتفاع، بوحدات البكسل، لهذه الصورة. |
| [Tag](../../system.drawing/image/tag/) { get; set; } | يحصل أو يضبط كائنًا يوفر بيانات إضافية حول الصورة. |
| [VerticalResolution](../../system.drawing/image/verticalresolution/) { get; } | يحصل على الدقة العمودية، بوحدات البكسل لكل بوصة، لهذه Image. |
| override [Width](../../system.drawing/bitmap/width/) { get; } | يحصل على عرض هذا الـ Bitmap بالبكسل. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [Clone](../../system.drawing/image/clone/)() | ينشئ نسخة مطابقة تمامًا من هذه Image. |
| [Clone](../../system.drawing/bitmap/clone/#clone)(Rectangle, PixelFormat) | ينشئ نسخة من الجزء من هذا الـ Bitmap المحدد بواسطة هيكل Rectangle ومع تعداد PixelFormat المحدد. |
| [Clone](../../system.drawing/bitmap/clone/#clone_1)(RectangleF, PixelFormat) | ينشئ نسخة من الجزء من هذا الـ Bitmap المحدد بتعداد PixelFormat المحدد. |
| virtual [Dispose](../../system.drawing/image/dispose/)() | يطلق جميع الموارد المستخدمة بواسطة هذه Image. |
| [GetBounds](../../system.drawing/image/getbounds/)(ref GraphicsUnit) | يحصل على حدود الصورة بالوحدة المحددة. |
| [GetFrameCount](../../system.drawing/image/getframecount/)(FrameDimension) | يعيد عدد الإطارات للبعد المحدد. |
| [GetPixel](../../system.drawing/bitmap/getpixel/)(int, int) | يحصل على لون البكسل المحدد في هذا الـ Bitmap. |
| override [GetPropertyItem](../../system.drawing/bitmap/getpropertyitem/)(int) | يحصل على عنصر الخاصية المحدد من هذه Image. |
| [GetThumbnailImage](../../system.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | يعيد صورة مصغرة لهذه Image. |
| [LockBits](../../system.drawing/bitmap/lockbits/)(Rectangle, ImageLockMode, PixelFormat) | يقفل الـ Bitmap في ذاكرة النظام. |
| [MakeTransparent](../../system.drawing/bitmap/maketransparent/#maketransparent)() | يجعل اللون المحدد شفافًا لهذا الـ Bitmap. |
| [MakeTransparent](../../system.drawing/bitmap/maketransparent/#maketransparent_1)(Color) | يجعل اللون المحدد شفافًا لهذا الـ Bitmap. |
| [ReadArgb32Pixels](../../system.drawing/bitmap/readargb32pixels/)(int[]) | يقرأ بكسلات الـ bitmap بتنسيق ARGB32 إلى المصفوفة المعطاة. |
| override [RemovePropertyItem](../../system.drawing/bitmap/removepropertyitem/)(int) | يزيل عنصر الخاصية المحدد من هذه Image. |
| override [RotateFlip](../../system.drawing/bitmap/rotateflip/)(RotateFlipType) | هذه الطريقة تدور، تقلب، أو تدور وتقلب الصورة. |
| [Save](../../system.drawing/image/save/)(string) | يحفظ هذه Image إلى الملف أو الدفق المحدد. |
| [Save](../../system.drawing/image/save/)(Stream, ImageFormat) | يحفظ هذه الصورة إلى الدفق المحدد بالتنسيق المحدد. |
| [Save](../../system.drawing/image/save/)(string, ImageFormat) | يحفظ هذه الصورة إلى الملف المحدد بالتنسيق المحدد. |
| [Save](../../system.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | يحفظ هذه الصورة إلى الدفق المحدد، باستخدام المشفر المحدد ومعلمات مشفر الصورة. |
| [Save](../../system.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | يحفظ هذه الصورة إلى الملف المحدد، باستخدام المشفر المحدد ومعلمات مشفر الصورة. |
| [SaveAdd](../../system.drawing/image/saveadd/)(EncoderParameters) | يضيف إطارًا إلى الملف أو الدفق المحدد في استدعاء سابق لأحد أساليب Image.Save(...). استخدم هذه الطريقة لحفظ الإطارات المحددة من صورة متعددة الإطارات إلى صورة متعددة الإطارات أخرى. |
| [SaveAdd](../../system.drawing/image/saveadd/)(Image, EncoderParameters) | يضيف إطارًا إلى الملف أو الدفق المحدد في استدعاء سابق لأحد أساليب Image.Save(...). |
| [SelectActiveFrame](../../system.drawing/image/selectactiveframe/)(FrameDimension, int) | يختار الإطار المحدد حسب البُعد والفهرس. |
| [SetPixel](../../system.drawing/bitmap/setpixel/)(int, int, Color) | يضبط لون البكسل المحدد في هذا الـ Bitmap. |
| override [SetPropertyItem](../../system.drawing/bitmap/setpropertyitem/)(PropertyItem) | يخزن عنصر خاصية (قطعة من البيانات الوصفية) في هذه الصورة. |
| [SetResolution](../../system.drawing/bitmap/setresolution/)(float, float) | يضبط الدقة لهذه Bitmap. |
| [UnlockBits](../../system.drawing/bitmap/unlockbits/)(BitmapData) | يفك قفل هذه Bitmap من ذاكرة النظام. |
| [WriteArgb32Pixels](../../system.drawing/bitmap/writeargb32pixels/)(int[]) | يكتب البكسلات إلى الـ bitmap. |

### انظر أيضًا

* class [Image](../image/)
* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


