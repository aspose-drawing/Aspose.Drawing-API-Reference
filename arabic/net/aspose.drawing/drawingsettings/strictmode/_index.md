---
title: "DrawingSettings.StrictMode"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "خاصية DrawingSettings. يحصل أو يضبط قيمة تشير إلى ما إذا كان تمكين التقاط أكثر صرامة للميزات غير المنفذة."
type: docs
weight: 10
url: /ar/net/aspose.drawing/drawingsettings/strictmode/
---
## DrawingSettings.StrictMode property

يحصل أو يعيّن قيمة تشير إلى ما إذا كان تفعيل التقاط أكثر صرامة للميزات غير المنفذة مفعلاً.

```csharp
public static bool StrictMode { get; set; }
```

## ملاحظات

إذا تم تعيينه إلى true، في حالة استخدام ميزات/معلمات لا تعمل بشكل صحيح في التنفيذ الحالي، ستقوم المكتبة بإلقاء استثناء NotImplementedException. إذا تم تعيينه إلى false، قد يتم تجاهل بعض المعلمات لإعطاء برنامج المستخدم فرصة للعمل. في هذه الحالة قد تبدو نتائج الرسم مختلفة مقارنةً بـ GDI+.

### انظر أيضًا

* class [DrawingSettings](../)
* namespace [Aspose.Drawing](../../drawingsettings/)
* assembly [Aspose.Drawing.Common](../../../)


