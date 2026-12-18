---
title: "Enum ImageLockMode"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Aspose.Drawing.Imaging.ImageLockMode enum. Anger flaggor som skickas till flagg‑parametern i LockBits‑metoden. LockBits‑metoden låser en del av en bild så att du kan läsa eller skriva pixeldata"
type: docs
weight: 750
url: /sv/net/aspose.drawing.imaging/imagelockmode/
---
## ImageLockMode enumeration

Anger flaggor som skickas till flagg‑parametern i [`LockBits`](../../aspose.drawing/bitmap/lockbits/)‑metoden. [`LockBits`](../../aspose.drawing/bitmap/lockbits/)‑metoden låser en del av en bild så att du kan läsa eller skriva pixeldata.

```csharp
public enum ImageLockMode
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| ReadOnly | `1` | Anger att en del av bilden är låst för läsning. |
| WriteOnly | `2` | Anger att en del av bilden är låst för skrivning. |
| ReadWrite | `3` | Anger att en del av bilden är låst för läsning eller skrivning. |
| UserInputBuffer | `4` | Anger att bufferten som används för att läsa eller skriva pixeldata allokeras av användaren. Om denna flagga är satt, fungerar *flags*-parametern i [`LockBits`](../../aspose.drawing/bitmap/lockbits/)‑metoden som en inparameter (och eventuellt som en utparameter). Om flaggan rensas, fungerar *flags*-parametern endast som en utparameter. |

### Se även

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


