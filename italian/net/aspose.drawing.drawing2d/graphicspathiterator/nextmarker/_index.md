---
title: "GraphicsPathIterator.NextMarker"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Metodo GraphicsPathIterator. Incrementa il GraphicsPathIterator al marcatore successivo nel percorso e restituisce gli indici di inizio e fine tramite i parametri out."
type: docs
weight: 80
url: /it/net/aspose.drawing.drawing2d/graphicspathiterator/nextmarker/
---
## NextMarker(out int, out int) {#nextmarker_1}

Incrementa il [`GraphicsPathIterator`](../) al marcatore successivo nel percorso e restituisce gli indici di inizio e fine tramite i parametri [out].

```csharp
public int NextMarker(out int startIndex, out int endIndex)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| startIndex | Int32& | [out] Il riferimento intero fornito a questo parametro riceve l'indice del punto che avvia un sotto-percorso. |
| endIndex | Int32& | [out] Il riferimento intero fornito a questo parametro riceve l'indice del punto che termina il sotto-percorso a cui punta startIndex. |

### Valore di ritorno

Il numero di punti tra questo marcatore e il successivo.

### Vedi anche

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextMarker(GraphicsPath) {#nextmarker}

Questo oggetto [`GraphicsPathIterator`](../) ha un oggetto [`GraphicsPath`](../../graphicspath/) associato. Questo metodo incrementa il [`GraphicsPath`](../../graphicspath/) associato al marcatore successivo nel suo percorso e copia tutti i punti contenuti tra il marcatore corrente e il marcatore successivo (o la fine del percorso) in un secondo oggetto [`GraphicsPath`](../../graphicspath/) passato come parametro.

```csharp
public int NextMarker(GraphicsPath path)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| path | GraphicsPath | L'oggetto [`GraphicsPath`](../../graphicspath/) a cui i punti saranno copiati. |

### Valore di ritorno

Il numero di punti tra questo marcatore e il successivo.

### Vedi anche

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


