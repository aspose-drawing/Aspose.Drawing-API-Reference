---
title: "المندوب Graphics.DrawImageAbort"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "يوفر طريقة رد نداء لتحديد متى يجب أن تُلغي طريقة DrawImage التنفيذ مسبقًا وتوقف رسم الصورة"
type: docs
weight: 510
url: /ar/net/aspose.drawing/graphics.drawimageabort/
---
## Graphics.DrawImageAbort delegate

يوفر طريقة رد نداء لتحديد متى يجب أن تُلغي طريقة [`DrawImage`](../graphics/drawimage/) التنفيذ مسبقًا وتوقف رسم الصورة.

```csharp
public delegate bool DrawImageAbort(IntPtr callbackdata);
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| callbackdata | IntPtr | مؤشر داخلي يحدد البيانات لطريقة رد النداء. هذا المعامل لا يُمرّر بواسطة جميع إصدارات [`DrawImage`](../graphics/drawimage/). يمكنك اختبار غيابه بالتحقق من القيمة Zero. |

### قيمة الإرجاع

ترجع هذه الطريقة true إذا قررت أن طريقة [`DrawImage`](../graphics/drawimage/) يجب أن توقف التنفيذ مسبقًا. وإلا ترجع false للإشارة إلى أن طريقة [`DrawImage`](../graphics/drawimage/) يجب أن تواصل التنفيذ.

### انظر أيضًا

* class [Graphics](../graphics/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


