---
title: "Struttura RectangleF"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Aspose.Drawing.RectangleF struct. Memorizza un insieme di quattro numeri a virgola mobile che rappresentano la posizione e le dimensioni di un rettangolo. Per funzioni di regione più avanzate usa un oggetto Region."
type: docs
weight: 1010
url: /it/net/aspose.drawing/rectanglef/
---
## RectangleF structure

Memorizza un insieme di quattro numeri in virgola mobile che rappresentano la posizione e le dimensioni di un rettangolo. Per funzioni di regione più avanzate, utilizzare un oggetto Region.

```csharp
public struct RectangleF : IEquatable<RectangleF>
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [RectangleF](rectanglef/#constructor)(PointF, SizeF) | Inizializza una nuova istanza della struttura RectangleF con la posizione e le dimensioni specificate. |
| [RectangleF](rectanglef/#constructor_1)(float, float, float, float) | Inizializza una nuova istanza della struttura RectangleF con la posizione e le dimensioni specificate. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Bottom](../../aspose.drawing/rectanglef/bottom/) { get; } | Restituisce la coordinata y che è la somma di Y e Height di questa struttura RectangleF. |
| [Height](../../aspose.drawing/rectanglef/height/) { get; set; } | Ottiene o imposta l'altezza di questa struttura RectangleF. |
| [IsEmpty](../../aspose.drawing/rectanglef/isempty/) { get; } | Restituisce un valore che indica se la proprietà Width o Height di questo RectangleF ha valore zero. |
| [Left](../../aspose.drawing/rectanglef/left/) { get; } | Restituisce la coordinata x del bordo sinistro di questa struttura RectangleF. |
| [Location](../../aspose.drawing/rectanglef/location/) { get; set; } | Ottiene o imposta le coordinate dell'angolo superiore sinistro di questa struttura RectangleF. |
| [Right](../../aspose.drawing/rectanglef/right/) { get; } | Restituisce la coordinata x che è la somma di X e Width di questa struttura RectangleF. |
| [Size](../../aspose.drawing/rectanglef/size/) { get; set; } | Ottiene o imposta le dimensioni di questo RectangleF. |
| [Top](../../aspose.drawing/rectanglef/top/) { get; } | Restituisce la coordinata y del bordo superiore di questa struttura RectangleF. |
| [Width](../../aspose.drawing/rectanglef/width/) { get; set; } | Ottiene o imposta la larghezza di questa struttura RectangleF. |
| [X](../../aspose.drawing/rectanglef/x/) { get; set; } | Ottiene o imposta la coordinata x dell'angolo superiore sinistro di questa struttura RectangleF. |
| [Y](../../aspose.drawing/rectanglef/y/) { get; set; } | Ottiene o imposta la coordinata x dell'angolo superiore sinistro di questa struttura RectangleF. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| static [FromLTRB](../../aspose.drawing/rectanglef/fromltrb/)(float, float, float, float) | Crea una struttura RectangleF con l'angolo superiore sinistro e l'angolo inferiore destro nelle posizioni specificate. |
| static [Inflate](../../aspose.drawing/rectanglef/inflate/)(RectangleF, float, float) | Crea e restituisce una copia ingrandita della struttura RectangleF specificata. La copia è ingrandita dell'importo specificato. Il rettangolo originale rimane invariato. |
| static [Intersect](../../aspose.drawing/rectanglef/intersect/)(RectangleF, RectangleF) | Restituisce una struttura RectangleF che rappresenta l'intersezione di due rettangoli. Se non c'è intersezione, viene restituito un RectangleF vuoto. |
| static [Union](../../aspose.drawing/rectanglef/union/)(RectangleF, RectangleF) | Crea il terzo rettangolo più piccolo possibile che può contenere entrambi i due rettangoli che formano un'unione. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains)(PointF) | Determina se il punto specificato è contenuto all'interno di questa struttura RectangleF. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains_1)(RectangleF) | Determina se la regione rettangolare rappresentata da *rect* è interamente contenuta in questa struttura RectangleF. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains_2)(float, float) | Determina se il punto specificato è contenuto all'interno di questa struttura RectangleF. |
| override [Equals](../../aspose.drawing/rectanglef/equals/#equals_1)(object) | Determina se l'Object specificato è uguale a questa istanza. |
| [Equals](../../aspose.drawing/rectanglef/equals/#equals)(RectangleF) | Verifica se un'altra struttura `RectangleF` ha la stessa posizione e dimensione di questa struttura `RectangleF`. |
| override [GetHashCode](../../aspose.drawing/rectanglef/gethashcode/)() | Restituisce un codice hash per questa istanza. |
| [Inflate](../../aspose.drawing/rectanglef/inflate/#inflate)(SizeF) | Espande questo RectangleF dell'importo specificato. |
| [Inflate](../../aspose.drawing/rectanglef/inflate/#inflate_1)(float, float) | Espande questa struttura RectangleF dell'importo specificato. |
| [Intersect](../../aspose.drawing/rectanglef/intersect/)(RectangleF) | Sostituisce questa struttura RectangleF con l'intersezione di sé stessa e della struttura RectangleF specificata. |
| [IntersectsWith](../../aspose.drawing/rectanglef/intersectswith/)(RectangleF) | Determina se questo rettangolo interseca con *rect*. |
| [Offset](../../aspose.drawing/rectanglef/offset/#offset)(PointF) | Regola la posizione di questo rettangolo dell'importo specificato. |
| [Offset](../../aspose.drawing/rectanglef/offset/#offset_1)(float, float) | Regola la posizione di questo rettangolo dell'importo specificato. |
| override [ToString](../../aspose.drawing/rectanglef/tostring/)() | Converte gli attributi di questo [`Rectangle`](../rectangle/) in una stringa leggibile dall'uomo. |
| [operator ==](../../aspose.drawing/rectanglef/op_equality/) | Verifica se due strutture RectangleF hanno la stessa posizione e dimensione. |
| [implicit operator](../../aspose.drawing/rectanglef/op_implicit/) | Converte la struttura Rectangle specificata in una struttura RectangleF. |
| [operator !=](../../aspose.drawing/rectanglef/op_inequality/) | Verifica se due strutture RectangleF differiscono per posizione o dimensione. |

## Campi

| Nome | Descrizione |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectanglef/empty/) | Rappresenta un'istanza della classe RectangleF i cui membri non sono inizializzati. |

### Vedi anche

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


