---
title: "Classe FontFamily"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Classe System.Drawing.FontFamily. Definisce un gruppo di caratteri tipografici con un design di base simile e alcune variazioni negli stili. Questa classe non può essere ereditata."
type: docs
weight: 500
url: /it/net/system.drawing/fontfamily/
---
## FontFamily class

Definisce un gruppo di tipi di carattere con un design di base simile e alcune variazioni di stile. Questa classe non può essere ereditata.

```csharp
public sealed class FontFamily : IDisposable
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [FontFamily](fontfamily/#constructor)(string) | Inizializza una nuova istanza della classe `FontFamily` con il nome specificato. |
| [FontFamily](fontfamily/#constructor_1)(string, FontCollection) | Inizializza una nuova istanza della classe `FontFamily`. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| static [GenericMonospace](../../system.drawing/fontfamily/genericmonospace/) { get; } | Ottiene un FontFamily monospazio generico. |
| static [GenericSansSerif](../../system.drawing/fontfamily/genericsansserif/) { get; } | Ottiene un oggetto FontFamily sans serif generico. |
| static [GenericSerif](../../system.drawing/fontfamily/genericserif/) { get; } | Ottiene un FontFamily serif generico. |
| [Name](../../system.drawing/fontfamily/name/) { get; } | Ottiene il nome di questo FontFamily. |
| static [Families](../../system.drawing/fontfamily/families/) { get; } | Ottiene un array che contiene tutti gli oggetti FontFamily associati al contesto grafico corrente. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [Dispose](../../system.drawing/fontfamily/dispose/)() | Rilascia tutte le risorse utilizzate da questo FontFamily. |
| override [Equals](../../system.drawing/fontfamily/equals/)(object) | Indica se l'oggetto specificato è un FontFamily ed è identico a questo FontFamily. |
| [GetCellAscent](../../system.drawing/fontfamily/getcellascent/)(FontStyle) | Restituisce l'ascesa della cella, in unità di design, del FontFamily dello stile specificato. |
| [GetCellDescent](../../system.drawing/fontfamily/getcelldescent/)(FontStyle) | Restituisce la discesa della cella, in unità di design, del FontFamily dello stile specificato. |
| [GetEmHeight](../../system.drawing/fontfamily/getemheight/)(FontStyle) | Ottiene l'altezza, in unità di design del font, del quadrato EM per lo stile specificato. |
| override [GetHashCode](../../system.drawing/fontfamily/gethashcode/)() | Ottiene un codice hash per questo FontFamily. |
| [GetLineSpacing](../../system.drawing/fontfamily/getlinespacing/)(FontStyle) | Restituisce l'interlinea, in unità di design, del FontFamily dello stile specificato. L'interlinea è la distanza verticale tra le linee di base di due righe di testo consecutive. |
| [GetName](../../system.drawing/fontfamily/getname/)(int) | Restituisce il nome, nella lingua specificata, di questo FontFamily. |
| [IsStyleAvailable](../../system.drawing/fontfamily/isstyleavailable/)(FontStyle) | Indica se l'enumerazione FontStyle specificata è disponibile. |

### Vedi anche

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


