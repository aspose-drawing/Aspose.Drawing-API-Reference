---
title: "Clase GraphicsPath"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Clase Aspose.Drawing.Drawing2D.GraphicsPath. Representa una serie de líneas y curvas conectadas"
type: docs
weight: 230
url: /es/net/aspose.drawing.drawing2d/graphicspath/
---
## GraphicsPath class

Representa una serie de líneas y curvas conectadas.

```csharp
public class GraphicsPath : IDisposable
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [GraphicsPath](graphicspath/#constructor)() | Inicializa una nueva instancia de la clase GraphicsPath con un valor FillMode de Alternate. |
| [GraphicsPath](graphicspath/#constructor_1)(FillMode) | Inicializa una nueva instancia de la clase `GraphicsPath` con la enumeración FillMode especificada. |
| [GraphicsPath](graphicspath/#constructor_2)(PointF[], byte[]) | Inicializa una nueva instancia de la clase `GraphicsPath` con los [`PathPointType`](../pathpointtype/) y matrices PointF especificados. |
| [GraphicsPath](graphicspath/#constructor_4)(Point[], byte[]) | Inicializa una nueva instancia de la clase `GraphicsPath` con los [`PathPointType`](../pathpointtype/) y matrices Point especificados. |
| [GraphicsPath](graphicspath/#constructor_3)(PointF[], byte[], FillMode) | Inicializa una nueva instancia de la clase `GraphicsPath` con los tipos PathPointType y matrices PointF especificados y con el elemento de enumeración FillMode especificado. |
| [GraphicsPath](graphicspath/#constructor_5)(Point[], byte[], FillMode) | Inicializa una nueva instancia de la clase `GraphicsPath` con los tipos PathPointType y matrices Point especificados y con el elemento de enumeración FillMode especificado. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [FillMode](../../aspose.drawing.drawing2d/graphicspath/fillmode/) { get; set; } | Obtiene o establece una enumeración FillMode que determina cómo se rellenan los interiores de las formas en este GraphicsPath. |
| [PathData](../../aspose.drawing.drawing2d/graphicspath/pathdata/) { get; } | Obtiene un PathData que encapsula matrices de puntos y tipos para este GraphicsPath |
| [PathPoints](../../aspose.drawing.drawing2d/graphicspath/pathpoints/) { get; } | Obtiene los puntos en la ruta. |
| [PathTypes](../../aspose.drawing.drawing2d/graphicspath/pathtypes/) { get; } | Obtiene los tipos de los puntos correspondientes en la matriz PathPoints. |
| [PointCount](../../aspose.drawing.drawing2d/graphicspath/pointcount/) { get; } | Obtiene el número de elementos en la matriz PathPoints o en la matriz PathTypes. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [AddArc](../../aspose.drawing.drawing2d/graphicspath/addarc/#addarc)(RectangleF, float, float) | Añade un arco elíptico a la figura actual. |
| [AddArc](../../aspose.drawing.drawing2d/graphicspath/addarc/#addarc_1)(float, float, float, float, float, float) | Añade un arco elíptico a la figura actual. |
| [AddBezier](../../aspose.drawing.drawing2d/graphicspath/addbezier/#addbezier)(PointF, PointF, PointF, PointF) | Agrega una curva Bézier cúbica a la figura actual. |
| [AddBezier](../../aspose.drawing.drawing2d/graphicspath/addbezier/#addbezier_1)(float, float, float, float, float, float, float, float) | Agrega una curva Bézier cúbica a la figura actual. |
| [AddBeziers](../../aspose.drawing.drawing2d/graphicspath/addbeziers/#addbeziers)(PointF[]) | Agrega una secuencia de curvas Bézier cúbicas conectadas a la figura actual. |
| [AddBeziers](../../aspose.drawing.drawing2d/graphicspath/addbeziers/#addbeziers_1)(Point[]) | Agrega una secuencia de curvas Bézier cúbicas conectadas a la figura actual. |
| [AddClosedCurve](../../aspose.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve)(PointF[]) | Agrega una curva cerrada a esta ruta. Se utiliza una curva spline cardinal porque la curva pasa por cada uno de los puntos en la matriz. |
| [AddClosedCurve](../../aspose.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve_1)(PointF[], float) | Agrega una curva cerrada a esta ruta. Se utiliza una curva spline cardinal porque la curva pasa por cada uno de los puntos en la matriz. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve)(PointF[]) | Agrega una curva spline a la figura actual. Se utiliza una curva spline cardinal porque la curva pasa por cada uno de los puntos en la matriz. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_3)(Point[]) | Agrega una curva spline a la figura actual. Se utiliza una curva spline cardinal porque la curva pasa por cada uno de los puntos en la matriz. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_2)(PointF[], float) | Agrega una curva spline a la figura actual. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_1)(PointF[], int, int, float) | Agrega una curva spline a la figura actual. |
| [AddEllipse](../../aspose.drawing.drawing2d/graphicspath/addellipse/#addellipse)(RectangleF) | Agrega una elipse a la ruta actual. |
| [AddEllipse](../../aspose.drawing.drawing2d/graphicspath/addellipse/#addellipse_1)(float, float, float, float) | Agrega una elipse a la ruta actual. |
| [AddLine](../../aspose.drawing.drawing2d/graphicspath/addline/#addline)(PointF, PointF) | Añade un segmento de línea a este GraphicsPath. |
| [AddLine](../../aspose.drawing.drawing2d/graphicspath/addline/#addline_1)(float, float, float, float) | Añade un segmento de línea a este GraphicsPath. |
| [AddLines](../../aspose.drawing.drawing2d/graphicspath/addlines/#addlines)(PointF[]) | Añade una serie de segmentos de línea conectados al final de este GraphicsPath. |
| [AddLines](../../aspose.drawing.drawing2d/graphicspath/addlines/#addlines_1)(Point[]) | Añade una serie de segmentos de línea conectados al final de este GraphicsPath. |
| [AddPath](../../aspose.drawing.drawing2d/graphicspath/addpath/)(GraphicsPath, bool) | Añade el GraphicsPath especificado a esta ruta. |
| [AddPie](../../aspose.drawing.drawing2d/graphicspath/addpie/#addpie)(Rectangle, float, float) | Agrega el contorno de una forma de pastel a esta ruta. |
| [AddPie](../../aspose.drawing.drawing2d/graphicspath/addpie/#addpie_1)(float, float, float, float, float, float) | Agrega el contorno de una forma de pastel a esta ruta. |
| [AddPolygon](../../aspose.drawing.drawing2d/graphicspath/addpolygon/#addpolygon)(PointF[]) | Agrega un polígono a esta ruta. |
| [AddPolygon](../../aspose.drawing.drawing2d/graphicspath/addpolygon/#addpolygon_1)(Point[]) | Agrega un polígono a esta ruta. |
| [AddRectangle](../../aspose.drawing.drawing2d/graphicspath/addrectangle/#addrectangle)(Rectangle) | Agrega un rectángulo a esta ruta. |
| [AddRectangle](../../aspose.drawing.drawing2d/graphicspath/addrectangle/#addrectangle_1)(RectangleF) | Agrega un rectángulo a esta ruta. |
| [AddRectangles](../../aspose.drawing.drawing2d/graphicspath/addrectangles/#addrectangles)(RectangleF[]) | Agrega una serie de rectángulos a esta ruta. |
| [AddRectangles](../../aspose.drawing.drawing2d/graphicspath/addrectangles/#addrectangles_1)(Rectangle[]) | Agrega una serie de rectángulos a esta ruta. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring)(string, FontFamily, int, float, Point, StringFormat) | Agrega una cadena de texto a esta ruta. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_1)(string, FontFamily, int, float, PointF, StringFormat) | Agrega una cadena de texto a esta ruta. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_2)(string, FontFamily, int, float, Rectangle, StringFormat) | Agrega una cadena de texto a esta ruta. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_3)(string, FontFamily, int, float, RectangleF, StringFormat) | Agrega una cadena de texto a esta ruta. |
| [Clone](../../aspose.drawing.drawing2d/graphicspath/clone/)() | Crea una copia del objeto de ruta actual. |
| [CloseAllFigures](../../aspose.drawing.drawing2d/graphicspath/closeallfigures/)() | Cierra todas las figuras abiertas en esta ruta y comienza una nueva figura. Cierra cada figura abierta conectando una línea desde su punto final hasta su punto de inicio. |
| [CloseFigure](../../aspose.drawing.drawing2d/graphicspath/closefigure/)() | Cierra la figura actual y comienza una nueva figura. Si la figura actual contiene una secuencia de líneas y curvas conectadas, el método cierra el bucle conectando una línea desde el punto final hasta el punto de inicio. |
| [Dispose](../../aspose.drawing.drawing2d/graphicspath/dispose/)() | Libera todos los recursos utilizados por este GraphicsPath. |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten)() | Convierte cada curva en esta ruta en una secuencia de segmentos de línea conectados. |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten_1)(Matrix) | Aplica la transformación especificada y luego convierte cada curva en este GraphicsPath. |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten_2)(Matrix, float) | Convierte cada curva en este GraphicsPath en una secuencia de segmentos de línea conectados. |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds)() | Devuelve un rectángulo que delimita este GraphicsPath. |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds_1)(Matrix) | Devuelve un rectángulo que delimita este GraphicsPath cuando esta ruta se transforma mediante la Matrix especificada. |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds_2)(Matrix, Pen) | Devuelve un rectángulo que delimita este GraphicsPath cuando la ruta actual se transforma mediante la Matrix especificada y se dibuja con la Pen especificada. |
| [GetLastPoint](../../aspose.drawing.drawing2d/graphicspath/getlastpoint/)() | Obtiene el último punto en la matriz PathPoints de este `GraphicsPath`. |
| [IsOutlineVisible](../../aspose.drawing.drawing2d/graphicspath/isoutlinevisible/)(PointF, Pen) | Indica si el punto especificado está contenido dentro (bajo) del contorno de este GraphicsPath cuando se dibuja con la Pen especificada. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible)(Point) | Indica si el punto especificado está contenido dentro de este GraphicsPath. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_2)(PointF) | Indica si el punto especificado está contenido dentro de este GraphicsPath. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_6)(float, float) | Indica si el punto especificado está contenido dentro de este GraphicsPath. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_4)(int, int) | Indica si el punto especificado está contenido dentro de este GraphicsPath. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_1)(Point, Graphics) | Indica si el punto especificado está contenido dentro de este GraphicsPath, usando el Graphics especificado. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_3)(PointF, Graphics) | Indica si el punto especificado está contenido dentro de este GraphicsPath, usando el Graphics especificado. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_7)(float, float, Graphics) | Indica si el punto especificado está contenido dentro de este GraphicsPath, usando el Graphics especificado. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_5)(int, int, Graphics) | Indica si el punto especificado está contenido dentro de este GraphicsPath, usando el Graphics especificado. |
| [Reset](../../aspose.drawing.drawing2d/graphicspath/reset/)() | Vacía los arreglos [`PathPoints`](./pathpoints/) y [`PathTypes`](./pathtypes/) y establece el [`FillMode`](../fillmode/) a Alternate. |
| [Reverse](../../aspose.drawing.drawing2d/graphicspath/reverse/)() | Invierte el orden de los puntos en la matriz [`PathPoints`](./pathpoints/) de este `GraphicsPath`. |
| [SetMarkers](../../aspose.drawing.drawing2d/graphicspath/setmarkers/)() | Establece un marcador en este `GraphicsPath`. |
| [StartFigure](../../aspose.drawing.drawing2d/graphicspath/startfigure/)() | Inicia una nueva figura sin cerrar la figura actual. Todos los puntos posteriores añadidos a la ruta se añaden a esta nueva figura. |
| [Transform](../../aspose.drawing.drawing2d/graphicspath/transform/)(Matrix) | Aplica una matriz de transformación a este GraphicsPath. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp)(PointF[], RectangleF) | Aplica una transformación de deformación, definida por un rectángulo y un paralelogramo, a este `GraphicsPath`. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_1)(PointF[], RectangleF, Matrix) | Aplica una transformación de deformación, definida por un rectángulo y un paralelogramo, a este `GraphicsPath`. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_2)(PointF[], RectangleF, Matrix, WarpMode) | Aplica una transformación de deformación, definida por un rectángulo y un paralelogramo, a este `GraphicsPath`. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_3)(PointF[], RectangleF, Matrix, WarpMode, float) | Aplica una transformación de deformación, definida por un rectángulo y un paralelogramo, a este `GraphicsPath`. |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen)(Pen) | Añade un contorno adicional a la ruta. |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen_1)(Pen, Matrix) | Añade un contorno adicional al GraphicsPath. |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen_2)(Pen, Matrix, float) | Reemplaza este GraphicsPath con curvas que encierran el área que se rellena cuando esta ruta se dibuja con la pen especificada. |

### Ver también

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


