---
title: "Kelas Metered"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Kelas System.Drawing.AsposeDrawing.Metered. Menyediakan metode untuk mengatur kunci meter."
type: docs
weight: 30
url: /id/net/system.drawing.asposedrawing/metered/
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
| [Dispose](../../system.drawing.asposedrawing/metered/dispose/)() | Melakukan tugas yang ditentukan aplikasi terkait dengan membebaskan, melepaskan, atau mereset sumber daya yang tidak dikelola. |
| [SetMeteredKey](../../system.drawing.asposedrawing/metered/setmeteredkey/)(string, string) | Mengatur kunci publik dan privat yang bermeter. |
| static [GetConsumptionCredit](../../system.drawing.asposedrawing/metered/getconsumptioncredit/)() | Mendapatkan kredit konsumsi. |
| static [GetConsumptionQuantity](../../system.drawing.asposedrawing/metered/getconsumptionquantity/)() | Mendapatkan ukuran file konsumsi. |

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

### Lihat Juga

* namespace [System.Drawing.AsposeDrawing](../../system.drawing.asposedrawing/)
* assembly [Aspose.Drawing](../../)


