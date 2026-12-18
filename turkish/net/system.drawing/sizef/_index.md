---
title: "Yapı SizeF"
second_title: "Aspose.Drawing .NET API Referansı"
description: "System.Drawing.SizeF yapısı. Genellikle bir dikdörtgenin genişliği ve yüksekliği olan sıralı bir kayan nokta sayı çifti depolar."
type: docs
weight: 1050
url: /tr/net/system.drawing/sizef/
---
## SizeF structure

Genellikle bir dikdörtgenin genişliği ve yüksekliği olan kayan noktalı sayılardan oluşan sıralı bir çifti depolar.

```csharp
public struct SizeF : IEquatable<SizeF>
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [SizeF](sizef/#constructor_1)(PointF) | `SizeF` yapısının yeni bir örneğini başlatır. |
| [SizeF](sizef/#constructor_2)(SizeF) | `SizeF` yapısının yeni bir örneğini başlatır. |
| [SizeF](sizef/#constructor)(float, float) | Belirtilen boyutlardan yeni bir SizeF yapısı örneği başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Height](../../system.drawing/sizef/height/) { get; set; } | Bu SizeF yapısının dikey bileşenini alır veya ayarlar. |
| [IsEmpty](../../system.drawing/sizef/isempty/) { get; } | Bu SizeF yapısının sıfır genişlik ve yüksekliğe sahip olup olmadığını gösteren bir değeri alır. |
| [Width](../../system.drawing/sizef/width/) { get; set; } | Bu SizeF yapısının yatay bileşenini alır veya ayarlar. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [Add](../../system.drawing/sizef/add/)(SizeF, SizeF) | Bir SizeF yapısının genişlik ve yüksekliğini başka bir SizeF yapısının genişlik ve yüksekliğine ekler. |
| static [Subtract](../../system.drawing/sizef/subtract/)(SizeF, SizeF) | Bir SizeF yapısının genişlik ve yüksekliğini başka bir SizeF yapısının genişlik ve yüksekliğinden çıkarır. |
| override [Equals](../../system.drawing/sizef/equals/#equals_1)(object) | Belirtilen nesnenin bu SizeF yapısı ile aynı boyutlara sahip bir SizeF yapısı olup olmadığını test eder. |
| [Equals](../../system.drawing/sizef/equals/#equals)(SizeF) | Diğer `SizeF` yapısının bu `SizeF` yapısı ile aynı boyuta sahip olup olmadığını test eder. |
| override [GetHashCode](../../system.drawing/sizef/gethashcode/)() | Bu SizeF yapısı için bir hash kodu döndürür. |
| [ToPointF](../../system.drawing/sizef/topointf/)() | Bir SizeF yapısını PointF yapısına dönüştürür. |
| [ToSize](../../system.drawing/sizef/tosize/)() | Bir SizeF yapısını Size yapısına dönüştürür. |
| override [ToString](../../system.drawing/sizef/tostring/)() | Bu `SizeF`'in özniteliklerini insan tarafından okunabilir bir dizeye dönüştürür. |
| [operator +](../../system.drawing/sizef/op_addition/) | Bir SizeF yapısının genişlik ve yüksekliğini başka bir SizeF yapısının genişlik ve yüksekliğine ekler. |
| [operator /](../../system.drawing/sizef/op_division/) | `SizeF`'yi bir Single ile bölerek `SizeF` üretir. |
| [operator ==](../../system.drawing/sizef/op_equality/) | İki SizeF yapısının eşit olup olmadığını test eder. |
| [explicit operator](../../system.drawing/sizef/op_explicit/) | Belirtilen `SizeF`'yi bir [`PointF`](../pointf/) nesnesine dönüştürür. |
| [operator !=](../../system.drawing/sizef/op_inequality/) | İki SizeF yapısının farklı olup olmadığını test eder. |
| [operator *](../../system.drawing/sizef/op_multiply/#op_multiply) | `SizeF`'yi bir Single ile çarparak `SizeF` üretir. (2 operatör) |
| [operator -](../../system.drawing/sizef/op_subtraction/) | Bir SizeF yapısının genişlik ve yüksekliğini başka bir SizeF yapısının genişlik ve yüksekliğinden çıkarır. |

## Alanlar

| Ad | Açıklama |
| --- | --- |
| static readonly [Empty](../../system.drawing/sizef/empty/) | Yükseklik ve Genişlik değeri 0 olan bir SizeF yapısı alır. |

### Ayrıca Bakınız

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


