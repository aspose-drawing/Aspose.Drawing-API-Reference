---
title: "Enum StringFormatFlags"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Aspose.Drawing.StringFormatFlags enum. Specificeert de weergave‑ en lay-outinformatie voor tekstreeksen."
type: docs
weight: 1100
url: /nl/net/aspose.drawing/stringformatflags/
---
## StringFormatFlags enumeration

Specificeert de weergave‑ en lay‑outinformatie voor tekstreeksen.

```csharp
[Flags]
public enum StringFormatFlags
```

### Waarden

| Naam | Waarde | Beschrijving |
| --- | --- | --- |
| DirectionRightToLeft | `1` | Tekst wordt van rechts naar links weergegeven. |
| DirectionVertical | `2` | Tekst is verticaal uitgelijnd. |
| FitBlackBox | `4` | Deel van tekens mogen buiten de lay-outrechthoek van de string uitsteken. Standaard worden tekens opnieuw gepositioneerd om overhang te voorkomen. |
| DisplayFormatControl | `20` | Controlekarakters zoals het links-naar-rechts‑teken worden in de uitvoer weergegeven met een representatieve glyf. |
| NoFontFallback | `400` | Terugvallen op alternatieve lettertypen voor tekens die niet worden ondersteund door het opgegeven lettertype is uitgeschakeld. Ontbrekende tekens worden weergegeven met de ontbrekende glyf van het lettertype, meestal een open vierkant. |
| MeasureTrailingSpaces | `800` | Bevat de afsluitende spatie aan het einde van elke regel. Standaard sluit de grensrechthoek die door de MeasureString‑methode wordt geretourneerd de spatie aan het einde van elke regel uit. Stel deze vlag in om die spatie bij de meting op te nemen. |
| NoWrap | `1000` | Tekstomloop tussen regels bij opmaken binnen een rechthoek is uitgeschakeld. Deze vlag wordt geïmpliceerd wanneer een punt wordt doorgegeven in plaats van een rechthoek, of wanneer de opgegeven rechthoek een nul regel lengte heeft. |
| LineLimit | `2000` | Alleen volledige regels worden geplaatst in de opmaakrechthoek. Standaard gaat de lay-out door tot het einde van de tekst, of tot er geen regels meer zichtbaar zijn als gevolg van afsnijden, afhankelijk van wat het eerst gebeurt. Merk op dat de standaardinstellingen toestaan dat de laatste regel gedeeltelijk wordt verborgen door een opmaakrechthoek die geen geheel veelvoud van de regelhoogte is. Om ervoor te zorgen dat alleen volledige regels zichtbaar zijn, specificeer deze waarde en zorg ervoor dat u een opmaakrechthoek opgeeft die minstens zo hoog is als de hoogte van één regel. |
| NoClip | `4000` | Uitschietende delen van glyphs, en niet-omgeslagen tekst die buiten de opmaakrechthoek komt, mogen worden weergegeven. Standaard worden alle tekst- en glyph‑delen die buiten de opmaakrechthoek komen, afgesneden. |

### Zie ook

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


