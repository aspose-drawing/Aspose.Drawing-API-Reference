---
title: "Sınıf TextureBrush"
second_title: "Aspose.Drawing .NET API Referansı"
description: "System.Drawing.TextureBrush sınıfı. TextureBrush sınıfının her özelliği, bir şeklin içini doldurmak için bir görüntü kullanan bir Brush nesnesidir. Bu sınıf miras alınamaz."
type: docs
weight: 1210
url: /tr/net/system.drawing/texturebrush/
---
## TextureBrush class

TextureBrush sınıfının her özelliği, bir şeklin içini bir görüntüyle dolduran bir Brush nesnesidir. Bu sınıf kalıtılamaz.

```csharp
public sealed class TextureBrush : Brush
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [TextureBrush](texturebrush/#constructor)(Image) | Belirtilen görüntüyü kullanan `TextureBrush` sınıfının yeni bir örneğini başlatır. |
| [TextureBrush](texturebrush/#constructor_3)(Image, RectangleF) | Belirtilen görüntüyü ve sınırlayıcı dikdörtgeni kullanan `TextureBrush` sınıfının yeni bir örneğini başlatır. |
| [TextureBrush](texturebrush/#constructor_1)(Image, WrapMode) | Belirtilen görüntüyü ve sarma modunu kullanan `TextureBrush` sınıfının yeni bir örneğini başlatır. |
| [TextureBrush](texturebrush/#constructor_4)(Image, RectangleF, ImageAttributes) | Belirtilen görüntüyü, sınırlayıcı dikdörtgeni ve görüntü özniteliklerini kullanan `TextureBrush` sınıfının yeni bir örneğini başlatır. |
| [TextureBrush](texturebrush/#constructor_2)(Image, WrapMode, RectangleF) | Belirtilen görüntüyü, sarma modunu ve sınırlayıcı dikdörtgeni kullanan `TextureBrush` sınıfının yeni bir örneğini başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Image](../../system.drawing/texturebrush/image/) { get; } | Bu TextureBrush nesnesiyle ilişkili Image nesnesini alır. |
| [Transform](../../system.drawing/texturebrush/transform/) { get; set; } | Bu TextureBrush nesnesiyle ilişkili görüntü için yerel geometrik dönüşümü tanımlayan Matrix nesnesinin bir kopyasını alır veya ayarlar. |
| [WrapMode](../../system.drawing/texturebrush/wrapmode/) { get; set; } | Bu TextureBrush nesnesi için sarma modunu belirten bir WrapMode numaralandırmasını alır veya ayarlar. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| override [Clone](../../system.drawing/texturebrush/clone/)() | Bu TextureBrush nesnesinin tam bir kopyasını oluşturur. |
| [Dispose](../../system.drawing/brush/dispose/)() | Bu Brush nesnesi tarafından kullanılan tüm kaynakları serbest bırakır. |
| [MultiplyTransform](../../system.drawing/texturebrush/multiplytransform/#multiplytransform)(Matrix) | Bu TextureBrush nesnesinin yerel geometrik dönüşümünü temsil eden Matrix nesnesini, belirtilen Matrix nesnesiyle, belirtilen Matrix nesnesi ön eklenerek çarpar. |
| [MultiplyTransform](../../system.drawing/texturebrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Bu TextureBrush nesnesinin yerel geometrik dönüşümünü temsil eden Matrix nesnesini, belirtilen Matrix nesnesiyle belirtilen sırada çarpar. |
| [ResetTransform](../../system.drawing/texturebrush/resettransform/)() | Bu TextureBrush nesnesinin Transform özelliğini birim (identity) haline getirir. |
| [RotateTransform](../../system.drawing/texturebrush/rotatetransform/#rotatetransform)(float) | Bu TextureBrush nesnesinin yerel geometrik dönüşümünü belirtilen miktarda döndürür. Bu yöntem dönüşüme rotasyonu ön ekler. |
| [RotateTransform](../../system.drawing/texturebrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Bu TextureBrush nesnesinin yerel geometrik dönüşümünü belirtilen miktarda belirtilen sırada döndürür. |
| [ScaleTransform](../../system.drawing/texturebrush/scaletransform/#scaletransform)(float, float) | Bu TextureBrush nesnesinin yerel geometrik dönüşümünü belirtilen miktarlarda ölçeklendirir. Bu yöntem dönüşüme ölçekleme matrisini ön ekler. |
| [ScaleTransform](../../system.drawing/texturebrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Bu TextureBrush nesnesinin yerel geometrik dönüşümünü belirtilen miktarlarda belirtilen sırada ölçeklendirir. |
| [TranslateTransform](../../system.drawing/texturebrush/translatetransform/#translatetransform)(float, float) | Bu TextureBrush nesnesinin yerel geometrik dönüşümünü belirtilen boyutlarla çevirir. Bu yöntem dönüşüme çevirme işlemini ön ekler. |
| [TranslateTransform](../../system.drawing/texturebrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Bu TextureBrush nesnesinin yerel geometrik dönüşümünü belirtilen boyutlarla belirtilen sırada çevirir. |

### Ayrıca Bakınız

* class [Brush](../brush/)
* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


