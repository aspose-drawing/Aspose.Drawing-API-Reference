---
title: "Classe PathGradientBrush"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Aspose.Drawing.Drawing2D.PathGradientBrush classe. Incapsula un oggetto Brush che riempie l'interno di un oggetto GraphicsPath con un gradiente. Questa classe non può essere ereditata"
type: docs
weight: 360
url: /it/net/aspose.drawing.drawing2d/pathgradientbrush/
---
## PathGradientBrush class

Incapsula un oggetto Brush che riempie l'interno di un oggetto GraphicsPath con un gradiente. Questa classe non può essere ereditata.

```csharp
public sealed class PathGradientBrush : Brush
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [PathGradientBrush](pathgradientbrush/#constructor)(GraphicsPath) | Inizializza una nuova istanza della classe `PathGradientBrush` con il percorso specificato. |
| [PathGradientBrush](pathgradientbrush/#constructor_1)(PointF[]) | Inizializza una nuova istanza della classe `PathGradientBrush` con i punti specificati. |
| [PathGradientBrush](pathgradientbrush/#constructor_3)(Point[]) | Inizializza una nuova istanza della classe `PathGradientBrush` con i punti specificati. |
| [PathGradientBrush](pathgradientbrush/#constructor_2)(PointF[], WrapMode) | Inizializza una nuova istanza della classe `PathGradientBrush` con i punti specificati e la modalità di avvolgimento. |
| [PathGradientBrush](pathgradientbrush/#constructor_4)(Point[], WrapMode) | Inizializza una nuova istanza della classe `PathGradientBrush` con i punti specificati e la modalità di avvolgimento. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Blend](../../aspose.drawing.drawing2d/pathgradientbrush/blend/) { get; set; } | Ottiene o imposta un Blend che specifica le posizioni e i fattori che definiscono un decadimento personalizzato per il gradiente. |
| [CenterColor](../../aspose.drawing.drawing2d/pathgradientbrush/centercolor/) { get; set; } | Ottiene o imposta il colore al centro del gradiente del percorso. |
| [CenterPoint](../../aspose.drawing.drawing2d/pathgradientbrush/centerpoint/) { get; set; } | Ottiene o imposta il punto centrale del gradiente del percorso. |
| [FocusScales](../../aspose.drawing.drawing2d/pathgradientbrush/focusscales/) { get; set; } | Ottiene o imposta il punto focale per la caduta del gradiente. |
| [InterpolationColors](../../aspose.drawing.drawing2d/pathgradientbrush/interpolationcolors/) { get; set; } | Ottiene o imposta un ColorBlend che definisce un gradiente lineare multicolore. |
| [Rectangle](../../aspose.drawing.drawing2d/pathgradientbrush/rectangle/) { get; } | Ottiene un rettangolo di delimitazione per questo PathGradientBrush. |
| [SurroundColors](../../aspose.drawing.drawing2d/pathgradientbrush/surroundcolors/) { get; set; } | Ottiene o imposta un array di colori che corrispondono ai punti nel percorso riempito da questo PathGradientBrush. |
| [Transform](../../aspose.drawing.drawing2d/pathgradientbrush/transform/) { get; set; } | Ottiene o imposta una copia della Matrix che definisce una trasformazione geometrica locale per questo PathGradientBrush. |
| [WrapMode](../../aspose.drawing.drawing2d/pathgradientbrush/wrapmode/) { get; set; } | Ottiene o imposta un WrapMode che indica la modalità di avvolgimento per questo PathGradientBrush. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| override [Clone](../../aspose.drawing.drawing2d/pathgradientbrush/clone/)() | Crea una copia esatta di questo PathGradientBrush. |
| [Dispose](../../aspose.drawing/brush/dispose/)() | Rilascia tutte le risorse utilizzate da questo oggetto Brush. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform)(Matrix) | Aggiorna la matrice di trasformazione del pennello con il prodotto della matrice di trasformazione del pennello moltiplicata per un'altra matrice. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Aggiorna la matrice di trasformazione del pennello con il prodotto della matrice di trasformazione del pennello moltiplicata per un'altra matrice. |
| [ResetTransform](../../aspose.drawing.drawing2d/pathgradientbrush/resettransform/)() | Reimposta la proprietà Transform all'identità. |
| [RotateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform)(float) | Ruota la trasformazione geometrica locale dell'importo specificato. Questo metodo antepone la rotazione alla trasformazione. |
| [RotateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Ruota la trasformazione geometrica locale dell'importo specificato nell'ordine specificato. |
| [ScaleTransform](../../aspose.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform)(float, float) | Scala la trasformazione geometrica locale degli importi specificati. Questo metodo antepone la matrix di scaling alla trasformazione. |
| [ScaleTransform](../../aspose.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Scala la trasformazione geometrica locale di quantità specificate nell'ordine specificato. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | Crea un gradiente con un colore centrale e una caduta lineare verso un colore circostante. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | Crea un gradiente con un colore centrale e una caduta lineare verso ciascun colore circostante. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape)(float) | Crea un pennello gradiente che cambia colore partendo dal centro del percorso verso l'esterno fino al confine del percorso. La transizione da un colore all'altro si basa su una curva a forma di campana. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | Crea un pennello gradiente che cambia colore partendo dal centro del percorso verso l'esterno fino al confine del percorso. La transizione da un colore all'altro si basa su una curva a forma di campana. |
| [TranslateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform)(float, float) | Applica la traduzione specificata alla trasformazione geometrica locale. Questo metodo antepone la traduzione alla trasformazione. |
| [TranslateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Applica la traduzione specificata alla trasformazione geometrica locale nell'ordine specificato. |

### Vedi anche

* class [Brush](../../aspose.drawing/brush/)
* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


