---
title: "Struct Rectangle"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "System.Drawing.Rectangle struct. Memorizza un insieme di quattro interi che rappresentano la posizione e le dimensioni di un rettangolo."
type: docs
weight: 1000
url: /it/net/system.drawing/rectangle/
---
## Rectangle structure

Memorizza un insieme di quattro interi che rappresentano la posizione e le dimensioni di un rettangolo.

```csharp
public struct Rectangle : IEquatable<Rectangle>
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Rectangle](rectangle/#constructor_1)(Point, Size) | Inizializza una nuova istanza della struct `Rectangle` con la posizione e le dimensioni specificate. |
| [Rectangle](rectangle/#constructor)(int, int, int, int) | Inizializza una nuova istanza della struttura Rectangle con la posizione e le dimensioni specificate. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Bottom](../../system.drawing/rectangle/bottom/) { get; } | Ottiene la coordinata y che è la somma dei valori delle proprietà Y e Height di questa struttura Rectangle. |
| [Height](../../system.drawing/rectangle/height/) { get; set; } | Ottiene o imposta l'altezza di questa struttura Rectangle. |
| [IsEmpty](../../system.drawing/rectangle/isempty/) { get; } | Restituisce un valore che indica se tutte le proprietà numeriche di questo `Rectangle` hanno valore zero. |
| [Left](../../system.drawing/rectangle/left/) { get; } | Ottiene la coordinata x del bordo sinistro di questa struttura Rectangle. |
| [Location](../../system.drawing/rectangle/location/) { get; set; } | Ottiene o imposta le coordinate dell'angolo superiore sinistro di questa struttura Rectangle. |
| [Right](../../system.drawing/rectangle/right/) { get; } | Ottiene la coordinata x che è la somma dei valori delle proprietà X e Width di questa struttura Rectangle. |
| [Size](../../system.drawing/rectangle/size/) { get; set; } | Ottiene o imposta la dimensione di questo Rectangle. |
| [Top](../../system.drawing/rectangle/top/) { get; } | Ottiene la coordinata y del bordo superiore di questa struttura Rectangle. |
| [Width](../../system.drawing/rectangle/width/) { get; set; } | Ottiene o imposta la larghezza di questa struttura Rectangle. |
| [X](../../system.drawing/rectangle/x/) { get; set; } | Ottiene o imposta la coordinata x dell'angolo superiore sinistro di questa struttura Rectangle. |
| [Y](../../system.drawing/rectangle/y/) { get; set; } | Ottiene o imposta la coordinata y dell'angolo superiore sinistro di questa struttura Rectangle. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| static [Ceiling](../../system.drawing/rectangle/ceiling/)(RectangleF) | Converte la struttura RectangleF specificata in una struttura Rectangle arrotondando i valori di RectangleF al successivo valore intero più alto. |
| static [FromLTRB](../../system.drawing/rectangle/fromltrb/)(int, int, int, int) | Crea una struttura Rectangle con le posizioni dei bordi specificate. |
| static [Inflate](../../system.drawing/rectangle/inflate/)(Rectangle, int, int) | Crea un `Rectangle` che viene ingrandito dell'importo specificato. |
| static [Intersect](../../system.drawing/rectangle/intersect/)(Rectangle, Rectangle) | Restituisce una terza struttura Rectangle che rappresenta l'intersezione di due altre strutture Rectangle. Se non c'è intersezione, viene restituito un Rectangle vuoto. |
| static [Round](../../system.drawing/rectangle/round/)(RectangleF) | Converte il RectangleF specificato in un Rectangle arrotondando i valori di RectangleF al valore intero più vicino. |
| static [Truncate](../../system.drawing/rectangle/truncate/)(RectangleF) | Converte il RectangleF specificato in un Rectangle troncando i valori di RectangleF. |
| static [Union](../../system.drawing/rectangle/union/)(Rectangle, Rectangle) | Ottiene una struttura Rectangle che contiene l'unione di due strutture Rectangle. |
| [Contains](../../system.drawing/rectangle/contains/#contains_1)(Point) | Determina se il punto specificato è contenuto all'interno di questa struttura Rectangle. |
| [Contains](../../system.drawing/rectangle/contains/#contains_2)(Rectangle) | Determina se la regione rettangolare rappresentata da *rect* è interamente contenuta nella regione rettangolare rappresentata da questo `Rectangle`. |
| [Contains](../../system.drawing/rectangle/contains/#contains)(int, int) | Determina se il punto specificato è contenuto all'interno di questa struttura Rectangle. |
| override [Equals](../../system.drawing/rectangle/equals/#equals_1)(object) | Verifica se obj è una struttura Rectangle con la stessa posizione e dimensione di questa struttura Rectangle. |
| [Equals](../../system.drawing/rectangle/equals/#equals)(Rectangle) | Verifica se l'altra struttura `Rectangle` ha la stessa posizione e dimensione di questa struttura `Rectangle`. |
| override [GetHashCode](../../system.drawing/rectangle/gethashcode/)() | Restituisce il codice hash per questa struttura Rectangle. Per informazioni sull'uso dei codici hash, vedere GetHashCode. |
| [Inflate](../../system.drawing/rectangle/inflate/#inflate_1)(Size) | Ingrandisce questo Rectangle dell'importo specificato. |
| [Inflate](../../system.drawing/rectangle/inflate/#inflate)(int, int) | Ingrandisce questo Rectangle dell'importo specificato. |
| [Intersect](../../system.drawing/rectangle/intersect/)(Rectangle) | Sostituisce questo Rectangle con l'intersezione di sé stesso e del Rectangle specificato. |
| [IntersectsWith](../../system.drawing/rectangle/intersectswith/)(Rectangle) | Determina se questo rettangolo interseca con *rect*. |
| [Offset](../../system.drawing/rectangle/offset/#offset_1)(Point) | Regola la posizione di questo rettangolo dell'importo specificato. |
| [Offset](../../system.drawing/rectangle/offset/#offset)(int, int) | Regola la posizione di questo rettangolo dell'importo specificato. |
| override [ToString](../../system.drawing/rectangle/tostring/)() | Converte gli attributi di questo `Rectangle` in una stringa leggibile dall'uomo. |
| [operator ==](../../system.drawing/rectangle/op_equality/) | Verifica se due strutture Rectangle hanno la stessa posizione e dimensione. |
| [operator !=](../../system.drawing/rectangle/op_inequality/) | Verifica se due strutture Rectangle differiscono per posizione o dimensione. |

## Campi

| Nome | Descrizione |
| --- | --- |
| static readonly [Empty](../../system.drawing/rectangle/empty/) | Rappresenta una struttura Rectangle con le sue proprietà lasciate non inizializzate. |

### Vedi anche

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


