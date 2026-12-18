---
title: "Yapı Point"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Aspose.Drawing.Point yapısı. İki boyutlu bir düzlemde bir noktayı tanımlayan tamsayı x ve y koordinatlarından oluşan sıralı bir çift temsil eder."
type: docs
weight: 900
url: /tr/net/aspose.drawing/point/
---
## Point structure

İki boyutlu bir düzlemde bir noktayı tanımlayan tamsayı x ve y koordinatlarından oluşan sıralı bir çifti temsil eder.

```csharp
public struct Point : IEquatable<Point>
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Point](point/#constructor_1)(int) | Tam sayı değeriyle belirtilen koordinatları kullanarak `Point` yapısının yeni bir örneğini başlatır. |
| [Point](point/#constructor)(Size) | Bir [`Size`](../size/) kaynağından `Point` yapısının yeni bir örneğini başlatır. |
| [Point](point/#constructor_2)(int, int) | Belirtilen koordinatlarla `Point` yapısının yeni bir örneğini başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [IsEmpty](../../aspose.drawing/point/isempty/) { get; } | Bu Point'in boş olup olmadığını gösteren bir değer alır. |
| [X](../../aspose.drawing/point/x/) { get; set; } | Bu Point'in x koordinatını alır veya ayarlar. |
| [Y](../../aspose.drawing/point/y/) { get; set; } | Bu Point'in y koordinatını alır veya ayarlar. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [Add](../../aspose.drawing/point/add/)(Point, Size) | Belirtilen Size'ı belirtilen Point'e ekler. |
| static [Ceiling](../../aspose.drawing/point/ceiling/)(PointF) | Tüm koordinatlara tavan (ceil) işlemi uygulayarak bir [`PointF`](../pointf/) nesnesini `Point`'e dönüştürür. |
| static [Round](../../aspose.drawing/point/round/)(PointF) | Belirtilen PointF'i, Point değerlerini en yakın tam sayıya yuvarlayarak bir Point nesnesine dönüştürür. |
| static [Subtract](../../aspose.drawing/point/subtract/)(Point, Size) | Verilen bir [`Size`](../size/) nesnesinin negatifine göre bir `Point`'i kaydırır. |
| static [Truncate](../../aspose.drawing/point/truncate/)(PointF) | Tüm koordinatlara kırpma (truncate) işlemi uygulayarak bir PointF'i Point'e dönüştürür. |
| override [Equals](../../aspose.drawing/point/equals/#equals_1)(object) | Bu Point'in, belirtilen Nesne ile aynı koordinatları içerip içermediğini belirtir. |
| [Equals](../../aspose.drawing/point/equals/#equals)(Point) | Diğer `Point` yapısının bu `Point` yapısının aynı konuma sahip olup olmadığını test eder. |
| override [GetHashCode](../../aspose.drawing/point/gethashcode/)() | Bu Point için bir karma kod döndürür. |
| [Offset](../../aspose.drawing/point/offset/#offset)(Point) | Bu Point'i belirtilen Point kadar kaydırır. |
| [Offset](../../aspose.drawing/point/offset/#offset_1)(int, int) | Bu Point'i belirtilen miktar kadar kaydırır. |
| override [ToString](../../aspose.drawing/point/tostring/)() | `Point` öğesinin özelliklerini insan tarafından okunabilir bir dizeye dönüştürür. |
| [operator +](../../aspose.drawing/point/op_addition/) | Bir `Point`'i verilen [`Size`](../size/) kadar kaydırır . |
| [operator ==](../../aspose.drawing/point/op_equality/) | İki Point nesnesini karşılaştırır. Sonuç, iki Point nesnesinin X ve Y özelliklerinin değerlerinin eşit olup olmadığını belirtir. |
| [explicit operator](../../aspose.drawing/point/op_explicit/) | Belirtilen `Point`'in koordinatlarıyla bir [`Size`](../size/) oluşturur. |
| [implicit operator](../../aspose.drawing/point/op_implicit/) | Belirtilen Point yapısını bir PointF yapısına dönüştürür. |
| [operator !=](../../aspose.drawing/point/op_inequality/) | İki Point nesnesini karşılaştırır. Sonuç, iki Point nesnesinin X veya Y özelliklerinin değerlerinin eşit olmamasını belirtir. |
| [operator -](../../aspose.drawing/point/op_subtraction/) | Verilen bir [`Size`](../size/) nesnesinin negatifine göre bir `Point`'i kaydırır. |

## Alanlar

| Ad | Açıklama |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/point/empty/) | X ve Y değerleri sıfır olarak ayarlanmış bir Point'i temsil eder. |

### Ayrıca Bakınız

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


