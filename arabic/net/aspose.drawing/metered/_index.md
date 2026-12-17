---
title: "الفئة Metered"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "Aspose.Drawing.Metered class. يوفّر طرقًا لتعيين المفتاح المقيس"
type: docs
weight: 870
url: /ar/net/aspose.drawing/metered/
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
| [Dispose](../../aspose.drawing/metered/dispose/)() | ينفّذ مهامًا معرفة من قبل التطبيق مرتبطة بتحرير أو إلغاء أو إعادة ضبط الموارد غير المُدارة. |
| [SetMeteredKey](../../aspose.drawing/metered/setmeteredkey/)(string, string) | يضبط المفتاح العام والخاص المقيس |
| static [GetConsumptionCredit](../../aspose.drawing/metered/getconsumptioncredit/)() | يحصل على رصيد الاستهلاك. |
| static [GetConsumptionQuantity](../../aspose.drawing/metered/getconsumptionquantity/)() | يحصل على حجم ملف الاستهلاك. |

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

ملف jar الخاص بالمكوّن:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### انظر أيضًا

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


