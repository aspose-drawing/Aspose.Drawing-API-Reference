---
title: "Klass Metered"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Aspose.Drawing.Metered class. Tillhandahåller metoder för att ställa in metered‑nyckel"
type: docs
weight: 870
url: /sv/net/aspose.drawing/metered/
---
## Metered class

Tillhandahåller metoder för att ställa in mätad nyckel.

```csharp
public sealed class Metered : IDisposable
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [Metered](metered/)() | Initierar en ny instans av `Metered`-klassen. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Dispose](../../aspose.drawing/metered/dispose/)() | Utför applikationsdefinierade uppgifter som är relaterade till att frigöra, släppa eller återställa ohanterade resurser. |
| [SetMeteredKey](../../aspose.drawing/metered/setmeteredkey/)(string, string) | Ställer in metered offentlig och privat nyckel |
| static [GetConsumptionCredit](../../aspose.drawing/metered/getconsumptioncredit/)() | Hämtar förbrukningskredit. |
| static [GetConsumptionQuantity](../../aspose.drawing/metered/getconsumptionquantity/)() | Hämtar förbrukningsfilens storlek. |

## Exempel

I det här exemplet kommer ett försök att ställa in metered offentlig och privat nyckel att göras

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

komponent‑jar‑filen:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### Se även

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


