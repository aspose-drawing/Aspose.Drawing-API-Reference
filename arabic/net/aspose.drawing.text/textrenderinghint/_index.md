---
title: "تعداد TextRenderingHint"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "تعداد Aspose.Drawing.Text.TextRenderingHint. يحدد جودة عرض النص."
type: docs
weight: 1200
url: /ar/net/aspose.drawing.text/textrenderinghint/
---
## TextRenderingHint enumeration

يحدد جودة عرض النص.

```csharp
public enum TextRenderingHint
```

### القيم

| الاسم | القيمة | الوصف |
| --- | --- | --- |
| SystemDefault | `0` | يتم رسم كل حرف باستخدام صورة البت الخاصة بالرمز، مع تلميح العرض الافتراضي للنظام. سيتم رسم النص باستخدام أي إعدادات تنعيم الخط التي اختارها المستخدم للنظام. |
| SingleBitPerPixelGridFit | `1` | يتم رسم كل حرف باستخدام صورة البت الخاصة بالرمز. يُستخدم التلميح لتحسين مظهر الحرف على الجذوع والانحناءات. |
| SingleBitPerPixel | `2` | يتم رسم كل حرف باستخدام صورة البت الخاصة بالرمز. لا يُستخدم التلميح. |
| AntiAliasGridFit | `3` | يتم رسم كل حرف باستخدام صورة البت المضادة للتمويه مع التلميح. جودة أفضل بكثير بفضل مضاد التمويه، لكن بتكلفة أداء أعلى. |
| AntiAlias | `4` | يتم رسم كل حرف باستخدام صورة البت المضادة للتمويه دون التلميح. جودة أفضل بفضل مضاد التمويه. قد تكون اختلافات عرض الجذوع ملحوظة لأن التلميح مُعطل. |
| ClearTypeGridFit | `5` | يتم رسم كل حرف باستخدام صورة البت ClearType مع التلميح. أعلى إعداد للجودة. يُستخدم للاستفادة من ميزات خط ClearType. |

### انظر أيضًا

* namespace [Aspose.Drawing.Text](../../aspose.drawing.text/)
* assembly [Aspose.Drawing.Common](../../)


