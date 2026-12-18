---
title: "Klasse Metered"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Aspose.Drawing.Metered class. Biedt methoden om een metered‑sleutel in te stellen"
type: docs
weight: 870
url: /nl/net/aspose.drawing/metered/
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
| [Dispose](../../aspose.drawing/metered/dispose/)() | Voert door de toepassing gedefinieerde taken uit die verband houden met het vrijgeven, loslaten of resetten van niet-beheerde bronnen. |
| [SetMeteredKey](../../aspose.drawing/metered/setmeteredkey/)(string, string) | Stelt de openbare en privé‑metered‑sleutel in |
| static [GetConsumptionCredit](../../aspose.drawing/metered/getconsumptioncredit/)() | Haalt verbruikskrediet op. |
| static [GetConsumptionQuantity](../../aspose.drawing/metered/getconsumptionquantity/)() | Haalt de bestandsgrootte van het verbruik op. |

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

het component‑jar‑bestand:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### Zie ook

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


