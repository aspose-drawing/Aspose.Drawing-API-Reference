---
title: "Class Graphics"
second_title: "Aspose.Drawing .NET API Referansı"
description: "System.Drawing.Graphics sınıfı. Çizim yüzeyini kapsüller."
type: docs
weight: 520
url: /tr/net/system.drawing/graphics/
---
## Graphics class

Çizim yüzeyini kapsüller.

```csharp
public class Graphics : IDisposable
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Clip](../../system.drawing/graphics/clip/) { get; set; } | Bu Graphics'in çizim bölgesini sınırlayan bir Region'ı alır veya ayarlar. |
| [ClipBounds](../../system.drawing/graphics/clipbounds/) { get; } | Bu `Graphics`'in kırpma bölgesini sınırlayan bir [`RectangleF`](../rectanglef/) yapısını alır. |
| [CompositingMode](../../system.drawing/graphics/compositingmode/) { get; set; } | Bu Graphics'e birleştirilmiş görüntülerin nasıl çizileceğini belirten bir değeri alır veya ayarlar. |
| [CompositingQuality](../../system.drawing/graphics/compositingquality/) { get; set; } | Bu Graphics'e çizilen birleştirilmiş görüntülerin işleme kalitesini alır veya ayarlar. |
| [DpiX](../../system.drawing/graphics/dpix/) { get; } | Bu Graphics'in yatay çözünürlüğünü alır. |
| [DpiY](../../system.drawing/graphics/dpiy/) { get; } | Bu Graphics'in dikey çözünürlüğünü alır. |
| [InterpolationMode](../../system.drawing/graphics/interpolationmode/) { get; set; } | Bu Graphics ile ilişkili ara değerleme modunu alır veya ayarlar. |
| [IsClipEmpty](../../system.drawing/graphics/isclipempty/) { get; } | Bu Graphics'in kırpma bölgesinin boş olup olmadığını gösteren bir değeri alır. |
| [IsVisibleClipEmpty](../../system.drawing/graphics/isvisibleclipempty/) { get; } | Bu Graphics'in görünür kırpma bölgesinin boş olup olmadığını gösteren bir değeri alır. |
| [PageScale](../../system.drawing/graphics/pagescale/) { get; set; } | Bu Graphics için dünya birimleri ile sayfa birimleri arasındaki ölçeklemeyi alır veya ayarlar. |
| [PageUnit](../../system.drawing/graphics/pageunit/) { get; set; } | Bu Graphics'te sayfa koordinatları için kullanılan ölçü birimini alır veya ayarlar. |
| [PixelOffsetMode](../../system.drawing/graphics/pixeloffsetmode/) { get; set; } | Bu Graphics'in işlenmesi sırasında piksellerin nasıl kaydırılacağını belirten bir değeri alır veya ayarlar. |
| [RenderingOrigin](../../system.drawing/graphics/renderingorigin/) { get; set; } | Bu Graphics'in dithering ve tarama fırçaları için işleme başlangıç noktasını alır veya ayarlar. |
| [SmoothingMode](../../system.drawing/graphics/smoothingmode/) { get; set; } | Bu Graphics için işleme kalitesini alır veya ayarlar. |
| [TextContrast](../../system.drawing/graphics/textcontrast/) { get; set; } | Metin işleme için gama düzeltme değerini alır veya ayarlar. |
| [TextRenderingHint](../../system.drawing/graphics/textrenderinghint/) { get; set; } | Bu Graphics ile ilişkili metin için işleme modunu alır veya ayarlar. |
| [Transform](../../system.drawing/graphics/transform/) { get; set; } | Bu Graphics için geometrik dünya dönüşümünün bir kopyasını alır veya ayarlar. |
| [VisibleClipBounds](../../system.drawing/graphics/visibleclipbounds/) { get; } | Bu Graphics'in görünür kırpma bölgesinin sınırlayıcı dikdörtgenini alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [FromHwnd](../../system.drawing/graphics/fromhwnd/)(IntPtr) | Belirtilen pencere tutamacından yeni bir Graphics oluşturur. |
| static [FromImage](../../system.drawing/graphics/fromimage/)(Image) | Belirtilen Image'dan yeni bir Graphics oluşturur. |
| [AddMetafileComment](../../system.drawing/graphics/addmetafilecomment/)(byte[]) | Mevcut Metafile'a bir yorum ekler. |
| [BeginContainer](../../system.drawing/graphics/begincontainer/#begincontainer)() | Bu Graphics'in mevcut durumu ile bir grafik konteyneri kaydeder ve yeni bir grafik konteyneri açar ve kullanır. |
| [BeginContainer](../../system.drawing/graphics/begincontainer/#begincontainer_1)(Rectangle, Rectangle, GraphicsUnit) | Bu Graphics'in mevcut durumu ile bir grafik konteyneri kaydeder ve belirtilen ölçek dönüşümüyle yeni bir grafik konteyneri açar ve kullanır. |
| [BeginContainer](../../system.drawing/graphics/begincontainer/#begincontainer_2)(RectangleF, RectangleF, GraphicsUnit) | Bu Graphics'in mevcut durumu ile bir grafik konteyneri kaydeder ve belirtilen ölçek dönüşümüyle yeni bir grafik konteyneri açar ve kullanır. |
| [Clear](../../system.drawing/graphics/clear/)(Color) | Tüm çizim yüzeyini temizler ve belirtilen arka plan rengiyle doldurur. |
| [CopyFromScreen](../../system.drawing/graphics/copyfromscreen/#copyfromscreen_1)(Point, Point, Size) | Ekrandan Graphics'in çizim yüzeyine, piksel dikdörtgenine karşılık gelen renk verisinin bit-blok aktarımını gerçekleştirir. |
| [CopyFromScreen](../../system.drawing/graphics/copyfromscreen/#copyfromscreen_2)(Point, Point, Size, CopyPixelOperation) | Ekrandan Graphics'in çizim yüzeyine, piksel dikdörtgenine karşılık gelen renk verisinin bit-blok aktarımını gerçekleştirir. |
| [CopyFromScreen](../../system.drawing/graphics/copyfromscreen/#copyfromscreen)(int, int, int, int, Size, CopyPixelOperation) | Ekrandan Graphics'in çizim yüzeyine, piksel dikdörtgenine karşılık gelen renk verilerinin bit-blok aktarımını gerçekleştirir. |
| [Dispose](../../system.drawing/graphics/dispose/)() | Bu Graphics tarafından kullanılan tüm kaynakları serbest bırakır. |
| [DrawArc](../../system.drawing/graphics/drawarc/#drawarc_1)(Pen, RectangleF, float, float) | RectangleF yapısı ile belirtilen bir elipsin bir bölümünü temsil eden bir yay çizer. |
| [DrawArc](../../system.drawing/graphics/drawarc/#drawarc)(Pen, float, float, float, float, float, float) | Koordinat çifti, genişlik ve yükseklik ile belirtilen bir elipsin bir bölümünü temsil eden bir yay çizer. |
| [DrawBezier](../../system.drawing/graphics/drawbezier/#drawbezier_1)(Pen, PointF, PointF, PointF, PointF) | Dört PointF yapısı ile tanımlanan bir Bézier eğrisi çizer. |
| [DrawBezier](../../system.drawing/graphics/drawbezier/#drawbezier)(Pen, float, float, float, float, float, float, float, float) | Noktaları temsil eden dört sıralı koordinat çifti ile tanımlanan bir Bézier eğrisi çizer. |
| [DrawBeziers](../../system.drawing/graphics/drawbeziers/#drawbeziers)(Pen, PointF[]) | Point yapılarının bir dizisinden bir dizi Bézier eğrisi çizer. |
| [DrawBeziers](../../system.drawing/graphics/drawbeziers/#drawbeziers_1)(Pen, Point[]) | PointF yapılarının bir dizisinden bir dizi Bézier eğrisi çizer. |
| [DrawClosedCurve](../../system.drawing/graphics/drawclosedcurve/#drawclosedcurve)(Pen, PointF[]) | PointF yapılarının bir dizisiyle tanımlanan kapalı bir kardinal spline çizer. |
| [DrawClosedCurve](../../system.drawing/graphics/drawclosedcurve/#drawclosedcurve_2)(Pen, Point[]) | Point yapılarının bir dizisiyle tanımlanan kapalı bir kardinal spline çizer. |
| [DrawClosedCurve](../../system.drawing/graphics/drawclosedcurve/#drawclosedcurve_1)(Pen, PointF[], float, FillMode) | Belirtilen bir gerilim kullanarak, PointF yapılarının bir dizisiyle tanımlanan kapalı bir kardinal spline çizer. |
| [DrawClosedCurve](../../system.drawing/graphics/drawclosedcurve/#drawclosedcurve_3)(Pen, Point[], float, FillMode) | Belirtilen bir gerilim kullanarak, Point yapılarının bir dizisiyle tanımlanan kapalı bir kardinal spline çizer. |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve)(Pen, PointF[]) | Belirtilen PointF yapıları dizisi üzerinden bir kardinal spline çizer. |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve_4)(Pen, Point[]) | Belirtilen Point yapıları dizisi üzerinden bir kardinal spline çizer. |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve_3)(Pen, PointF[], float) | Belirtilen bir gerilim kullanarak, belirtilen PointF yapıları dizisi üzerinden bir kardinal spline çizer. |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve_6)(Pen, Point[], float) | Belirtilen bir gerilim kullanarak, belirtilen Point yapıları dizisi üzerinden bir kardinal spline çizer. |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve_1)(Pen, PointF[], int, int) | Belirtilen bir gerilim kullanarak, belirtilen PointF yapıları dizisi üzerinden bir kardinal spline çizer. Çizim, dizinin başından bir kayma ile başlar. |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve_2)(Pen, PointF[], int, int, float) | Belirtilen bir gerilim kullanarak, belirtilen PointF yapıları dizisi üzerinden bir kardinal spline çizer. Çizim, dizinin başından bir kayma ile başlar. |
| [DrawCurve](../../system.drawing/graphics/drawcurve/#drawcurve_5)(Pen, Point[], int, int, float) | Belirtilen bir gerilim kullanarak, belirtilen Point yapıları dizisi üzerinden bir kardinal spline çizer. Çizim, dizinin başından bir kayma ile başlar. |
| [DrawEllipse](../../system.drawing/graphics/drawellipse/#drawellipse_1)(Pen, RectangleF) | Sınırlayıcı RectangleF ile tanımlanan bir elips çizer. |
| [DrawEllipse](../../system.drawing/graphics/drawellipse/#drawellipse)(Pen, float, float, float, float) | Koordinat çifti, yükseklik ve genişlik ile belirtilen sınırlayıcı dikdörtgenle tanımlanan bir elips çizer. |
| [DrawIcon](../../system.drawing/graphics/drawicon/#drawicon_1)(Icon, Rectangle) | Belirtilen Icon tarafından temsil edilen görüntüyü, Rectangle yapısı ile belirtilen alanda çizer. |
| [DrawIcon](../../system.drawing/graphics/drawicon/#drawicon)(Icon, int, int) | Belirtilen Icon tarafından temsil edilen görüntüyü, belirtilen koordinatlarda çizer. |
| [DrawIconUnstretched](../../system.drawing/graphics/drawiconunstretched/)(Icon, Rectangle) | Belirtilen Icon tarafından temsil edilen görüntüyü, görüntüyü ölçeklendirmeden çizer. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_6)(Image, Point) | Belirtilen Image'ı, özgün fiziksel boyutunu kullanarak, belirtilen konumda çizer. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_7)(Image, PointF) | Belirtilen Image'ı, özgün fiziksel boyutunu kullanarak, belirtilen konumda çizer. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_8)(Image, PointF[]) | Belirtilen Image'ı, belirtilen konumda ve belirtilen şekil ve boyutta çizer. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_11)(Image, Point[]) | Belirtilen Е:Image'ı belirtilen konumda ve belirtilen şekil ve boyutta çizer. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_14)(Image, Rectangle) | Belirtilen Image'ı belirtilen konumda ve belirtilen boyutta çizer. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_20)(Image, RectangleF) | Belirtilen Image'ı belirtilen konumda ve belirtilen boyutta çizer. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_3)(Image, float, float) | Belirtilen Image'ı, özgün fiziksel boyutunu kullanarak, belirtilen konumda çizer. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage)(Image, int, int) | Belirtilen resmi, özgün fiziksel boyutunu kullanarak, koordinat çiftiyle belirtilen konumda çizer. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_9)(Image, PointF[], RectangleF, GraphicsUnit) | Belirtilen Image'ın belirtilen bölümünü belirtilen konumda ve belirtilen boyutta çizer. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_12)(Image, Point[], Rectangle, GraphicsUnit) | Belirtilen Image'ın belirtilen bölümünü belirtilen konumda ve belirtilen boyutta çizer. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_19)(Image, Rectangle, Rectangle, GraphicsUnit) | Belirtilen Image'ın belirtilen bölümünü belirtilen konumda ve belirtilen boyutta çizer. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_21)(Image, RectangleF, RectangleF, GraphicsUnit) | Belirtilen Image'ın belirtilen bölümünü belirtilen konumda ve belirtilen boyutta çizer. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_4)(Image, float, float, float, float) | Belirtilen Image'ı, özgün fiziksel boyutunu kullanarak, belirtilen konumda ve belirtilen boyutta çizer. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_5)(Image, float, float, RectangleF, GraphicsUnit) | Bir resmin bir bölümünü belirtilen konumda çizer. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_1)(Image, int, int, int, int) | Belirtilen Image'ı belirtilen konumda ve belirtilen boyutta çizer. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_2)(Image, int, int, Rectangle, GraphicsUnit) | Bir resmin bir bölümünü belirtilen konumda çizer. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_10)(Image, PointF[], RectangleF, GraphicsUnit, ImageAttributes) | Belirtilen Image'ın belirtilen bölümünü belirtilen konumda ve belirtilen boyutta çizer. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_13)(Image, Point[], Rectangle, GraphicsUnit, ImageAttributes) | Belirtilen Image'ın belirtilen bölümünü belirtilen konumda ve belirtilen boyutta çizer. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_17)(Image, Rectangle, float, float, float, float, GraphicsUnit) | Belirtilen Image'ın belirtilen bölümünü belirtilen konumda ve belirtilen boyutta çizer. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_15)(Image, Rectangle, int, int, int, int, GraphicsUnit) | Belirtilen Image'ın belirtilen bölümünü belirtilen konumda ve belirtilen boyutta çizer. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_18)(Image, Rectangle, float, float, float, float, GraphicsUnit, ImageAttributes) | Belirtilen Image'ın belirtilen bölümünü belirtilen konumda ve belirtilen boyutta çizer. |
| [DrawImage](../../system.drawing/graphics/drawimage/#drawimage_16)(Image, Rectangle, int, int, int, int, GraphicsUnit, ImageAttributes) | Belirtilen Image'ın belirtilen bölümünü belirtilen konumda ve belirtilen boyutta çizer. |
| [DrawImageUnscaled](../../system.drawing/graphics/drawimageunscaled/#drawimageunscaled_2)(Image, Point) | Belirtilen resmi, özgün fiziksel boyutunu kullanarak, belirtilen konumda çizer. |
| [DrawImageUnscaled](../../system.drawing/graphics/drawimageunscaled/#drawimageunscaled_3)(Image, Rectangle) | Belirtilen resmi, özgün fiziksel boyutunu kullanarak, belirtilen konumda çizer. |
| [DrawImageUnscaled](../../system.drawing/graphics/drawimageunscaled/#drawimageunscaled)(Image, int, int) | Belirtilen resmi, özgün fiziksel boyutunu kullanarak, koordinat çiftiyle belirtilen konumda çizer. |
| [DrawImageUnscaled](../../system.drawing/graphics/drawimageunscaled/#drawimageunscaled_1)(Image, int, int, int, int) | Belirtilen resmi, özgün fiziksel boyutunu kullanarak, koordinat çiftiyle belirtilen konumda çizer. |
| [DrawImageUnscaledAndClipped](../../system.drawing/graphics/drawimageunscaledandclipped/)(Image, Rectangle) | Belirtilen resmi ölçeklendirmeden çizer ve gerekirse, belirtilen dikdörtgene sığdırmak için kırpar. |
| [DrawLine](../../system.drawing/graphics/drawline/#drawline_2)(Pen, Point, Point) | İki Point yapısını bağlayan bir çizgi çizer. |
| [DrawLine](../../system.drawing/graphics/drawline/#drawline_3)(Pen, PointF, PointF) | İki PointF yapısını bağlayan bir çizgi çizer. |
| [DrawLine](../../system.drawing/graphics/drawline/#drawline_1)(Pen, float, float, float, float) | Koordinat çiftleriyle belirtilen iki noktayı bağlayan bir çizgi çizer. |
| [DrawLine](../../system.drawing/graphics/drawline/#drawline)(Pen, int, int, int, int) | Koordinat çiftleriyle belirtilen iki noktayı bağlayan bir çizgi çizer. |
| [DrawLines](../../system.drawing/graphics/drawlines/#drawlines)(Pen, PointF[]) | Bir dizi PointF yapısını bağlayan bir dizi çizgi parçası çizer. |
| [DrawLines](../../system.drawing/graphics/drawlines/#drawlines_1)(Pen, Point[]) | Bir dizi Point yapısını bağlayan bir dizi çizgi parçası çizer. |
| [DrawPath](../../system.drawing/graphics/drawpath/)(Pen, GraphicsPath) | Bir GraphicsPath çizer. |
| [DrawPie](../../system.drawing/graphics/drawpie/#drawpie_1)(Pen, RectangleF, float, float) | RectangleF yapısı ve iki radyal çizgiyle tanımlanan bir elips tarafından tanımlanan bir pasta şekli çizer. |
| [DrawPie](../../system.drawing/graphics/drawpie/#drawpie)(Pen, float, float, float, float, float, float) | Koordinat çifti, genişlik, yükseklik ve iki radyal çizgiyle tanımlanan bir elips tarafından tanımlanan bir pasta şekli çizer. |
| [DrawPolygon](../../system.drawing/graphics/drawpolygon/#drawpolygon)(Pen, PointF[]) | Bir dizi PointF yapısıyla tanımlanan bir çokgen çizer. |
| [DrawPolygon](../../system.drawing/graphics/drawpolygon/#drawpolygon_1)(Pen, Point[]) | Bir dizi Point yapısıyla tanımlanan bir çokgen çizer. |
| [DrawRectangle](../../system.drawing/graphics/drawrectangle/#drawrectangle_2)(Pen, Rectangle) | Rectangle yapısıyla belirtilen bir dikdörtgen çizer. |
| [DrawRectangle](../../system.drawing/graphics/drawrectangle/#drawrectangle_1)(Pen, float, float, float, float) | Koordinat çifti, genişlik ve yükseklikle belirtilen bir dikdörtgen çizer. |
| [DrawRectangle](../../system.drawing/graphics/drawrectangle/#drawrectangle)(Pen, int, int, int, int) | Koordinat çifti, genişlik ve yükseklikle belirtilen bir dikdörtgen çizer. |
| [DrawRectangles](../../system.drawing/graphics/drawrectangles/#drawrectangles)(Pen, RectangleF[]) | RectangleF yapılarıyla belirtilen bir dizi dikdörtgen çizer. |
| [DrawRectangles](../../system.drawing/graphics/drawrectangles/#drawrectangles_1)(Pen, Rectangle[]) | Rectangle yapılarıyla belirtilen bir dizi dikdörtgen çizer. |
| [DrawString](../../system.drawing/graphics/drawstring/#drawstring_2)(string, Font, Brush, PointF) | Belirtilen metin dizesini belirtilen konumda, belirtilen Brush ve Font nesneleriyle çizer. |
| [DrawString](../../system.drawing/graphics/drawstring/#drawstring_4)(string, Font, Brush, RectangleF) | Belirtilen metin dizesini belirtilen dikdörtgende, belirtilen Brush ve Font nesneleriyle ve belirtilen StringFormat'ın biçimlendirme özelliklerini kullanarak çizer. |
| [DrawString](../../system.drawing/graphics/drawstring/#drawstring)(string, Font, Brush, float, float) | Belirtilen metin dizesini belirtilen konumda, belirtilen Brush ve Font nesneleriyle çizer. |
| [DrawString](../../system.drawing/graphics/drawstring/#drawstring_3)(string, Font, Brush, PointF, StringFormat) | Belirtilen StringFormat'in biçimlendirme özniteliklerini kullanarak, belirtilen konumda belirtilen metin dizesini belirtilen Brush ve Font nesneleriyle çizer. |
| [DrawString](../../system.drawing/graphics/drawstring/#drawstring_5)(string, Font, Brush, RectangleF, StringFormat) | Belirtilen metin dizesini belirtilen dikdörtgende, belirtilen Brush ve Font nesneleriyle ve belirtilen StringFormat'ın biçimlendirme özelliklerini kullanarak çizer. |
| [DrawString](../../system.drawing/graphics/drawstring/#drawstring_1)(string, Font, Brush, float, float, StringFormat) | Belirtilen StringFormat'in biçimlendirme özniteliklerini kullanarak, belirtilen konumda belirtilen metin dizesini belirtilen Brush ve Font nesneleriyle çizer. |
| [EndContainer](../../system.drawing/graphics/endcontainer/)(GraphicsContainer) | Mevcut grafik konteynerini kapatır ve bu Graphics'in durumunu BeginContainer metodunun çağrısıyla kaydedilen duruma geri yükler. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile)(Metafile, Point, EnumerateMetafileProc) | Belirtilen [`Metafile`](../../system.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirtilen bir noktada görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_6)(Metafile, PointF, EnumerateMetafileProc) | Belirtilen [`Metafile`](../../system.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirtilen bir noktada görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_12)(Metafile, PointF[], EnumerateMetafileProc) | Belirtilen [`Metafile`](../../system.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirtilen bir paralelkenarda görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_18)(Metafile, Point[], EnumerateMetafileProc) | Belirtilen [`Metafile`](../../system.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirtilen bir paralelkenarda görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_24)(Metafile, Rectangle, EnumerateMetafileProc) | Belirtilen [`Metafile`](../../system.drawing.imaging/metafile/) kayıtlarını, tek tek, belirtilen bir dikdörtgende görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_30)(Metafile, RectangleF, EnumerateMetafileProc) | Belirtilen [`Metafile`](../../system.drawing.imaging/metafile/) kayıtlarını, tek tek, belirtilen bir dikdörtgende görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_1)(Metafile, Point, EnumerateMetafileProc, IntPtr) | Belirtilen [`Metafile`](../../system.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirtilen bir noktada görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_7)(Metafile, PointF, EnumerateMetafileProc, IntPtr) | Belirtilen [`Metafile`](../../system.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirtilen bir noktada görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_13)(Metafile, PointF[], EnumerateMetafileProc, IntPtr) | Belirtilen [`Metafile`](../../system.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirtilen bir paralelkenarda görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_19)(Metafile, Point[], EnumerateMetafileProc, IntPtr) | Belirtilen [`Metafile`](../../system.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirtilen bir paralelkenarda görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_25)(Metafile, Rectangle, EnumerateMetafileProc, IntPtr) | Belirtilen [`Metafile`](../../system.drawing.imaging/metafile/) kayıtlarını, tek tek, belirtilen bir dikdörtgende görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_31)(Metafile, RectangleF, EnumerateMetafileProc, IntPtr) | Belirtilen [`Metafile`](../../system.drawing.imaging/metafile/) kayıtlarını, tek tek, belirtilen bir dikdörtgende görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_2)(Metafile, Point, EnumerateMetafileProc, IntPtr, ImageAttributes) | Belirtilen [`Metafile`](../../system.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirtilen bir noktada, belirtilen görüntü özniteliklerini kullanarak görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_3)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc) | Bir [`Metafile`](../../system.drawing.imaging/metafile/) içindeki seçili bir dikdörtgenden kayıtları, tek tek, belirtilen bir noktada görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_8)(Metafile, PointF, EnumerateMetafileProc, IntPtr, ImageAttributes) | Belirtilen [`Metafile`](../../system.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirtilen bir noktada, belirtilen görüntü özniteliklerini kullanarak görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_9)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc) | Bir [`Metafile`](../../system.drawing.imaging/metafile/) içindeki seçili bir dikdörtgenden kayıtları, tek tek, belirtilen bir noktada görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_14)(Metafile, PointF[], EnumerateMetafileProc, IntPtr, ImageAttributes) | Belirtilen [`Metafile`](../../system.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirtilen bir paralelkenarda, belirtilen görüntü özniteliklerini kullanarak görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_15)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc) | Bir S[`Metafile`](../../system.drawing.imaging/metafile/) içindeki seçili bir dikdörtgenden kayıtları, tek tek, belirtilen bir paralelkenarda görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_20)(Metafile, Point[], EnumerateMetafileProc, IntPtr, ImageAttributes) | Belirtilen [`Metafile`](../../system.drawing.imaging/metafile/) içindeki kayıtları, tek tek, belirtilen bir paralelkenarda, belirtilen görüntü özniteliklerini kullanarak görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_21)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc) | Bir [`Metafile`](../../system.drawing.imaging/metafile/) içindeki seçili bir dikdörtgenden kayıtları, tek tek, belirtilen bir paralelkenarda görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_26)(Metafile, Rectangle, EnumerateMetafileProc, IntPtr, ImageAttributes) | Belirtilen [`Metafile`](../../system.drawing.imaging/metafile/) kayıtlarını, tek tek, belirtilen bir dikdörtgende, belirtilen görüntü özniteliklerini kullanarak görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_27)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc) | Bir [`Metafile`](../../system.drawing.imaging/metafile/) içindeki seçili bir dikdörtgenin kayıtlarını, tek tek, belirtilen bir dikdörtgende görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_32)(Metafile, RectangleF, EnumerateMetafileProc, IntPtr, ImageAttributes) | Belirtilen [`Metafile`](../../system.drawing.imaging/metafile/) kayıtlarını, tek tek, belirtilen bir dikdörtgende, belirtilen görüntü özniteliklerini kullanarak görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_33)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc) | Bir [`Metafile`](../../system.drawing.imaging/metafile/) içindeki seçili bir dikdörtgenin kayıtlarını, tek tek, belirtilen bir dikdörtgende görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_4)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | Bir [`Metafile`](../../system.drawing.imaging/metafile/) içindeki seçili bir dikdörtgenden kayıtları, tek tek, belirtilen bir noktada görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_10)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | Bir [`Metafile`](../../system.drawing.imaging/metafile/) içindeki seçili bir dikdörtgenden kayıtları, tek tek, belirtilen bir noktada görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_16)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | Bir [`Metafile`](../../system.drawing.imaging/metafile/) içindeki seçili bir dikdörtgenden kayıtları, tek tek, belirtilen bir paralelkenarda görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_22)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | Bir [`Metafile`](../../system.drawing.imaging/metafile/) içindeki seçili bir dikdörtgenden kayıtları, tek tek, belirtilen bir paralelkenarda görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_28)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | Bir [`Metafile`](../../system.drawing.imaging/metafile/) içindeki seçili bir dikdörtgenin kayıtlarını, tek tek, belirtilen bir dikdörtgende görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_34)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | Bir [`Metafile`](../../system.drawing.imaging/metafile/) içindeki seçili bir dikdörtgenin kayıtlarını, tek tek, belirtilen bir dikdörtgende görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_5)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | Bir [`Metafile`](../../system.drawing.imaging/metafile/) içindeki seçili bir dikdörtgenden kayıtları, tek tek, belirtilen bir noktada, belirtilen görüntü özniteliklerini kullanarak görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_11)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | Bir [`Metafile`](../../system.drawing.imaging/metafile/) içindeki seçili bir dikdörtgenden kayıtları, tek tek, belirtilen bir noktada, belirtilen görüntü özniteliklerini kullanarak görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_17)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | Bir [`Metafile`](../../system.drawing.imaging/metafile/) içindeki seçili bir dikdörtgenden kayıtları, tek tek, belirtilen bir paralelkenarda, belirtilen görüntü özniteliklerini kullanarak görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_23)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | Bir [`Metafile`](../../system.drawing.imaging/metafile/) içindeki seçili bir dikdörtgenden kayıtları, tek tek, belirtilen bir paralelkenarda, belirtilen görüntü özniteliklerini kullanarak görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_29)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | Bir [`Metafile`](../../system.drawing.imaging/metafile/) içindeki seçili bir dikdörtgenin kayıtlarını, tek tek, belirtilen bir dikdörtgende, belirtilen görüntü özniteliklerini kullanarak görüntüleme için bir geri çağırma metoduna gönderir. |
| [EnumerateMetafile](../../system.drawing/graphics/enumeratemetafile/#enumeratemetafile_35)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | Bir [`Metafile`](../../system.drawing.imaging/metafile/) içindeki seçili bir dikdörtgenin kayıtlarını, tek tek, belirtilen bir dikdörtgende, belirtilen görüntü özniteliklerini kullanarak görüntüleme için bir geri çağırma metoduna gönderir. |
| [ExcludeClip](../../system.drawing/graphics/excludeclip/#excludeclip)(Rectangle) | Bu Graphics'in kırpma bölgesini, bir Rectangle tarafından belirtilen alanı dışlamak üzere günceller. |
| [ExcludeClip](../../system.drawing/graphics/excludeclip/#excludeclip_1)(Region) | Bu Graphics'in kırpma bölgesini, bir Region tarafından belirtilen alanı dışlamak üzere günceller. |
| [FillClosedCurve](../../system.drawing/graphics/fillclosedcurve/#fillclosedcurve)(Brush, PointF[]) | PointF yapı dizisiyle tanımlanan kapalı bir kardinal spline eğrisinin içini doldurur. |
| [FillClosedCurve](../../system.drawing/graphics/fillclosedcurve/#fillclosedcurve_3)(Brush, Point[]) | Point yapı dizisiyle tanımlanan kapalı bir kardinal spline eğrisinin içini doldurur. |
| [FillClosedCurve](../../system.drawing/graphics/fillclosedcurve/#fillclosedcurve_1)(Brush, PointF[], FillMode) | PointF yapı dizisiyle tanımlanan kapalı bir kardinal spline eğrisinin içini, belirtilen doldurma modu kullanarak doldurur. |
| [FillClosedCurve](../../system.drawing/graphics/fillclosedcurve/#fillclosedcurve_4)(Brush, Point[], FillMode) | Point yapı dizisiyle tanımlanan kapalı bir kardinal spline eğrisinin içini, belirtilen doldurma modu kullanarak doldurur. |
| [FillClosedCurve](../../system.drawing/graphics/fillclosedcurve/#fillclosedcurve_2)(Brush, PointF[], FillMode, float) | PointF yapı dizisiyle tanımlanan kapalı bir kardinal spline eğrisinin içini, belirtilen doldurma modu ve gerilim kullanarak doldurur. |
| [FillClosedCurve](../../system.drawing/graphics/fillclosedcurve/#fillclosedcurve_5)(Brush, Point[], FillMode, float) | Point yapı dizisiyle tanımlanan kapalı bir kardinal spline eğrisinin içini, belirtilen doldurma modu kullanarak doldurur. |
| [FillEllipse](../../system.drawing/graphics/fillellipse/#fillellipse_1)(Brush, RectangleF) | RectangleF yapısı tarafından belirtilen sınırlayıcı dikdörtgenle tanımlanan bir elipsin içini doldurur. |
| [FillEllipse](../../system.drawing/graphics/fillellipse/#fillellipse)(Brush, float, float, float, float) | Bir koordinat çifti, genişlik ve yükseklik ile belirtilen sınırlayıcı dikdörtgenle tanımlanan bir elipsin içini doldurur. |
| [FillPath](../../system.drawing/graphics/fillpath/)(Brush, GraphicsPath) | Bir GraphicsPath'in içini doldurur. |
| [FillPie](../../system.drawing/graphics/fillpie/#fillpie_2)(Brush, Rectangle, float, float) | Bir Dikdörtgen yapısı ve iki radyal çizgiyle tanımlanan bir elips tarafından belirlenen pasta diliminin içini doldurur. |
| [FillPie](../../system.drawing/graphics/fillpie/#fillpie_1)(Brush, float, float, float, float, float, float) | Bir çift koordinat, bir genişlik, bir yükseklik ve iki radyal çizgiyle tanımlanan bir elips tarafından belirlenen pasta diliminin içini doldurur. |
| [FillPie](../../system.drawing/graphics/fillpie/#fillpie)(Brush, int, int, int, int, int, int) | Bir çift koordinat, bir genişlik, bir yükseklik ve iki radyal çizgiyle tanımlanan bir elips tarafından belirlenen pasta diliminin içini doldurur. |
| [FillPolygon](../../system.drawing/graphics/fillpolygon/#fillpolygon)(Brush, PointF[]) | PointF yapılarıyla belirtilen bir dizi nokta tarafından tanımlanan çokgenin içini doldurur. |
| [FillPolygon](../../system.drawing/graphics/fillpolygon/#fillpolygon_2)(Brush, Point[]) | Point yapılarıyla belirtilen bir dizi nokta tarafından tanımlanan çokgenin içini doldurur. |
| [FillPolygon](../../system.drawing/graphics/fillpolygon/#fillpolygon_1)(Brush, PointF[], FillMode) | Belirtilen doldurma modu kullanılarak PointF yapılarıyla belirtilen bir dizi nokta tarafından tanımlanan çokgenin içini doldurur. |
| [FillPolygon](../../system.drawing/graphics/fillpolygon/#fillpolygon_3)(Brush, Point[], FillMode) | Belirtilen doldurma modu kullanılarak Point yapılarıyla belirtilen bir dizi nokta tarafından tanımlanan çokgenin içini doldurur. |
| [FillRectangle](../../system.drawing/graphics/fillrectangle/#fillrectangle_1)(Brush, RectangleF) | RectangleF yapısı tarafından belirtilen bir dikdörtgenin içini doldurur. |
| [FillRectangle](../../system.drawing/graphics/fillrectangle/#fillrectangle)(Brush, float, float, float, float) | Bir çift koordinat, bir genişlik ve bir yükseklik tarafından belirtilen bir dikdörtgenin içini doldurur. |
| [FillRectangles](../../system.drawing/graphics/fillrectangles/#fillrectangles)(Brush, RectangleF[]) | RectangleF yapılarıyla belirtilen bir dizi dikdörtgenin içlerini doldurur. |
| [FillRectangles](../../system.drawing/graphics/fillrectangles/#fillrectangles_1)(Brush, Rectangle[]) | Rectangle yapılarıyla belirtilen bir dizi dikdörtgenin içlerini doldurur. |
| [FillRegion](../../system.drawing/graphics/fillregion/)(Brush, Region) | Bir Bölgenin içini doldurur. |
| [Flush](../../system.drawing/graphics/flush/#flush)() | Bekleyen tüm grafik işlemlerinin yürütülmesini zorlar ve işlemlerin tamamlanmasını beklemeden hemen döner. |
| [Flush](../../system.drawing/graphics/flush/#flush_1)(FlushIntention) | Belirtilen şekilde, yöntemin bekleyip beklemeyeceğine göre, bekleyen tüm grafik işlemlerinin yürütülmesini zorlar ve işlemler bitmeden döner. |
| [GetHdc](../../system.drawing/graphics/gethdc/)() | Bu Grafik nesnesiyle ilişkili cihaz bağlamının tutamacını alır. |
| [GetNearestColor](../../system.drawing/graphics/getnearestcolor/)(Color) | Belirtilen Color yapısına en yakın rengi alır. |
| [IntersectClip](../../system.drawing/graphics/intersectclip/#intersectclip)(Rectangle) | Bu Grafik nesnesinin kırpma bölgesini, mevcut kırpma bölgesi ile belirtilen Rectangle yapısının kesişimine günceller. |
| [IntersectClip](../../system.drawing/graphics/intersectclip/#intersectclip_1)(RectangleF) | Bu Grafik nesnesinin kırpma bölgesini, mevcut kırpma bölgesi ile belirtilen RectangleF yapısının kesişimine günceller. |
| [IntersectClip](../../system.drawing/graphics/intersectclip/#intersectclip_2)(Region) | Bu Grafik nesnesinin kırpma bölgesini, mevcut kırpma bölgesi ile belirtilen Bölgenin kesişimine günceller. |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_4)(Point) | Belirtilen Point yapısının bu Grafik nesnesinin görünür kırpma bölgesi içinde olup olmadığını gösterir. |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_5)(PointF) | Belirtilen PointF yapısının bu Grafik nesnesinin görünür kırpma bölgesi içinde olup olmadığını gösterir. |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_6)(Rectangle) | Rectangle yapısı ile belirtilen dikdörtgenin bu Grafik nesnesinin görünür kırpma bölgesi içinde olup olmadığını gösterir. |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_7)(RectangleF) | RectangleF yapısı ile belirtilen dikdörtgenin bu Grafik nesnesinin görünür kırpma bölgesi içinde olup olmadığını gösterir. |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_2)(float, float) | Bir çift koordinat ile belirtilen noktanın bu Grafik nesnesinin görünür kırpma bölgesi içinde olup olmadığını gösterir. |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible)(int, int) | Bir çift koordinat ile belirtilen noktanın bu Grafik nesnesinin görünür kırpma bölgesi içinde olup olmadığını gösterir. |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_3)(float, float, float, float) | Bir çift koordinat, bir genişlik ve bir yükseklik ile belirtilen dikdörtgenin bu Grafik nesnesinin görünür kırpma bölgesi içinde olup olmadığını gösterir. |
| [IsVisible](../../system.drawing/graphics/isvisible/#isvisible_1)(int, int, int, int) | Bir çift koordinat, bir genişlik ve bir yükseklik ile belirtilen dikdörtgenin bu Grafik nesnesinin görünür kırpma bölgesi içinde olup olmadığını gösterir. |
| [MeasureCharacterRanges](../../system.drawing/graphics/measurecharacterranges/)(string, Font, RectangleF, StringFormat) | Belirtilen dizede karakter konumları aralığını sınırlayan her bir Region nesnesi içeren bir dizi alır. |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring)(string, Font) | Belirtilen Yazı Tipi ile çizildiğinde belirtilen dizeyi ölçer. |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring_1)(string, Font, int) | Belirtilen Yazı Tipi ile çizildiğinde belirtilen dizeyi ölçer. |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring_4)(string, Font, SizeF) | Belirtilen Yazı Tipi ile çizildiğinde belirtilen dizeyi ölçer. |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring_2)(string, Font, int, StringFormat) | Belirtilen Yazı Tipi ile çizildiğinde ve belirtilen StringFormat ile biçimlendirildiğinde belirtilen dizeyi ölçer. |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring_3)(string, Font, PointF, StringFormat) | Belirtilen Yazı Tipi ile çizildiğinde ve belirtilen StringFormat ile biçimlendirildiğinde belirtilen dizeyi ölçer. |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring_5)(string, Font, SizeF, StringFormat) | Belirtilen Yazı Tipi ile çizildiğinde ve belirtilen StringFormat ile biçimlendirildiğinde belirtilen dizeyi ölçer. |
| [MeasureString](../../system.drawing/graphics/measurestring/#measurestring_6)(string, Font, SizeF, StringFormat, out int, out int) | Belirtilen Yazı Tipi ile çizildiğinde ve belirtilen StringFormat ile biçimlendirildiğinde belirtilen dizeyi ölçer. |
| [MultiplyTransform](../../system.drawing/graphics/multiplytransform/#multiplytransform)(Matrix) | Bu Graphics nesnesinin dünya dönüşümünü ve belirtilen Matrisi çarpar. |
| [MultiplyTransform](../../system.drawing/graphics/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Bu Graphics nesnesinin dünya dönüşümünü ve belirtilen Matrisi belirtilen sırada çarpar. |
| [ReleaseHdc](../../system.drawing/graphics/releasehdc/#releasehdc)() | Bu Graphics nesnesinin GetHdc yöntemiyle daha önce alınan bir cihaz bağlamı tutamacını serbest bırakır. |
| [ReleaseHdc](../../system.drawing/graphics/releasehdc/#releasehdc_1)(IntPtr) | Bu Graphics nesnesinin GetHdc yöntemiyle daha önce alınan bir cihaz bağlamı tutamacını serbest bırakır. |
| [ResetClip](../../system.drawing/graphics/resetclip/)() | Bu Graphics nesnesinin kırpma bölgesini sonsuz bir bölgeye sıfırlar. |
| [ResetTransform](../../system.drawing/graphics/resettransform/)() | Bu Graphics nesnesinin dünya dönüşüm matrisini birim matrisine sıfırlar. |
| [Restore](../../system.drawing/graphics/restore/)(GraphicsState) | Bu `Graphics` nesnesinin durumunu bir [`GraphicsState`](../../system.drawing.drawing2d/graphicsstate/) tarafından temsil edilen duruma geri yükler. |
| [RotateTransform](../../system.drawing/graphics/rotatetransform/#rotatetransform)(float) | Belirtilen dönüşümü bu Graphics nesnesinin dönüşüm matrisine uygular. |
| [RotateTransform](../../system.drawing/graphics/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Belirtilen dönüşümü bu Graphics nesnesinin dönüşüm matrisine belirtilen sırada uygular. |
| [Save](../../system.drawing/graphics/save/)() | Bu `Graphics` nesnesinin mevcut durumunu kaydeder ve kaydedilen durumu bir [`GraphicsState`](../../system.drawing.drawing2d/graphicsstate/) ile tanımlar. |
| [ScaleTransform](../../system.drawing/graphics/scaletransform/#scaletransform)(float, float) | Belirtilen ölçekleme işlemini bu Graphics nesnesinin dönüşüm matrisine, nesnenin dönüşüm matrisinin önüne ekleyerek uygular. |
| [ScaleTransform](../../system.drawing/graphics/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Belirtilen ölçekleme işlemini bu Graphics nesnesinin dönüşüm matrisine belirtilen sırada uygular. |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_2)(Graphics) | Bu `Graphics` nesnesinin kırpma bölgesini belirtilen `Graphics` nesnesinin Clip özelliğine ayarlar. |
| [SetClip](../../system.drawing/graphics/setclip/#setclip)(GraphicsPath) | Bu `Graphics` nesnesinin kırpma bölgesini belirtilen [`GraphicsPath`](../../system.drawing.drawing2d/graphicspath/) olarak ayarlar. |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_4)(Rectangle) | Bu `Graphics` nesnesinin kırpma bölgesini, mevcut kırpma bölgesi ile bir [`Rectangle`](../rectangle/) yapısı tarafından belirtilen dikdörtgeni birleştiren belirtilen işlemin sonucu olarak ayarlar. |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_6)(RectangleF) | Bu `Graphics` nesnesinin kırpma bölgesini, mevcut kırpma bölgesi ile bir [`RectangleF`](../rectanglef/) yapısı tarafından belirtilen dikdörtgeni birleştiren belirtilen işlemin sonucu olarak ayarlar. |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_3)(Graphics, CombineMode) | Bu `Graphics` nesnesinin kırpma bölgesini, mevcut kırpma bölgesi ile belirtilen `Graphics` nesnesinin Clip özelliğini birleştiren belirtilen işlemin sonucu olarak ayarlar. |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_1)(GraphicsPath, CombineMode) | Bu `Graphics` nesnesinin kırpma bölgesini, mevcut kırpma bölgesi ile belirtilen [`GraphicsPath`](../../system.drawing.drawing2d/graphicspath/) öğesini birleştiren belirtilen işlemin sonucu olarak ayarlar. |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_5)(Rectangle, CombineMode) | Bu `Graphics` nesnesinin kırpma bölgesini, mevcut kırpma bölgesi ile bir [`Rectangle`](../rectangle/) yapısı tarafından belirtilen dikdörtgeni birleştiren belirtilen işlemin sonucu olarak ayarlar. |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_7)(RectangleF, CombineMode) | Bu `Graphics` nesnesinin kırpma bölgesini, mevcut kırpma bölgesi ile bir [`RectangleF`](../rectanglef/) yapısı tarafından belirtilen dikdörtgeni birleştiren belirtilen işlemin sonucu olarak ayarlar. |
| [SetClip](../../system.drawing/graphics/setclip/#setclip_8)(Region, CombineMode) | Bu Graphics nesnesinin kırpma bölgesini, mevcut kırpma bölgesi ile belirtilen Region öğesini birleştiren belirtilen işlemin sonucu olarak ayarlar. |
| [TransformPoints](../../system.drawing/graphics/transformpoints/#transformpoints)(CoordinateSpace, CoordinateSpace, PointF[]) | Bu Graphics nesnesinin mevcut dünya ve sayfa dönüşümlerini kullanarak bir dizi noktayı bir koordinat uzayından diğerine dönüştürür. |
| [TransformPoints](../../system.drawing/graphics/transformpoints/#transformpoints_1)(CoordinateSpace, CoordinateSpace, Point[]) | Bu Graphics nesnesinin mevcut dünya ve sayfa dönüşümlerini kullanarak bir dizi noktayı bir koordinat uzayından diğerine dönüştürür. |
| [TranslateClip](../../system.drawing/graphics/translateclip/#translateclip_1)(float, float) | Bu Graphics nesnesinin kırpma bölgesini yatay ve dikey yönlerde belirtilen miktarlarda kaydırır. |
| [TranslateClip](../../system.drawing/graphics/translateclip/#translateclip)(int, int) | Bu Graphics nesnesinin kırpma bölgesini yatay ve dikey yönlerde belirtilen miktarlarda kaydırır. |
| [TranslateTransform](../../system.drawing/graphics/translatetransform/#translatetransform)(float, float) | Bu Graphics nesnesinin dönüşüm matrisinin önüne belirtilen çeviriyi ekleyerek koordinat sisteminin orijini değiştirir. |
| [TranslateTransform](../../system.drawing/graphics/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Bu Graphics nesnesinin dönüşüm matrisine belirtilen çeviriyi belirtilen sırada uygulayarak koordinat sisteminin orijini değiştirir. |

## Diğer Üyeler

| Ad | Açıklama |
| --- | --- |
| delegate [DrawImageAbort](../../system.drawing/graphics.drawimageabort) | [`DrawImage`](./drawimage/) yönteminin ne zaman erken iptal edilmesi ve bir görüntünün çiziminin durdurulması gerektiğine karar vermek için bir geri çağırma yöntemi sağlar. |
| delegate [EnumerateMetafileProc](../../system.drawing/graphics.enumeratemetafileproc) | [`EnumerateMetafile`](./enumeratemetafile/) yöntemi için bir geri arama yöntemi sağlar. |

### Ayrıca Bakınız

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


