---
title: "StringFormat.DigitSubstitutionLanguage"
second_title: "Aspose.Drawing för .NET API-referens"
description: "StringFormat‑egenskap. Hämtar språket som används när lokala siffror ersätts med västerländska siffror."
type: docs
weight: 50
url: /sv/net/aspose.drawing/stringformat/digitsubstitutionlanguage/
---
## StringFormat.DigitSubstitutionLanguage property

Hämtar språket som används när lokala siffror ersätts med västerländska siffror.

```csharp
public int DigitSubstitutionLanguage { get; }
```

### Returvärde

Ett National Language Support (NLS)-språkidentifierare som identifierar det språk som ska användas när lokala siffror ersätts med västerländska siffror. Du kan skicka LCID‑egenskapen för ett CultureInfo‑objekt som NLS‑språkidentifierare. Till exempel, anta att du skapar ett CultureInfo‑objekt genom att skicka strängen "ar-EG" till en CultureInfo‑konstruktor. Om du skickar LCID‑egenskapen för det CultureInfo‑objektet tillsammans med .Traditional till metoden [`SetDigitSubstitution`](../setdigitsubstitution/) så kommer arabiskt‑indiska siffror att ersättas med västerländska siffror vid visning.

### Se även

* class [StringFormat](../)
* namespace [Aspose.Drawing](../../stringformat/)
* assembly [Aspose.Drawing.Common](../../../)


