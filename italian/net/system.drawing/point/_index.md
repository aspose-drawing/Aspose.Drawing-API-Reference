---
title: "Struttura Point"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Struct System.Drawing.Point. Rappresenta una coppia ordinata di coordinate intere x e y che definisce un punto in un piano bidimensionale."
type: docs
weight: 900
url: /it/net/system.drawing/point/
---
## Point structure

Rappresenta una coppia ordinata di coordinate intere x e y che definisce un punto in un piano bidimensionale.

```csharp
public struct Point : IEquatable<Point>
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Point](point/#constructor)(int) | Inizializza una nuova istanza della struct `Point` utilizzando coordinate specificate da un valore intero. |
| [Point](point/#constructor_2)(Size) | Inizializza una nuova istanza della struct `Point` da un [`Size`](../size/) . |
| [Point](point/#constructor_1)(int, int) | Inizializza una nuova istanza della struct `Point` con le coordinate specificate. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [IsEmpty](../../system.drawing/point/isempty/) { get; } | Ottiene un valore che indica se questo Point è vuoto. |
| [X](../../system.drawing/point/x/) { get; set; } | Ottiene o imposta la coordinata x di questo Point. |
| [Y](../../system.drawing/point/y/) { get; set; } | Ottiene o imposta la coordinata y di questo Point. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| static [Add](../../system.drawing/point/add/)(Point, Size) | Aggiunge la Size specificata al Point specificato. |
| static [Ceiling](../../system.drawing/point/ceiling/)(PointF) | Converte un [`PointF`](../pointf/) in un `Point` eseguendo un'operazione di arrotondamento per eccesso su tutte le coordinate. |
| static [Round](../../system.drawing/point/round/)(PointF) | Converte il PointF specificato in un oggetto Point arrotondando i valori del Point al numero intero più vicino. |
| static [Subtract](../../system.drawing/point/subtract/)(Point, Size) | Trasla un `Point` usando il valore negativo di una data [`Size`](../size/) . |
| static [Truncate](../../system.drawing/point/truncate/)(PointF) | Converte un PointF in un Point eseguendo un'operazione di troncamento su tutte le coordinate. |
| override [Equals](../../system.drawing/point/equals/#equals_1)(object) | Specifica se questo Point contiene le stesse coordinate dell'Object specificato. |
| [Equals](../../system.drawing/point/equals/#equals)(Point) | Verifica se un'altra struttura `Point` ha la stessa posizione di questa struttura `Point`. |
| override [GetHashCode](../../system.drawing/point/gethashcode/)() | Restituisce un codice hash per questo Point. |
| [Offset](../../system.drawing/point/offset/#offset_1)(Point) | Trasla questo Point del Point specificato. |
| [Offset](../../system.drawing/point/offset/#offset)(int, int) | Trasla questo Point dell'importo specificato. |
| override [ToString](../../system.drawing/point/tostring/)() | Converte gli attributi di questo `Point` in una stringa leggibile dall'uomo. |
| [operator +](../../system.drawing/point/op_addition/) | Trasla un `Point` di una data [`Size`](../size/) . |
| [operator ==](../../system.drawing/point/op_equality/) | Confronta due oggetti Point. Il risultato specifica se i valori delle proprietà X e Y dei due oggetti Point sono uguali. |
| [explicit operator](../../system.drawing/point/op_explicit/) | Crea una [`Size`](../size/) con le coordinate del `Point` specificato. |
| [implicit operator](../../system.drawing/point/op_implicit/) | Converte la struttura Point specificata in una struttura PointF. |
| [operator !=](../../system.drawing/point/op_inequality/) | Confronta due oggetti Point. Il risultato specifica se i valori delle proprietà X o Y dei due oggetti Point sono diversi. |
| [operator -](../../system.drawing/point/op_subtraction/) | Trasla un `Point` usando il valore negativo di una data [`Size`](../size/) . |

## Campi

| Nome | Descrizione |
| --- | --- |
| static readonly [Empty](../../system.drawing/point/empty/) | Rappresenta un Point i cui valori X e Y sono impostati a zero. |

### Vedi anche

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


