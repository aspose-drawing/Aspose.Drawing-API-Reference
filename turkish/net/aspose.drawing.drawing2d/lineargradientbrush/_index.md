---
title: "Sınıf LinearGradientBrush"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Aspose.Drawing.Drawing2D.LinearGradientBrush sınıfı. Doğrusal degrade içeren bir Brush'ı kapsüller. Bu sınıf kalıtılamaz."
type: docs
weight: 310
url: /tr/net/aspose.drawing.drawing2d/lineargradientbrush/
---
## LinearGradientBrush class

Doğrusal bir degrade ile bir Brush'ı kapsüller. Bu sınıf devralınamaz.

```csharp
public sealed class LinearGradientBrush : Brush
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [LinearGradientBrush](lineargradientbrush/#constructor)(Point, Point, Color, Color) | `LinearGradientBrush` sınıfının belirtilen noktalar ve renklerle yeni bir örneğini başlatır. |
| [LinearGradientBrush](lineargradientbrush/#constructor_1)(PointF, PointF, Color, Color) | `LinearGradientBrush` sınıfının belirtilen noktalar ve renklerle yeni bir örneğini başlatır. |
| [LinearGradientBrush](lineargradientbrush/#constructor_3)(Rectangle, Color, Color, float) | `LinearGradientBrush` sınıfının bir dikdörtgen, başlangıç ve bitiş renkleri ve bir yön açısı temelinde yeni bir örneğini başlatır. |
| [LinearGradientBrush](lineargradientbrush/#constructor_2)(Rectangle, Color, Color, LinearGradientMode) | `LinearGradientBrush` sınıfının bir dikdörtgen, başlangıç ve bitiş renkleri ve yön temelinde yeni bir örneğini başlatır. |
| [LinearGradientBrush](lineargradientbrush/#constructor_6)(RectangleF, Color, Color, float) | `LinearGradientBrush` sınıfının bir dikdörtgen, başlangıç ve bitiş renkleri ve bir yön açısı temelinde yeni bir örneğini başlatır. |
| [LinearGradientBrush](lineargradientbrush/#constructor_5)(RectangleF, Color, Color, LinearGradientMode) | `LinearGradientBrush` sınıfının bir dikdörtgen, başlangıç ve bitiş renkleri ve bir yön modu temelinde yeni bir örneğini başlatır. |
| [LinearGradientBrush](lineargradientbrush/#constructor_4)(Rectangle, Color, Color, float, bool) | `LinearGradientBrush` sınıfının bir dikdörtgen, başlangıç ve bitiş renkleri ve bir yön açısı temelinde yeni bir örneğini başlatır. |
| [LinearGradientBrush](lineargradientbrush/#constructor_7)(RectangleF, Color, Color, float, bool) | `LinearGradientBrush` sınıfının bir dikdörtgen, başlangıç ve bitiş renkleri ve bir yön açısı temelinde yeni bir örneğini başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Blend](../../aspose.drawing.drawing2d/lineargradientbrush/blend/) { get; set; } | Degrenin özel bir düşüşünü tanımlayan konumları ve faktörleri belirten bir Blend'i alır veya ayarlar. |
| [GammaCorrection](../../aspose.drawing.drawing2d/lineargradientbrush/gammacorrection/) { get; set; } | Bu LinearGradientBrush için gama düzeltmesinin etkin olup olmadığını gösteren bir değeri alır veya ayarlar. |
| [InterpolationColors](../../aspose.drawing.drawing2d/lineargradientbrush/interpolationcolors/) { get; set; } | Çok renkli bir lineer degrade tanımlayan bir ColorBlend'i alır veya ayarlar. |
| [LinearColors](../../aspose.drawing.drawing2d/lineargradientbrush/linearcolors/) { get; set; } | Degrenin başlangıç ve bitiş renklerini alır veya ayarlar. |
| [Rectangle](../../aspose.drawing.drawing2d/lineargradientbrush/rectangle/) { get; } | Degrenin başlangıç ve bitiş noktalarını tanımlayan dikdörtgen bir bölgeyi alır. |
| [Transform](../../aspose.drawing.drawing2d/lineargradientbrush/transform/) { get; set; } | Bu LinearGradientBrush için yerel bir geometrik dönüşüm tanımlayan bir kopya Matrix'i alır veya ayarlar. |
| [WrapMode](../../aspose.drawing.drawing2d/lineargradientbrush/wrapmode/) { get; set; } | Bu LinearGradientBrush için sarma modunu gösteren bir WrapMode enum değerini alır veya ayarlar. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| override [Clone](../../aspose.drawing.drawing2d/lineargradientbrush/clone/)() | Bu LinearGradientBrush'ın tam bir kopyasını oluşturur. |
| [Dispose](../../aspose.drawing/brush/dispose/)() | Bu Brush nesnesi tarafından kullanılan tüm kaynakları serbest bırakır. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/lineargradientbrush/multiplytransform/#multiplytransform)(Matrix) | Bu LinearGradientBrush'ın yerel geometrik dönüşümünü temsil eden Matrix'i, belirtilen Matrix'i ön ekleyerek belirtilen Matrix ile çarpar. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/lineargradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Bu LinearGradientBrush'ın yerel geometrik dönüşümünü temsil eden Matrix'i, belirtilen sırada belirtilen Matrix ile çarpar. |
| [ResetTransform](../../aspose.drawing.drawing2d/lineargradientbrush/resettransform/)() | Transform özelliğini birim matrisine sıfırlar. |
| [RotateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/rotatetransform/#rotatetransform)(float) | Yerel geometrik dönüşümü belirtilen miktarda döndürür. Bu yöntem rotasyonu dönüşüme ön ekler. |
| [RotateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Yerel geometrik dönüşümü belirtilen miktarda, belirtilen sırada döndürür. |
| [ScaleTransform](../../aspose.drawing.drawing2d/lineargradientbrush/scaletransform/#scaletransform)(float, float) | Yerel geometrik dönüşümü belirtilen miktarlarda ölçeklendirir. Bu yöntem ölçekleme matrisini dönüşüme ön ekler. |
| [ScaleTransform](../../aspose.drawing.drawing2d/lineargradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Yerel geometrik dönüşümü belirtilen miktarlarla, belirtilen sırada ölçeklendirir. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/lineargradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | Ortadaki renk ve her iki uçta tek bir renge doğru doğrusal bir düşüşle bir doğrusal degrade oluşturur. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/lineargradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | Ortadaki renk ve her iki uçta tek bir renge doğru doğrusal bir düşüşle bir doğrusal degrade oluşturur. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/lineargradientbrush/setsigmabellshape/#setsigmabellshape)(float) | Çan şeklinde bir eğriye dayalı bir degrade düşüşü oluşturur. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/lineargradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | Çan şeklinde bir eğriye dayalı bir degrade düşüşü oluşturur. |
| [TranslateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/translatetransform/#translatetransform)(float, float) | Yerel geometrik dönüşümü belirtilen boyutlarla çevirir. Bu yöntem çeviriyi dönüşüme ön ek olarak ekler. |
| [TranslateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Yerel geometrik dönüşümü belirtilen boyutlarla, belirtilen sırada çevirir. |

### Ayrıca Bakınız

* class [Brush](../../aspose.drawing/brush/)
* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


