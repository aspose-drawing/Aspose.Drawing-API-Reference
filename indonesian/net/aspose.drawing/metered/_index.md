---
title: "Kelas Metered"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Aspose.Drawing.Metered class. Menyediakan metode untuk mengatur kunci bermeter"
type: docs
weight: 870
url: /id/net/aspose.drawing/metered/
---
## Metered class

Menyediakan metode untuk mengatur kunci bermeter.

```csharp
public sealed class Metered : IDisposable
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [Metered](metered/)() | Menginisialisasi sebuah instance baru dari kelas `Metered`. |

## Metode

| Nama | Description |
| --- | --- |
| [Dispose](../../aspose.drawing/metered/dispose/)() | Melakukan tugas yang ditentukan aplikasi terkait dengan membebaskan, melepaskan, atau mereset sumber daya yang tidak dikelola. |
| [SetMeteredKey](../../aspose.drawing/metered/setmeteredkey/)(string, string) | Mengatur kunci publik dan privat yang bermeter. |
| static [GetConsumptionCredit](../../aspose.drawing/metered/getconsumptioncredit/)() | Mendapatkan kredit konsumsi. |
| static [GetConsumptionQuantity](../../aspose.drawing/metered/getconsumptionquantity/)() | Mendapatkan ukuran file konsumsi. |

## Contoh

Dalam contoh ini, akan dicoba untuk mengatur kunci publik dan privat yang bermeter.

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

file jar komponen:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### Lihat Juga

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


