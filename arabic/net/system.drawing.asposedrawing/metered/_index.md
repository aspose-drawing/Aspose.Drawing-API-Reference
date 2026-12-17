---
title: "الفئة Metered"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "الفئة System.Drawing.AsposeDrawing.Metered. توفر طرقًا لتعيين المفتاح المقيس."
type: docs
weight: 30
url: /ar/net/system.drawing.asposedrawing/metered/
---
## Metered class

يوفر طرقًا لتعيين المفتاح القائم على القياس.

```csharp
public sealed class Metered : IDisposable
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [Metered](metered/)() | يُنشئ مثيلاً جديدًا من الفئة `Metered`. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [Dispose](../../system.drawing.asposedrawing/metered/dispose/)() | ينفّذ مهامًا معرفة من قبل التطبيق مرتبطة بتحرير أو إلغاء أو إعادة ضبط الموارد غير المُدارة. |
| [SetMeteredKey](../../system.drawing.asposedrawing/metered/setmeteredkey/)(string, string) | يضبط المفتاح العام والخاص المقيس |
| static [GetConsumptionCredit](../../system.drawing.asposedrawing/metered/getconsumptioncredit/)() | يحصل على رصيد الاستهلاك. |
| static [GetConsumptionQuantity](../../system.drawing.asposedrawing/metered/getconsumptionquantity/)() | يحصل على حجم ملف الاستهلاك. |

## أمثلة

في هذا المثال، سيتم محاولة ضبط المفتاح العام والخاص المقيس

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

### انظر أيضًا

* namespace [System.Drawing.AsposeDrawing](../../system.drawing.asposedrawing/)
* assembly [Aspose.Drawing](../../)


