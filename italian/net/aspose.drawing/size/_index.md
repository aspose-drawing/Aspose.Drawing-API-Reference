---
title: "Struttura Size"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Aspose.Drawing.Size struct. Memorizza una coppia ordinata di interi tipicamente larghezza e altezza di un rettangolo"
type: docs
weight: 1040
url: /it/net/aspose.drawing/size/
---
## Size structure

Memorizza una coppia ordinata di interi, tipicamente la larghezza e l'altezza di un rettangolo.

```csharp
public struct Size : IEquatable<Size>
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Size](size/#constructor)(Point) | Inizializza una nuova istanza della struttura `Size` dal Point specificato. |
| [Size](size/#constructor_1)(int, int) | Inizializza una nuova istanza della struttura `Size` dalle dimensioni specificate. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Height](../../aspose.drawing/size/height/) { get; set; } | Ottiene o imposta la componente verticale di questo Size. |
| [IsEmpty](../../aspose.drawing/size/isempty/) { get; } | Ottiene un valore che indica se questo Size ha larghezza e altezza pari a 0. |
| [Width](../../aspose.drawing/size/width/) { get; set; } | Ottiene o imposta la componente orizzontale di questo Size. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| static [Add](../../aspose.drawing/size/add/)(Size, Size) | Aggiunge la larghezza e l'altezza di una struttura Size alla larghezza e all'altezza di un'altra struttura Size. |
| static [Ceiling](../../aspose.drawing/size/ceiling/)(SizeF) | Converte la struttura SizeF specificata in una struttura Size arrotondando i valori della struttura Size al prossimo intero superiore. |
| static [Round](../../aspose.drawing/size/round/)(SizeF) | Converte la struttura SizeF specificata in una struttura Size arrotondando i valori della struttura SizeF al valore intero più vicino. |
| static [Subtract](../../aspose.drawing/size/subtract/)(Size, Size) | Sottrae la larghezza e l'altezza di una struttura Size dalla larghezza e dall'altezza di un'altra struttura Size. |
| static [Truncate](../../aspose.drawing/size/truncate/)(SizeF) | Converte la struttura SizeF specificata in una struttura Size troncando i valori della struttura SizeF al prossimo intero inferiore. |
| override [Equals](../../aspose.drawing/size/equals/#equals_1)(object) | Verifica se l'oggetto specificato è un Size con le stesse dimensioni di questo Size. |
| [Equals](../../aspose.drawing/size/equals/#equals)(Size) | Verifica se l'altra struttura `Size` ha le stesse dimensioni di questa struttura `Size`. |
| override [GetHashCode](../../aspose.drawing/size/gethashcode/)() | Restituisce un codice hash per questa struttura Size. |
| override [ToString](../../aspose.drawing/size/tostring/)() | Converte gli attributi di questo `Size` in una stringa leggibile dall'uomo. |
| [operator +](../../aspose.drawing/size/op_addition/) | Aggiunge la larghezza e l'altezza di una struttura Size alla larghezza e all'altezza di un'altra struttura Size. |
| [operator /](../../aspose.drawing/size/op_division/#op_division) | Divide `Size` per un Int32 producendo `Size`. (2 operatori) |
| [operator ==](../../aspose.drawing/size/op_equality/) | Verifica se due strutture Size sono uguali. |
| [explicit operator](../../aspose.drawing/size/op_explicit/) | Converte il Size specificato in un Point. |
| [implicit operator](../../aspose.drawing/size/op_implicit/) | Converte il Size specificato in un SizeF. |
| [operator !=](../../aspose.drawing/size/op_inequality/) | Verifica se due strutture Size sono diverse. |
| [operator *](../../aspose.drawing/size/op_multiply/#op_multiply_1) | Moltiplica un `Size` per un Int32 producendo `Size`. (4 operatori) |
| [operator -](../../aspose.drawing/size/op_subtraction/) | Sottrae la larghezza e l'altezza di una struttura Size dalla larghezza e dall'altezza di un'altra struttura Size. |

## Campi

| Nome | Descrizione |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/size/empty/) | Ottiene una struttura Size che ha valori di Height e Width pari a 0. |

### Vedi anche

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


