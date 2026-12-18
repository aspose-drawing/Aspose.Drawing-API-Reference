---
title: "Enum TextRenderingHint"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Aspose.Drawing.Text.TextRenderingHint enum. Specifica la qualità del rendering del testo"
type: docs
weight: 1200
url: /it/net/aspose.drawing.text/textrenderinghint/
---
## TextRenderingHint enumeration

Specifica la qualità del rendering del testo.

```csharp
public enum TextRenderingHint
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| SystemDefault | `0` | Ogni carattere viene disegnato usando il bitmap del suo glifo, con il suggerimento di rendering predefinito del sistema. Il testo verrà disegnato utilizzando le impostazioni di anti-aliasing dei font selezionate dall'utente per il sistema. |
| SingleBitPerPixelGridFit | `1` | Ogni carattere viene disegnato usando il bitmap del suo glifo. L'hinting è usato per migliorare l'aspetto dei caratteri su tratti e curvature. |
| SingleBitPerPixel | `2` | Ogni carattere è disegnato usando il suo bitmap di glifo. L'hinting non è utilizzato. |
| AntiAliasGridFit | `3` | Ogni carattere è disegnato usando il suo bitmap di glifo antialiasato con hinting. Qualità molto migliore grazie all'antialiasing, ma a un costo di prestazioni più elevato. |
| AntiAlias | `4` | Ogni carattere è disegnato usando il suo bitmap di glifo antialiasato senza hinting. Qualità migliore grazie all'antialiasing. Le differenze di larghezza dei tratti possono essere evidenti perché l'hinting è disattivato. |
| ClearTypeGridFit | `5` | Ogni carattere è disegnato usando il suo bitmap di glifo ClearType con hinting. L'impostazione di qualità più alta. Utilizzato per sfruttare le funzionalità dei font ClearType. |

### Vedi anche

* namespace [Aspose.Drawing.Text](../../aspose.drawing.text/)
* assembly [Aspose.Drawing.Common](../../)


