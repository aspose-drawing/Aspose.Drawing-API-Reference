---
title: "Classe Metered"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "System.Drawing.AsposeDrawing.Metered classe. Fornisce metodi per impostare la chiave a consumo"
type: docs
weight: 30
url: /it/net/system.drawing.asposedrawing/metered/
---
## Metered class

Fornisce metodi per impostare la chiave a consumo.

```csharp
public sealed class Metered : IDisposable
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Metered](metered/)() | Inizializza una nuova istanza della classe `Metered`. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [Dispose](../../system.drawing.asposedrawing/metered/dispose/)() | Esegue attività definite dall'applicazione associate al rilascio, alla liberazione o al reset delle risorse non gestite. |
| [SetMeteredKey](../../system.drawing.asposedrawing/metered/setmeteredkey/)(string, string) | Imposta la chiave pubblica e privata a consumo |
| static [GetConsumptionCredit](../../system.drawing.asposedrawing/metered/getconsumptioncredit/)() | Ottiene il credito di consumo. |
| static [GetConsumptionQuantity](../../system.drawing.asposedrawing/metered/getconsumptionquantity/)() | Ottiene la dimensione del file di consumo. |

## Esempi

In questo esempio, verrà tentato di impostare la chiave pubblica e privata a consumo

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

### Vedi anche

* namespace [System.Drawing.AsposeDrawing](../../system.drawing.asposedrawing/)
* assembly [Aspose.Drawing](../../)


