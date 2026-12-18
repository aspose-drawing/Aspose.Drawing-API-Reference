---
title: "Enum ImageLockMode"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Aspose.Drawing.Imaging.ImageLockMode enum. Specifica i flag che vengono passati al parametro flags del metodo LockBits. Il metodo LockBits blocca una porzione di un'immagine in modo da poter leggere o scrivere i dati pixel."
type: docs
weight: 750
url: /it/net/aspose.drawing.imaging/imagelockmode/
---
## ImageLockMode enumeration

Specifica i flag che vengono passati al parametro flags del metodo [`LockBits`](../../aspose.drawing/bitmap/lockbits/). Il metodo [`LockBits`](../../aspose.drawing/bitmap/lockbits/) blocca una porzione di un'immagine in modo da poter leggere o scrivere i dati pixel.

```csharp
public enum ImageLockMode
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| ReadOnly | `1` | Specifica che una porzione dell'immagine è bloccata per la lettura. |
| WriteOnly | `2` | Specifica che una porzione dell'immagine è bloccata per la scrittura. |
| ReadWrite | `3` | Specifica che una porzione dell'immagine è bloccata per la lettura o la scrittura. |
| UserInputBuffer | `4` | Specifica che il buffer usato per leggere o scrivere i dati pixel è allocato dall'utente. Se questo flag è impostato, il parametro *flags* del metodo [`LockBits`](../../aspose.drawing/bitmap/lockbits/) funge da parametro di input (e possibilmente anche da parametro di output). Se questo flag è cancellato, allora il parametro *flags* funge solo da parametro di output. |

### Vedi anche

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


