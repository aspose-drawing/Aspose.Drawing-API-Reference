---
title: "Bitmap.LockBits"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "طريقة Bitmap. تقفل Bitmap في ذاكرة النظام."
type: docs
weight: 130
url: /ar/net/system.drawing/bitmap/lockbits/
---
## Bitmap.LockBits method

يقفل الـ Bitmap في ذاكرة النظام.

```csharp
public BitmapData LockBits(Rectangle rect, ImageLockMode flags, PixelFormat format)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | Rectangle | بنية Rectangle التي تحدد الجزء من Bitmap الذي سيتم قفله. |
| علامات | ImageLockMode | تعداد ImageLockMode الذي يحدد مستوى الوصول (قراءة/كتابة) للـ Bitmap. |
| تنسيق | PixelFormat | تعداد PixelFormat الذي يحدد تنسيق البيانات لهذا Bitmap. |

### قيمة الإرجاع

كائن BitmapData يحتوي على معلومات حول عملية القفل هذه.

### انظر أيضًا

* class [BitmapData](../../../system.drawing.imaging/bitmapdata/)
* struct [Rectangle](../../rectangle/)
* enum [ImageLockMode](../../../system.drawing.imaging/imagelockmode/)
* enum [PixelFormat](../../../system.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [System.Drawing](../../bitmap/)
* assembly [Aspose.Drawing](../../../)


