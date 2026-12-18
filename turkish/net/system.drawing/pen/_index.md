---
title: "Pen sınıfı"
second_title: "Aspose.Drawing .NET API Referansı"
description: "System.Drawing.Pen sınıfı. Çizgileri ve eğrileri çizmek için kullanılan bir nesneyi tanımlar."
type: docs
weight: 880
url: /tr/net/system.drawing/pen/
---
## Pen class

Çizgileri ve eğrileri çizmek için kullanılan bir nesneyi tanımlar.

```csharp
public class Pen : IDisposable
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Pen](pen/#constructor)(Brush) | `Pen` sınıfının belirtilen Brush ile yeni bir örneğini başlatır. |
| [Pen](pen/#constructor_2)(Color) | `Pen` sınıfının belirtilen Color ile yeni bir örneğini başlatır. |
| [Pen](pen/#constructor_1)(Brush, float) | Pen sınıfının belirtilen Brush ve Width ile yeni bir örneğini başlatır. |
| [Pen](pen/#constructor_3)(Color, float) | Pen sınıfının belirtilen Color ve Width özellikleri ile yeni bir örneğini başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Alignment](../../system.drawing/pen/alignment/) { get; set; } | Bu Pen için hizalamayı alır veya ayarlar. |
| [Brush](../../system.drawing/pen/brush/) { get; set; } | Bu Pen'in özelliklerini belirleyen Brush'ı alır veya ayarlar. |
| [Color](../../system.drawing/pen/color/) { get; set; } | Bu Pen'in rengini alır veya ayarlar. |
| [CompoundArray](../../system.drawing/pen/compoundarray/) { get; set; } | Bir birleşik kalemi belirten değerler dizisini alır veya ayarlar. Bir birleşik kalem, paralel çizgiler ve boşluklardan oluşan birleşik bir çizgi çizer. |
| [CustomEndCap](../../system.drawing/pen/customendcap/) { get; set; } | Bu Pen ile çizilen satırların sonunda kullanılacak özel bir kapak alır veya ayarlar. |
| [CustomStartCap](../../system.drawing/pen/customstartcap/) { get; set; } | Bu Pen ile çizilen satırların başlangıcında kullanılacak özel bir kapak alır veya ayarlar. |
| [DashCap](../../system.drawing/pen/dashcap/) { get; set; } | Bu Pen ile çizilen kesikli çizgileri oluşturan tirelerin sonunda kullanılan kapak stilini alır veya ayarlar. |
| [DashOffset](../../system.drawing/pen/dashoffset/) { get; set; } | Bir satırın başlangıcından tire deseninin başlangıcına olan mesafeyi alır veya ayarlar. |
| [DashPattern](../../system.drawing/pen/dashpattern/) { get; set; } | Özel tire ve boşluklardan oluşan bir dizi alır veya ayarlar. |
| [DashStyle](../../system.drawing/pen/dashstyle/) { get; set; } | Bu Pen ile çizilen kesikli çizgiler için kullanılan stili alır veya ayarlar. |
| [EndCap](../../system.drawing/pen/endcap/) { get; set; } | Bu Pen ile çizilen satırların sonunda kullanılan kapak stilini alır veya ayarlar. |
| [LineJoin](../../system.drawing/pen/linejoin/) { get; set; } | Bu Pen ile çizilen iki ardışık satırın uçları için birleşim stilini alır veya ayarlar. |
| [MiterLimit](../../system.drawing/pen/miterlimit/) { get; set; } | Köşe birleşiminde eklemenin kalınlık sınırını alır veya ayarlar. |
| [PenType](../../system.drawing/pen/pentype/) { get; } | Bu Pen ile çizilen çizgilerin stilini alır. |
| [StartCap](../../system.drawing/pen/startcap/) { get; set; } | Bu `Pen` ile çizilen satırların başlangıcında kullanılan kap stilini alır veya ayarlar. |
| [Transform](../../system.drawing/pen/transform/) { get; set; } | Bu `Pen` için geometrik dönüşümün bir kopyasını alır veya ayarlar. |
| [Width](../../system.drawing/pen/width/) { get; set; } | Bu `Pen`in genişliğini, çizim için kullanılan Graphics nesnesinin birimlerinde alır veya ayarlar. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [Clone](../../system.drawing/pen/clone/)() | Bu `Pen`in tam bir kopyasını oluşturur. |
| [Dispose](../../system.drawing/pen/dispose/)() | Bu `Pen` tarafından kullanılan tüm kaynakları serbest bırakır. |
| [MultiplyTransform](../../system.drawing/pen/multiplytransform/#multiplytransform)(Matrix) | Bu `Pen` için dönüşüm matrisini belirtilen Matrix ile çarpar. |
| [MultiplyTransform](../../system.drawing/pen/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Bu `Pen` için dönüşüm matrisini belirtilen Matrix ile belirtilen sırada çarpar. |
| [ResetTransform](../../system.drawing/pen/resettransform/)() | Bu `Pen` için geometrik dönüşüm matrisini birim (identity) matrisine sıfırlar. |
| [RotateTransform](../../system.drawing/pen/rotatetransform/#rotatetransform)(float) | Yerel geometrik dönüşümü belirtilen açıyla döndürür. Bu yöntem dönüşüme rotasyonu ön ekler. |
| [RotateTransform](../../system.drawing/pen/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Yerel geometrik dönüşümü belirtilen açıyla belirtilen sırada döndürür. |
| [ScaleTransform](../../system.drawing/pen/scaletransform/#scaletransform)(float, float) | Yerel geometrik dönüşümü belirtilen faktörlerle ölçeklendirir. Bu yöntem dönüşüme ölçekleme matrisini ön ekler. |
| [ScaleTransform](../../system.drawing/pen/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Yerel geometrik dönüşümü belirtilen faktörlerle belirtilen sırada ölçeklendirir. |
| [SetLineCap](../../system.drawing/pen/setlinecap/)(LineCap, LineCap, DashCap) | Bu `Pen` ile çizilen satırların sonlandırılmasında kullanılan kap stilini belirleyen değerleri ayarlar. |
| [TranslateTransform](../../system.drawing/pen/translatetransform/#translatetransform)(float, float) | Yerel geometrik dönüşümü belirtilen boyutlarla çevirir. Bu yöntem dönüşüme çevirme (translation) işlemini ön ekler. |
| [TranslateTransform](../../system.drawing/pen/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Yerel geometrik dönüşümü belirtilen boyutlarla belirtilen sırada çevirir. |

### Ayrıca Bakınız

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


