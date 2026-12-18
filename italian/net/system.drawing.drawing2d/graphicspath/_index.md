---
title: "Classe GraphicsPath"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Classe System.Drawing.Drawing2D.GraphicsPath. Rappresenta una serie di linee e curve collegate."
type: docs
weight: 260
url: /it/net/system.drawing.drawing2d/graphicspath/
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
| [FillMode](../../system.drawing.drawing2d/graphicspath/fillmode/) { get; set; } | Ottiene o imposta un'enumerazione FillMode che determina come vengono riempiti gli interni delle forme in questo GraphicsPath. |
| [PathData](../../system.drawing.drawing2d/graphicspath/pathdata/) { get; } | Restituisce un PathData che incapsula gli array di punti e tipi per questo GraphicsPath. |
| [PathPoints](../../system.drawing.drawing2d/graphicspath/pathpoints/) { get; } | Restituisce i punti nel percorso. |
| [PathTypes](../../system.drawing.drawing2d/graphicspath/pathtypes/) { get; } | Ottiene i tipi dei punti corrispondenti nell'array PathPoints. |
| [PointCount](../../system.drawing.drawing2d/graphicspath/pointcount/) { get; } | Ottiene il numero di elementi nell'array PathPoints o nell'array PathTypes. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [AddArc](../../system.drawing.drawing2d/graphicspath/addarc/#addarc_1)(RectangleF, float, float) | Aggiunge un arco ellittico alla figura corrente. |
| [AddArc](../../system.drawing.drawing2d/graphicspath/addarc/#addarc)(float, float, float, float, float, float) | Aggiunge un arco ellittico alla figura corrente. |
| [AddBezier](../../system.drawing.drawing2d/graphicspath/addbezier/#addbezier_1)(PointF, PointF, PointF, PointF) | Aggiunge una curva Bézier cubica alla figura corrente. |
| [AddBezier](../../system.drawing.drawing2d/graphicspath/addbezier/#addbezier)(float, float, float, float, float, float, float, float) | Aggiunge una curva Bézier cubica alla figura corrente. |
| [AddBeziers](../../system.drawing.drawing2d/graphicspath/addbeziers/#addbeziers)(PointF[]) | Aggiunge una sequenza di curve Bézier cubiche connesse alla figura corrente. |
| [AddBeziers](../../system.drawing.drawing2d/graphicspath/addbeziers/#addbeziers_1)(Point[]) | Aggiunge una sequenza di curve Bézier cubiche connesse alla figura corrente. |
| [AddClosedCurve](../../system.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve)(PointF[]) | Aggiunge una curva chiusa a questo percorso. Viene utilizzata una curva spline cardinale perché la curva passa attraverso ciascuno dei punti nell'array. |
| [AddClosedCurve](../../system.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve_1)(PointF[], float) | Aggiunge una curva chiusa a questo percorso. Viene utilizzata una curva spline cardinale perché la curva passa attraverso ciascuno dei punti nell'array. |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve)(PointF[]) | Aggiunge una curva spline alla figura corrente. Viene utilizzata una curva spline cardinale perché la curva passa attraverso ciascuno dei punti nell'array. |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve_3)(Point[]) | Aggiunge una curva spline alla figura corrente. Viene utilizzata una curva spline cardinale perché la curva passa attraverso ciascuno dei punti nell'array. |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve_2)(PointF[], float) | Aggiunge una curva spline alla figura corrente. |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve_1)(PointF[], int, int, float) | Aggiunge una curva spline alla figura corrente. |
| [AddEllipse](../../system.drawing.drawing2d/graphicspath/addellipse/#addellipse_1)(RectangleF) | Aggiunge un'ellisse al percorso corrente. |
| [AddEllipse](../../system.drawing.drawing2d/graphicspath/addellipse/#addellipse)(float, float, float, float) | Aggiunge un'ellisse al percorso corrente. |
| [AddLine](../../system.drawing.drawing2d/graphicspath/addline/#addline_1)(PointF, PointF) | Aggiunge un segmento di linea a questo GraphicsPath. |
| [AddLine](../../system.drawing.drawing2d/graphicspath/addline/#addline)(float, float, float, float) | Aggiunge un segmento di linea a questo GraphicsPath. |
| [AddLines](../../system.drawing.drawing2d/graphicspath/addlines/#addlines)(PointF[]) | Aggiunge una serie di segmenti di linea connessi alla fine di questo GraphicsPath. |
| [AddLines](../../system.drawing.drawing2d/graphicspath/addlines/#addlines_1)(Point[]) | Aggiunge una serie di segmenti di linea connessi alla fine di questo GraphicsPath. |
| [AddPath](../../system.drawing.drawing2d/graphicspath/addpath/)(GraphicsPath, bool) | Aggiunge il GraphicsPath specificato a questo percorso. |
| [AddPie](../../system.drawing.drawing2d/graphicspath/addpie/#addpie_1)(Rectangle, float, float) | Aggiunge il contorno di una forma a torta a questo percorso. |
| [AddPie](../../system.drawing.drawing2d/graphicspath/addpie/#addpie)(float, float, float, float, float, float) | Aggiunge il contorno di una forma a torta a questo percorso. |
| [AddPolygon](../../system.drawing.drawing2d/graphicspath/addpolygon/#addpolygon)(PointF[]) | Aggiunge un poligono a questo percorso. |
| [AddPolygon](../../system.drawing.drawing2d/graphicspath/addpolygon/#addpolygon_1)(Point[]) | Aggiunge un poligono a questo percorso. |
| [AddRectangle](../../system.drawing.drawing2d/graphicspath/addrectangle/#addrectangle)(Rectangle) | Aggiunge un rettangolo a questo percorso. |
| [AddRectangle](../../system.drawing.drawing2d/graphicspath/addrectangle/#addrectangle_1)(RectangleF) | Aggiunge un rettangolo a questo percorso. |
| [AddRectangles](../../system.drawing.drawing2d/graphicspath/addrectangles/#addrectangles)(RectangleF[]) | Aggiunge una serie di rettangoli a questo percorso. |
| [AddRectangles](../../system.drawing.drawing2d/graphicspath/addrectangles/#addrectangles_1)(Rectangle[]) | Aggiunge una serie di rettangoli a questo percorso. |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring)(string, FontFamily, int, float, Point, StringFormat) | Aggiunge una stringa di testo a questo percorso. |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring_1)(string, FontFamily, int, float, PointF, StringFormat) | Aggiunge una stringa di testo a questo percorso. |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring_2)(string, FontFamily, int, float, Rectangle, StringFormat) | Aggiunge una stringa di testo a questo percorso. |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring_3)(string, FontFamily, int, float, RectangleF, StringFormat) | Aggiunge una stringa di testo a questo percorso. |
| [Clone](../../system.drawing.drawing2d/graphicspath/clone/)() | Crea una copia dell'oggetto percorso corrente. |
| [CloseAllFigures](../../system.drawing.drawing2d/graphicspath/closeallfigures/)() | Chiude tutte le figure aperte in questo percorso e avvia una nuova figura. Chiude ogni figura aperta collegando una linea dal suo punto finale al punto di partenza. |
| [CloseFigure](../../system.drawing.drawing2d/graphicspath/closefigure/)() | Chiude la figura corrente e avvia una nuova figura. Se la figura corrente contiene una sequenza di linee e curve connesse, il metodo chiude il ciclo collegando una linea dal punto finale al punto di partenza. |
| [Dispose](../../system.drawing.drawing2d/graphicspath/dispose/)() | Rilascia tutte le risorse utilizzate da questo GraphicsPath. |
| [Flatten](../../system.drawing.drawing2d/graphicspath/flatten/#flatten)() | Converte ogni curva in questo percorso in una sequenza di segmenti di linea connessi. |
| [Flatten](../../system.drawing.drawing2d/graphicspath/flatten/#flatten_1)(Matrix) | Applica la trasformazione specificata e poi converte ogni curva in questo GraphicsPath. |
| [Flatten](../../system.drawing.drawing2d/graphicspath/flatten/#flatten_2)(Matrix, float) | Converte ogni curva in questo GraphicsPath in una sequenza di segmenti di linea connessi. |
| [GetBounds](../../system.drawing.drawing2d/graphicspath/getbounds/#getbounds)() | Restituisce un rettangolo che delimita questo GraphicsPath. |
| [GetBounds](../../system.drawing.drawing2d/graphicspath/getbounds/#getbounds_1)(Matrix) | Restituisce un rettangolo che delimita questo GraphicsPath quando questo percorso è trasformato dalla Matrix specificata. |
| [GetBounds](../../system.drawing.drawing2d/graphicspath/getbounds/#getbounds_2)(Matrix, Pen) | Restituisce un rettangolo che delimita questo GraphicsPath quando il percorso corrente è trasformato dalla Matrix specificata e disegnato con la Pen specificata. |
| [GetLastPoint](../../system.drawing.drawing2d/graphicspath/getlastpoint/)() | Ottiene l'ultimo punto nell'array PathPoints di questo `GraphicsPath`. |
| [IsOutlineVisible](../../system.drawing.drawing2d/graphicspath/isoutlinevisible/)(PointF, Pen) | Indica se il punto specificato è contenuto all'interno (sotto) del contorno di questo GraphicsPath quando è disegnato con la Pen specificata. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_4)(Point) | Indica se il punto specificato è contenuto all'interno di questo GraphicsPath. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_6)(PointF) | Indica se il punto specificato è contenuto all'interno di questo GraphicsPath. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_2)(float, float) | Indica se il punto specificato è contenuto all'interno di questo GraphicsPath. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible)(int, int) | Indica se il punto specificato è contenuto all'interno di questo GraphicsPath. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_5)(Point, Graphics) | Indica se il punto specificato è contenuto all'interno di questo GraphicsPath, utilizzando il Graphics specificato. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_7)(PointF, Graphics) | Indica se il punto specificato è contenuto all'interno di questo GraphicsPath, utilizzando il Graphics specificato. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_3)(float, float, Graphics) | Indica se il punto specificato è contenuto all'interno di questo GraphicsPath, utilizzando il Graphics specificato. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_1)(int, int, Graphics) | Indica se il punto specificato è contenuto all'interno di questo GraphicsPath, utilizzando il Graphics specificato. |
| [Reset](../../system.drawing.drawing2d/graphicspath/reset/)() | Svuota gli array [`PathPoints`](./pathpoints/) e [`PathTypes`](./pathtypes/) e imposta [`FillMode`](../fillmode/) su Alternate. |
| [Reverse](../../system.drawing.drawing2d/graphicspath/reverse/)() | Inverte l'ordine dei punti nell'array [`PathPoints`](./pathpoints/) di questo `GraphicsPath`. |
| [SetMarkers](../../system.drawing.drawing2d/graphicspath/setmarkers/)() | Imposta un marcatore su questo `GraphicsPath`. |
| [StartFigure](../../system.drawing.drawing2d/graphicspath/startfigure/)() | Avvia una nuova figura senza chiudere la figura corrente. Tutti i punti successivi aggiunti al percorso sono aggiunti a questa nuova figura. |
| [Transform](../../system.drawing.drawing2d/graphicspath/transform/)(Matrix) | Applica una matrice di trasformazione a questo GraphicsPath. |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp)(PointF[], RectangleF) | Applica una trasformazione di deformazione, definita da un rettangolo e da un parallelogramma, a questo `GraphicsPath`. |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp_1)(PointF[], RectangleF, Matrix) | Applica una trasformazione di deformazione, definita da un rettangolo e da un parallelogramma, a questo `GraphicsPath`. |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp_2)(PointF[], RectangleF, Matrix, WarpMode) | Applica una trasformazione di deformazione, definita da un rettangolo e da un parallelogramma, a questo `GraphicsPath`. |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp_3)(PointF[], RectangleF, Matrix, WarpMode, float) | Applica una trasformazione di deformazione, definita da un rettangolo e da un parallelogramma, a questo `GraphicsPath`. |
| [Widen](../../system.drawing.drawing2d/graphicspath/widen/#widen)(Pen) | Aggiunge un contorno aggiuntivo al percorso. |
| [Widen](../../system.drawing.drawing2d/graphicspath/widen/#widen_1)(Pen, Matrix) | Aggiunge un contorno aggiuntivo al GraphicsPath. |
| [Widen](../../system.drawing.drawing2d/graphicspath/widen/#widen_2)(Pen, Matrix, float) | Sostituisce questo GraphicsPath con curve che racchiudono l'area che viene riempita quando questo percorso è disegnato con la Pen specificata. |

### Vedi anche

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


