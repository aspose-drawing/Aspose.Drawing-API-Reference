---
title: "Klasse Icon"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Aspose.Drawing.Icon class. Vertegenwoordigt een Windows‑pictogram dat een klein bitmap‑beeld is dat wordt gebruikt om een object weer te geven. Pictogrammen kunnen worden beschouwd als transparante bitmaps, hoewel hun grootte door het systeem wordt bepaald."
type: docs
weight: 540
url: /nl/net/aspose.drawing/icon/
---
## Icon class

Stelt een Windows-pictogram voor, een kleine bitmap-afbeelding die wordt gebruikt om een object weer te geven. Pictogrammen kunnen worden beschouwd als transparante bitmaps, hoewel hun grootte door het systeem wordt bepaald.

```csharp
public sealed class Icon : ICloneable, IDisposable, ISerializable
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Icon](icon/#constructor_2)(Stream) | Initialiseert een nieuw exemplaar van de `Icon`-klasse vanuit de opgegeven gegevensstroom. |
| [Icon](icon/#constructor_5)(string) | Initialiseert een nieuw exemplaar van de `Icon`-klasse vanuit de opgegeven bestandsnaam. |
| [Icon](icon/#constructor)(Icon, Size) | Initialiseert een nieuw exemplaar van de `Icon`-klasse en probeert een versie van het pictogram te vinden die overeenkomt met de gevraagde grootte. |
| [Icon](icon/#constructor_3)(Stream, Size) | Initialiseert een nieuw exemplaar van de `Icon`-klasse van de opgegeven grootte vanuit de opgegeven stream. |
| [Icon](icon/#constructor_6)(string, Size) | Initialiseert een nieuw exemplaar van de `Icon`-klasse van de opgegeven grootte vanuit het opgegeven bestand. |
| [Icon](icon/#constructor_8)(Type, string) | Initialiseert een nieuw exemplaar van de `Icon`-klasse vanuit een resource in de opgegeven assembly. |
| [Icon](icon/#constructor_1)(Icon, int, int) | Initialiseert een nieuw exemplaar van de `Icon`-klasse en probeert een versie van het pictogram te vinden die overeenkomt met de gevraagde grootte. |
| [Icon](icon/#constructor_4)(Stream, int, int) | Initialiseert een nieuw exemplaar van de `Icon`-klasse vanuit de opgegeven datastroom en met de opgegeven breedte en hoogte. |
| [Icon](icon/#constructor_7)(string, int, int) | Initialiseert een nieuw exemplaar van de `Icon`-klasse met de opgegeven breedte en hoogte vanuit het opgegeven bestand. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Handle](../../aspose.drawing/icon/handle/) { get; } | Haalt de handle op voor dit Icon. Dit is geen kopie van de handle; maak deze niet vrij. |
| [Height](../../aspose.drawing/icon/height/) { get; } | Haalt de hoogte op van dit Icon. |
| [Size](../../aspose.drawing/icon/size/) { get; } | Haalt de grootte op van dit Icon. |
| [Width](../../aspose.drawing/icon/width/) { get; } | Haalt de breedte op van dit Icon. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| static [ExtractAssociatedIcon](../../aspose.drawing/icon/extractassociatedicon/)(string) | Retourneert een pictogramrepresentatie van een afbeelding die zich bevindt in het opgegeven bestand. |
| static [FromHandle](../../aspose.drawing/icon/fromhandle/)(IntPtr) | Maakt een GDI+ Icon aan vanuit de opgegeven Windows-handle naar een pictogram (HICON). |
| [Clone](../../aspose.drawing/icon/clone/)() | Kloont het Icon en maakt een duplicaatafbeelding. |
| [Dispose](../../aspose.drawing/icon/dispose/)() | Voert door de toepassing gedefinieerde taken uit die verband houden met het vrijgeven, loslaten of resetten van niet-beheerde bronnen. |
| [Save](../../aspose.drawing/icon/save/)(Stream) | Slaat dit Icon op in de opgegeven uitvoer‑Stream. |
| [ToBitmap](../../aspose.drawing/icon/tobitmap/)() | Converteert dit Icon naar een GDI+ Bitmap. |
| override [ToString](../../aspose.drawing/icon/tostring/)() | Haalt een menselijk leesbare tekenreeks op die het Icon beschrijft. |

### Zie ook

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


