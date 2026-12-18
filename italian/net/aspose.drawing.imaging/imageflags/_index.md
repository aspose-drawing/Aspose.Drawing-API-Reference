---
title: "Enum ImageFlags"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Aspose.Drawing.Imaging.ImageFlags enum. Specifica gli attributi dei dati pixel contenuti in un oggetto Image. La proprietà Flags restituisce un membro di questa enumerazione. Questa enumerazione ha un attributo FlagsAttribute che consente una combinazione bitwise dei suoi valori membri."
type: docs
weight: 730
url: /it/net/aspose.drawing.imaging/imageflags/
---
## ImageFlags enumeration

Specifica gli attributi dei dati pixel contenuti in un oggetto [`Image`](../../aspose.drawing/image/). La proprietà Flags restituisce un membro di questa enumerazione. Questa enumerazione ha un attributo FlagsAttribute che consente una combinazione bitwise dei suoi valori membri.

```csharp
[Flags]
public enum ImageFlags
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| None | `0` | Non ci sono informazioni sul formato. |
| Scalable | `1` | I dati pixel sono scalabili. |
| HasAlpha | `2` | I dati pixel contengono informazioni alfa. |
| HasTranslucent | `4` | Specifica che i dati pixel hanno valori alfa diversi da 0 (trasparente) e 255 (opaco). |
| PartiallyScalable | `8` | I dati pixel sono parzialmente scalabili, ma ci sono alcune limitazioni. |
| ColorSpaceRgb | `10` | I dati dei pixel utilizzano uno spazio colore RGB. |
| ColorSpaceCmyk | `20` | I dati dei pixel utilizzano uno spazio colore CMYK. |
| ColorSpaceGray | `40` | I dati dei pixel sono in scala di grigi. |
| ColorSpaceYcbcr | `80` | Specifica che l'immagine è memorizzata usando uno spazio colore YCBCR. |
| ColorSpaceYcck | `100` | Specifica che l'immagine è memorizzata usando uno spazio colore YCCK. |
| HasRealDpi | `1000` | Specifica che le informazioni sui punti per pollice sono memorizzate nell'immagine. |
| HasRealPixelSize | `2000` | Specifica che la dimensione del pixel è memorizzata nell'immagine. |
| ReadOnly | `10000` | I dati dei pixel sono di sola lettura. |
| Caching | `20000` | I dati dei pixel possono essere memorizzati nella cache per un accesso più veloce. |

### Vedi anche

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


