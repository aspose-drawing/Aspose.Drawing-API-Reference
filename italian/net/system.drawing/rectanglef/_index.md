---
title: "Struttura RectangleF"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Struttura System.Drawing.RectangleF. Memorizza un insieme di quattro numeri a virgola mobile che rappresentano la posizione e le dimensioni di un rettangolo. Per funzioni di regione più avanzate utilizzare un oggetto Region."
type: docs
weight: 1010
url: /it/net/system.drawing/rectanglef/
---
## RectangleF structure

Memorizza un insieme di quattro numeri in virgola mobile che rappresentano la posizione e le dimensioni di un rettangolo. Per funzioni di regione più avanzate, utilizzare un oggetto Region.

```csharp
public struct RectangleF : IEquatable<RectangleF>
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [RectangleF](rectanglef/#constructor_1)(PointF, SizeF) | Inizializza una nuova istanza della struttura RectangleF con la posizione e le dimensioni specificate. |
| [RectangleF](rectanglef/#constructor)(float, float, float, float) | Inizializza una nuova istanza della struttura RectangleF con la posizione e le dimensioni specificate. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Bottom](../../system.drawing/rectanglef/bottom/) { get; } | Restituisce la coordinata y che è la somma di Y e Height di questa struttura RectangleF. |
| [Height](../../system.drawing/rectanglef/height/) { get; set; } | Ottiene o imposta l'altezza di questa struttura RectangleF. |
| [IsEmpty](../../system.drawing/rectanglef/isempty/) { get; } | Restituisce un valore che indica se la proprietà Width o Height di questo RectangleF ha valore zero. |
| [Left](../../system.drawing/rectanglef/left/) { get; } | Restituisce la coordinata x del bordo sinistro di questa struttura RectangleF. |
| [Location](../../system.drawing/rectanglef/location/) { get; set; } | Ottiene o imposta le coordinate dell'angolo superiore sinistro di questa struttura RectangleF. |
| [Right](../../system.drawing/rectanglef/right/) { get; } | Restituisce la coordinata x che è la somma di X e Width di questa struttura RectangleF. |
| [Size](../../system.drawing/rectanglef/size/) { get; set; } | Ottiene o imposta le dimensioni di questo RectangleF. |
| [Top](../../system.drawing/rectanglef/top/) { get; } | Restituisce la coordinata y del bordo superiore di questa struttura RectangleF. |
| [Width](../../system.drawing/rectanglef/width/) { get; set; } | Ottiene o imposta la larghezza di questa struttura RectangleF. |
| [X](../../system.drawing/rectanglef/x/) { get; set; } | Ottiene o imposta la coordinata x dell'angolo superiore sinistro di questa struttura RectangleF. |
| [Y](../../system.drawing/rectanglef/y/) { get; set; } | Ottiene o imposta la coordinata x dell'angolo superiore sinistro di questa struttura RectangleF. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| static [FromLTRB](../../system.drawing/rectanglef/fromltrb/)(float, float, float, float) | Crea una struttura RectangleF con l'angolo superiore sinistro e l'angolo inferiore destro nelle posizioni specificate. |
| static [Inflate](../../system.drawing/rectanglef/inflate/)(RectangleF, float, float) | Crea e restituisce una copia ingrandita della struttura RectangleF specificata. La copia è ingrandita dell'importo specificato. Il rettangolo originale rimane invariato. |
| static [Intersect](../../system.drawing/rectanglef/intersect/)(RectangleF, RectangleF) | Restituisce una struttura RectangleF che rappresenta l'intersezione di due rettangoli. Se non c'è intersezione, viene restituito un RectangleF vuoto. |
| static [Union](../../system.drawing/rectanglef/union/)(RectangleF, RectangleF) | Crea il terzo rettangolo più piccolo possibile che può contenere entrambi i due rettangoli che formano un'unione. |
| [Contains](../../system.drawing/rectanglef/contains/#contains_1)(PointF) | Determina se il punto specificato è contenuto all'interno di questa struttura RectangleF. |
| [Contains](../../system.drawing/rectanglef/contains/#contains_2)(RectangleF) | Determina se la regione rettangolare rappresentata da *rect* è interamente contenuta in questa struttura RectangleF. |
| [Contains](../../system.drawing/rectanglef/contains/#contains)(float, float) | Determina se il punto specificato è contenuto all'interno di questa struttura RectangleF. |
| override [Equals](../../system.drawing/rectanglef/equals/#equals_1)(object) | Determina se l'Object specificato è uguale a questa istanza. |
| [Equals](../../system.drawing/rectanglef/equals/#equals)(RectangleF) | Verifica se un'altra struttura `RectangleF` ha la stessa posizione e dimensione di questa struttura `RectangleF`. |
| override [GetHashCode](../../system.drawing/rectanglef/gethashcode/)() | Restituisce un codice hash per questa istanza. |
| [Inflate](../../system.drawing/rectanglef/inflate/#inflate_1)(SizeF) | Espande questo RectangleF dell'importo specificato. |
| [Inflate](../../system.drawing/rectanglef/inflate/#inflate)(float, float) | Espande questa struttura RectangleF dell'importo specificato. |
| [Intersect](../../system.drawing/rectanglef/intersect/)(RectangleF) | Sostituisce questa struttura RectangleF con l'intersezione di sé stessa e della struttura RectangleF specificata. |
| [IntersectsWith](../../system.drawing/rectanglef/intersectswith/)(RectangleF) | Determina se questo rettangolo interseca con *rect*. |
| [Offset](../../system.drawing/rectanglef/offset/#offset_1)(PointF) | Regola la posizione di questo rettangolo dell'importo specificato. |
| [Offset](../../system.drawing/rectanglef/offset/#offset)(float, float) | Regola la posizione di questo rettangolo dell'importo specificato. |
| override [ToString](../../system.drawing/rectanglef/tostring/)() | Converte gli attributi di questo [`Rectangle`](../rectangle/) in una stringa leggibile dall'uomo. |
| [operator ==](../../system.drawing/rectanglef/op_equality/) | Verifica se due strutture RectangleF hanno la stessa posizione e dimensione. |
| [implicit operator](../../system.drawing/rectanglef/op_implicit/) | Converte la struttura Rectangle specificata in una struttura RectangleF. |
| [operator !=](../../system.drawing/rectanglef/op_inequality/) | Verifica se due strutture RectangleF differiscono per posizione o dimensione. |

## Campi

| Nome | Descrizione |
| --- | --- |
| static readonly [Empty](../../system.drawing/rectanglef/empty/) | Rappresenta un'istanza della classe RectangleF i cui membri non sono inizializzati. |

### Vedi anche

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


