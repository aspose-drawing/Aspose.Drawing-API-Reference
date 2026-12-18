---
title: "Struct Rectangle"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Aspose.Drawing.Rectangle struct. Memorizza un insieme di quattro interi che rappresentano la posizione e le dimensioni di un rettangolo"
type: docs
weight: 1000
url: /it/net/aspose.drawing/rectangle/
---
## Rectangle structure

Memorizza un insieme di quattro interi che rappresentano la posizione e le dimensioni di un rettangolo.

```csharp
public struct Rectangle : IEquatable<Rectangle>
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Rectangle](rectangle/#constructor)(Point, Size) | Inizializza una nuova istanza della struct `Rectangle` con la posizione e le dimensioni specificate. |
| [Rectangle](rectangle/#constructor_1)(int, int, int, int) | Inizializza una nuova istanza della struttura Rectangle con la posizione e le dimensioni specificate. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Bottom](../../aspose.drawing/rectangle/bottom/) { get; } | Ottiene la coordinata y che è la somma dei valori delle proprietà Y e Height di questa struttura Rectangle. |
| [Height](../../aspose.drawing/rectangle/height/) { get; set; } | Ottiene o imposta l'altezza di questa struttura Rectangle. |
| [IsEmpty](../../aspose.drawing/rectangle/isempty/) { get; } | Restituisce un valore che indica se tutte le proprietà numeriche di questo `Rectangle` hanno valore zero. |
| [Left](../../aspose.drawing/rectangle/left/) { get; } | Ottiene la coordinata x del bordo sinistro di questa struttura Rectangle. |
| [Location](../../aspose.drawing/rectangle/location/) { get; set; } | Ottiene o imposta le coordinate dell'angolo superiore sinistro di questa struttura Rectangle. |
| [Right](../../aspose.drawing/rectangle/right/) { get; } | Ottiene la coordinata x che è la somma dei valori delle proprietà X e Width di questa struttura Rectangle. |
| [Size](../../aspose.drawing/rectangle/size/) { get; set; } | Ottiene o imposta la dimensione di questo Rectangle. |
| [Top](../../aspose.drawing/rectangle/top/) { get; } | Ottiene la coordinata y del bordo superiore di questa struttura Rectangle. |
| [Width](../../aspose.drawing/rectangle/width/) { get; set; } | Ottiene o imposta la larghezza di questa struttura Rectangle. |
| [X](../../aspose.drawing/rectangle/x/) { get; set; } | Ottiene o imposta la coordinata x dell'angolo superiore sinistro di questa struttura Rectangle. |
| [Y](../../aspose.drawing/rectangle/y/) { get; set; } | Ottiene o imposta la coordinata y dell'angolo superiore sinistro di questa struttura Rectangle. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| static [Ceiling](../../aspose.drawing/rectangle/ceiling/)(RectangleF) | Converte la struttura RectangleF specificata in una struttura Rectangle arrotondando i valori di RectangleF al successivo valore intero più alto. |
| static [FromLTRB](../../aspose.drawing/rectangle/fromltrb/)(int, int, int, int) | Crea una struttura Rectangle con le posizioni dei bordi specificate. |
| static [Inflate](../../aspose.drawing/rectangle/inflate/)(Rectangle, int, int) | Crea un `Rectangle` che viene ingrandito dell'importo specificato. |
| static [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle, Rectangle) | Restituisce una terza struttura Rectangle che rappresenta l'intersezione di due altre strutture Rectangle. Se non c'è intersezione, viene restituito un Rectangle vuoto. |
| static [Round](../../aspose.drawing/rectangle/round/)(RectangleF) | Converte il RectangleF specificato in un Rectangle arrotondando i valori di RectangleF al valore intero più vicino. |
| static [Truncate](../../aspose.drawing/rectangle/truncate/)(RectangleF) | Converte il RectangleF specificato in un Rectangle troncando i valori di RectangleF. |
| static [Union](../../aspose.drawing/rectangle/union/)(Rectangle, Rectangle) | Ottiene una struttura Rectangle che contiene l'unione di due strutture Rectangle. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains)(Point) | Determina se il punto specificato è contenuto all'interno di questa struttura Rectangle. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_1)(Rectangle) | Determina se la regione rettangolare rappresentata da *rect* è interamente contenuta nella regione rettangolare rappresentata da questo `Rectangle`. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_2)(int, int) | Determina se il punto specificato è contenuto all'interno di questa struttura Rectangle. |
| override [Equals](../../aspose.drawing/rectangle/equals/#equals_1)(object) | Verifica se obj è una struttura Rectangle con la stessa posizione e dimensione di questa struttura Rectangle. |
| [Equals](../../aspose.drawing/rectangle/equals/#equals)(Rectangle) | Verifica se l'altra struttura `Rectangle` ha la stessa posizione e dimensione di questa struttura `Rectangle`. |
| override [GetHashCode](../../aspose.drawing/rectangle/gethashcode/)() | Restituisce il codice hash per questa struttura Rectangle. Per informazioni sull'uso dei codici hash, vedere GetHashCode. |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate)(Size) | Ingrandisce questo Rectangle dell'importo specificato. |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate_1)(int, int) | Ingrandisce questo Rectangle dell'importo specificato. |
| [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle) | Sostituisce questo Rectangle con l'intersezione di sé stesso e del Rectangle specificato. |
| [IntersectsWith](../../aspose.drawing/rectangle/intersectswith/)(Rectangle) | Determina se questo rettangolo interseca con *rect*. |
| [Offset](../../aspose.drawing/rectangle/offset/#offset)(Point) | Regola la posizione di questo rettangolo dell'importo specificato. |
| [Offset](../../aspose.drawing/rectangle/offset/#offset_1)(int, int) | Regola la posizione di questo rettangolo dell'importo specificato. |
| override [ToString](../../aspose.drawing/rectangle/tostring/)() | Converte gli attributi di questo `Rectangle` in una stringa leggibile dall'uomo. |
| [operator ==](../../aspose.drawing/rectangle/op_equality/) | Verifica se due strutture Rectangle hanno la stessa posizione e dimensione. |
| [operator !=](../../aspose.drawing/rectangle/op_inequality/) | Verifica se due strutture Rectangle differiscono per posizione o dimensione. |

## Campi

| Nome | Descrizione |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectangle/empty/) | Rappresenta una struttura Rectangle con le sue proprietà lasciate non inizializzate. |

### Vedi anche

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


