---
title: "Klass FontFamily"
second_title: "Aspose.Drawing för .NET API-referens"
description: "System.Drawing.FontFamily-klass. Definierar en grupp av typsnitt med en liknande grunddesign och vissa variationer i stilar. Denna klass kan inte ärvas"
type: docs
weight: 500
url: /sv/net/system.drawing/fontfamily/
---
## FontFamily class

Definierar en grupp av teckensnitt med en liknande grunddesign och vissa variationer i stilar. Denna klass kan inte ärvas.

```csharp
public sealed class FontFamily : IDisposable
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [FontFamily](fontfamily/#constructor)(string) | Initierar en ny instans av klassen `FontFamily` med det angivna namnet. |
| [FontFamily](fontfamily/#constructor_1)(string, FontCollection) | Initierar en ny instans av klassen `FontFamily`. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| static [GenericMonospace](../../system.drawing/fontfamily/genericmonospace/) { get; } | Hämtar en generisk monospaced FontFamily. |
| static [GenericSansSerif](../../system.drawing/fontfamily/genericsansserif/) { get; } | Hämtar ett generiskt sans serif FontFamily-objekt. |
| static [GenericSerif](../../system.drawing/fontfamily/genericserif/) { get; } | Hämtar en generisk serif FontFamily. |
| [Name](../../system.drawing/fontfamily/name/) { get; } | Hämtar namnet på denna FontFamily. |
| static [Families](../../system.drawing/fontfamily/families/) { get; } | Hämtar en array som innehåller alla FontFamily-objekt som är associerade med det aktuella grafik‑kontextet. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Dispose](../../system.drawing/fontfamily/dispose/)() | Frigör alla resurser som används av denna FontFamily. |
| override [Equals](../../system.drawing/fontfamily/equals/)(object) | Anger om det angivna objektet är en FontFamily och är identisk med denna FontFamily. |
| [GetCellAscent](../../system.drawing/fontfamily/getcellascent/)(FontStyle) | Returnerar cellens uppstigning, i designenheter, för FontFamily för den angivna stilen. |
| [GetCellDescent](../../system.drawing/fontfamily/getcelldescent/)(FontStyle) | Returnerar cellens nedstigning, i designenheter, för FontFamily för den angivna stilen. |
| [GetEmHeight](../../system.drawing/fontfamily/getemheight/)(FontStyle) | Hämtar höjden, i teckensnittets designenheter, för EM‑kvadraten för den angivna stilen. |
| override [GetHashCode](../../system.drawing/fontfamily/gethashcode/)() | Hämtar en hash‑kod för denna FontFamily. |
| [GetLineSpacing](../../system.drawing/fontfamily/getlinespacing/)(FontStyle) | Returnerar radavståndet, i designenheter, för FontFamily för den angivna stilen. Radavståndet är det vertikala avståndet mellan baslinjerna för två på varandra följande textrader. |
| [GetName](../../system.drawing/fontfamily/getname/)(int) | Returnerar namnet, på det angivna språket, för denna FontFamily. |
| [IsStyleAvailable](../../system.drawing/fontfamily/isstyleavailable/)(FontStyle) | Anger om den angivna FontStyle‑enumerationen är tillgänglig. |

### Se även

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


