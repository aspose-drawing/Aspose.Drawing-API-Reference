---
title: "Classe TextureBrush"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Aspose.Drawing.TextureBrush class. Ogni proprietà della classe TextureBrush è un oggetto Brush che utilizza un'immagine per riempire l'interno di una forma. Questa classe non può essere ereditata"
type: docs
weight: 1210
url: /it/net/aspose.drawing/texturebrush/
---
## TextureBrush class

Ogni proprietà della classe TextureBrush è un oggetto Brush che utilizza un'immagine per riempire l'interno di una forma. Questa classe non può essere ereditata.

```csharp
public sealed class TextureBrush : Brush
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [TextureBrush](texturebrush/#constructor)(Image) | Inizializza una nuova istanza della classe `TextureBrush` che utilizza l'immagine specificata. |
| [TextureBrush](texturebrush/#constructor_3)(Image, RectangleF) | Inizializza una nuova istanza della classe `TextureBrush` che utilizza l'immagine specificata e il rettangolo di delimitazione. |
| [TextureBrush](texturebrush/#constructor_1)(Image, WrapMode) | Inizializza una nuova istanza della classe `TextureBrush` che utilizza l'immagine specificata e la modalità di avvolgimento. |
| [TextureBrush](texturebrush/#constructor_4)(Image, RectangleF, ImageAttributes) | Inizializza una nuova istanza della classe `TextureBrush` che utilizza l'immagine specificata, il rettangolo di delimitazione e gli attributi dell'immagine. |
| [TextureBrush](texturebrush/#constructor_2)(Image, WrapMode, RectangleF) | Inizializza una nuova istanza della classe `TextureBrush` che utilizza l'immagine specificata, la modalità di avvolgimento e il rettangolo di delimitazione. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Image](../../aspose.drawing/texturebrush/image/) { get; } | Ottiene l'oggetto Image associato a questo oggetto TextureBrush. |
| [Transform](../../aspose.drawing/texturebrush/transform/) { get; set; } | Ottiene o imposta una copia dell'oggetto Matrix che definisce una trasformazione geometrica locale per l'immagine associata a questo oggetto TextureBrush. |
| [WrapMode](../../aspose.drawing/texturebrush/wrapmode/) { get; set; } | Ottiene o imposta un'enumerazione WrapMode che indica la modalità di avvolgimento per questo oggetto TextureBrush. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| override [Clone](../../aspose.drawing/texturebrush/clone/)() | Crea una copia esatta di questo oggetto TextureBrush. |
| [Dispose](../../aspose.drawing/brush/dispose/)() | Rilascia tutte le risorse utilizzate da questo oggetto Brush. |
| [MultiplyTransform](../../aspose.drawing/texturebrush/multiplytransform/#multiplytransform)(Matrix) | Moltiplica l'oggetto Matrix che rappresenta la trasformazione geometrica locale di questo oggetto TextureBrush per l'oggetto Matrix specificato, anteponendo l'oggetto Matrix specificato. |
| [MultiplyTransform](../../aspose.drawing/texturebrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Moltiplica l'oggetto Matrix che rappresenta la trasformazione geometrica locale di questo oggetto TextureBrush per l'oggetto Matrix specificato nell'ordine specificato. |
| [ResetTransform](../../aspose.drawing/texturebrush/resettransform/)() | Reimposta la proprietà Transform di questo oggetto TextureBrush all'identità. |
| [RotateTransform](../../aspose.drawing/texturebrush/rotatetransform/#rotatetransform)(float) | Ruota la trasformazione geometrica locale di questo oggetto TextureBrush dell'importo specificato. Questo metodo antepone la rotazione alla trasformazione. |
| [RotateTransform](../../aspose.drawing/texturebrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Ruota la trasformazione geometrica locale di questo oggetto TextureBrush dell'importo specificato nell'ordine specificato. |
| [ScaleTransform](../../aspose.drawing/texturebrush/scaletransform/#scaletransform)(float, float) | Scala la trasformazione geometrica locale di questo oggetto TextureBrush delle quantità specificate. Questo metodo antepone la matrice di scaling alla trasformazione. |
| [ScaleTransform](../../aspose.drawing/texturebrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Scala la trasformazione geometrica locale di questo oggetto TextureBrush delle quantità specificate nell'ordine specificato. |
| [TranslateTransform](../../aspose.drawing/texturebrush/translatetransform/#translatetransform)(float, float) | Trasla la trasformazione geometrica locale di questo oggetto TextureBrush delle dimensioni specificate. Questo metodo antepone la traslazione alla trasformazione. |
| [TranslateTransform](../../aspose.drawing/texturebrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Trasla la trasformazione geometrica locale di questo oggetto TextureBrush delle dimensioni specificate nell'ordine specificato. |

### Vedi anche

* class [Brush](../brush/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


