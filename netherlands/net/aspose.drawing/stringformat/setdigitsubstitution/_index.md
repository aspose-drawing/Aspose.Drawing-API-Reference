---
title: "StringFormat.SetDigitSubstitution"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "StringFormat methode. Specificeert de taal en methode die gebruikt worden wanneer lokale cijfers worden vervangen door westerse cijfers"
type: docs
weight: 140
url: /nl/net/aspose.drawing/stringformat/setdigitsubstitution/
---
## StringFormat.SetDigitSubstitution method

Specificeert de taal en methode die moeten worden gebruikt wanneer lokale cijfers worden vervangen door westerse cijfers.

```csharp
public void SetDigitSubstitution(int language, StringDigitSubstitute substitute)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| language | Int32 | Een National Language Support (NLS) taalidentificatie die de taal aangeeft die wordt gebruikt wanneer lokale cijfers worden vervangen door westerse cijfers. Je kunt de LCID‑eigenschap van een CultureInfo‑object doorgeven als de NLS‑taalidentificatie. Bijvoorbeeld, stel dat je een CultureInfo‑object maakt door de tekenreeks `\"ar-EG\"` door te geven aan een CultureInfo‑constructor. Als je de LCID‑eigenschap van dat CultureInfo‑object samen met Traditional doorgeeft aan de Int32,StringDigitSubstitute)‑methode, dan worden Arabisch-Indic cijfers vervangen door westerse cijfers tijdens het weergeven. |
| substitute | StringDigitSubstitute | Een element van de StringDigitSubstitute‑enumeratie dat aangeeft hoe cijfers worden weergegeven. |

### Zie ook

* enum [StringDigitSubstitute](../../stringdigitsubstitute/)
* class [StringFormat](../)
* namespace [Aspose.Drawing](../../stringformat/)
* assembly [Aspose.Drawing.Common](../../../)


