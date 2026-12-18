---
title: "Klasse FontFamily"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "System.Drawing.FontFamily-klasse. Definieert een groep lettertypen met een vergelijkbaar basisontwerp en bepaalde variaties in stijlen. Deze klasse kan niet worden geërfd."
type: docs
weight: 500
url: /nl/net/system.drawing/fontfamily/
---
## FontFamily class

Definieert een groep lettertypen met een vergelijkbaar basisontwerp en bepaalde variaties in stijlen. Deze klasse kan niet worden geërfd.

```csharp
public sealed class FontFamily : IDisposable
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [FontFamily](fontfamily/#constructor)(string) | Initialiseert een nieuw exemplaar van de `FontFamily` class met de opgegeven naam. |
| [FontFamily](fontfamily/#constructor_1)(string, FontCollection) | Initialiseert een nieuw exemplaar van de `FontFamily` class. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| static [GenericMonospace](../../system.drawing/fontfamily/genericmonospace/) { get; } | Haalt een generieke monospace FontFamily op. |
| static [GenericSansSerif](../../system.drawing/fontfamily/genericsansserif/) { get; } | Haalt een generiek sans serif FontFamily-object op. |
| static [GenericSerif](../../system.drawing/fontfamily/genericserif/) { get; } | Haalt een generieke serif FontFamily op. |
| [Name](../../system.drawing/fontfamily/name/) { get; } | Haalt de naam van deze FontFamily op. |
| static [Families](../../system.drawing/fontfamily/families/) { get; } | Haalt een array op die alle FontFamily-objecten bevat die zijn gekoppeld aan de huidige grafische context. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [Dispose](../../system.drawing/fontfamily/dispose/)() | Geeft alle resources vrij die door deze FontFamily worden gebruikt. |
| override [Equals](../../system.drawing/fontfamily/equals/)(object) | Geeft aan of het opgegeven object een FontFamily is en identiek is aan deze FontFamily. |
| [GetCellAscent](../../system.drawing/fontfamily/getcellascent/)(FontStyle) | Retourneert de celstijging, in ontwerpeenheden, van de FontFamily van de opgegeven stijl. |
| [GetCellDescent](../../system.drawing/fontfamily/getcelldescent/)(FontStyle) | Retourneert de celafdaling, in ontwerpeenheden, van de FontFamily van de opgegeven stijl. |
| [GetEmHeight](../../system.drawing/fontfamily/getemheight/)(FontStyle) | Haalt de hoogte, in lettertype-ontwerpeenheden, van het EM-kwadraat op voor de opgegeven stijl. |
| override [GetHashCode](../../system.drawing/fontfamily/gethashcode/)() | Haalt een hashcode op voor deze FontFamily. |
| [GetLineSpacing](../../system.drawing/fontfamily/getlinespacing/)(FontStyle) | Retourneert de regelafstand, in ontwerpeenheden, van de FontFamily van de opgegeven stijl. De regelafstand is de verticale afstand tussen de basislijnen van twee opeenvolgende tekstregels. |
| [GetName](../../system.drawing/fontfamily/getname/)(int) | Retourneert de naam, in de opgegeven taal, van deze FontFamily. |
| [IsStyleAvailable](../../system.drawing/fontfamily/isstyleavailable/)(FontStyle) | Geeft aan of de opgegeven FontStyle-enumeratie beschikbaar is. |

### Zie ook

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


