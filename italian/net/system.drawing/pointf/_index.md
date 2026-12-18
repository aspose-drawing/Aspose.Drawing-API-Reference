---
title: "Struttura PointF"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "System.Drawing.PointF struct. Rappresenta una coppia ordinata di coordinate x e y a virgola mobile che definisce un punto in un piano bidimensionale."
type: docs
weight: 910
url: /it/net/system.drawing/pointf/
---
## PointF structure

Rappresenta una coppia ordinata di coordinate in virgola mobile x e y che definisce un punto in un piano bidimensionale.

```csharp
public struct PointF : IEquatable<PointF>
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [PointF](pointf/)(float, float) | Inizializza una nuova istanza della struttura PointF con le coordinate specificate. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [IsEmpty](../../system.drawing/pointf/isempty/) { get; } | Restituisce un valore che indica se questo PointF è vuoto. |
| [X](../../system.drawing/pointf/x/) { get; set; } | Ottiene o imposta la coordinata x di questo PointF. |
| [Y](../../system.drawing/pointf/y/) { get; set; } | Ottiene o imposta la coordinata y di questo PointF. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| static [Add](../../system.drawing/pointf/add/#add)(PointF, Size) | Trasla un dato PointF di una SizeF specificata. |
| static [Add](../../system.drawing/pointf/add/#add_1)(PointF, SizeF) | Trasla un dato PointF di una SizeF specificata. |
| static [Subtract](../../system.drawing/pointf/subtract/#subtract)(PointF, Size) | Trasla un `PointF` del negativo di una [`Size`](../size/) . |
| static [Subtract](../../system.drawing/pointf/subtract/#subtract_1)(PointF, SizeF) | Trasla un `PointF` del negativo di una [`Size`](../size/) . |
| override [Equals](../../system.drawing/pointf/equals/#equals_1)(object) | Specifica se questo PointF contiene le stesse coordinate dell'Object specificato. |
| [Equals](../../system.drawing/pointf/equals/#equals)(PointF) | Verifica se un'altra struttura `PointF` ha la stessa posizione di questa struttura `PointF`. |
| override [GetHashCode](../../system.drawing/pointf/gethashcode/)() | Restituisce un codice hash per questa istanza. |
| override [ToString](../../system.drawing/pointf/tostring/)() | Converte gli attributi di questo `PointF` in una stringa leggibile dall'uomo. |
| [operator +](../../system.drawing/pointf/op_addition/#op_addition) | Trasla un `PointF` di una [`Size`](../size/) data . (2 operatori) |
| [operator ==](../../system.drawing/pointf/op_equality/) | Confronta due strutture PointF. Il risultato specifica se i valori delle proprietà X e Y delle due strutture PointF sono uguali. |
| [operator !=](../../system.drawing/pointf/op_inequality/) | Determina se le coordinate dei punti specificati non sono uguali. |
| [operator -](../../system.drawing/pointf/op_subtraction/#op_subtraction) | Trasla un `PointF` del negativo di una [`Size`](../size/) data . (2 operatori) |

## Campi

| Nome | Descrizione |
| --- | --- |
| static readonly [Empty](../../system.drawing/pointf/empty/) | Rappresenta una nuova istanza della classe PointF con i dati dei membri lasciati non inizializzati. |

### Vedi anche

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


