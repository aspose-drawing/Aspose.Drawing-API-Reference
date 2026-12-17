---
title: "الفئة Icon"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "الفئة System.Drawing.Icon. تمثل أيقونة Windows وهي صورة bitmap صغيرة تُستخدم لتمثيل كائن. يمكن اعتبار الأيقونات كصور bitmap شفافة رغم أن حجمها يحدده النظام"
type: docs
weight: 560
url: /ar/net/system.drawing/icon/
---
## Icon class

تمثل أيقونة Windows، وهي صورة نقطية صغيرة تُستخدم لتمثيل كائن. يمكن اعتبار الأيقونات كصور نقطية شفافة، رغم أن حجمها يُحدده النظام.

```csharp
public sealed class Icon : ICloneable, IDisposable, ISerializable
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [Icon](icon/#constructor_2)(Stream) | يُنشئ مثلاً جديداً من الفئة `Icon` من تدفق البيانات المحدد. |
| [Icon](icon/#constructor_5)(string) | يُنشئ مثلاً جديداً من الفئة `Icon` من اسم الملف المحدد. |
| [Icon](icon/#constructor_1)(Icon, Size) | يُنشئ مثلاً جديداً من الفئة `Icon` ويحاول العثور على نسخة من الأيقونة تتطابق مع الحجم المطلوب. |
| [Icon](icon/#constructor_4)(Stream, Size) | يُنشئ مثلاً جديداً من الفئة `Icon` بالحجم المحدد من التدفق المحدد. |
| [Icon](icon/#constructor_7)(string, Size) | يُنشئ مثلاً جديداً من الفئة `Icon` بالحجم المحدد من الملف المحدد. |
| [Icon](icon/#constructor_8)(Type, string) | يُنشئ مثلاً جديداً من الفئة `Icon` من مورد في التجميع المحدد. |
| [Icon](icon/#constructor)(Icon, int, int) | يُنشئ مثلاً جديداً من الفئة `Icon` ويحاول العثور على نسخة من الأيقونة تتطابق مع الحجم المطلوب.. |
| [Icon](icon/#constructor_3)(Stream, int, int) | يُنشئ مثلاً جديداً من الفئة `Icon` من تدفق البيانات المحدد وبالعرض والارتفاع المحددين. |
| [Icon](icon/#constructor_6)(string, int, int) | يُنشئ مثيلًا جديدًا من الفئة `Icon` بالعرض والارتفاع المحددين من الملف المحدد. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Handle](../../system.drawing/icon/handle/) { get; } | يحصل على المقابض لهذا الـ `Icon`. هذه ليست نسخة من المقابض؛ لا تقم بتحريرها. |
| [Height](../../system.drawing/icon/height/) { get; } | يحصل على ارتفاع هذا الـ `Icon`. |
| [Size](../../system.drawing/icon/size/) { get; } | يحصل على حجم هذا الـ `Icon`. |
| [Width](../../system.drawing/icon/width/) { get; } | يحصل على عرض هذا الـ `Icon`. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| static [ExtractAssociatedIcon](../../system.drawing/icon/extractassociatedicon/)(string) | يرجع تمثيل أيقونة لصورة موجودة في الملف المحدد. |
| static [FromHandle](../../system.drawing/icon/fromhandle/)(IntPtr) | ينشئ أيقونة GDI+ من المقابض Windows المحدد إلى أيقونة (HICON). |
| [Clone](../../system.drawing/icon/clone/)() | ينسخ الـ `Icon`، مُنشئًا صورة مكررة. |
| [Dispose](../../system.drawing/icon/dispose/)() | ينفّذ مهامًا معرفة من قبل التطبيق مرتبطة بتحرير أو إلغاء أو إعادة ضبط الموارد غير المُدارة. |
| [Save](../../system.drawing/icon/save/)(Stream) | يحفظ هذا الـ `Icon` إلى تدفق الإخراج المحدد. |
| [ToBitmap](../../system.drawing/icon/tobitmap/)() | يحوّل هذا الـ `Icon` إلى صورة Bitmap من نوع GDI+. |
| override [ToString](../../system.drawing/icon/tostring/)() | يحصل على سلسلة قابلة للقراءة تصف الـ `Icon`. |

### انظر أيضًا

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


