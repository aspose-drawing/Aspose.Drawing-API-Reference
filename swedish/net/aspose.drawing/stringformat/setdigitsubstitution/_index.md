---
title: "StringFormat.SetDigitSubstitution"
second_title: "Aspose.Drawing för .NET API-referens"
description: "StringFormat metod. Anger språket och metoden som ska användas när lokala siffror ersätts med västerländska siffror."
type: docs
weight: 140
url: /sv/net/aspose.drawing/stringformat/setdigitsubstitution/
---
## StringFormat.SetDigitSubstitution method

Anger språket och metoden som ska användas när lokala siffror ersätts med västerländska siffror.

```csharp
public void SetDigitSubstitution(int language, StringDigitSubstitute substitute)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| språk | Int32 | Ett National Language Support (NLS)-språkidentifierare som identifierar språket som ska användas när lokala siffror ersätts med västerländska siffror. Du kan skicka LCID‑egenskapen för ett CultureInfo‑objekt som NLS‑språkidentifierare. Till exempel, anta att du skapar ett CultureInfo‑objekt genom att skicka strängen `"ar-EG"` till en CultureInfo‑konstruktor. Om du skickar LCID‑egenskapen för det CultureInfo‑objektet tillsammans med Traditional till metoden Int32,StringDigitSubstitute) så kommer arabiskt‑indiska siffror att ersättas med västerländska siffror vid visning. |
| substituera | StringDigitSubstitute | Ett element i StringDigitSubstitute‑enumerationen som anger hur siffror visas. |

### Se även

* enum [StringDigitSubstitute](../../stringdigitsubstitute/)
* class [StringFormat](../)
* namespace [Aspose.Drawing](../../stringformat/)
* assembly [Aspose.Drawing.Common](../../../)


