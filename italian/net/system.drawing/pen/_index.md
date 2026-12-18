---
title: "Classe Pen"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Classe System.Drawing.Pen. Definisce un oggetto usato per disegnare linee e curve."
type: docs
weight: 880
url: /it/net/system.drawing/pen/
---
## Pen class

Definisce un oggetto utilizzato per disegnare linee e curve.

```csharp
public class Pen : IDisposable
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Pen](pen/#constructor)(Brush) | Inizializza una nuova istanza della classe `Pen` con il Brush specificato. |
| [Pen](pen/#constructor_2)(Color) | Inizializza una nuova istanza della classe `Pen` con il Color specificato. |
| [Pen](pen/#constructor_1)(Brush, float) | Inizializza una nuova istanza della classe Pen con il Brush e la Width specificati. |
| [Pen](pen/#constructor_3)(Color, float) | Inizializza una nuova istanza della classe Pen con le proprietà Color e Width specificate. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Alignment](../../system.drawing/pen/alignment/) { get; set; } | Ottiene o imposta l'allineamento per questa Pen. |
| [Brush](../../system.drawing/pen/brush/) { get; set; } | Ottiene o imposta il pennello che determina gli attributi di questa penna. |
| [Color](../../system.drawing/pen/color/) { get; set; } | Ottiene o imposta il colore di questa penna. |
| [CompoundArray](../../system.drawing/pen/compoundarray/) { get; set; } | Ottiene o imposta un array di valori che specifica una penna composta. Una penna composta disegna una linea composta formata da linee parallele e spazi. |
| [CustomEndCap](../../system.drawing/pen/customendcap/) { get; set; } | Ottiene o imposta un cappuccio personalizzato da utilizzare alla fine delle linee disegnate con questa penna. |
| [CustomStartCap](../../system.drawing/pen/customstartcap/) { get; set; } | Ottiene o imposta un cappuccio personalizzato da utilizzare all'inizio delle linee disegnate con questa penna. |
| [DashCap](../../system.drawing/pen/dashcap/) { get; set; } | Ottiene o imposta lo stile del cappuccio usato alla fine dei trattini che compongono le linee tratteggiate disegnate con questa penna. |
| [DashOffset](../../system.drawing/pen/dashoffset/) { get; set; } | Ottiene o imposta la distanza dall'inizio di una linea all'inizio di un modello di trattini. |
| [DashPattern](../../system.drawing/pen/dashpattern/) { get; set; } | Ottiene o imposta un array di trattini e spazi personalizzati. |
| [DashStyle](../../system.drawing/pen/dashstyle/) { get; set; } | Ottiene o imposta lo stile usato per le linee tratteggiate disegnate con questa penna. |
| [EndCap](../../system.drawing/pen/endcap/) { get; set; } | Ottiene o imposta lo stile del cappuccio usato alla fine delle linee disegnate con questa penna. |
| [LineJoin](../../system.drawing/pen/linejoin/) { get; set; } | Ottiene o imposta lo stile di unione per le estremità di due linee consecutive disegnate con questa penna. |
| [MiterLimit](../../system.drawing/pen/miterlimit/) { get; set; } | Ottiene o imposta il limite dello spessore dell'unione su un angolo a spigolo. |
| [PenType](../../system.drawing/pen/pentype/) { get; } | Ottiene lo stile delle linee disegnate con questa penna. |
| [StartCap](../../system.drawing/pen/startcap/) { get; set; } | Ottiene o imposta lo stile del cappuccio usato all'inizio delle linee disegnate con questa penna. |
| [Transform](../../system.drawing/pen/transform/) { get; set; } | Ottiene o imposta una copia della trasformazione geometrica per questa penna. |
| [Width](../../system.drawing/pen/width/) { get; set; } | Ottiene o imposta la larghezza di questa penna, nelle unità dell'oggetto Graphics utilizzato per il disegno. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [Clone](../../system.drawing/pen/clone/)() | Crea una copia esatta di questa penna. |
| [Dispose](../../system.drawing/pen/dispose/)() | Rilascia tutte le risorse utilizzate da questa penna. |
| [MultiplyTransform](../../system.drawing/pen/multiplytransform/#multiplytransform)(Matrix) | Moltiplica la matrice di trasformazione per questa penna per la Matrice specificata. |
| [MultiplyTransform](../../system.drawing/pen/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Moltiplica la matrice di trasformazione per questa penna per la Matrice specificata nell'ordine specificato. |
| [ResetTransform](../../system.drawing/pen/resettransform/)() | Reimposta la matrice di trasformazione geometrica per questa penna all'identità. |
| [RotateTransform](../../system.drawing/pen/rotatetransform/#rotatetransform)(float) | Ruota la trasformazione geometrica locale dell'angolo specificato. Questo metodo antepone la rotazione alla trasformazione. |
| [RotateTransform](../../system.drawing/pen/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Ruota la trasformazione geometrica locale dell'angolo specificato nell'ordine specificato. |
| [ScaleTransform](../../system.drawing/pen/scaletransform/#scaletransform)(float, float) | Scala la trasformazione geometrica locale per i fattori specificati. Questo metodo antepone la matrice di scala alla trasformazione. |
| [ScaleTransform](../../system.drawing/pen/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Scala la trasformazione geometrica locale per i fattori specificati nell'ordine specificato. |
| [SetLineCap](../../system.drawing/pen/setlinecap/)(LineCap, LineCap, DashCap) | Imposta i valori che determinano lo stile del cap usato per terminare le linee disegnate da questo `Pen`. |
| [TranslateTransform](../../system.drawing/pen/translatetransform/#translatetransform)(float, float) | Trasla la trasformazione geometrica locale delle dimensioni specificate. Questo metodo antepone la traslazione alla trasformazione. |
| [TranslateTransform](../../system.drawing/pen/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Trasla la trasformazione geometrica locale delle dimensioni specificate nell'ordine specificato. |

### Vedi anche

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


