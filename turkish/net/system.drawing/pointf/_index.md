---
title: "Yapı PointF"
second_title: "Aspose.Drawing .NET API Referansı"
description: "System.Drawing.PointF yapısı. İki boyutlu bir düzlemde bir noktayı tanımlayan, kayan noktalı x ve y koordinatlarından oluşan sıralı bir çift temsil eder."
type: docs
weight: 910
url: /tr/net/system.drawing/pointf/
---
## PointF structure

İki boyutlu bir düzlemde bir noktayı tanımlayan kayan noktalı x ve y koordinatlarından oluşan sıralı bir çifti temsil eder.

```csharp
public struct PointF : IEquatable<PointF>
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [PointF](pointf/)(float, float) | Belirtilen koordinatlarla yeni bir PointF yapısı örneği başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [IsEmpty](../../system.drawing/pointf/isempty/) { get; } | Bu PointF'nin boş olup olmadığını gösteren bir değer alır. |
| [X](../../system.drawing/pointf/x/) { get; set; } | Bu PointF'nin x koordinatını alır veya ayarlar. |
| [Y](../../system.drawing/pointf/y/) { get; set; } | Bu PointF'nin y koordinatını alır veya ayarlar. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [Add](../../system.drawing/pointf/add/#add)(PointF, Size) | Verilen PointF'yi belirtilen SizeF ile çevirir. |
| static [Add](../../system.drawing/pointf/add/#add_1)(PointF, SizeF) | Verilen PointF'yi belirtilen SizeF ile çevirir. |
| static [Subtract](../../system.drawing/pointf/subtract/#subtract)(PointF, Size) | Verilen [`Size`](../size/) negatifine göre bir `PointF`'yi çevirir. |
| static [Subtract](../../system.drawing/pointf/subtract/#subtract_1)(PointF, SizeF) | Verilen [`Size`](../size/) negatifine göre bir `PointF`'yi çevirir. |
| override [Equals](../../system.drawing/pointf/equals/#equals_1)(object) | Bu PointF'nin belirtilen Nesne ile aynı koordinatları içerip içermediğini belirtir. |
| [Equals](../../system.drawing/pointf/equals/#equals)(PointF) | Diğer `PointF` yapısının bu `PointF` yapısının aynı konumda olup olmadığını test eder. |
| override [GetHashCode](../../system.drawing/pointf/gethashcode/)() | Bu örnek için bir hash kodu döndürür. |
| override [ToString](../../system.drawing/pointf/tostring/)() | Bu `PointF`'nin özniteliklerini insan tarafından okunabilir bir dizeye dönüştürür. |
| [operator +](../../system.drawing/pointf/op_addition/#op_addition) | Verilen bir [`Size`](../size/) ile bir `PointF`'yi çevirir. (2 operatör) |
| [operator ==](../../system.drawing/pointf/op_equality/) | İki PointF yapısını karşılaştırır. Sonuç, iki PointF yapısının X ve Y özellik değerlerinin eşit olup olmadığını belirtir. |
| [operator !=](../../system.drawing/pointf/op_inequality/) | Belirtilen noktaların koordinatlarının eşit olmamış olup olmadığını belirler. |
| [operator -](../../system.drawing/pointf/op_subtraction/#op_subtraction) | Verilen bir [`Size`](../size/) negatif değeriyle bir `PointF`'yi çevirir. (2 operatör) |

## Alanlar

| Ad | Açıklama |
| --- | --- |
| static readonly [Empty](../../system.drawing/pointf/empty/) | Üye verileri başlatılmamış şekilde PointF sınıfının yeni bir örneğini temsil eder. |

### Ayrıca Bakınız

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


