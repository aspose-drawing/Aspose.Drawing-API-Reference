---
title: "Klass Icon"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Aspose.Drawing.Icon-klass. Representerar en Windows-ikon som är en liten bitmap-bild som används för att representera ett objekt. Ikoner kan betraktas som transparenta bitmaps även om deras storlek bestäms av systemet"
type: docs
weight: 540
url: /sv/net/aspose.drawing/icon/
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
| [Icon](icon/#constructor)(Icon, Size) | Initierar en ny instans av `Icon`-klassen och försöker hitta en version av ikonen som matchar den begärda storleken. |
| [Icon](icon/#constructor_3)(Stream, Size) | Initierar en ny instans av `Icon`-klassen med den angivna storleken från den angivna strömmen. |
| [Icon](icon/#constructor_6)(string, Size) | Initierar en ny instans av `Icon`-klassen med den angivna storleken från den angivna filen. |
| [Icon](icon/#constructor_8)(Type, string) | Initierar en ny instans av `Icon`-klassen från en resurs i den angivna samlingen. |
| [Icon](icon/#constructor_1)(Icon, int, int) | Initierar en ny instans av `Icon`-klassen och försöker hitta en version av ikonen som matchar den begärda storleken.. |
| [Icon](icon/#constructor_4)(Stream, int, int) | Initierar en ny instans av `Icon`-klassen från den angivna datastreamen och med den angivna bredden och höjden. |
| [Icon](icon/#constructor_7)(string, int, int) | Initierar en ny instans av `Icon`-klassen med den angivna bredden och höjden från den angivna filen. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Handle](../../aspose.drawing/icon/handle/) { get; } | Hämtar handtaget för denna Icon. Detta är inte en kopia av handtaget; frigör det inte. |
| [Height](../../aspose.drawing/icon/height/) { get; } | Hämtar höjden på denna Icon. |
| [Size](../../aspose.drawing/icon/size/) { get; } | Hämtar storleken på denna Icon. |
| [Width](../../aspose.drawing/icon/width/) { get; } | Hämtar bredden på denna Icon. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [ExtractAssociatedIcon](../../aspose.drawing/icon/extractassociatedicon/)(string) | Returnerar en ikonrepresentation av en bild som finns i den angivna filen. |
| static [FromHandle](../../aspose.drawing/icon/fromhandle/)(IntPtr) | Skapar en GDI+-ikon från det angivna Windows-handtaget till en ikon (HICON). |
| [Clone](../../aspose.drawing/icon/clone/)() | Klonar ikonen och skapar en duplicerad bild. |
| [Dispose](../../aspose.drawing/icon/dispose/)() | Utför applikationsdefinierade uppgifter som är relaterade till att frigöra, släppa eller återställa ohanterade resurser. |
| [Save](../../aspose.drawing/icon/save/)(Stream) | Sparar denna Icon till den angivna utdata‑strömmen. |
| [ToBitmap](../../aspose.drawing/icon/tobitmap/)() | Konverterar denna Icon till en GDI+-bitmap. |
| override [ToString](../../aspose.drawing/icon/tostring/)() | Hämtar en människoläsbar sträng som beskriver ikonen. |

### Se även

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


