---
title: "Enum ImageLockMode"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Enum System.Drawing.Imaging.ImageLockMode. Specifica i flag che vengono passati al parametro flags del metodo LockBits. Il metodo LockBits blocca una porzione di un'immagine in modo da poter leggere o scrivere i dati dei pixel."
type: docs
weight: 770
url: /it/net/system.drawing.imaging/imagelockmode/
---
## ImageLockMode enumeration

Specifica i flag che vengono passati al parametro flags del metodo [`LockBits`](../../system.drawing/bitmap/lockbits/). Il metodo [`LockBits`](../../system.drawing/bitmap/lockbits/) blocca una porzione di un'immagine in modo da poter leggere o scrivere i dati dei pixel.

```csharp
public enum ImageLockMode
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| ReadOnly | `1` | Specifica che una porzione dell'immagine è bloccata per la lettura. |
| WriteOnly | `2` | Specifica che una porzione dell'immagine è bloccata per la scrittura. |
| ReadWrite | `3` | Specifica che una porzione dell'immagine è bloccata per la lettura o la scrittura. |
| UserInputBuffer | `4` | Specifica che il buffer utilizzato per la lettura o la scrittura dei dati dei pixel è allocato dall'utente. Se questo flag è impostato, il parametro *flags* del metodo [`LockBits`](../../system.drawing/bitmap/lockbits/) funge da parametro di input (e possibilmente anche da parametro di output). Se questo flag è cancellato, allora il parametro *flags* funge solo da parametro di output. |

### Vedi anche

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


