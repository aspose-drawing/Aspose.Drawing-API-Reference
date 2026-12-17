---
title: "StringFormat.DigitSubstitutionLanguage"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "خاصية StringFormat. تحصل على اللغة المستخدمة عندما يتم استبدال الأرقام المحلية بالأرقام الغربية"
type: docs
weight: 50
url: /ar/net/aspose.drawing/stringformat/digitsubstitutionlanguage/
---
## StringFormat.DigitSubstitutionLanguage property

يحصل على اللغة المستخدمة عندما يتم استبدال الأرقام المحلية بالأرقام الغربية.

```csharp
public int DigitSubstitutionLanguage { get; }
```

### قيمة الإرجاع

معرف لغة دعم اللغة الوطنية (NLS) يحدد اللغة التي سيتم استخدامها عندما يتم استبدال الأرقام المحلية بالأرقام الغربية. يمكنك تمرير خاصية LCID لكائن CultureInfo كمعرف لغة NLS. على سبيل المثال، افترض أنك تنشئ كائن CultureInfo بتمرير السلسلة "ar-EG" إلى مُنشئ CultureInfo. إذا مررت خاصية LCID لذلك الكائن CultureInfo مع Traditional إلى طريقة [`SetDigitSubstitution`](../setdigitsubstitution/)، فستستبدل الأرقام العربية-الهندية بالأرقام الغربية عند وقت العرض.

### انظر أيضًا

* class [StringFormat](../)
* namespace [Aspose.Drawing](../../stringformat/)
* assembly [Aspose.Drawing.Common](../../../)


