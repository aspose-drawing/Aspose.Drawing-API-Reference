---
title: "الفئة CustomLineCap"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "System.Drawing.Drawing2D.CustomLineCap class. يضم غطاء خط مخصص معرف من قبل المستخدم"
type: docs
weight: 200
url: /ar/net/system.drawing.drawing2d/customlinecap/
---
## CustomLineCap class

يحتوي على غطاء خط مخصص يُعرّفه المستخدم.

```csharp
public class CustomLineCap : ICloneable, IDisposable
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [CustomLineCap](customlinecap/#constructor)(GraphicsPath, GraphicsPath) | ينشئ مثيلاً جديداً للفئة `CustomLineCap` مع المخطط المحدد والملء. |
| [CustomLineCap](customlinecap/#constructor_1)(GraphicsPath, GraphicsPath, LineCap) | ينشئ مثيلاً جديداً للفئة `CustomLineCap` من تعداد LineCap الموجود المحدد مع المخطط المحدد والملء. |
| [CustomLineCap](customlinecap/#constructor_2)(GraphicsPath, GraphicsPath, LineCap, float) | ينشئ مثيلاً جديداً للفئة `CustomLineCap` من تعداد LineCap الموجود المحدد مع المخطط المحدد، والملء، والمسافة الداخلية. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [BaseCap](../../system.drawing.drawing2d/customlinecap/basecap/) { get; set; } | يحصل أو يضبط تعداد LineCap الذي تستند إليه هذه CustomLineCap. |
| [BaseInset](../../system.drawing.drawing2d/customlinecap/baseinset/) { get; set; } | يحصل أو يضبط المسافة بين الغطاء والخط. |
| [StrokeJoin](../../system.drawing.drawing2d/customlinecap/strokejoin/) { get; set; } | يحصل أو يضبط تعداد LineJoin الذي يحدد كيفية ربط الخطوط التي تُكوّن كائن CustomLineCap هذا. |
| [WidthScale](../../system.drawing.drawing2d/customlinecap/widthscale/) { get; set; } | يحصل أو يضبط مقدار التحجيم لكائن CustomLineCap Class بالنسبة إلى عرض كائن Pen. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [Clone](../../system.drawing.drawing2d/customlinecap/clone/)() | ينشئ نسخة مطابقة تماماً من هذه CustomLineCap. |
| [Dispose](../../system.drawing.drawing2d/customlinecap/dispose/)() | يطلق جميع الموارد المستخدمة من قبل كائن CustomLineCap هذا. |
| [GetStrokeCaps](../../system.drawing.drawing2d/customlinecap/getstrokecaps/)(out LineCap, out LineCap) | يحصل على الأغطية المستخدمة لبدء وإنهاء الخطوط التي تشكّل هذا الغطاء المخصص. |
| [SetStrokeCaps](../../system.drawing.drawing2d/customlinecap/setstrokecaps/)(LineCap, LineCap) | يضبط الأغطية المستخدمة لبدء وإنهاء الخطوط التي تشكّل هذا الغطاء المخصص. |

### انظر أيضًا

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


