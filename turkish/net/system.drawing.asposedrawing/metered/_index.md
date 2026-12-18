---
title: "Sınıf Metered"
second_title: "Aspose.Drawing .NET API Referansı"
description: "System.Drawing.AsposeDrawing.Metered sınıfı. Ölçülen anahtarı ayarlamak için yöntemler sağlar"
type: docs
weight: 30
url: /tr/net/system.drawing.asposedrawing/metered/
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
| [Dispose](../../system.drawing.asposedrawing/metered/dispose/)() | Yönetilmeyen kaynakların serbest bırakılması, bırakılması veya sıfırlanmasıyla ilgili uygulama tanımlı görevleri yürütür. |
| [SetMeteredKey](../../system.drawing.asposedrawing/metered/setmeteredkey/)(string, string) | Metered genel ve özel anahtarı ayarlar |
| static [GetConsumptionCredit](../../system.drawing.asposedrawing/metered/getconsumptioncredit/)() | Tüketim kredisini alır. |
| static [GetConsumptionQuantity](../../system.drawing.asposedrawing/metered/getconsumptionquantity/)() | Tüketim dosya boyutunu alır. |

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

### Ayrıca Bakınız

* namespace [System.Drawing.AsposeDrawing](../../system.drawing.asposedrawing/)
* assembly [Aspose.Drawing](../../)


