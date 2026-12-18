---
title: "Struttura Size"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Struttura System.Drawing.Size. Memorizza una coppia ordinata di interi tipicamente la larghezza e l'altezza di un rettangolo."
type: docs
weight: 1040
url: /it/net/system.drawing/size/
---
## Size structure

Memorizza una coppia ordinata di interi, tipicamente la larghezza e l'altezza di un rettangolo.

```csharp
public struct Size : IEquatable<Size>
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Size](size/#constructor_1)(Point) | Inizializza una nuova istanza della struttura `Size` dal Point specificato. |
| [Size](size/#constructor)(int, int) | Inizializza una nuova istanza della struttura `Size` dalle dimensioni specificate. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Height](../../system.drawing/size/height/) { get; set; } | Ottiene o imposta la componente verticale di questo Size. |
| [IsEmpty](../../system.drawing/size/isempty/) { get; } | Ottiene un valore che indica se questo Size ha larghezza e altezza pari a 0. |
| [Width](../../system.drawing/size/width/) { get; set; } | Ottiene o imposta la componente orizzontale di questo Size. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| static [Add](../../system.drawing/size/add/)(Size, Size) | Aggiunge la larghezza e l'altezza di una struttura Size alla larghezza e all'altezza di un'altra struttura Size. |
| static [Ceiling](../../system.drawing/size/ceiling/)(SizeF) | Converte la struttura SizeF specificata in una struttura Size arrotondando i valori della struttura Size al prossimo intero superiore. |
| static [Round](../../system.drawing/size/round/)(SizeF) | Converte la struttura SizeF specificata in una struttura Size arrotondando i valori della struttura SizeF al valore intero più vicino. |
| static [Subtract](../../system.drawing/size/subtract/)(Size, Size) | Sottrae la larghezza e l'altezza di una struttura Size dalla larghezza e dall'altezza di un'altra struttura Size. |
| static [Truncate](../../system.drawing/size/truncate/)(SizeF) | Converte la struttura SizeF specificata in una struttura Size troncando i valori della struttura SizeF al prossimo intero inferiore. |
| override [Equals](../../system.drawing/size/equals/#equals_1)(object) | Verifica se l'oggetto specificato è un Size con le stesse dimensioni di questo Size. |
| [Equals](../../system.drawing/size/equals/#equals)(Size) | Verifica se l'altra struttura `Size` ha le stesse dimensioni di questa struttura `Size`. |
| override [GetHashCode](../../system.drawing/size/gethashcode/)() | Restituisce un codice hash per questa struttura Size. |
| override [ToString](../../system.drawing/size/tostring/)() | Converte gli attributi di questo `Size` in una stringa leggibile dall'uomo. |
| [operator +](../../system.drawing/size/op_addition/) | Aggiunge la larghezza e l'altezza di una struttura Size alla larghezza e all'altezza di un'altra struttura Size. |
| [operator /](../../system.drawing/size/op_division/#op_division) | Divide `Size` per un Int32 producendo `Size`. (2 operatori) |
| [operator ==](../../system.drawing/size/op_equality/) | Verifica se due strutture Size sono uguali. |
| [explicit operator](../../system.drawing/size/op_explicit/) | Converte il Size specificato in un Point. |
| [implicit operator](../../system.drawing/size/op_implicit/) | Converte il Size specificato in un SizeF. |
| [operator !=](../../system.drawing/size/op_inequality/) | Verifica se due strutture Size sono diverse. |
| [operator *](../../system.drawing/size/op_multiply/#op_multiply) | Moltiplica un `Size` per un Int32 producendo `Size`. (4 operatori) |
| [operator -](../../system.drawing/size/op_subtraction/) | Sottrae la larghezza e l'altezza di una struttura Size dalla larghezza e dall'altezza di un'altra struttura Size. |

## Campi

| Nome | Descrizione |
| --- | --- |
| static readonly [Empty](../../system.drawing/size/empty/) | Ottiene una struttura Size che ha valori di Height e Width pari a 0. |

### Vedi anche

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


