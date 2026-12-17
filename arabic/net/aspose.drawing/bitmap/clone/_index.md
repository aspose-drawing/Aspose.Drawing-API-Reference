---
title: "Bitmap.Clone"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "طريقة Bitmap. تنشئ نسخة من الجزء من هذه الـ Bitmap المحدد بواسطة بنية Rectangle ومع تعداد PixelFormat المحدد"
type: docs
weight: 100
url: /ar/net/aspose.drawing/bitmap/clone/
---
## Clone(Rectangle, PixelFormat) {#clone}

ينشئ نسخة من الجزء من هذا الـ Bitmap المحدد بواسطة هيكل Rectangle ومع تعداد PixelFormat المحدد.

```csharp
public Bitmap Clone(Rectangle rect, PixelFormat format)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | Rectangle | يحدد الجزء من هذه الـ Bitmap الذي سيتم نسخه. الإحداثيات نسبية لهذه الـ Bitmap. |
| تنسيق | PixelFormat | يحدد تعداد PixelFormat للـ Bitmap الوجهة. |

### قيمة الإرجاع

الـ Bitmap الجديد الذي تنشئه هذه الطريقة.

### انظر أيضًا

* struct [Rectangle](../../rectangle/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Clone(RectangleF, PixelFormat) {#clone_1}

ينشئ نسخة من الجزء من هذا الـ Bitmap المحدد بتعداد PixelFormat المحدد.

```csharp
public Bitmap Clone(RectangleF rect, PixelFormat format)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | RectangleF | يحدد الجزء من هذه الـ Bitmap الذي سيتم نسخه. |
| تنسيق | PixelFormat | يحدد تعداد PixelFormat للـ Bitmap الوجهة. |

### قيمة الإرجاع

الـ Bitmap الذي تنشئه هذه الطريقة.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| OutOfMemoryException | *rect* خارج حدود الـ bitmap المصدر. |
| ArgumentException | ارتفاع أو عرض *rect* يساوي 0. |

### انظر أيضًا

* struct [RectangleF](../../rectanglef/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


