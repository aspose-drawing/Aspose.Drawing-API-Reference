---
title: "Delegate Graphics.DrawImageAbort"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Biedt een callback‑methode om te bepalen wanneer de DrawImage‑methode de uitvoering voortijdig moet annuleren en stoppen met het tekenen van een afbeelding."
type: docs
weight: 510
url: /nl/net/aspose.drawing/graphics.drawimageabort/
---
## Graphics.DrawImageAbort delegate

Biedt een callback‑methode om te bepalen wanneer de methode [`DrawImage`](../graphics/drawimage/) de uitvoering voortijdig moet annuleren en stoppen met het tekenen van een afbeelding.

```csharp
public delegate bool DrawImageAbort(IntPtr callbackdata);
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| callbackdata | IntPtr | Interne pointer die gegevens specificeert voor de callback‑methode. Deze parameter wordt niet door alle overloads van [`DrawImage`](../graphics/drawimage/) doorgegeven. U kunt de afwezigheid testen door te controleren op de waarde Zero. |

### Retourwaarde

Deze methode retourneert true als wordt besloten dat de methode [`DrawImage`](../graphics/drawimage/) de uitvoering voortijdig moet stoppen. Anders retourneert het false om aan te geven dat de methode [`DrawImage`](../graphics/drawimage/) de uitvoering moet voortzetten.

### Zie ook

* class [Graphics](../graphics/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


