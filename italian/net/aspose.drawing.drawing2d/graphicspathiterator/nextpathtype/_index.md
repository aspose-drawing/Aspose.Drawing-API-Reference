---
title: "GraphicsPathIterator.NextPathType"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "GraphicsPathIterator method. Ottiene l'indice iniziale e l'indice finale del prossimo gruppo di punti dati che hanno tutti lo stesso tipo"
type: docs
weight: 90
url: /it/net/aspose.drawing.drawing2d/graphicspathiterator/nextpathtype/
---
## GraphicsPathIterator.NextPathType method

Ottiene l'indice di inizio e l'indice di fine del prossimo gruppo di punti dati che hanno tutti lo stesso tipo.

```csharp
public int NextPathType(out byte pathType, out int startIndex, out int endIndex)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| pathType | Byte& | [out] Riceve il tipo di punto condiviso da tutti i punti nel gruppo. I tipi possibili possono essere recuperati dall'enumerazione PathPointType. |
| startIndex | Int32& | [out] Riceve l'indice iniziale del gruppo di punti. |
| endIndex | Int32& | [out] Riceve l'indice finale del gruppo di punti. |

### Valore di ritorno

Questo metodo restituisce il numero di punti dati nel gruppo. Se non ci sono più gruppi nel percorso, questo metodo restituisce 0.

### Vedi anche

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


