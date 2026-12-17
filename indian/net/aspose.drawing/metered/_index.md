---
title: "क्लास Metered"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "Aspose.Drawing.Metered क्लास. मीटर की सेट करने के लिए मेथड्स प्रदान करती है"
type: docs
weight: 870
url: /hi/net/aspose.drawing/metered/
---
## Metered class

मीटर की कुंजी सेट करने के लिए मेथड प्रदान करता है।

```csharp
public sealed class Metered : IDisposable
```

## निर्माता

| नाम | विवरण |
| --- | --- |
| [Metered](metered/)() | `Metered` क्लास का एक नया इंस्टेंस इनिशियलाइज़ करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [Dispose](../../aspose.drawing/metered/dispose/)() | अनुप्रयोग-परिभाषित कार्यों को निष्पादित करता है जो अनमैनेज्ड संसाधनों को मुक्त करने, जारी करने या रीसेट करने से संबंधित होते हैं। |
| [SetMeteredKey](../../aspose.drawing/metered/setmeteredkey/)(string, string) | मीटर सार्वजनिक और निजी कुंजी सेट करता है। |
| static [GetConsumptionCredit](../../aspose.drawing/metered/getconsumptioncredit/)() | उपभोग क्रेडिट प्राप्त करता है। |
| static [GetConsumptionQuantity](../../aspose.drawing/metered/getconsumptionquantity/)() | उपभोग फ़ाइल आकार प्राप्त करता है। |

## उदाहरण

इस उदाहरण में, मीटर सार्वजनिक और निजी कुंजी सेट करने का प्रयास किया जाएगा।

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

घटक jar फ़ाइल:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### संबंधित देखें

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


