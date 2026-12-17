---
title: "StringFormat.SetDigitSubstitution"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "StringFormat-Methode. Gibt die Sprache und Methode an, die verwendet werden soll, wenn lokale Ziffern durch westliche Ziffern ersetzt werden."
type: docs
weight: 140
url: /de/net/aspose.drawing/stringformat/setdigitsubstitution/
---
## StringFormat.SetDigitSubstitution method

Gibt die Sprache und Methode an, die verwendet werden soll, wenn lokale Ziffern durch westliche Ziffern ersetzt werden.

```csharp
public void SetDigitSubstitution(int language, StringDigitSubstitute substitute)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Sprache | Int32 | Ein National Language Support (NLS)-Sprachbezeichner, der die Sprache angibt, die verwendet wird, wenn lokale Ziffern durch westliche Ziffern ersetzt werden. Sie können die LCID‑Eigenschaft eines CultureInfo‑Objekts als NLS‑Sprachbezeichner übergeben. Zum Beispiel, wenn Sie ein CultureInfo‑Objekt erstellen, indem Sie den String `"ar-EG"` an einen CultureInfo‑Konstruktor übergeben. Wenn Sie die LCID‑Eigenschaft dieses CultureInfo‑Objekts zusammen mit Traditional an die Methode Int32,StringDigitSubstitute) übergeben, werden arabisch‑indische Ziffern zur Anzeigezeit durch westliche Ziffern ersetzt. |
| ersetzen | StringDigitSubstitute | Ein Element der StringDigitSubstitute‑Aufzählung, das festlegt, wie Ziffern angezeigt werden. |

### Siehe auch

* enum [StringDigitSubstitute](../../stringdigitsubstitute/)
* class [StringFormat](../)
* namespace [Aspose.Drawing](../../stringformat/)
* assembly [Aspose.Drawing.Common](../../../)


