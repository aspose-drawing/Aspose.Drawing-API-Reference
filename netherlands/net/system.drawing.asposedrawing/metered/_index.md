---
title: "Klasse Metered"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "System.Drawing.AsposeDrawing.Metered class. Biedt methoden om de metered‑sleutel in te stellen"
type: docs
weight: 30
url: /nl/net/system.drawing.asposedrawing/metered/
---
## Metered class

Biedt methoden om een meter‑sleutel in te stellen.

```csharp
public sealed class Metered : IDisposable
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Metered](metered/)() | Initialiseert een nieuw exemplaar van de `Metered`‑klasse. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [Dispose](../../system.drawing.asposedrawing/metered/dispose/)() | Voert door de toepassing gedefinieerde taken uit die verband houden met het vrijgeven, loslaten of resetten van niet-beheerde bronnen. |
| [SetMeteredKey](../../system.drawing.asposedrawing/metered/setmeteredkey/)(string, string) | Stelt de openbare en privé‑metered‑sleutel in |
| static [GetConsumptionCredit](../../system.drawing.asposedrawing/metered/getconsumptioncredit/)() | Haalt verbruikskrediet op. |
| static [GetConsumptionQuantity](../../system.drawing.asposedrawing/metered/getconsumptionquantity/)() | Haalt de bestandsgrootte van het verbruik op. |

## Voorbeelden

In dit voorbeeld wordt geprobeerd de openbare en privé‑metered‑sleutel in te stellen

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

### Zie ook

* namespace [System.Drawing.AsposeDrawing](../../system.drawing.asposedrawing/)
* assembly [Aspose.Drawing](../../)


