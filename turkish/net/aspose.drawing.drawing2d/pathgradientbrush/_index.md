---
title: "Sınıf PathGradientBrush"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Aspose.Drawing.Drawing2D.PathGradientBrush sınıfı. Bir GraphicsPath nesnesinin içini bir degrade ile dolduran bir Brush nesnesini kapsüller. Bu sınıf kalıtılamaz."
type: docs
weight: 360
url: /tr/net/aspose.drawing.drawing2d/pathgradientbrush/
---
## PathGradientBrush class

Bir GraphicsPath nesnesinin içini bir degrade ile dolduran bir Brush nesnesini kapsüller. Bu sınıf devralınamaz.

```csharp
public sealed class PathGradientBrush : Brush
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [PathGradientBrush](pathgradientbrush/#constructor)(GraphicsPath) | Belirtilen yol ile `PathGradientBrush` sınıfının yeni bir örneğini başlatır. |
| [PathGradientBrush](pathgradientbrush/#constructor_1)(PointF[]) | Belirtilen noktalar ile `PathGradientBrush` sınıfının yeni bir örneğini başlatır. |
| [PathGradientBrush](pathgradientbrush/#constructor_3)(Point[]) | Belirtilen noktalar ile `PathGradientBrush` sınıfının yeni bir örneğini başlatır. |
| [PathGradientBrush](pathgradientbrush/#constructor_2)(PointF[], WrapMode) | Belirtilen noktalar ve sarma modu ile `PathGradientBrush` sınıfının yeni bir örneğini başlatır. |
| [PathGradientBrush](pathgradientbrush/#constructor_4)(Point[], WrapMode) | Belirtilen noktalar ve sarma modu ile `PathGradientBrush` sınıfının yeni bir örneğini başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Blend](../../aspose.drawing.drawing2d/pathgradientbrush/blend/) { get; set; } | Degrenin özel bir düşüşünü tanımlayan konumları ve faktörleri belirten bir Blend'i alır veya ayarlar. |
| [CenterColor](../../aspose.drawing.drawing2d/pathgradientbrush/centercolor/) { get; set; } | Yol gradyanının merkezindeki rengi alır veya ayarlar. |
| [CenterPoint](../../aspose.drawing.drawing2d/pathgradientbrush/centerpoint/) { get; set; } | Yol gradyanının merkez noktasını alır veya ayarlar. |
| [FocusScales](../../aspose.drawing.drawing2d/pathgradientbrush/focusscales/) { get; set; } | Gradyan düşüşü için odak noktasını alır veya ayarlar. |
| [InterpolationColors](../../aspose.drawing.drawing2d/pathgradientbrush/interpolationcolors/) { get; set; } | Çok renkli bir lineer degrade tanımlayan bir ColorBlend'i alır veya ayarlar. |
| [Rectangle](../../aspose.drawing.drawing2d/pathgradientbrush/rectangle/) { get; } | Bu PathGradientBrush için sınırlayıcı bir dikdörtgen alır. |
| [SurroundColors](../../aspose.drawing.drawing2d/pathgradientbrush/surroundcolors/) { get; set; } | Bu PathGradientBrush'un doldurduğu yoldaki noktalara karşılık gelen renk dizisini alır veya ayarlar. |
| [Transform](../../aspose.drawing.drawing2d/pathgradientbrush/transform/) { get; set; } | Bu PathGradientBrush için yerel bir geometrik dönüşüm tanımlayan Matrix'in bir kopyasını alır veya ayarlar. |
| [WrapMode](../../aspose.drawing.drawing2d/pathgradientbrush/wrapmode/) { get; set; } | Bu PathGradientBrush için sarma modunu belirten bir WrapMode alır veya ayarlar. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| override [Clone](../../aspose.drawing.drawing2d/pathgradientbrush/clone/)() | Bu PathGradientBrush'un tam bir kopyasını oluşturur. |
| [Dispose](../../aspose.drawing/brush/dispose/)() | Bu Brush nesnesi tarafından kullanılan tüm kaynakları serbest bırakır. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform)(Matrix) | Fırçanın dönüşüm matrisini, fırçanın dönüşüm matrisinin başka bir matrisle çarpımının sonucu ile günceller. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Fırçanın dönüşüm matrisini, fırçanın dönüşüm matrisinin başka bir matrisle çarpımının sonucu ile günceller. |
| [ResetTransform](../../aspose.drawing.drawing2d/pathgradientbrush/resettransform/)() | Transform özelliğini birim matrisine sıfırlar. |
| [RotateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform)(float) | Yerel geometrik dönüşümü belirtilen miktarda döndürür. Bu yöntem rotasyonu dönüşüme ön ekler. |
| [RotateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Yerel geometrik dönüşümü belirtilen miktarda, belirtilen sırada döndürür. |
| [ScaleTransform](../../aspose.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform)(float, float) | Yerel geometrik dönüşümü belirtilen miktarlarda ölçeklendirir. Bu yöntem ölçekleme matrisini dönüşüme ön ekler. |
| [ScaleTransform](../../aspose.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Yerel geometrik dönüşümü belirtilen miktarlarla, belirtilen sırada ölçeklendirir. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | Merkez rengi ve bir çevre rengine doğru lineer düşüşe sahip bir gradyan oluşturur. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | Merkez rengi ve çevredeki her renge doğru lineer azalma ile bir degrade oluşturur. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape)(float) | Yolun merkezinden yolun sınırına doğru renk değiştiren bir degrade fırça oluşturur. Bir renkten diğerine geçiş, çan şeklinde bir eğriye dayanır. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | Yolun merkezinden yolun sınırına doğru renk değiştiren bir degrade fırça oluşturur. Bir renkten diğerine geçiş, çan şeklinde bir eğriye dayanır. |
| [TranslateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform)(float, float) | Belirtilen çeviriyi yerel geometrik dönüşüme uygular. Bu yöntem çeviriyi dönüşümün başına ekler. |
| [TranslateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Belirtilen çeviriyi, belirtilen sırayla yerel geometrik dönüşüme uygular. |

### Ayrıca Bakınız

* class [Brush](../../aspose.drawing/brush/)
* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


