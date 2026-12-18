---
title: "Class Matrix"
second_title: "Aspose.Drawing .NET API Referansı"
description: "System.Drawing.Drawing2D.Matrix class. Geometrik bir dönüşümü temsil eden 3x3 affine matrisini kapsüller. Bu sınıf kalıtılamaz."
type: docs
weight: 360
url: /tr/net/system.drawing.drawing2d/matrix/
---
## Matrix class

Geometrik bir dönüşümü temsil eden 3x3 affine matrisini kapsüller. Bu sınıf kalıtılamaz.

```csharp
public sealed class Matrix : IDisposable
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Matrix](matrix/#constructor)() | Matrix sınıfının yeni bir örneğini birim matris olarak başlatır. |
| [Matrix](matrix/#constructor_2)(Rectangle, Point[]) | Belirtilen dikdörtgen ve nokta dizisi tarafından tanımlanan geometrik dönüşümle `Matrix` sınıfının yeni bir örneğini başlatır. |
| [Matrix](matrix/#constructor_3)(RectangleF, PointF[]) | Belirtilen dikdörtgen ve nokta dizisi tarafından tanımlanan geometrik dönüşümle `Matrix` sınıfının yeni bir örneğini başlatır. |
| [Matrix](matrix/#constructor_1)(float, float, float, float, float, float) | Matrix sınıfının yeni bir örneğini belirtilen öğelerle başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Elements](../../system.drawing.drawing2d/matrix/elements/) { get; } | Bu Matrix'in öğelerini temsil eden kayan nokta değerlerinden oluşan bir dizi alır. |
| [IsIdentity](../../system.drawing.drawing2d/matrix/isidentity/) { get; } | Bu Matrix'in birim matris olup olmadığını gösteren bir değer alır. |
| [IsInvertible](../../system.drawing.drawing2d/matrix/isinvertible/) { get; } | Bu Matrix'in terslenebilir olup olmadığını gösteren bir değer alır. |
| [OffsetX](../../system.drawing.drawing2d/matrix/offsetx/) { get; } | Bu Matrix'in x çeviri değerini (dx değeri veya üçüncü satırın birinci sütunundaki öğeyi) alır. |
| [OffsetY](../../system.drawing.drawing2d/matrix/offsety/) { get; } | Bu Matrix'in y çeviri değerini (`dy` değeri veya üçüncü satırın ikinci sütunundaki öğeyi) alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [Clone](../../system.drawing.drawing2d/matrix/clone/)() | Bu Matrix'in tam bir kopyasını oluşturur. |
| [Dispose](../../system.drawing.drawing2d/matrix/dispose/)() | Bu Matrix tarafından kullanılan tüm kaynakları serbest bırakır. |
| [Invert](../../system.drawing.drawing2d/matrix/invert/)() | Bu Matrix'i, eğer terslenebilir ise, tersine çevirir. |
| [Multiply](../../system.drawing.drawing2d/matrix/multiply/#multiply)(Matrix) | Bu Matrix'i, *matrix* parametresinde belirtilen matrisle, belirtilen Matrix'i ön ekleyerek çarpar. |
| [Multiply](../../system.drawing.drawing2d/matrix/multiply/#multiply_1)(Matrix, MatrixOrder) | Bu Matrix'i, *matrix* parametresinde belirtilen matrisle ve *order* parametresinde belirtilen sırayla çarpar. |
| [Reset](../../system.drawing.drawing2d/matrix/reset/)() | Bu Matrix'i birim matrisin elemanlarına sıfırlar. |
| [Rotate](../../system.drawing.drawing2d/matrix/rotate/#rotate)(float) | Bu Matrix'e, orijinin etrafında ve belirtilen açıyla saat yönünde bir döndürme ekler. |
| [Rotate](../../system.drawing.drawing2d/matrix/rotate/#rotate_1)(float, MatrixOrder) | Bu Matrix için, açı parametresinde belirtilen miktarda, orijinin (sıfır x ve y koordinatları) etrafında saat yönünde bir döndürme uygular. |
| [RotateAt](../../system.drawing.drawing2d/matrix/rotateat/#rotateat)(float, PointF) | Point parametresinde belirtilen nokta etrafında, bu Matrix'e saat yönünde bir döndürme uygular ve döndürmeyi ön ekleyerek gerçekleştirir. |
| [RotateAt](../../system.drawing.drawing2d/matrix/rotateat/#rotateat_1)(float, PointF, MatrixOrder) | Belirtilen nokta etrafında saat yönünde bir döndürmeyi bu Matrix'e belirtilen sırada uygular. |
| [Scale](../../system.drawing.drawing2d/matrix/scale/#scale)(float, float) | Belirtilen ölçek vektörünü bu Matrix'e, ölçek vektörünü ön ekleyerek uygular. |
| [Scale](../../system.drawing.drawing2d/matrix/scale/#scale_1)(float, float, MatrixOrder) | Belirtilen ölçek vektörünü (scaleX ve scaleY) bu Matrix'e belirtilen sırayı kullanarak uygular. |
| [Shear](../../system.drawing.drawing2d/matrix/shear/#shear)(float, float) | Belirtilen kayma vektörünü bu Matrix'e, kayma dönüşümünü ön ekleyerek uygular. |
| [Shear](../../system.drawing.drawing2d/matrix/shear/#shear_1)(float, float, MatrixOrder) | Belirtilen kayma vektörünü bu Matrix'e belirtilen sırada uygular. |
| [TransformPoints](../../system.drawing.drawing2d/matrix/transformpoints/#transformpoints)(PointF[]) | Bu Matrix tarafından temsil edilen geometrik dönüşümü belirtilen nokta dizisine uygular. |
| [TransformPoints](../../system.drawing.drawing2d/matrix/transformpoints/#transformpoints_1)(Point[]) | Bu Matrix tarafından temsil edilen geometrik dönüşümü belirtilen nokta dizisine uygular. |
| [TransformVectors](../../system.drawing.drawing2d/matrix/transformvectors/)(PointF[]) | Bir dizideki her vektörü matrisle çarpar. Bu matrisin kaydırma öğeleri (üçüncü satır) göz ardı edilir. |
| [Translate](../../system.drawing.drawing2d/matrix/translate/#translate)(float, float) | Belirtilen çeviri vektörünü (offsetX ve offsetY) bu Matrix'e, çeviri vektörünü ön ekleyerek uygular. |
| [Translate](../../system.drawing.drawing2d/matrix/translate/#translate_1)(float, float, MatrixOrder) | Belirtilen çeviri vektörünü bu Matrix'e belirtilen sırada uygular. |

### Ayrıca Bakınız

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


