---
title: "التعداد CombineMode"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "التعداد Aspose.Drawing.Drawing2D.CombineMode. يحدد كيفية دمج مناطق القص المختلفة."
type: docs
weight: 130
url: /ar/net/aspose.drawing.drawing2d/combinemode/
---
## CombineMode enumeration

يحدد كيفية دمج مناطق القص المختلفة.

```csharp
public enum CombineMode
```

### القيم

| الاسم | القيمة | الوصف |
| --- | --- | --- |
| Replace | `0` | يتم استبدال منطقة قص واحدة بأخرى. |
| Intersect | `1` | يتم دمج منطقتي قص بأخذ تقاطعهما. |
| Union | `2` | يتم دمج منطقتي قص بأخذ اتحادهما. |
| Xor | `3` | يتم دمج منطقتي قص بأخذ المناطق المحصورة فقط في إحداهما أو الأخرى، ولكن ليس كليهما. |
| Exclude | `4` | يحدد أن المنطقة الحالية تُستبدل بنتيجة إزالة المنطقة الجديدة من المنطقة الحالية. بعبارة أخرى، تُستبعد المنطقة الجديدة من المنطقة الحالية. |
| Complement | `5` | يحدد أن المنطقة الحالية تُستبدل بنتيجة إزالة المنطقة الحالية من المنطقة الجديدة. بعبارة أخرى، تُستبعد المنطقة الحالية من المنطقة الجديدة. |

### انظر أيضًا

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


