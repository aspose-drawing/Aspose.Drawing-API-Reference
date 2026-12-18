---
title: "Classe Metered"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Aspose.Drawing.Metered class. Fornisce metodi per impostare la chiave a consumo"
type: docs
weight: 870
url: /it/net/aspose.drawing/metered/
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
| [Dispose](../../aspose.drawing/metered/dispose/)() | Esegue attività definite dall'applicazione associate al rilascio, alla liberazione o al reset delle risorse non gestite. |
| [SetMeteredKey](../../aspose.drawing/metered/setmeteredkey/)(string, string) | Imposta la chiave pubblica e privata a consumo |
| static [GetConsumptionCredit](../../aspose.drawing/metered/getconsumptioncredit/)() | Ottiene il credito di consumo. |
| static [GetConsumptionQuantity](../../aspose.drawing/metered/getconsumptionquantity/)() | Ottiene la dimensione del file di consumo. |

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

il file jar del componente:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### Vedi anche

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


