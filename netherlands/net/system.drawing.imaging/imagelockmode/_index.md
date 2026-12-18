---
title: "Enum ImageLockMode"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "System.Drawing.Imaging.ImageLockMode enum. Specificeert vlaggen die worden doorgegeven aan de flags‑parameter van de LockBits‑methode. De LockBits‑methode vergrendelt een deel van een afbeelding zodat u de pixelgegevens kunt lezen of schrijven."
type: docs
weight: 770
url: /nl/net/system.drawing.imaging/imagelockmode/
---
## ImageLockMode enumeration

Specificeert vlaggen die worden doorgegeven aan de flags‑parameter van de [`LockBits`](../../system.drawing/bitmap/lockbits/) methode. De [`LockBits`](../../system.drawing/bitmap/lockbits/) methode vergrendelt een deel van een afbeelding zodat u de pixelgegevens kunt lezen of schrijven.

```csharp
public enum ImageLockMode
```

### Waarden

| Naam | Waarde | Beschrijving |
| --- | --- | --- |
| ReadOnly | `1` | Specificeert dat een deel van de afbeelding is vergrendeld voor lezen. |
| WriteOnly | `2` | Specificeert dat een deel van de afbeelding is vergrendeld voor schrijven. |
| ReadWrite | `3` | Specificeert dat een deel van de afbeelding is vergrendeld voor lezen of schrijven. |
| UserInputBuffer | `4` | Specificeert dat de buffer die wordt gebruikt voor het lezen of schrijven van pixelgegevens door de gebruiker wordt toegewezen. Als deze vlag is ingesteld, dient de *flags*-parameter van de [`LockBits`](../../system.drawing/bitmap/lockbits/) methode als een invoerparameter (en mogelijk als een uitvoerparameter). Als deze vlag wordt gewist, dient de *flags*-parameter alleen als een uitvoerparameter. |

### Zie ook

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


