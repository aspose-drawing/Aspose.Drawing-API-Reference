---
title: "Klass Metered"
second_title: "Aspose.Drawing för .NET API-referens"
description: "System.Drawing.AsposeDrawing.Metered klass. Tillhandahåller metoder för att ställa in metered‑nyckel"
type: docs
weight: 30
url: /sv/net/system.drawing.asposedrawing/metered/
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
| [Dispose](../../system.drawing.asposedrawing/metered/dispose/)() | Utför applikationsdefinierade uppgifter som är relaterade till att frigöra, släppa eller återställa ohanterade resurser. |
| [SetMeteredKey](../../system.drawing.asposedrawing/metered/setmeteredkey/)(string, string) | Ställer in metered offentlig och privat nyckel |
| static [GetConsumptionCredit](../../system.drawing.asposedrawing/metered/getconsumptioncredit/)() | Hämtar förbrukningskredit. |
| static [GetConsumptionQuantity](../../system.drawing.asposedrawing/metered/getconsumptionquantity/)() | Hämtar förbrukningsfilens storlek. |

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

### Se även

* namespace [System.Drawing.AsposeDrawing](../../system.drawing.asposedrawing/)
* assembly [Aspose.Drawing](../../)


