---
title: "Klasse Metered"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "System.Drawing.AsposeDrawing.Metered‑Klasse. Stellt Methoden zum Festlegen des Metered‑Schlüssels bereit"
type: docs
weight: 30
url: /de/net/system.drawing.asposedrawing/metered/
---
## Metered class

Stellt Methoden zum Festlegen eines verbrauchsabhängigen Schlüssels bereit.

```csharp
public sealed class Metered : IDisposable
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [Metered](metered/)() | Initialisiert eine neue Instanz der `Metered`‑Klasse. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [Dispose](../../system.drawing.asposedrawing/metered/dispose/)() | Führt anwendungsspezifische Aufgaben aus, die mit dem Freigeben, Freisetzen oder Zurücksetzen nicht verwalteter Ressourcen verbunden sind. |
| [SetMeteredKey](../../system.drawing.asposedrawing/metered/setmeteredkey/)(string, string) | Setzt den öffentlichen und privaten Metered‑Schlüssel |
| static [GetConsumptionCredit](../../system.drawing.asposedrawing/metered/getconsumptioncredit/)() | Liefert den Verbrauchsguthaben. |
| static [GetConsumptionQuantity](../../system.drawing.asposedrawing/metered/getconsumptionquantity/)() | Liefert die Verbrauchsdateigröße. |

## Beispiele

In diesem Beispiel wird versucht, den gemessenen öffentlichen und privaten Schlüssel festzulegen.

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

### Siehe auch

* namespace [System.Drawing.AsposeDrawing](../../system.drawing.asposedrawing/)
* assembly [Aspose.Drawing](../../)


