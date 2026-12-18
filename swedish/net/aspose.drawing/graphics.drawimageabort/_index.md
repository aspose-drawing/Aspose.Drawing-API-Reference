---
title: "Delegat Graphics.DrawImageAbort"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Tillhandahåller en återuppringningsmetod för att avgöra när DrawImage‑metoden ska avbryta körningen i förtid och sluta rita en bild."
type: docs
weight: 510
url: /sv/net/aspose.drawing/graphics.drawimageabort/
---
## Graphics.DrawImageAbort delegate

Tillhandahåller en återuppringningsmetod för att avgöra när metoden [`DrawImage`](../graphics/drawimage/) ska avbryta körningen i förtid och sluta rita en bild.

```csharp
public delegate bool DrawImageAbort(IntPtr callbackdata);
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| callbackdata | IntPtr | Intern pekare som specificerar data för återuppringningsmetoden. Denna parameter skickas inte av alla överlagringar av [`DrawImage`](../graphics/drawimage/). Du kan testa dess frånvaro genom att kontrollera om värdet är Zero. |

### Returvärde

Denna metod returnerar true om den beslutar att metoden [`DrawImage`](../graphics/drawimage/) ska avbryta körningen i förtid. Annars returnerar den false för att indikera att metoden [`DrawImage`](../graphics/drawimage/) ska fortsätta köras.

### Se även

* class [Graphics](../graphics/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


