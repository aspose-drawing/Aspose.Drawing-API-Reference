---
title: "Class GraphicsPath"
second_title: "Aspose.Drawing .NET API Referansı"
description: "System.Drawing.Drawing2D.GraphicsPath class. Bağlantılı çizgiler ve eğrilerden oluşan bir seriyi temsil eder."
type: docs
weight: 260
url: /tr/net/system.drawing.drawing2d/graphicspath/
---
## GraphicsPath class

Bağlı çizgiler ve eğrilerden oluşan bir seriyi temsil eder.

```csharp
public class GraphicsPath : IDisposable
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [GraphicsPath](graphicspath/#constructor)() | GraphicsPath sınıfının yeni bir örneğini Alternate değerine sahip FillMode ile başlatır. |
| [GraphicsPath](graphicspath/#constructor_1)(FillMode) | Belirtilen FillMode enum'ı ile `GraphicsPath` sınıfının yeni bir örneğini başlatır. |
| [GraphicsPath](graphicspath/#constructor_2)(PointF[], byte[]) | Belirtilen [`PathPointType`](../pathpointtype/) ve PointF dizileri ile `GraphicsPath` sınıfının yeni bir örneğini başlatır. |
| [GraphicsPath](graphicspath/#constructor_4)(Point[], byte[]) | Belirtilen [`PathPointType`](../pathpointtype/) ve Point dizileri ile `GraphicsPath` sınıfının yeni bir örneğini başlatır. |
| [GraphicsPath](graphicspath/#constructor_3)(PointF[], byte[], FillMode) | Belirtilen PathPointType ve PointF dizileri ile ayrıca belirtilen FillMode enum öğesi ile `GraphicsPath` sınıfının yeni bir örneğini başlatır.. |
| [GraphicsPath](graphicspath/#constructor_5)(Point[], byte[], FillMode) | Belirtilen PathPointType ve Point dizileri ile ayrıca belirtilen FillMode enum öğesi ile `GraphicsPath` sınıfının yeni bir örneğini başlatır.. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [FillMode](../../system.drawing.drawing2d/graphicspath/fillmode/) { get; set; } | Bu GraphicsPath içindeki şekillerin iç kısımlarının nasıl doldurulacağını belirleyen bir FillMode enum'ını alır veya ayarlar. |
| [PathData](../../system.drawing.drawing2d/graphicspath/pathdata/) { get; } | Bu GraphicsPath için nokta ve tip dizilerini kapsülleyen bir PathData alır. |
| [PathPoints](../../system.drawing.drawing2d/graphicspath/pathpoints/) { get; } | Yol içindeki noktaları alır. |
| [PathTypes](../../system.drawing.drawing2d/graphicspath/pathtypes/) { get; } | PathPoints dizisindeki ilgili noktaların tiplerini alır. |
| [PointCount](../../system.drawing.drawing2d/graphicspath/pointcount/) { get; } | PathPoints veya PathTypes dizisindeki öğe sayısını alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [AddArc](../../system.drawing.drawing2d/graphicspath/addarc/#addarc_1)(RectangleF, float, float) | Geçerli şekle eliptik bir yay ekler. |
| [AddArc](../../system.drawing.drawing2d/graphicspath/addarc/#addarc)(float, float, float, float, float, float) | Geçerli şekle eliptik bir yay ekler. |
| [AddBezier](../../system.drawing.drawing2d/graphicspath/addbezier/#addbezier_1)(PointF, PointF, PointF, PointF) | Geçerli şekle kübik Bézier eğrisi ekler. |
| [AddBezier](../../system.drawing.drawing2d/graphicspath/addbezier/#addbezier)(float, float, float, float, float, float, float, float) | Geçerli şekle kübik Bézier eğrisi ekler. |
| [AddBeziers](../../system.drawing.drawing2d/graphicspath/addbeziers/#addbeziers)(PointF[]) | Geçerli şekle bağlantılı kübik Bézier eğrileri dizisi ekler. |
| [AddBeziers](../../system.drawing.drawing2d/graphicspath/addbeziers/#addbeziers_1)(Point[]) | Geçerli şekle bağlantılı kübik Bézier eğrileri dizisi ekler. |
| [AddClosedCurve](../../system.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve)(PointF[]) | Bu yola kapalı bir eğri ekler. Eğri, dizi içindeki her noktadan geçtiği için kardinal spline eğrisi kullanılır. |
| [AddClosedCurve](../../system.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve_1)(PointF[], float) | Bu yola kapalı bir eğri ekler. Eğri, dizi içindeki her noktadan geçtiği için kardinal spline eğrisi kullanılır. |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve)(PointF[]) | Geçerli şekle spline eğrisi ekler. Eğri, dizi içindeki her noktadan geçtiği için kardinal spline eğrisi kullanılır. |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve_3)(Point[]) | Geçerli şekle spline eğrisi ekler. Eğri, dizi içindeki her noktadan geçtiği için kardinal spline eğrisi kullanılır. |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve_2)(PointF[], float) | Geçerli şekle spline eğrisi ekler. |
| [AddCurve](../../system.drawing.drawing2d/graphicspath/addcurve/#addcurve_1)(PointF[], int, int, float) | Geçerli şekle spline eğrisi ekler. |
| [AddEllipse](../../system.drawing.drawing2d/graphicspath/addellipse/#addellipse_1)(RectangleF) | Geçerli yola bir elips ekler. |
| [AddEllipse](../../system.drawing.drawing2d/graphicspath/addellipse/#addellipse)(float, float, float, float) | Geçerli yola bir elips ekler. |
| [AddLine](../../system.drawing.drawing2d/graphicspath/addline/#addline_1)(PointF, PointF) | Bu GraphicsPath'e bir çizgi segmenti ekler. |
| [AddLine](../../system.drawing.drawing2d/graphicspath/addline/#addline)(float, float, float, float) | Bu GraphicsPath'e bir çizgi segmenti ekler. |
| [AddLines](../../system.drawing.drawing2d/graphicspath/addlines/#addlines)(PointF[]) | Bu GraphicsPath'in sonuna bağlantılı çizgi segmentleri serisi ekler. |
| [AddLines](../../system.drawing.drawing2d/graphicspath/addlines/#addlines_1)(Point[]) | Bu GraphicsPath'in sonuna bağlantılı çizgi segmentleri serisi ekler. |
| [AddPath](../../system.drawing.drawing2d/graphicspath/addpath/)(GraphicsPath, bool) | Belirtilen GraphicsPath'i bu yola ekler. |
| [AddPie](../../system.drawing.drawing2d/graphicspath/addpie/#addpie_1)(Rectangle, float, float) | Bir pasta şeklinin dış hatlarını bu yola ekler. |
| [AddPie](../../system.drawing.drawing2d/graphicspath/addpie/#addpie)(float, float, float, float, float, float) | Bir pasta şeklinin dış hatlarını bu yola ekler. |
| [AddPolygon](../../system.drawing.drawing2d/graphicspath/addpolygon/#addpolygon)(PointF[]) | Bu yola bir çokgen ekler. |
| [AddPolygon](../../system.drawing.drawing2d/graphicspath/addpolygon/#addpolygon_1)(Point[]) | Bu yola bir çokgen ekler. |
| [AddRectangle](../../system.drawing.drawing2d/graphicspath/addrectangle/#addrectangle)(Rectangle) | Bu yola bir dikdörtgen ekler. |
| [AddRectangle](../../system.drawing.drawing2d/graphicspath/addrectangle/#addrectangle_1)(RectangleF) | Bu yola bir dikdörtgen ekler. |
| [AddRectangles](../../system.drawing.drawing2d/graphicspath/addrectangles/#addrectangles)(RectangleF[]) | Bu yola bir dizi dikdörtgen ekler. |
| [AddRectangles](../../system.drawing.drawing2d/graphicspath/addrectangles/#addrectangles_1)(Rectangle[]) | Bu yola bir dizi dikdörtgen ekler. |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring)(string, FontFamily, int, float, Point, StringFormat) | Bu yola bir metin dizesi ekler. |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring_1)(string, FontFamily, int, float, PointF, StringFormat) | Bu yola bir metin dizesi ekler. |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring_2)(string, FontFamily, int, float, Rectangle, StringFormat) | Bu yola bir metin dizesi ekler. |
| [AddString](../../system.drawing.drawing2d/graphicspath/addstring/#addstring_3)(string, FontFamily, int, float, RectangleF, StringFormat) | Bu yola bir metin dizesi ekler. |
| [Clone](../../system.drawing.drawing2d/graphicspath/clone/)() | Mevcut yol nesnesinin bir kopyasını oluştur. |
| [CloseAllFigures](../../system.drawing.drawing2d/graphicspath/closeallfigures/)() | Bu yoldaki tüm açık şekilleri kapatır ve yeni bir şekil başlatır. Her açık şekli, son noktasını başlangıç noktasına bağlayan bir çizgiyle kapatır. |
| [CloseFigure](../../system.drawing.drawing2d/graphicspath/closefigure/)() | Mevcut şekli kapatır ve yeni bir şekil başlatır. Mevcut şekil bağlı çizgiler ve eğrilerden oluşan bir dizi içeriyorsa, yöntem son noktayı başlangıç noktasına bağlayan bir çizgiyle döngüyü kapatır. |
| [Dispose](../../system.drawing.drawing2d/graphicspath/dispose/)() | Bu GraphicsPath tarafından kullanılan tüm kaynakları serbest bırakır. |
| [Flatten](../../system.drawing.drawing2d/graphicspath/flatten/#flatten)() | Bu yoldaki her eğriyi bağlı çizgi segmentlerinden oluşan bir diziye dönüştürür. |
| [Flatten](../../system.drawing.drawing2d/graphicspath/flatten/#flatten_1)(Matrix) | Belirtilen dönüşümü uygular ve ardından bu GraphicsPath içindeki her eğriyi dönüştürür. |
| [Flatten](../../system.drawing.drawing2d/graphicspath/flatten/#flatten_2)(Matrix, float) | Bu GraphicsPath içindeki her eğriyi bağlı çizgi segmentlerinden oluşan bir diziye dönüştürür. |
| [GetBounds](../../system.drawing.drawing2d/graphicspath/getbounds/#getbounds)() | Bu GraphicsPath'i sınırlayan bir dikdörtgen döndürür. |
| [GetBounds](../../system.drawing.drawing2d/graphicspath/getbounds/#getbounds_1)(Matrix) | Bu yol belirtilen Matris ile dönüştürüldüğünde bu GraphicsPath'i sınırlayan bir dikdörtgen döndürür. |
| [GetBounds](../../system.drawing.drawing2d/graphicspath/getbounds/#getbounds_2)(Matrix, Pen) | Mevcut yol belirtilen Matris ile dönüştürülüp belirtilen Kalem ile çizildiğinde bu GraphicsPath'i sınırlayan bir dikdörtgen döndürür. |
| [GetLastPoint](../../system.drawing.drawing2d/graphicspath/getlastpoint/)() | Bu `GraphicsPath`'in PathPoints dizisindeki son noktayı alır. |
| [IsOutlineVisible](../../system.drawing.drawing2d/graphicspath/isoutlinevisible/)(PointF, Pen) | Belirtilen noktanın, belirtilen Kalem ile çizildiğinde bu GraphicsPath'in dış hatları (altında) içinde olup olmadığını gösterir. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_4)(Point) | Belirtilen noktanın bu GraphicsPath içinde olup olmadığını gösterir. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_6)(PointF) | Belirtilen noktanın bu GraphicsPath içinde olup olmadığını gösterir. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_2)(float, float) | Belirtilen noktanın bu GraphicsPath içinde olup olmadığını gösterir. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible)(int, int) | Belirtilen noktanın bu GraphicsPath içinde olup olmadığını gösterir. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_5)(Point, Graphics) | Belirtilen noktanın bu GraphicsPath içinde olup olmadığını, belirtilen Graphics kullanarak gösterir. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_7)(PointF, Graphics) | Belirtilen noktanın bu GraphicsPath içinde olup olmadığını, belirtilen Graphics kullanarak gösterir. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_3)(float, float, Graphics) | Belirtilen noktanın bu GraphicsPath içinde olup olmadığını, belirtilen Graphics kullanarak gösterir. |
| [IsVisible](../../system.drawing.drawing2d/graphicspath/isvisible/#isvisible_1)(int, int, Graphics) | Belirtilen noktanın bu GraphicsPath içinde olup olmadığını, belirtilen Graphics kullanarak gösterir. |
| [Reset](../../system.drawing.drawing2d/graphicspath/reset/)() | `[`PathPoints`](./pathpoints/)` ve `[`PathTypes`](./pathtypes/)` dizilerini boşaltır ve `[`FillMode`](../fillmode/)` değerini Alternate olarak ayarlar. |
| [Reverse](../../system.drawing.drawing2d/graphicspath/reverse/)() | Bu `GraphicsPath`'in [`PathPoints`](./pathpoints/) dizisindeki nokta sırasını tersine çevirir. |
| [SetMarkers](../../system.drawing.drawing2d/graphicspath/setmarkers/)() | Bu `GraphicsPath` üzerinde bir işaretçi ayarlar. |
| [StartFigure](../../system.drawing.drawing2d/graphicspath/startfigure/)() | Mevcut şekli kapatmadan yeni bir şekil başlatır. Yola eklenen sonraki tüm noktalar bu yeni şekle eklenir. |
| [Transform](../../system.drawing.drawing2d/graphicspath/transform/)(Matrix) | Bu GraphicsPath'e bir dönüşüm matrisi uygular. |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp)(PointF[], RectangleF) | Bu `GraphicsPath` nesnesine, bir dikdörtgen ve bir paralelkenar tarafından tanımlanan bir çarpıtma dönüşümü uygular. |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp_1)(PointF[], RectangleF, Matrix) | Bu `GraphicsPath` nesnesine, bir dikdörtgen ve bir paralelkenar tarafından tanımlanan bir çarpıtma dönüşümü uygular. |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp_2)(PointF[], RectangleF, Matrix, WarpMode) | Bu `GraphicsPath` nesnesine, bir dikdörtgen ve bir paralelkenar tarafından tanımlanan bir çarpıtma dönüşümü uygular. |
| [Warp](../../system.drawing.drawing2d/graphicspath/warp/#warp_3)(PointF[], RectangleF, Matrix, WarpMode, float) | Bu `GraphicsPath` nesnesine, bir dikdörtgen ve bir paralelkenar tarafından tanımlanan bir çarpıtma dönüşümü uygular. |
| [Widen](../../system.drawing.drawing2d/graphicspath/widen/#widen)(Pen) | Yola ek bir dış hat ekler. |
| [Widen](../../system.drawing.drawing2d/graphicspath/widen/#widen_1)(Pen, Matrix) | GraphicsPath nesnesine ek bir dış hat ekler. |
| [Widen](../../system.drawing.drawing2d/graphicspath/widen/#widen_2)(Pen, Matrix, float) | Bu GraphicsPath'i, belirtilen kalemle yol çizildiğinde doldurulan alanı çevreleyen eğrilerle değiştirir. |

### Ayrıca Bakınız

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


