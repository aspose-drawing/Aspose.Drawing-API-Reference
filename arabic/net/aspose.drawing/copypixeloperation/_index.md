---
title: "تعداد CopyPixelOperation"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "تعداد Aspose.Drawing.CopyPixelOperation. يحدد كيفية دمج لون المصدر في عملية نسخ البكسل مع لون الوجهة للحصول على اللون النهائي"
type: docs
weight: 90
url: /ar/net/aspose.drawing/copypixeloperation/
---
## CopyPixelOperation enumeration

يحدد كيفية دمج لون المصدر في عملية نسخ البكسل مع لون الوجهة للحصول على اللون النهائي.

```csharp
public enum CopyPixelOperation
```

### القيم

| الاسم | القيمة | الوصف |
| --- | --- | --- |
| NoMirrorBitmap | `-2147483648` | الصورة النقطية (bitmap) غير معكوسة. |
| Blackness | `66` | يتم ملء منطقة الوجهة باستخدام اللون المرتبط بالفهرس 0 في لوحة الألوان الفيزيائية. (هذا اللون هو الأسود في لوحة الألوان الفيزيائية الافتراضية.) |
| NotSourceErase | `1114278` | يتم دمج ألوان المصدر والوجهة باستخدام العامل المنطقي `OR`، ثم يتم عكس اللون الناتج. |
| NotSourceCopy | `3342344` | يتم نسخ المنطقة المصدر المعكوسة إلى الوجهة. |
| SourceErase | `4457256` | يتم دمج الألوان المعكوسة لمنطقة الوجهة مع ألوان منطقة المصدر باستخدام العامل المنطقي `AND`. |
| DestinationInvert | `5570569` | يتم عكس منطقة الوجهة. |
| PatInvert | `5898313` | يتم دمج ألوان الفرشاة المحددة حاليًا في سياق جهاز الوجهة مع ألوان الوجهة باستخدام العامل المنطقي `XOR`. |
| SourceInvert | `6684742` | يتم دمج ألوان مناطق المصدر والوجهة باستخدام العامل المنطقي `XOR`. |
| SourceAnd | `8913094` | يتم دمج ألوان مناطق المصدر والوجهة باستخدام العامل المنطقي `AND`. |
| MergePaint | `12255782` | يتم دمج ألوان المنطقة المصدر المعكوسة مع ألوان منطقة الوجهة باستخدام العامل المنطقي `OR`. |
| MergeCopy | `12583114` | The colors of the source area are merged with the colors of the selected brush of the destination device context using the Boolean `AND` operator. |
| SourceCopy | `13369376` | The source area is copied directly to the destination area. |
| SourcePaint | `15597702` | The colors of the source and destination areas are combined using the Boolean `OR` operator. |
| PatCopy | `15728673` | The brush currently selected in the destination device context is copied to the destination bitmap. |
| PatPaint | `16452105` | The colors of the brush currently selected in the destination device context are combined with the colors of the inverted source area using the Boolean `OR` operator. The result of this operation is combined with the colors of the destination area using the Boolean `OR` operator. |
| Whiteness | `16711778` | The destination area is filled by using the color associated with index 1 in the physical palette. (This color is white for the default physical palette.) |
| CaptureBlt | `1073741824` | Windows that are layered on top of your window are included in the resulting image. By default, the image contains only your window. Note that this generally cannot be used for printing device contexts. |

### انظر أيضًا

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


