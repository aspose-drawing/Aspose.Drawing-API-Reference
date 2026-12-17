---
title: "Classe Metered"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Classe System.Drawing.AsposeDrawing.Metered. Fournit des méthodes pour définir la clé métérée"
type: docs
weight: 30
url: /fr/net/system.drawing.asposedrawing/metered/
---
## Metered class

Fournit des méthodes pour définir la clé mesurée.

```csharp
public sealed class Metered : IDisposable
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [Metered](metered/)() | Initialise une nouvelle instance de la classe `Metered`. |

## Méthodes

| Nom | Description |
| --- | --- |
| [Dispose](../../system.drawing.asposedrawing/metered/dispose/)() | Effectue les tâches définies par l'application associées à la libération, la remise ou la réinitialisation des ressources non gérées. |
| [SetMeteredKey](../../system.drawing.asposedrawing/metered/setmeteredkey/)(string, string) | Définit la clé publique et privée métérée |
| static [GetConsumptionCredit](../../system.drawing.asposedrawing/metered/getconsumptioncredit/)() | Obtient le crédit de consommation. |
| static [GetConsumptionQuantity](../../system.drawing.asposedrawing/metered/getconsumptionquantity/)() | Obtient la taille du fichier de consommation. |

## Exemples

Dans cet exemple, une tentative sera faite de définir la clé publique et privée mesurée.

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

### Voir aussi

* namespace [System.Drawing.AsposeDrawing](../../system.drawing.asposedrawing/)
* assembly [Aspose.Drawing](../../)


