---
title: "Enum StringFormatFlags"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Enum Aspose.Drawing.StringFormatFlags. Specifica le informazioni di visualizzazione e layout per le stringhe di testo"
type: docs
weight: 1100
url: /it/net/aspose.drawing/stringformatflags/
---
## StringFormatFlags enumeration

Specifica le informazioni di visualizzazione e layout per le stringhe di testo.

```csharp
[Flags]
public enum StringFormatFlags
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| DirectionRightToLeft | `1` | Il testo è visualizzato da destra a sinistra. |
| DirectionVertical | `2` | Il testo è allineato verticalmente. |
| FitBlackBox | `4` | Le parti dei caratteri possono sporgere dal rettangolo di layout della stringa. Per impostazione predefinita, i caratteri vengono riposizionati per evitare qualsiasi sporgenza. |
| DisplayFormatControl | `20` | I caratteri di controllo, come il segno da sinistra a destra, sono mostrati nell'output con un glifo rappresentativo. |
| NoFontFallback | `400` | Il fallback a font alternativi per i caratteri non supportati nel font richiesto è disabilitato. Qualsiasi carattere mancante viene visualizzato con il glifo mancante del font, solitamente un quadrato vuoto. |
| MeasureTrailingSpaces | `800` | Include lo spazio finale alla fine di ogni riga. Per impostazione predefinita il rettangolo di delimitazione restituito dal metodo MeasureString esclude lo spazio alla fine di ogni riga. Imposta questo flag per includere quello spazio nella misurazione. |
| NoWrap | `1000` | L'andare a capo del testo tra le righe durante la formattazione all'interno di un rettangolo è disabilitato. Questo flag è implicito quando viene passato un punto invece di un rettangolo, o quando il rettangolo specificato ha una lunghezza di linea zero. |
| LineLimit | `2000` | Solo le linee intere vengono disposte nel rettangolo di formattazione. Per impostazione predefinita il layout continua fino alla fine del testo, o fino a quando non ci sono più linee visibili a causa del ritaglio, a seconda di quale evento si verifichi per primo. Nota che le impostazioni predefinite consentono all'ultima linea di essere parzialmente oscurata da un rettangolo di formattazione che non è un multiplo intero dell'altezza della linea. Per garantire che vengano visualizzate solo linee intere, specifica questo valore e fai attenzione a fornire un rettangolo di formattazione alto almeno quanto l'altezza di una linea. |
| NoClip | `4000` | Le parti sporgenti dei glifi e il testo non a capo che si estende al di fuori del rettangolo di formattazione sono consentiti a essere visualizzati. Per impostazione predefinita tutti i testi e le parti dei glifi che si estendono al di fuori del rettangolo di formattazione vengono ritagliati. |

### Vedi anche

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


