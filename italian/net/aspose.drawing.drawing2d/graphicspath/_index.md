---
title: "Classe GraphicsPath"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Aspose.Drawing.Drawing2D.GraphicsPath classe. Rappresenta una serie di linee e curve collegate"
type: docs
weight: 230
url: /it/net/aspose.drawing.drawing2d/graphicspath/
---
## GraphicsPath class

Rappresenta una serie di linee e curve connesse.

```csharp
public class GraphicsPath : IDisposable
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [GraphicsPath](graphicspath/#constructor)() | Inizializza una nuova istanza della classe GraphicsPath con un valore FillMode di Alternate. |
| [GraphicsPath](graphicspath/#constructor_1)(FillMode) | Inizializza una nuova istanza della classe `GraphicsPath` con l'enumerazione FillMode specificata. |
| [GraphicsPath](graphicspath/#constructor_2)(PointF[], byte[]) | Inizializza una nuova istanza della classe `GraphicsPath` con i [`PathPointType`](../pathpointtype/) specificati e gli array PointF. |
| [GraphicsPath](graphicspath/#constructor_4)(Point[], byte[]) | Inizializza una nuova istanza della classe `GraphicsPath` con i [`PathPointType`](../pathpointtype/) specificati e gli array Point. |
| [GraphicsPath](graphicspath/#constructor_3)(PointF[], byte[], FillMode) | Inizializza una nuova istanza della classe `GraphicsPath` con i PathPointType e gli array PointF specificati e con l'elemento di enumerazione FillMode specificato.. |
| [GraphicsPath](graphicspath/#constructor_5)(Point[], byte[], FillMode) | Inizializza una nuova istanza della classe `GraphicsPath` con i PathPointType e gli array Point specificati e con l'elemento di enumerazione FillMode specificato.. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [FillMode](../../aspose.drawing.drawing2d/graphicspath/fillmode/) { get; set; } | Ottiene o imposta un'enumerazione FillMode che determina come vengono riempiti gli interni delle forme in questo GraphicsPath. |
| [PathData](../../aspose.drawing.drawing2d/graphicspath/pathdata/) { get; } | Restituisce un PathData che incapsula gli array di punti e tipi per questo GraphicsPath. |
| [PathPoints](../../aspose.drawing.drawing2d/graphicspath/pathpoints/) { get; } | Restituisce i punti nel percorso. |
| [PathTypes](../../aspose.drawing.drawing2d/graphicspath/pathtypes/) { get; } | Ottiene i tipi dei punti corrispondenti nell'array PathPoints. |
| [PointCount](../../aspose.drawing.drawing2d/graphicspath/pointcount/) { get; } | Ottiene il numero di elementi nell'array PathPoints o nell'array PathTypes. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [AddArc](../../aspose.drawing.drawing2d/graphicspath/addarc/#addarc)(RectangleF, float, float) | Aggiunge un arco ellittico alla figura corrente. |
| [AddArc](../../aspose.drawing.drawing2d/graphicspath/addarc/#addarc_1)(float, float, float, float, float, float) | Aggiunge un arco ellittico alla figura corrente. |
| [AddBezier](../../aspose.drawing.drawing2d/graphicspath/addbezier/#addbezier)(PointF, PointF, PointF, PointF) | Aggiunge una curva Bézier cubica alla figura corrente. |
| [AddBezier](../../aspose.drawing.drawing2d/graphicspath/addbezier/#addbezier_1)(float, float, float, float, float, float, float, float) | Aggiunge una curva Bézier cubica alla figura corrente. |
| [AddBeziers](../../aspose.drawing.drawing2d/graphicspath/addbeziers/#addbeziers)(PointF[]) | Aggiunge una sequenza di curve Bézier cubiche connesse alla figura corrente. |
| [AddBeziers](../../aspose.drawing.drawing2d/graphicspath/addbeziers/#addbeziers_1)(Point[]) | Aggiunge una sequenza di curve Bézier cubiche connesse alla figura corrente. |
| [AddClosedCurve](../../aspose.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve)(PointF[]) | Aggiunge una curva chiusa a questo percorso. Viene utilizzata una curva spline cardinale perché la curva passa attraverso ciascuno dei punti nell'array. |
| [AddClosedCurve](../../aspose.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve_1)(PointF[], float) | Aggiunge una curva chiusa a questo percorso. Viene utilizzata una curva spline cardinale perché la curva passa attraverso ciascuno dei punti nell'array. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve)(PointF[]) | Aggiunge una curva spline alla figura corrente. Viene utilizzata una curva spline cardinale perché la curva passa attraverso ciascuno dei punti nell'array. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_3)(Point[]) | Aggiunge una curva spline alla figura corrente. Viene utilizzata una curva spline cardinale perché la curva passa attraverso ciascuno dei punti nell'array. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_2)(PointF[], float) | Aggiunge una curva spline alla figura corrente. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_1)(PointF[], int, int, float) | Aggiunge una curva spline alla figura corrente. |
| [AddEllipse](../../aspose.drawing.drawing2d/graphicspath/addellipse/#addellipse)(RectangleF) | Aggiunge un'ellisse al percorso corrente. |
| [AddEllipse](../../aspose.drawing.drawing2d/graphicspath/addellipse/#addellipse_1)(float, float, float, float) | Aggiunge un'ellisse al percorso corrente. |
| [AddLine](../../aspose.drawing.drawing2d/graphicspath/addline/#addline)(PointF, PointF) | Aggiunge un segmento di linea a questo GraphicsPath. |
| [AddLine](../../aspose.drawing.drawing2d/graphicspath/addline/#addline_1)(float, float, float, float) | Aggiunge un segmento di linea a questo GraphicsPath. |
| [AddLines](../../aspose.drawing.drawing2d/graphicspath/addlines/#addlines)(PointF[]) | Aggiunge una serie di segmenti di linea connessi alla fine di questo GraphicsPath. |
| [AddLines](../../aspose.drawing.drawing2d/graphicspath/addlines/#addlines_1)(Point[]) | Aggiunge una serie di segmenti di linea connessi alla fine di questo GraphicsPath. |
| [AddPath](../../aspose.drawing.drawing2d/graphicspath/addpath/)(GraphicsPath, bool) | Aggiunge il GraphicsPath specificato a questo percorso. |
| [AddPie](../../aspose.drawing.drawing2d/graphicspath/addpie/#addpie)(Rectangle, float, float) | Aggiunge il contorno di una forma a torta a questo percorso. |
| [AddPie](../../aspose.drawing.drawing2d/graphicspath/addpie/#addpie_1)(float, float, float, float, float, float) | Aggiunge il contorno di una forma a torta a questo percorso. |
| [AddPolygon](../../aspose.drawing.drawing2d/graphicspath/addpolygon/#addpolygon)(PointF[]) | Aggiunge un poligono a questo percorso. |
| [AddPolygon](../../aspose.drawing.drawing2d/graphicspath/addpolygon/#addpolygon_1)(Point[]) | Aggiunge un poligono a questo percorso. |
| [AddRectangle](../../aspose.drawing.drawing2d/graphicspath/addrectangle/#addrectangle)(Rectangle) | Aggiunge un rettangolo a questo percorso. |
| [AddRectangle](../../aspose.drawing.drawing2d/graphicspath/addrectangle/#addrectangle_1)(RectangleF) | Aggiunge un rettangolo a questo percorso. |
| [AddRectangles](../../aspose.drawing.drawing2d/graphicspath/addrectangles/#addrectangles)(RectangleF[]) | Aggiunge una serie di rettangoli a questo percorso. |
| [AddRectangles](../../aspose.drawing.drawing2d/graphicspath/addrectangles/#addrectangles_1)(Rectangle[]) | Aggiunge una serie di rettangoli a questo percorso. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring)(string, FontFamily, int, float, Point, StringFormat) | Aggiunge una stringa di testo a questo percorso. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_1)(string, FontFamily, int, float, PointF, StringFormat) | Aggiunge una stringa di testo a questo percorso. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_2)(string, FontFamily, int, float, Rectangle, StringFormat) | Aggiunge una stringa di testo a questo percorso. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_3)(string, FontFamily, int, float, RectangleF, StringFormat) | Aggiunge una stringa di testo a questo percorso. |
| [Clone](../../aspose.drawing.drawing2d/graphicspath/clone/)() | Crea una copia dell'oggetto percorso corrente. |
| [CloseAllFigures](../../aspose.drawing.drawing2d/graphicspath/closeallfigures/)() | Chiude tutte le figure aperte in questo percorso e avvia una nuova figura. Chiude ogni figura aperta collegando una linea dal suo punto finale al punto di partenza. |
| [CloseFigure](../../aspose.drawing.drawing2d/graphicspath/closefigure/)() | Chiude la figura corrente e avvia una nuova figura. Se la figura corrente contiene una sequenza di linee e curve connesse, il metodo chiude il ciclo collegando una linea dal punto finale al punto di partenza. |
| [Dispose](../../aspose.drawing.drawing2d/graphicspath/dispose/)() | Rilascia tutte le risorse utilizzate da questo GraphicsPath. |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten)() | Converte ogni curva in questo percorso in una sequenza di segmenti di linea connessi. |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten_1)(Matrix) | Applica la trasformazione specificata e poi converte ogni curva in questo GraphicsPath. |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten_2)(Matrix, float) | Converte ogni curva in questo GraphicsPath in una sequenza di segmenti di linea connessi. |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds)() | Restituisce un rettangolo che delimita questo GraphicsPath. |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds_1)(Matrix) | Restituisce un rettangolo che delimita questo GraphicsPath quando questo percorso è trasformato dalla Matrix specificata. |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds_2)(Matrix, Pen) | Restituisce un rettangolo che delimita questo GraphicsPath quando il percorso corrente è trasformato dalla Matrix specificata e disegnato con la Pen specificata. |
| [GetLastPoint](../../aspose.drawing.drawing2d/graphicspath/getlastpoint/)() | Ottiene l'ultimo punto nell'array PathPoints di questo `GraphicsPath`. |
| [IsOutlineVisible](../../aspose.drawing.drawing2d/graphicspath/isoutlinevisible/)(PointF, Pen) | Indica se il punto specificato è contenuto all'interno (sotto) del contorno di questo GraphicsPath quando è disegnato con la Pen specificata. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible)(Point) | Indica se il punto specificato è contenuto all'interno di questo GraphicsPath. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_2)(PointF) | Indica se il punto specificato è contenuto all'interno di questo GraphicsPath. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_6)(float, float) | Indica se il punto specificato è contenuto all'interno di questo GraphicsPath. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_4)(int, int) | Indica se il punto specificato è contenuto all'interno di questo GraphicsPath. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_1)(Point, Graphics) | Indica se il punto specificato è contenuto all'interno di questo GraphicsPath, utilizzando il Graphics specificato. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_3)(PointF, Graphics) | Indica se il punto specificato è contenuto all'interno di questo GraphicsPath, utilizzando il Graphics specificato. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_7)(float, float, Graphics) | Indica se il punto specificato è contenuto all'interno di questo GraphicsPath, utilizzando il Graphics specificato. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_5)(int, int, Graphics) | Indica se il punto specificato è contenuto all'interno di questo GraphicsPath, utilizzando il Graphics specificato. |
| [Reset](../../aspose.drawing.drawing2d/graphicspath/reset/)() | Svuota gli array [`PathPoints`](./pathpoints/) e [`PathTypes`](./pathtypes/) e imposta [`FillMode`](../fillmode/) su Alternate. |
| [Reverse](../../aspose.drawing.drawing2d/graphicspath/reverse/)() | Inverte l'ordine dei punti nell'array [`PathPoints`](./pathpoints/) di questo `GraphicsPath`. |
| [SetMarkers](../../aspose.drawing.drawing2d/graphicspath/setmarkers/)() | Imposta un marcatore su questo `GraphicsPath`. |
| [StartFigure](../../aspose.drawing.drawing2d/graphicspath/startfigure/)() | Avvia una nuova figura senza chiudere la figura corrente. Tutti i punti successivi aggiunti al percorso sono aggiunti a questa nuova figura. |
| [Transform](../../aspose.drawing.drawing2d/graphicspath/transform/)(Matrix) | Applica una matrice di trasformazione a questo GraphicsPath. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp)(PointF[], RectangleF) | Applica una trasformazione di deformazione, definita da un rettangolo e da un parallelogramma, a questo `GraphicsPath`. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_1)(PointF[], RectangleF, Matrix) | Applica una trasformazione di deformazione, definita da un rettangolo e da un parallelogramma, a questo `GraphicsPath`. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_2)(PointF[], RectangleF, Matrix, WarpMode) | Applica una trasformazione di deformazione, definita da un rettangolo e da un parallelogramma, a questo `GraphicsPath`. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_3)(PointF[], RectangleF, Matrix, WarpMode, float) | Applica una trasformazione di deformazione, definita da un rettangolo e da un parallelogramma, a questo `GraphicsPath`. |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen)(Pen) | Aggiunge un contorno aggiuntivo al percorso. |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen_1)(Pen, Matrix) | Aggiunge un contorno aggiuntivo al GraphicsPath. |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen_2)(Pen, Matrix, float) | Sostituisce questo GraphicsPath con curve che racchiudono l'area che viene riempita quando questo percorso è disegnato con la Pen specificata. |

### Vedi anche

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


