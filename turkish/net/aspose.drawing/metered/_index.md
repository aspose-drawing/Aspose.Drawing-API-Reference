---
title: "Sınıf Metered"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Aspose.Drawing.Metered class. Ölçülen anahtarı ayarlamak için yöntemler sağlar"
type: docs
weight: 870
url: /tr/net/aspose.drawing/metered/
---
## Metered class

Ölçülen anahtarı ayarlamak için yöntemler sağlar.

```csharp
public sealed class Metered : IDisposable
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Metered](metered/)() | Yeni bir `Metered` sınıfı örneği başlatır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [Dispose](../../aspose.drawing/metered/dispose/)() | Yönetilmeyen kaynakların serbest bırakılması, bırakılması veya sıfırlanmasıyla ilgili uygulama tanımlı görevleri yürütür. |
| [SetMeteredKey](../../aspose.drawing/metered/setmeteredkey/)(string, string) | Metered genel ve özel anahtarı ayarlar |
| static [GetConsumptionCredit](../../aspose.drawing/metered/getconsumptioncredit/)() | Tüketim kredisini alır. |
| static [GetConsumptionQuantity](../../aspose.drawing/metered/getconsumptionquantity/)() | Tüketim dosya boyutunu alır. |

## Örnekler

Bu örnekte, metered genel ve özel anahtarını ayarlamaya çalışılacak

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

bileşen jar dosyası:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### Ayrıca Bakınız

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


