---
title: "Enum CopyPixelOperation"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Aspose.Drawing.CopyPixelOperation enum. Determina come il colore sorgente in un'operazione di copia pixel viene combinato con il colore di destinazione per produrre un colore finale"
type: docs
weight: 90
url: /it/net/aspose.drawing/copypixeloperation/
---
## CopyPixelOperation enumeration

Determina come il colore sorgente in un'operazione di copia pixel viene combinato con il colore di destinazione per ottenere un colore finale.

```csharp
public enum CopyPixelOperation
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| NoMirrorBitmap | `-2147483648` | Il bitmap non è specchiato. |
| Blackness | `66` | L'area di destinazione è riempita utilizzando il colore associato all'indice 0 nella palette fisica. (Questo colore è nero per la palette fisica predefinita.) |
| NotSourceErase | `1114278` | Il colore di origine e di destinazione sono combinati usando l'operatore booleano `OR`, e poi il colore risultante è invertito. |
| NotSourceCopy | `3342344` | L'area di origine invertita viene copiata nella destinazione. |
| SourceErase | `4457256` | I colori invertiti dell'area di destinazione sono combinati con i colori dell'area di origine usando l'operatore booleano `AND`. |
| DestinationInvert | `5570569` | L'area di destinazione è invertita. |
| PatInvert | `5898313` | I colori del pennello attualmente selezionato nel contesto del dispositivo di destinazione sono combinati con i colori della destinazione usando l'operatore booleano `XOR`. |
| SourceInvert | `6684742` | I colori delle aree sorgente e destinazione sono combinati usando l'operatore booleano `XOR`. |
| SourceAnd | `8913094` | I colori delle aree sorgente e destinazione sono combinati usando l'operatore booleano `AND`. |
| MergePaint | `12255782` | I colori dell'area sorgente invertita sono uniti ai colori dell'area di destinazione usando l'operatore booleano `OR`. |
| MergeCopy | `12583114` | I colori dell'area sorgente sono uniti ai colori del pennello selezionato nel contesto del dispositivo di destinazione usando l'operatore booleano `AND`. |
| SourceCopy | `13369376` | L'area sorgente è copiata direttamente nell'area di destinazione. |
| SourcePaint | `15597702` | I colori delle aree sorgente e destinazione sono combinati usando l'operatore booleano `OR`. |
| PatCopy | `15728673` | Il pennello attualmente selezionato nel contesto del dispositivo di destinazione è copiato nella bitmap di destinazione. |
| PatPaint | `16452105` | I colori del pennello attualmente selezionato nel contesto del dispositivo di destinazione sono combinati con i colori dell'area sorgente invertita usando l'operatore booleano `OR`. Il risultato di questa operazione è combinato con i colori dell'area di destinazione usando l'operatore booleano `OR`. |
| Whiteness | `16711778` | L'area di destinazione è riempita usando il colore associato all'indice 1 nella palette fisica. (Questo colore è bianco per la palette fisica predefinita.) |
| CaptureBlt | `1073741824` | Le finestre che sono sovrapposte alla tua finestra sono incluse nell'immagine risultante. Per impostazione predefinita, l'immagine contiene solo la tua finestra. Nota che generalmente questo non può essere usato per i contesti di stampa dei dispositivi. |

### Vedi anche

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


