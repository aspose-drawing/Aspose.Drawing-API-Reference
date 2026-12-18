---
title: "Classe GraphicsPathIterator"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Aspose.Drawing.Drawing2D.GraphicsPathIterator classe. Fornisce la possibilità di iterare attraverso i sotto-percorsi in un GraphicsPath e testare i tipi di forme contenute in ciascun sotto-percorso. Questa classe non può essere ereditata"
type: docs
weight: 240
url: /it/net/aspose.drawing.drawing2d/graphicspathiterator/
---
## GraphicsPathIterator class

Fornisce la capacità di iterare attraverso i sottopercorsi in un GraphicsPath e testare i tipi di forme contenute in ciascun sottopercorso. Questa classe non può essere ereditata.

```csharp
public sealed class GraphicsPathIterator : IDisposable
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [GraphicsPathIterator](graphicspathiterator/)(GraphicsPath) | Inizializza una nuova istanza della classe `GraphicsPathIterator`. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Count](../../aspose.drawing.drawing2d/graphicspathiterator/count/) { get; } | Ottiene il numero di punti nel percorso. |
| [SubpathCount](../../aspose.drawing.drawing2d/graphicspathiterator/subpathcount/) { get; } | Ottiene il numero di sotto‑percorsi nel percorso. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [CopyData](../../aspose.drawing.drawing2d/graphicspathiterator/copydata/)(ref PointF[], ref byte[], int, int) | Copia le proprietà GraphicsPath.PathPoints e GraphicsPath.PathTypes dell'[`GraphicsPath`](../graphicspath/) associato negli due array specificati. |
| [Dispose](../../aspose.drawing.drawing2d/graphicspathiterator/dispose/)() | Esegue attività definite dall'applicazione associate al rilascio, alla liberazione o al reset delle risorse non gestite. |
| [Enumerate](../../aspose.drawing.drawing2d/graphicspathiterator/enumerate/)(ref PointF[], ref byte[]) | Copia le proprietà GraphicsPath.PathPoints e GraphicsPath.PathTypes dell'[`GraphicsPath`](../graphicspath/) associato negli due array specificati. |
| [HasCurve](../../aspose.drawing.drawing2d/graphicspathiterator/hascurve/)() | Indica se il percorso associato a questo `GraphicsPathIterator` contiene una curva. |
| [NextMarker](../../aspose.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker)(GraphicsPath) | Questo oggetto `GraphicsPathIterator` ha un oggetto [`GraphicsPath`](../graphicspath/) associato. Questo metodo avanza l'[`GraphicsPath`](../graphicspath/) associato al marcatore successivo nel suo percorso e copia tutti i punti compresi tra il marcatore corrente e il marcatore successivo (o la fine del percorso) in un secondo oggetto [`GraphicsPath`](../graphicspath/) passato come parametro. |
| [NextMarker](../../aspose.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker_1)(out int, out int) | Avanza il `GraphicsPathIterator` al marcatore successivo nel percorso e restituisce gli indici di inizio e fine tramite i parametri [out]. |
| [NextPathType](../../aspose.drawing.drawing2d/graphicspathiterator/nextpathtype/)(out byte, out int, out int) | Ottiene l'indice di inizio e l'indice di fine del prossimo gruppo di punti dati che hanno tutti lo stesso tipo. |
| [NextSubpath](../../aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath)(GraphicsPath, out bool) | Ottiene la figura successiva (sotto‑percorso) dal percorso associato a questo `GraphicsPathIterator`. |
| [NextSubpath](../../aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath_1)(out int, out int, out bool) | Sposta il `GraphicsPathIterator` al prossimo sotto‑percorso nel percorso. L'indice di inizio e l'indice di fine del prossimo sotto‑percorso sono contenuti nei parametri [out]. |
| [Rewind](../../aspose.drawing.drawing2d/graphicspathiterator/rewind/)() | Riporta indietro questo `GraphicsPathIterator` all'inizio del suo percorso associato. |

### Vedi anche

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


