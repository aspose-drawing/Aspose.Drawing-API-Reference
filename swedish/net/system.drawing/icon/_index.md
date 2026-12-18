---
title: "Klass Icon"
second_title: "Aspose.Drawing för .NET API-referens"
description: "System.Drawing.Icon-klass. Representerar en Windows‑ikon som är en liten bitmap‑bild som används för att representera ett objekt. Ikoner kan betraktas som transparenta bitmapar även om deras storlek bestäms av systemet."
type: docs
weight: 560
url: /sv/net/system.drawing/icon/
---
## Icon class

Representerar en Windows-ikon, som är en liten bitmap-bild som används för att representera ett objekt. Ikoner kan betraktas som transparenta bitmaps, även om deras storlek bestäms av systemet.

```csharp
public sealed class Icon : ICloneable, IDisposable, ISerializable
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [Icon](icon/#constructor_2)(Stream) | Initierar en ny instans av `Icon`-klassen från den angivna datastreamen. |
| [Icon](icon/#constructor_5)(string) | Initierar en ny instans av `Icon`-klassen från det angivna filnamnet. |
| [Icon](icon/#constructor_1)(Icon, Size) | Initierar en ny instans av `Icon`-klassen och försöker hitta en version av ikonen som matchar den begärda storleken. |
| [Icon](icon/#constructor_4)(Stream, Size) | Initierar en ny instans av `Icon`-klassen med den angivna storleken från den angivna strömmen. |
| [Icon](icon/#constructor_7)(string, Size) | Initierar en ny instans av `Icon`-klassen med den angivna storleken från den angivna filen. |
| [Icon](icon/#constructor_8)(Type, string) | Initierar en ny instans av `Icon`-klassen från en resurs i den angivna samlingen. |
| [Icon](icon/#constructor)(Icon, int, int) | Initierar en ny instans av `Icon`-klassen och försöker hitta en version av ikonen som matchar den begärda storleken.. |
| [Icon](icon/#constructor_3)(Stream, int, int) | Initierar en ny instans av `Icon`-klassen från den angivna datastreamen och med den angivna bredden och höjden. |
| [Icon](icon/#constructor_6)(string, int, int) | Initierar en ny instans av `Icon`-klassen med den angivna bredden och höjden från den angivna filen. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Handle](../../system.drawing/icon/handle/) { get; } | Hämtar handtaget för denna Icon. Detta är inte en kopia av handtaget; frigör det inte. |
| [Height](../../system.drawing/icon/height/) { get; } | Hämtar höjden på denna Icon. |
| [Size](../../system.drawing/icon/size/) { get; } | Hämtar storleken på denna Icon. |
| [Width](../../system.drawing/icon/width/) { get; } | Hämtar bredden på denna Icon. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [ExtractAssociatedIcon](../../system.drawing/icon/extractassociatedicon/)(string) | Returnerar en ikonrepresentation av en bild som finns i den angivna filen. |
| static [FromHandle](../../system.drawing/icon/fromhandle/)(IntPtr) | Skapar en GDI+-ikon från det angivna Windows-handtaget till en ikon (HICON). |
| [Clone](../../system.drawing/icon/clone/)() | Klonar ikonen och skapar en duplicerad bild. |
| [Dispose](../../system.drawing/icon/dispose/)() | Utför applikationsdefinierade uppgifter som är relaterade till att frigöra, släppa eller återställa ohanterade resurser. |
| [Save](../../system.drawing/icon/save/)(Stream) | Sparar denna Icon till den angivna utdata‑strömmen. |
| [ToBitmap](../../system.drawing/icon/tobitmap/)() | Konverterar denna Icon till en GDI+-bitmap. |
| override [ToString](../../system.drawing/icon/tostring/)() | Hämtar en människoläsbar sträng som beskriver ikonen. |

### Se även

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


