---
title: "Classe GraphicsPath"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Classe Aspose.Drawing.Drawing2D.GraphicsPath. Représente une série de lignes et de courbes connectées"
type: docs
weight: 230
url: /fr/net/aspose.drawing.drawing2d/graphicspath/
---
## GraphicsPath class

Représente une série de lignes et de courbes connectées.

```csharp
public class GraphicsPath : IDisposable
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [GraphicsPath](graphicspath/#constructor)() | Initialise une nouvelle instance de la classe GraphicsPath avec une valeur FillMode de Alternate. |
| [GraphicsPath](graphicspath/#constructor_1)(FillMode) | Initialise une nouvelle instance de la classe `GraphicsPath` avec l'énumération FillMode spécifiée. |
| [GraphicsPath](graphicspath/#constructor_2)(PointF[], byte[]) | Initialise une nouvelle instance de la classe `GraphicsPath` avec le [`PathPointType`](../pathpointtype/) et les tableaux PointF spécifiés. |
| [GraphicsPath](graphicspath/#constructor_4)(Point[], byte[]) | Initialise une nouvelle instance de la classe `GraphicsPath` avec le [`PathPointType`](../pathpointtype/) et les tableaux Point spécifiés. |
| [GraphicsPath](graphicspath/#constructor_3)(PointF[], byte[], FillMode) | Initialise une nouvelle instance de la classe `GraphicsPath` avec les PathPointType et les tableaux PointF spécifiés ainsi qu'avec l'élément d'énumération FillMode spécifié.. |
| [GraphicsPath](graphicspath/#constructor_5)(Point[], byte[], FillMode) | Initialise une nouvelle instance de la classe `GraphicsPath` avec les PathPointType et les tableaux Point spécifiés ainsi qu'avec l'élément d'énumération FillMode spécifié.. |

## Propriétés

| Nom | Description |
| --- | --- |
| [FillMode](../../aspose.drawing.drawing2d/graphicspath/fillmode/) { get; set; } | Obtient ou définit une énumération FillMode qui détermine comment les intérieurs des formes dans ce GraphicsPath sont remplis. |
| [PathData](../../aspose.drawing.drawing2d/graphicspath/pathdata/) { get; } | Obtient un PathData qui encapsule des tableaux de points et de types pour ce GraphicsPath |
| [PathPoints](../../aspose.drawing.drawing2d/graphicspath/pathpoints/) { get; } | Obtient les points du chemin. |
| [PathTypes](../../aspose.drawing.drawing2d/graphicspath/pathtypes/) { get; } | Obtient les types des points correspondants dans le tableau PathPoints. |
| [PointCount](../../aspose.drawing.drawing2d/graphicspath/pointcount/) { get; } | Obtient le nombre d'éléments dans le tableau PathPoints ou le tableau PathTypes. |

## Méthodes

| Nom | Description |
| --- | --- |
| [AddArc](../../aspose.drawing.drawing2d/graphicspath/addarc/#addarc)(RectangleF, float, float) | Ajoute un arc elliptique à la figure actuelle. |
| [AddArc](../../aspose.drawing.drawing2d/graphicspath/addarc/#addarc_1)(float, float, float, float, float, float) | Ajoute un arc elliptique à la figure actuelle. |
| [AddBezier](../../aspose.drawing.drawing2d/graphicspath/addbezier/#addbezier)(PointF, PointF, PointF, PointF) | Ajoute une courbe cubique Bézier à la figure actuelle. |
| [AddBezier](../../aspose.drawing.drawing2d/graphicspath/addbezier/#addbezier_1)(float, float, float, float, float, float, float, float) | Ajoute une courbe cubique Bézier à la figure actuelle. |
| [AddBeziers](../../aspose.drawing.drawing2d/graphicspath/addbeziers/#addbeziers)(PointF[]) | Ajoute une séquence de courbes cubiques Bézier connectées à la figure actuelle. |
| [AddBeziers](../../aspose.drawing.drawing2d/graphicspath/addbeziers/#addbeziers_1)(Point[]) | Ajoute une séquence de courbes cubiques Bézier connectées à la figure actuelle. |
| [AddClosedCurve](../../aspose.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve)(PointF[]) | Ajoute une courbe fermée à ce chemin. Une courbe spline cardinal est utilisée car la courbe passe par chacun des points du tableau. |
| [AddClosedCurve](../../aspose.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve_1)(PointF[], float) | Ajoute une courbe fermée à ce chemin. Une courbe spline cardinal est utilisée car la courbe passe par chacun des points du tableau. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve)(PointF[]) | Ajoute une courbe spline à la figure actuelle. Une courbe spline cardinal est utilisée car la courbe passe par chacun des points du tableau. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_3)(Point[]) | Ajoute une courbe spline à la figure actuelle. Une courbe spline cardinal est utilisée car la courbe passe par chacun des points du tableau. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_2)(PointF[], float) | Ajoute une courbe spline à la figure actuelle. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_1)(PointF[], int, int, float) | Ajoute une courbe spline à la figure actuelle. |
| [AddEllipse](../../aspose.drawing.drawing2d/graphicspath/addellipse/#addellipse)(RectangleF) | Ajoute une ellipse au chemin actuel. |
| [AddEllipse](../../aspose.drawing.drawing2d/graphicspath/addellipse/#addellipse_1)(float, float, float, float) | Ajoute une ellipse au chemin actuel. |
| [AddLine](../../aspose.drawing.drawing2d/graphicspath/addline/#addline)(PointF, PointF) | Ajoute un segment de ligne à ce `GraphicsPath`. |
| [AddLine](../../aspose.drawing.drawing2d/graphicspath/addline/#addline_1)(float, float, float, float) | Ajoute un segment de ligne à ce `GraphicsPath`. |
| [AddLines](../../aspose.drawing.drawing2d/graphicspath/addlines/#addlines)(PointF[]) | Ajoute une série de segments de ligne connectés à la fin de ce `GraphicsPath`. |
| [AddLines](../../aspose.drawing.drawing2d/graphicspath/addlines/#addlines_1)(Point[]) | Ajoute une série de segments de ligne connectés à la fin de ce `GraphicsPath`. |
| [AddPath](../../aspose.drawing.drawing2d/graphicspath/addpath/)(GraphicsPath, bool) | Ajoute le `GraphicsPath` spécifié à ce chemin. |
| [AddPie](../../aspose.drawing.drawing2d/graphicspath/addpie/#addpie)(Rectangle, float, float) | Ajoute le contour d'une forme de secteur à ce chemin. |
| [AddPie](../../aspose.drawing.drawing2d/graphicspath/addpie/#addpie_1)(float, float, float, float, float, float) | Ajoute le contour d'une forme de secteur à ce chemin. |
| [AddPolygon](../../aspose.drawing.drawing2d/graphicspath/addpolygon/#addpolygon)(PointF[]) | Ajoute un polygone à ce chemin. |
| [AddPolygon](../../aspose.drawing.drawing2d/graphicspath/addpolygon/#addpolygon_1)(Point[]) | Ajoute un polygone à ce chemin. |
| [AddRectangle](../../aspose.drawing.drawing2d/graphicspath/addrectangle/#addrectangle)(Rectangle) | Ajoute un rectangle à ce chemin. |
| [AddRectangle](../../aspose.drawing.drawing2d/graphicspath/addrectangle/#addrectangle_1)(RectangleF) | Ajoute un rectangle à ce chemin. |
| [AddRectangles](../../aspose.drawing.drawing2d/graphicspath/addrectangles/#addrectangles)(RectangleF[]) | Ajoute une série de rectangles à ce chemin. |
| [AddRectangles](../../aspose.drawing.drawing2d/graphicspath/addrectangles/#addrectangles_1)(Rectangle[]) | Ajoute une série de rectangles à ce chemin. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring)(string, FontFamily, int, float, Point, StringFormat) | Ajoute une chaîne de texte à ce chemin. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_1)(string, FontFamily, int, float, PointF, StringFormat) | Ajoute une chaîne de texte à ce chemin. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_2)(string, FontFamily, int, float, Rectangle, StringFormat) | Ajoute une chaîne de texte à ce chemin. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_3)(string, FontFamily, int, float, RectangleF, StringFormat) | Ajoute une chaîne de texte à ce chemin. |
| [Clone](../../aspose.drawing.drawing2d/graphicspath/clone/)() | Crée une copie de l'objet de chemin actuel. |
| [CloseAllFigures](../../aspose.drawing.drawing2d/graphicspath/closeallfigures/)() | Ferme toutes les figures ouvertes dans ce chemin et démarre une nouvelle figure. Elle ferme chaque figure ouverte en reliant une ligne de son point final à son point de départ. |
| [CloseFigure](../../aspose.drawing.drawing2d/graphicspath/closefigure/)() | Ferme la figure actuelle et démarre une nouvelle figure. Si la figure actuelle contient une séquence de lignes et de courbes connectées, la méthode ferme la boucle en reliant une ligne du point final au point de départ. |
| [Dispose](../../aspose.drawing.drawing2d/graphicspath/dispose/)() | Libère toutes les ressources utilisées par ce `GraphicsPath`. |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten)() | Convertit chaque courbe de ce chemin en une séquence de segments de ligne connectés. |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten_1)(Matrix) | Applique la transformation spécifiée puis convertit chaque courbe de ce `GraphicsPath`. |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten_2)(Matrix, float) | Convertit chaque courbe de ce `GraphicsPath` en une séquence de segments de ligne connectés. |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds)() | Renvoie un rectangle qui encadre ce `GraphicsPath`. |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds_1)(Matrix) | Renvoie un rectangle qui encadre ce `GraphicsPath` lorsque ce chemin est transformé par la matrice spécifiée. |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds_2)(Matrix, Pen) | Renvoie un rectangle qui encadre ce `GraphicsPath` lorsque le chemin actuel est transformé par la matrice spécifiée et dessiné avec le crayon spécifié. |
| [GetLastPoint](../../aspose.drawing.drawing2d/graphicspath/getlastpoint/)() | Obtient le dernier point du tableau PathPoints de ce `GraphicsPath`. |
| [IsOutlineVisible](../../aspose.drawing.drawing2d/graphicspath/isoutlinevisible/)(PointF, Pen) | Indique si le point spécifié se trouve à l'intérieur (ou sous) du contour de ce `GraphicsPath` lorsqu'il est dessiné avec le crayon spécifié. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible)(Point) | Indique si le point spécifié se trouve à l'intérieur de ce `GraphicsPath`. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_2)(PointF) | Indique si le point spécifié se trouve à l'intérieur de ce `GraphicsPath`. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_6)(float, float) | Indique si le point spécifié se trouve à l'intérieur de ce `GraphicsPath`. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_4)(int, int) | Indique si le point spécifié se trouve à l'intérieur de ce `GraphicsPath`. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_1)(Point, Graphics) | Indique si le point spécifié se trouve à l'intérieur de ce `GraphicsPath`, en utilisant le `Graphics` spécifié. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_3)(PointF, Graphics) | Indique si le point spécifié se trouve à l'intérieur de ce `GraphicsPath`, en utilisant le `Graphics` spécifié. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_7)(float, float, Graphics) | Indique si le point spécifié se trouve à l'intérieur de ce `GraphicsPath`, en utilisant le `Graphics` spécifié. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_5)(int, int, Graphics) | Indique si le point spécifié se trouve à l'intérieur de ce `GraphicsPath`, en utilisant le `Graphics` spécifié. |
| [Reset](../../aspose.drawing.drawing2d/graphicspath/reset/)() | Vide les tableaux [`PathPoints`](./pathpoints/) et [`PathTypes`](./pathtypes/) et définit le [`FillMode`](../fillmode/) sur Alternate. |
| [Reverse](../../aspose.drawing.drawing2d/graphicspath/reverse/)() | Inverse l'ordre des points dans le tableau [`PathPoints`](./pathpoints/) de ce `GraphicsPath`. |
| [SetMarkers](../../aspose.drawing.drawing2d/graphicspath/setmarkers/)() | Définit un marqueur sur ce `GraphicsPath`. |
| [StartFigure](../../aspose.drawing.drawing2d/graphicspath/startfigure/)() | Démarre une nouvelle figure sans fermer la figure actuelle. Tous les points suivants ajoutés au chemin sont ajoutés à cette nouvelle figure. |
| [Transform](../../aspose.drawing.drawing2d/graphicspath/transform/)(Matrix) | Applique une matrice de transformation à ce GraphicsPath. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp)(PointF[], RectangleF) | Applique une transformation de déformation, définie par un rectangle et un parallélogramme, à ce `GraphicsPath`. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_1)(PointF[], RectangleF, Matrix) | Applique une transformation de déformation, définie par un rectangle et un parallélogramme, à ce `GraphicsPath`. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_2)(PointF[], RectangleF, Matrix, WarpMode) | Applique une transformation de déformation, définie par un rectangle et un parallélogramme, à ce `GraphicsPath`. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_3)(PointF[], RectangleF, Matrix, WarpMode, float) | Applique une transformation de déformation, définie par un rectangle et un parallélogramme, à ce `GraphicsPath`. |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen)(Pen) | Ajoute un contour supplémentaire au chemin. |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen_1)(Pen, Matrix) | Ajoute un contour supplémentaire au GraphicsPath. |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen_2)(Pen, Matrix, float) | Remplace ce GraphicsPath par des courbes qui entourent la zone remplie lorsque ce chemin est tracé avec le stylo spécifié. |

### Voir aussi

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


