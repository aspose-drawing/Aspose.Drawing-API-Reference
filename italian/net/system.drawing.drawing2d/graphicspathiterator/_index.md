---
title: "Classe GraphicsPathIterator"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Classe System.Drawing.Drawing2D.GraphicsPathIterator. Fornisce la possibilità di iterare attraverso i sotto‑percorsi in un GraphicsPath e testare i tipi di forme contenute in ciascun sotto‑percorso. Questa classe non può essere ereditata."
type: docs
weight: 270
url: /it/net/system.drawing.drawing2d/graphicspathiterator/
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
| [Count](../../system.drawing.drawing2d/graphicspathiterator/count/) { get; } | Ottiene il numero di punti nel percorso. |
| [SubpathCount](../../system.drawing.drawing2d/graphicspathiterator/subpathcount/) { get; } | Ottiene il numero di sotto‑percorsi nel percorso. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [CopyData](../../system.drawing.drawing2d/graphicspathiterator/copydata/)(ref PointF[], ref byte[], int, int) | Copia le proprietà GraphicsPath.PathPoints e GraphicsPath.PathTypes dell'[`GraphicsPath`](../graphicspath/) associato negli due array specificati. |
| [Dispose](../../system.drawing.drawing2d/graphicspathiterator/dispose/)() | Esegue attività definite dall'applicazione associate al rilascio, alla liberazione o al reset delle risorse non gestite. |
| [Enumerate](../../system.drawing.drawing2d/graphicspathiterator/enumerate/)(ref PointF[], ref byte[]) | Copia le proprietà GraphicsPath.PathPoints e GraphicsPath.PathTypes dell'[`GraphicsPath`](../graphicspath/) associato negli due array specificati. |
| [HasCurve](../../system.drawing.drawing2d/graphicspathiterator/hascurve/)() | Indica se il percorso associato a questo `GraphicsPathIterator` contiene una curva. |
| [NextMarker](../../system.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker_1)(GraphicsPath) | Questo oggetto `GraphicsPathIterator` ha un oggetto [`GraphicsPath`](../graphicspath/) associato. Questo metodo avanza l'[`GraphicsPath`](../graphicspath/) associato al marcatore successivo nel suo percorso e copia tutti i punti compresi tra il marcatore corrente e il marcatore successivo (o la fine del percorso) in un secondo oggetto [`GraphicsPath`](../graphicspath/) passato come parametro. |
| [NextMarker](../../system.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker)(out int, out int) | Avanza il `GraphicsPathIterator` al marcatore successivo nel percorso e restituisce gli indici di inizio e fine tramite i parametri [out]. |
| [NextPathType](../../system.drawing.drawing2d/graphicspathiterator/nextpathtype/)(out byte, out int, out int) | Ottiene l'indice di inizio e l'indice di fine del prossimo gruppo di punti dati che hanno tutti lo stesso tipo. |
| [NextSubpath](../../system.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath_1)(GraphicsPath, out bool) | Ottiene la figura successiva (sotto‑percorso) dal percorso associato a questo `GraphicsPathIterator`. |
| [NextSubpath](../../system.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath)(out int, out int, out bool) | Sposta il `GraphicsPathIterator` al prossimo sotto‑percorso nel percorso. L'indice di inizio e l'indice di fine del prossimo sotto‑percorso sono contenuti nei parametri [out]. |
| [Rewind](../../system.drawing.drawing2d/graphicspathiterator/rewind/)() | Riporta indietro questo `GraphicsPathIterator` all'inizio del suo percorso associato. |

### Vedi anche

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


