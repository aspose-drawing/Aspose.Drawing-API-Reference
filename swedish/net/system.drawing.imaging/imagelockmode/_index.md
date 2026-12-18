---
title: "Enum ImageLockMode"
second_title: "Aspose.Drawing för .NET API-referens"
description: "System.Drawing.Imaging.ImageLockMode‑enum. Anger flaggor som skickas till flagg‑parametern för LockBits‑metoden. LockBits‑metoden låser en del av en bild så att du kan läsa eller skriva pixeldata."
type: docs
weight: 770
url: /sv/net/system.drawing.imaging/imagelockmode/
---
## ImageLockMode enumeration

Anger flaggor som skickas till flagg‑parametern för [`LockBits`](../../system.drawing/bitmap/lockbits/)‑metoden. [`LockBits`](../../system.drawing/bitmap/lockbits/)‑metoden låser en del av en bild så att du kan läsa eller skriva pixeldata.

```csharp
public enum ImageLockMode
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| ReadOnly | `1` | Anger att en del av bilden är låst för läsning. |
| WriteOnly | `2` | Anger att en del av bilden är låst för skrivning. |
| ReadWrite | `3` | Anger att en del av bilden är låst för läsning eller skrivning. |
| UserInputBuffer | `4` | Anger att bufferten som används för att läsa eller skriva pixeldata allokeras av användaren. Om denna flagga är satt fungerar *flags*-parametern för [`LockBits`](../../system.drawing/bitmap/lockbits/)‑metoden som en inparameter (och eventuellt även som en utparameter). Om flaggan är rensad fungerar *flags*-parametern endast som en utparameter. |

### Se även

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


