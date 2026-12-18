---
title: "Enum PixelFormat"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Aspose.Drawing.Imaging.PixelFormat enum. Specifica il formato dei dati colore per ogni pixel nell'immagine."
type: docs
weight: 810
url: /it/net/aspose.drawing.imaging/pixelformat/
---
## PixelFormat enumeration

Specifica il formato dei dati di colore per ogni pixel nell'immagine.

```csharp
public enum PixelFormat
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| Indexed | `65536` | I dati dei pixel contengono valori indicizzati per colore, il che significa che i valori sono un indice ai colori nella tabella dei colori di sistema, anziché valori di colore individuali. |
| Gdi | `131072` | I dati dei pixel contengono colori GDI. |
| Alpha | `262144` | I dati dei pixel contengono valori alfa non premoltiplicati. |
| PAlpha | `524288` | Il formato dei pixel contiene valori alfa premoltiplicati. |
| Extended | `1048576` | Valore riservato. |
| Canonical | `2097152` | Il formato pixel predefinito è di 32 bit per pixel. Il formato specifica una profondità colore a 24 bit e un canale alfa a 8 bit. |
| Undefined | `0` | Il formato pixel non è definito. |
| DontCare | `0` | Nessun formato pixel è specificato. |
| Format1bppIndexed | `196865` | Specifica che il formato pixel è di 1 bit per pixel e che utilizza colori indicizzati. La tavola dei colori contiene quindi due colori. |
| Format4bppIndexed | `197634` | Specifica che il formato è di 4 bit per pixel, indicizzato. |
| Format8bppIndexed | `198659` | Specifica che il formato è di 8 bit per pixel, indicizzato. La tavola dei colori contiene quindi 256 colori. |
| Format16bppGrayScale | `1052676` | Il formato pixel è di 16 bit per pixel. L'informazione colore specifica 65536 sfumature di grigio. |
| Format16bppRgb555 | `135173` | Specifica che il formato è di 16 bit per pixel; 5 bit ciascuno sono usati per i componenti rosso, verde e blu. Il bit rimanente non è usato. |
| Format16bppRgb565 | `135174` | Specifica che il formato è di 16 bit per pixel; 5 bit sono usati per il componente rosso, 6 bit sono usati per il componente verde e 5 bit sono usati per il componente blu. |
| Format16bppArgb1555 | `397319` | Il formato pixel è di 16 bit per pixel. L'informazione colore specifica 32768 sfumature di colore, di cui 5 bit sono rosso, 5 bit sono verde, 5 bit sono blu e 1 bit è alfa. |
| Format24bppRgb | `137224` | Specifica che il formato è di 24 bit per pixel; 8 bit ciascuno sono usati per i componenti rosso, verde e blu. |
| Format32bppRgb | `139273` | Specifica che il formato è di 32 bit per pixel; 8 bit ciascuno sono usati per i componenti rosso, verde e blu. Gli 8 bit rimanenti non sono usati. |
| Format32bppArgb | `2498570` | Specifica che il formato è di 32 bit per pixel; 8 bit ciascuno sono usati per i componenti alfa, rosso, verde e blu. |
| Format32bppPArgb | `925707` | Specifica che il formato è di 32 bit per pixel; 8 bit ciascuno sono usati per i componenti alfa, rosso, verde e blu. I componenti rosso, verde e blu sono premoltiplicati, secondo il componente alfa. |
| Format48bppRgb | `1060876` | Specifica che il formato è di 48 bit per pixel; 16 bit ciascuno sono usati per i componenti rosso, verde e blu. |
| Format64bppArgb | `3424269` | Specifica che il formato è di 64 bit per pixel; 16 bit ciascuno sono usati per i componenti alfa, rosso, verde e blu. |
| Format64bppPArgb | `1851406` | Specifica che il formato è di 64 bit per pixel; 16 bit ciascuno sono usati per i componenti alfa, rosso, verde e blu. I componenti rosso, verde e blu sono premoltiplicati secondo il componente alfa. |
| Max | `15` | Il valore massimo per questa enumerazione. |

### Vedi anche

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


