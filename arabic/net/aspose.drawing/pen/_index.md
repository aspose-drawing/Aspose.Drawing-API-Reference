---
title: "الفئة Pen"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "الفئة Aspose.Drawing.Pen. يعرّف كائنًا يُستخدم لرسم الخطوط والمنحنيات"
type: docs
weight: 880
url: /ar/net/aspose.drawing/pen/
---
## Pen class

يعرّف كائنًا يُستخدم لرسم الخطوط والمنحنيات.

```csharp
public class Pen : IDisposable
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [Pen](pen/#constructor)(Brush) | يُنشئ نسخة جديدة من الفئة `Pen` باستخدام الـ Brush المحدد. |
| [Pen](pen/#constructor_2)(Color) | يُنشئ نسخة جديدة من الفئة `Pen` باستخدام الـ Color المحدد. |
| [Pen](pen/#constructor_1)(Brush, float) | يُنشئ نسخة جديدة من الفئة Pen باستخدام الـ Brush والعرض المحددين. |
| [Pen](pen/#constructor_3)(Color, float) | يُنشئ نسخة جديدة من الفئة Pen باستخدام خصائص الـ Color والعرض المحددة. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Alignment](../../aspose.drawing/pen/alignment/) { get; set; } | يحصل أو يعيّن المحاذاة لهذا Pen. |
| [Brush](../../aspose.drawing/pen/brush/) { get; set; } | يحصل أو يعيّن الـ Brush الذي يحدد سمات هذا Pen. |
| [Color](../../aspose.drawing/pen/color/) { get; set; } | يحصل أو يعيّن لون هذا Pen. |
| [CompoundArray](../../aspose.drawing/pen/compoundarray/) { get; set; } | يحصل أو يعيّن مصفوفة القيم التي تحدد قلمًا مركبًا. القلم المركب يرسم خطًا مركبًا يتكون من خطوط متوازية ومسافات. |
| [CustomEndCap](../../aspose.drawing/pen/customendcap/) { get; set; } | يحصل أو يعيّن غطاءً مخصصًا لاستخدامه في نهاية الخطوط المرسومة بهذا Pen. |
| [CustomStartCap](../../aspose.drawing/pen/customstartcap/) { get; set; } | يحصل أو يعيّن غطاءً مخصصًا لاستخدامه في بداية الخطوط المرسومة بهذا Pen. |
| [DashCap](../../aspose.drawing/pen/dashcap/) { get; set; } | يحصل أو يعيّن نمط الغطاء المستخدم في نهاية الشرطات التي تشكل الخطوط المتقطعة المرسومة بهذا Pen. |
| [DashOffset](../../aspose.drawing/pen/dashoffset/) { get; set; } | يحصل أو يعيّن المسافة من بداية الخط إلى بداية نمط الشرط. |
| [DashPattern](../../aspose.drawing/pen/dashpattern/) { get; set; } | يحصل أو يعيّن مصفوفة من الشرطات والمسافات المخصصة. |
| [DashStyle](../../aspose.drawing/pen/dashstyle/) { get; set; } | يحصل أو يعيّن النمط المستخدم للخطوط المتقطعة المرسومة بهذا Pen. |
| [EndCap](../../aspose.drawing/pen/endcap/) { get; set; } | يحصل أو يعيّن نمط الغطاء المستخدم في نهاية الخطوط المرسومة بهذا Pen. |
| [LineJoin](../../aspose.drawing/pen/linejoin/) { get; set; } | يحصل أو يعيّن نمط الوصل لنهايات خطين متتاليين مرسومين بهذا Pen. |
| [MiterLimit](../../aspose.drawing/pen/miterlimit/) { get; set; } | يحصل أو يعيّن حد سمك الوصل عند زاوية مشطوفة. |
| [PenType](../../aspose.drawing/pen/pentype/) { get; } | يحصل على نمط الخطوط المرسومة بهذا Pen. |
| [StartCap](../../aspose.drawing/pen/startcap/) { get; set; } | يحصل أو يعيّن نمط الغطاء المستخدم في بداية الخطوط المرسومة بهذا Pen. |
| [Transform](../../aspose.drawing/pen/transform/) { get; set; } | يحصل أو يعيّن نسخة من التحويل الهندسي لهذا القلم. |
| [Width](../../aspose.drawing/pen/width/) { get; set; } | يحصل أو يعيّن عرض هذا القلم، بوحدات كائن Graphics المستخدم للرسم. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [Clone](../../aspose.drawing/pen/clone/)() | ينشئ نسخة مطابقة من هذا القلم. |
| [Dispose](../../aspose.drawing/pen/dispose/)() | يحرّر جميع الموارد المستخدمة من قبل هذا القلم. |
| [MultiplyTransform](../../aspose.drawing/pen/multiplytransform/#multiplytransform)(Matrix) | يضرب مصفوفة التحويل لهذا القلم بالمصفوفة المحددة. |
| [MultiplyTransform](../../aspose.drawing/pen/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | يضرب مصفوفة التحويل لهذا القلم بالمصفوفة المحددة بالترتيب المحدد. |
| [ResetTransform](../../aspose.drawing/pen/resettransform/)() | يعيد تعيين مصفوفة التحويل الهندسي لهذا القلم إلى هوية. |
| [RotateTransform](../../aspose.drawing/pen/rotatetransform/#rotatetransform)(float) | يدور التحويل الهندسي المحلي بالزاوية المحددة. تُضيف هذه الطريقة الدوران إلى بداية التحويل. |
| [RotateTransform](../../aspose.drawing/pen/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | يدور التحويل الهندسي المحلي بالزاوية المحددة بالترتيب المحدد. |
| [ScaleTransform](../../aspose.drawing/pen/scaletransform/#scaletransform)(float, float) | يقوم بتكبير التحويل الهندسي المحلي بالعوامل المحددة. تُضيف هذه الطريقة مصفوفة التكبير إلى بداية التحويل. |
| [ScaleTransform](../../aspose.drawing/pen/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | يقوم بتكبير التحويل الهندسي المحلي بالعوامل المحددة بالترتيب المحدد. |
| [SetLineCap](../../aspose.drawing/pen/setlinecap/)(LineCap, LineCap, DashCap) | يضبط القيم التي تحدد نمط القمة المستخدمة لإنهاء الخطوط المرسومة بواسطة هذا `Pen`. |
| [TranslateTransform](../../aspose.drawing/pen/translatetransform/#translatetransform)(float, float) | ينقل التحويل الهندسي المحلي بالأبعاد المحددة. تُضيف هذه الطريقة الترجمة إلى بداية التحويل. |
| [TranslateTransform](../../aspose.drawing/pen/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | ينقل التحويل الهندسي المحلي بالأبعاد المحددة بالترتيب المحدد. |

### انظر أيضًا

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


