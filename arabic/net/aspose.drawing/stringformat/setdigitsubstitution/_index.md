---
title: "StringFormat.SetDigitSubstitution"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "طريقة StringFormat. تحدد اللغة والطريقة التي سيتم استخدامها عندما يتم استبدال الأرقام المحلية بالأرقام الغربية."
type: docs
weight: 140
url: /ar/net/aspose.drawing/stringformat/setdigitsubstitution/
---
## StringFormat.SetDigitSubstitution method

يحدد اللغة والطريقة التي سيتم استخدامها عندما يتم استبدال الأرقام المحلية بالأرقام الغربية.

```csharp
public void SetDigitSubstitution(int language, StringDigitSubstitute substitute)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| اللغة | Int32 | معرف لغة دعم اللغة الوطنية (NLS) الذي يحدد اللغة التي ستُستخدم عندما يتم استبدال الأرقام المحلية بالأرقام الغربية. يمكنك تمرير الخاصية LCID لكائن CultureInfo كمعرف لغة NLS. على سبيل المثال، افترض أنك تنشئ كائن CultureInfo بتمرير السلسلة `"ar-EG"` إلى مُنشئ CultureInfo. إذا مررت الخاصية LCID لهذا الكائن مع Traditional إلى طريقة (Int32,StringDigitSubstitute) ، فسيتم استبدال الأرقام العربية-الهندية بالأرقام الغربية عند وقت العرض. |
| استبدال | StringDigitSubstitute | عنصر من تعداد StringDigitSubstitute يحدد كيفية عرض الأرقام. |

### انظر أيضًا

* enum [StringDigitSubstitute](../../stringdigitsubstitute/)
* class [StringFormat](../)
* namespace [Aspose.Drawing](../../stringformat/)
* assembly [Aspose.Drawing.Common](../../../)


