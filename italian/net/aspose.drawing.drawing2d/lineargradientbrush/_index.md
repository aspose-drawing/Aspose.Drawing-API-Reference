---
title: "Classe LinearGradientBrush"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Aspose.Drawing.Drawing2D.LinearGradientBrush classe. Incapsula un Brush con un gradiente lineare. Questa classe non può essere ereditata"
type: docs
weight: 310
url: /it/net/aspose.drawing.drawing2d/lineargradientbrush/
---
## LinearGradientBrush class

Incapsula un Brush con un gradiente lineare. Questa classe non può essere ereditata.

```csharp
public sealed class LinearGradientBrush : Brush
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [LinearGradientBrush](lineargradientbrush/#constructor)(Point, Point, Color, Color) | Inizializza una nuova istanza della classe `LinearGradientBrush` con i punti e i colori specificati. |
| [LinearGradientBrush](lineargradientbrush/#constructor_1)(PointF, PointF, Color, Color) | Inizializza una nuova istanza della classe `LinearGradientBrush` con i punti e i colori specificati. |
| [LinearGradientBrush](lineargradientbrush/#constructor_3)(Rectangle, Color, Color, float) | Inizializza una nuova istanza della classe `LinearGradientBrush` basata su un rettangolo, colori iniziali e finali, e un angolo di orientamento. |
| [LinearGradientBrush](lineargradientbrush/#constructor_2)(Rectangle, Color, Color, LinearGradientMode) | Inizializza una nuova istanza della classe `LinearGradientBrush` basata su un rettangolo, colori iniziali e finali, e orientamento. |
| [LinearGradientBrush](lineargradientbrush/#constructor_6)(RectangleF, Color, Color, float) | Inizializza una nuova istanza della classe `LinearGradientBrush` basata su un rettangolo, colori iniziali e finali, e un angolo di orientamento. |
| [LinearGradientBrush](lineargradientbrush/#constructor_5)(RectangleF, Color, Color, LinearGradientMode) | Inizializza una nuova istanza della classe `LinearGradientBrush` basata su un rettangolo, colori iniziali e finali, e una modalità di orientamento. |
| [LinearGradientBrush](lineargradientbrush/#constructor_4)(Rectangle, Color, Color, float, bool) | Inizializza una nuova istanza della classe `LinearGradientBrush` basata su un rettangolo, colori iniziali e finali, e un angolo di orientamento. |
| [LinearGradientBrush](lineargradientbrush/#constructor_7)(RectangleF, Color, Color, float, bool) | Inizializza una nuova istanza della classe `LinearGradientBrush` basata su un rettangolo, colori iniziali e finali, e un angolo di orientamento. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Blend](../../aspose.drawing.drawing2d/lineargradientbrush/blend/) { get; set; } | Ottiene o imposta un Blend che specifica le posizioni e i fattori che definiscono un decadimento personalizzato per il gradiente. |
| [GammaCorrection](../../aspose.drawing.drawing2d/lineargradientbrush/gammacorrection/) { get; set; } | Ottiene o imposta un valore che indica se la correzione gamma è abilitata per questo LinearGradientBrush. |
| [InterpolationColors](../../aspose.drawing.drawing2d/lineargradientbrush/interpolationcolors/) { get; set; } | Ottiene o imposta un ColorBlend che definisce un gradiente lineare multicolore. |
| [LinearColors](../../aspose.drawing.drawing2d/lineargradientbrush/linearcolors/) { get; set; } | Ottiene o imposta i colori iniziale e finale del gradiente. |
| [Rectangle](../../aspose.drawing.drawing2d/lineargradientbrush/rectangle/) { get; } | Ottiene una regione rettangolare che definisce i punti iniziale e finale del gradiente. |
| [Transform](../../aspose.drawing.drawing2d/lineargradientbrush/transform/) { get; set; } | Ottiene o imposta una copia della Matrix che definisce una trasformazione geometrica locale per questo LinearGradientBrush. |
| [WrapMode](../../aspose.drawing.drawing2d/lineargradientbrush/wrapmode/) { get; set; } | Ottiene o imposta un'enumerazione WrapMode che indica la modalità di avvolgimento per questo LinearGradientBrush. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| override [Clone](../../aspose.drawing.drawing2d/lineargradientbrush/clone/)() | Crea una copia esatta di questo LinearGradientBrush. |
| [Dispose](../../aspose.drawing/brush/dispose/)() | Rilascia tutte le risorse utilizzate da questo oggetto Brush. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/lineargradientbrush/multiplytransform/#multiplytransform)(Matrix) | Moltiplica la Matrix che rappresenta la trasformazione geometrica locale di questo LinearGradientBrush per la Matrix specificata, anteponendo la Matrix specificata. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/lineargradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Moltiplica la Matrix che rappresenta la trasformazione geometrica locale di questo LinearGradientBrush per la Matrix specificata nell'ordine specificato. |
| [ResetTransform](../../aspose.drawing.drawing2d/lineargradientbrush/resettransform/)() | Reimposta la proprietà Transform all'identità. |
| [RotateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/rotatetransform/#rotatetransform)(float) | Ruota la trasformazione geometrica locale dell'importo specificato. Questo metodo antepone la rotazione alla trasformazione. |
| [RotateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Ruota la trasformazione geometrica locale dell'importo specificato nell'ordine specificato. |
| [ScaleTransform](../../aspose.drawing.drawing2d/lineargradientbrush/scaletransform/#scaletransform)(float, float) | Scala la trasformazione geometrica locale degli importi specificati. Questo metodo antepone la matrix di scaling alla trasformazione. |
| [ScaleTransform](../../aspose.drawing.drawing2d/lineargradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Scala la trasformazione geometrica locale di quantità specificate nell'ordine specificato. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/lineargradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | Crea una sfumatura lineare con un colore centrale e una caduta lineare verso un unico colore su entrambe le estremità. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/lineargradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | Crea una sfumatura lineare con un colore centrale e una caduta lineare verso un unico colore su entrambe le estremità. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/lineargradientbrush/setsigmabellshape/#setsigmabellshape)(float) | Crea una caduta della sfumatura basata su una curva a forma di campana. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/lineargradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | Crea una caduta della sfumatura basata su una curva a forma di campana. |
| [TranslateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/translatetransform/#translatetransform)(float, float) | Trasla la trasformazione geometrica locale delle dimensioni specificate. Questo metodo antepone la traslazione alla trasformazione. |
| [TranslateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Trasla la trasformazione geometrica locale delle dimensioni specificate nell'ordine specificato. |

### Vedi anche

* class [Brush](../../aspose.drawing/brush/)
* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


