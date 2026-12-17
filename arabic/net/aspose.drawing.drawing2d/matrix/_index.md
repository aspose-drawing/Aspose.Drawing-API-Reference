---
title: "Class Matrix"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "فئة Aspose.Drawing.Drawing2D.Matrix. تُغلف مصفوفة إ affine بحجم 3by3 تمثل تحويلًا هندسيًا. لا يمكن وراثة هذه الفئة"
type: docs
weight: 330
url: /ar/net/aspose.drawing.drawing2d/matrix/
---
## Matrix class

يحتوي على مصفوفة إقليدية 3×3 تمثل تحويلًا هندسيًا. لا يمكن وراثة هذه الفئة.

```csharp
public sealed class Matrix : IDisposable
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [Matrix](matrix/#constructor)() | يُنشئ مثيلًا جديدًا لفئة Matrix كمصفوفة هوية. |
| [Matrix](matrix/#constructor_1)(Rectangle, Point[]) | يُنشئ مثيلًا جديدًا لفئة `Matrix` إلى التحويل الهندسي المحدد بالمستطيل المحدد ومصفوفة النقاط. |
| [Matrix](matrix/#constructor_2)(RectangleF, PointF[]) | يُنشئ مثيلًا جديدًا لفئة `Matrix` إلى التحويل الهندسي المحدد بالمستطيل المحدد ومصفوفة النقاط. |
| [Matrix](matrix/#constructor_3)(float, float, float, float, float, float) | يُنشئ مثيلًا جديدًا لفئة Matrix بالعناصر المحددة. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Elements](../../aspose.drawing.drawing2d/matrix/elements/) { get; } | يحصل على مصفوفة من القيم العائمة التي تمثل عناصر هذه Matrix. |
| [IsIdentity](../../aspose.drawing.drawing2d/matrix/isidentity/) { get; } | يحصل على قيمة تُشير إلى ما إذا كانت هذه Matrix هي مصفوفة الهوية. |
| [IsInvertible](../../aspose.drawing.drawing2d/matrix/isinvertible/) { get; } | يحصل على قيمة تُشير إلى ما إذا كانت هذه Matrix قابلة للعكس. |
| [OffsetX](../../aspose.drawing.drawing2d/matrix/offsetx/) { get; } | يحصل على قيمة الإزاحة في الاتجاه x (قيمة dx، أو العنصر في الصف الثالث والعمود الأول) لهذه Matrix. |
| [OffsetY](../../aspose.drawing.drawing2d/matrix/offsety/) { get; } | يحصل على قيمة الإزاحة في الاتجاه y (القيمة `dy`، أو العنصر في الصف الثالث والعمود الثاني) لهذه Matrix. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [Clone](../../aspose.drawing.drawing2d/matrix/clone/)() | ينشئ نسخة مطابقة تمامًا من هذه Matrix. |
| [Dispose](../../aspose.drawing.drawing2d/matrix/dispose/)() | يطلق جميع الموارد المستخدمة بواسطة هذه Matrix. |
| [Invert](../../aspose.drawing.drawing2d/matrix/invert/)() | يعكس هذه Matrix إذا كانت قابلة للعكس. |
| [Multiply](../../aspose.drawing.drawing2d/matrix/multiply/#multiply)(Matrix) | يضرب هذه Matrix بالمصفوفة المحددة في معامل *matrix*، عن طريق إلحاق الـ Matrix المحدد. |
| [Multiply](../../aspose.drawing.drawing2d/matrix/multiply/#multiply_1)(Matrix, MatrixOrder) | يضرب هذه Matrix بالمصفوفة المحددة في معامل *matrix*، وبالترتيب المحدد في معامل *order*. |
| [Reset](../../aspose.drawing.drawing2d/matrix/reset/)() | يعيد ضبط هذه Matrix لتحتوي على عناصر مصفوفة الهوية. |
| [Rotate](../../aspose.drawing.drawing2d/matrix/rotate/#rotate)(float) | يُضيف إلى هذه Matrix دورانًا باتجاه عقارب الساعة حول الأصل وبالزاوية المحددة. |
| [Rotate](../../aspose.drawing.drawing2d/matrix/rotate/#rotate_1)(float, MatrixOrder) | يطبق دورانًا باتجاه عقارب الساعة بمقدار محدد في معامل الزاوية، حول الأصل (إحداثيات x و y صفر) لهذه Matrix. |
| [RotateAt](../../aspose.drawing.drawing2d/matrix/rotateat/#rotateat)(float, PointF) | يطبق دورانًا باتجاه عقارب الساعة على هذه Matrix حول النقطة المحددة في معامل point، عن طريق إلحاق الدوران. |
| [RotateAt](../../aspose.drawing.drawing2d/matrix/rotateat/#rotateat_1)(float, PointF, MatrixOrder) | يطبق دورانًا باتجاه عقارب الساعة حول النقطة المحددة على هذه Matrix بالترتيب المحدد. |
| [Scale](../../aspose.drawing.drawing2d/matrix/scale/#scale)(float, float) | يطبق متجه التحجيم المحدد على هذه Matrix عن طريق إلحاق متجه التحجيم. |
| [Scale](../../aspose.drawing.drawing2d/matrix/scale/#scale_1)(float, float, MatrixOrder) | يطبق متجه التحجيم المحدد (scaleX و scaleY) على هذه Matrix باستخدام الترتيب المحدد. |
| [Shear](../../aspose.drawing.drawing2d/matrix/shear/#shear)(float, float) | يطبق متجه القص المحدد على هذه Matrix عن طريق إلحاق تحويل القص. |
| [Shear](../../aspose.drawing.drawing2d/matrix/shear/#shear_1)(float, float, MatrixOrder) | يطبق متجه القص المحدد على هذه Matrix بالترتيب المحدد. |
| [TransformPoints](../../aspose.drawing.drawing2d/matrix/transformpoints/#transformpoints)(PointF[]) | يطبق التحويل الهندسي الممثل بهذه Matrix على مصفوفة محددة من النقاط. |
| [TransformPoints](../../aspose.drawing.drawing2d/matrix/transformpoints/#transformpoints_1)(Point[]) | يطبق التحويل الهندسي الممثل بهذه Matrix على مصفوفة محددة من النقاط. |
| [TransformVectors](../../aspose.drawing.drawing2d/matrix/transformvectors/)(PointF[]) | يضرب كل متجه في مصفوفة بالمصفوفة. يتم تجاهل عناصر الإزاحة في هذه المصفوفة (الصف الثالث). |
| [Translate](../../aspose.drawing.drawing2d/matrix/translate/#translate)(float, float) | يطبق متجه الإزاحة المحدد (offsetX و offsetY) على هذه المصفوفة عن طريق إلحاق متجه الإزاحة في البداية. |
| [Translate](../../aspose.drawing.drawing2d/matrix/translate/#translate_1)(float, float, MatrixOrder) | يطبق متجه الإزاحة المحدد على هذه المصفوفة بالترتيب المحدد. |

### انظر أيضًا

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


