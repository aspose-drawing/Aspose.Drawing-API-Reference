---
title: "تعداد ImageFlags"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "تعداد Aspose.Drawing.Imaging.ImageFlags. يحدد سمات بيانات البكسل الموجودة في كائن Image. تُعيد الخاصية Flags عضوًا من هذا التعداد. يحتوي هذا التعداد على سمة FlagsAttribute التي تسمح بدمج قيم أعضائه على مستوى البت."
type: docs
weight: 730
url: /ar/net/aspose.drawing.imaging/imageflags/
---
## ImageFlags enumeration

يحدد سمات بيانات البكسل الموجودة في كائن [`Image`](../../aspose.drawing/image/). تُعيد الخاصية Flags عضوًا من هذا التعداد. يحتوي هذا التعداد على سمة FlagsAttribute التي تسمح بدمج قيم أعضائه على مستوى البت.

```csharp
[Flags]
public enum ImageFlags
```

### القيم

| الاسم | القيمة | الوصف |
| --- | --- | --- |
| None | `0` | لا توجد معلومات تنسيق |
| Scalable | `1` | بيانات البكسل قابلة للتوسيع. |
| HasAlpha | `2` | بيانات البكسل تحتوي على معلومات ألفا. |
| HasTranslucent | `4` | يحدد أن بيانات البكسل تحتوي على قيم ألفا غير 0 (شفاف) و 255 (معتم). |
| PartiallyScalable | `8` | بيانات البكسل قابلة للتوسيع جزئيًا، لكن هناك بعض القيود. |
| ColorSpaceRgb | `10` | بيانات البكسل تستخدم مساحة ألوان RGB. |
| ColorSpaceCmyk | `20` | بيانات البكسل تستخدم مساحة ألوان CMYK. |
| ColorSpaceGray | `40` | بيانات البكسل بالأبيض والأسود. |
| ColorSpaceYcbcr | `80` | يحدد أن الصورة مخزنة باستخدام مساحة ألوان YCBCR. |
| ColorSpaceYcck | `100` | يحدد أن الصورة مخزنة باستخدام مساحة ألوان YCCK. |
| HasRealDpi | `1000` | يحدد أن معلومات النقاط لكل بوصة مخزنة في الصورة. |
| HasRealPixelSize | `2000` | يحدد أن حجم البكسل مخزن في الصورة. |
| ReadOnly | `10000` | بيانات البكسل للقراءة فقط. |
| Caching | `20000` | يمكن تخزين بيانات البكسل مؤقتًا للوصول الأسرع. |

### انظر أيضًا

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


