---
title: "Enum CopyPixelOperation"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Aspose.Drawing.CopyPixelOperation enum. Bepaalt hoe de bronkleur in een copy‑pixel‑operatie wordt gecombineerd met de doellkleur om een eindkleur te verkrijgen"
type: docs
weight: 90
url: /nl/net/aspose.drawing/copypixeloperation/
---
## CopyPixelOperation enumeration

Bepaalt hoe de bronkleur in een kopieer-pixeloperatie wordt gecombineerd met de doelkleur om een eindkleur te verkrijgen.

```csharp
public enum CopyPixelOperation
```

### Waarden

| Naam | Waarde | Beschrijving |
| --- | --- | --- |
| NoMirrorBitmap | `-2147483648` | De bitmap is niet gespiegeld. |
| Blackness | `66` | Het doelgebied wordt gevuld met de kleur die geassocieerd is met index 0 in het fysieke palet. (Deze kleur is zwart voor het standaard fysieke palet.) |
| NotSourceErase | `1114278` | De bron- en doelkleuren worden gecombineerd met de Booleaanse `OR`-operator, waarna de resulterende kleur wordt geïnverteerd. |
| NotSourceCopy | `3342344` | Het geïnverteerde brongebied wordt gekopieerd naar het doel. |
| SourceErase | `4457256` | De geïnverteerde kleuren van het doelgebied worden gecombineerd met de kleuren van het brongebied met de Booleaanse `AND`-operator. |
| DestinationInvert | `5570569` | Het doelgebied wordt geïnverteerd. |
| PatInvert | `5898313` | De kleuren van de momenteel geselecteerde brush in de destination device context worden gecombineerd met de kleuren van het doel met de Booleaanse `XOR`-operator. |
| SourceInvert | `6684742` | De kleuren van de bron- en doelgebieden worden gecombineerd met de Booleaanse `XOR`-operator. |
| SourceAnd | `8913094` | De kleuren van de bron- en doelgebieden worden gecombineerd met de Booleaanse `AND`-operator. |
| MergePaint | `12255782` | De kleuren van het geïnverteerde brongebied worden samengevoegd met de kleuren van het doelgebied door gebruik te maken van de Booleaanse `OR`-operator. |
| MergeCopy | `12583114` | De kleuren van het brongebied worden samengevoegd met de kleuren van de geselecteerde penseel van de doelapparaatcontext met behulp van de Booleaanse `AND`-operator. |
| SourceCopy | `13369376` | Het brongebied wordt rechtstreeks gekopieerd naar het doelgebied. |
| SourcePaint | `15597702` | De kleuren van het bron- en doelgebied worden gecombineerd met behulp van de Booleaanse `OR`-operator. |
| PatCopy | `15728673` | Het momenteel geselecteerde penseel in de doelapparaatcontext wordt gekopieerd naar de doelbitmap. |
| PatPaint | `16452105` | De kleuren van het momenteel geselecteerde penseel in de doelapparaatcontext worden gecombineerd met de kleuren van het omgekeerde brongebied met behulp van de Booleaanse `OR`-operator. Het resultaat van deze bewerking wordt gecombineerd met de kleuren van het doelgebied met behulp van de Booleaanse `OR`-operator. |
| Whiteness | `16711778` | Het doelgebied wordt gevuld met de kleur die geassocieerd is met index 1 in het fysieke palet. (Deze kleur is wit voor het standaard fysieke palet.) |
| CaptureBlt | `1073741824` | Vensters die bovenop uw venster worden gestapeld, worden opgenomen in de resulterende afbeelding. Standaard bevat de afbeelding alleen uw venster. Merk op dat dit over het algemeen niet kan worden gebruikt voor het afdrukken van apparaatcontexten. |

### Zie ook

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


