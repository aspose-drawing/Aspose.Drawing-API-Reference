---
title: "StringFormat.SetDigitSubstitution"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Metodo StringFormat. Specifica la lingua e il metodo da utilizzare quando le cifre locali sono sostituite alle cifre occidentali"
type: docs
weight: 140
url: /it/net/aspose.drawing/stringformat/setdigitsubstitution/
---
## StringFormat.SetDigitSubstitution method

Specifica la lingua e il metodo da utilizzare quando le cifre locali vengono sostituite con quelle occidentali.

```csharp
public void SetDigitSubstitution(int language, StringDigitSubstitute substitute)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| lingua | Int32 | Un identificatore di lingua del National Language Support (NLS) che identifica la lingua da utilizzare quando le cifre locali sono sostituite alle cifre occidentali. È possibile passare la proprietà LCID di un oggetto CultureInfo come identificatore di lingua NLS. Ad esempio, supponiamo di creare un oggetto CultureInfo passando la stringa `\"ar-EG\"` al costruttore di CultureInfo. Se si passa la proprietà LCID di tale oggetto CultureInfo insieme a Traditional al metodo Int32,StringDigitSubstitute) , allora le cifre arabo-indiane saranno sostituite alle cifre occidentali al momento della visualizzazione. |
| sostituzione | StringDigitSubstitute | Un elemento dell'enumerazione StringDigitSubstitute che specifica come vengono visualizzate le cifre. |

### Vedi anche

* enum [StringDigitSubstitute](../../stringdigitsubstitute/)
* class [StringFormat](../)
* namespace [Aspose.Drawing](../../stringformat/)
* assembly [Aspose.Drawing.Common](../../../)


