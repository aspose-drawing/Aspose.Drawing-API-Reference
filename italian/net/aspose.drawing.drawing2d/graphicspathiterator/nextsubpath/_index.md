---
title: "GraphicsPathIterator.NextSubpath"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Metodo GraphicsPathIterator. Sposta il GraphicsPathIterator al prossimo sottopercorso nel percorso. L'indice di inizio e l'indice di fine del prossimo sottopercorso sono contenuti nei parametri out."
type: docs
weight: 100
url: /it/net/aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/
---
## NextSubpath(out int, out int, out bool) {#nextsubpath_1}

Sposta il [`GraphicsPathIterator`](../) al prossimo sottopercorso nel percorso. L'indice di inizio e l'indice di fine del prossimo sottopercorso sono contenuti nei parametri [out].

```csharp
public int NextSubpath(out int startIndex, out int endIndex, out bool isClosed)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| startIndex | Int32& | [out] Riceve l'indice di inizio del prossimo sottopercorso. |
| endIndex | Int32& | [out] Riceve l'indice di fine del prossimo sottopercorso. |
| isClosed | Boolean& | [out] Indica se il sotto-percorso è chiuso. |

### Valore di ritorno

Il numero di punti dati nella figura (sotto-percorso) recuperata. Se non ci sono altre figure da recuperare, viene restituito zero.

### Vedi anche

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextSubpath(GraphicsPath, out bool) {#nextsubpath}

Ottiene la figura successiva (sotto-percorso) dal percorso associato di questo [`GraphicsPathIterator`](../).

```csharp
public int NextSubpath(GraphicsPath path, out bool isClosed)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| path | GraphicsPath | Un [`GraphicsPath`](../../graphicspath/) i cui punti dati devono essere impostati per corrispondere ai punti dati della figura (sotto-percorso) recuperata per questo iteratore. |
| isClosed | Boolean& | [out] Indica se il sotto-percorso corrente è chiuso. È vero se la figura è chiusa, altrimenti è falso. |

### Valore di ritorno

Il numero di punti dati nella figura (sotto-percorso) recuperata. Se non ci sono altre figure da recuperare, viene restituito zero.

### Vedi anche

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


