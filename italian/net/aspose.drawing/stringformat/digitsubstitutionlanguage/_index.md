---
title: "StringFormat.DigitSubstitutionLanguage"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "StringFormat proprietà. Restituisce la lingua utilizzata quando le cifre locali sono sostituite con cifre occidentali"
type: docs
weight: 50
url: /it/net/aspose.drawing/stringformat/digitsubstitutionlanguage/
---
## StringFormat.DigitSubstitutionLanguage property

Ottiene la lingua utilizzata quando le cifre locali vengono sostituite con quelle occidentali.

```csharp
public int DigitSubstitutionLanguage { get; }
```

### Valore di ritorno

Un identificatore di lingua National Language Support (NLS) che identifica la lingua da utilizzare quando le cifre locali sono sostituite con cifre occidentali. È possibile passare la proprietà LCID di un oggetto CultureInfo come identificatore di lingua NLS. Ad esempio, supponiamo di creare un oggetto CultureInfo passando la stringa "ar-EG" al costruttore di CultureInfo. Se si passa la proprietà LCID di tale oggetto CultureInfo insieme a .Traditional al metodo [`SetDigitSubstitution`](../setdigitsubstitution/), le cifre arabo-indiane saranno sostituite alle cifre occidentali al momento della visualizzazione.

### Vedi anche

* class [StringFormat](../)
* namespace [Aspose.Drawing](../../stringformat/)
* assembly [Aspose.Drawing.Common](../../../)


