---
title: "Yapı Size"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Aspose.Drawing.Size struct. Genellikle bir dikdörtgenin genişlik ve yüksekliğini temsil eden sıralı iki tam sayı saklar"
type: docs
weight: 1040
url: /tr/net/aspose.drawing/size/
---
## Size structure

Genellikle bir dikdörtgenin genişliği ve yüksekliği olan tamsayılardan oluşan sıralı bir çifti depolar.

```csharp
public struct Size : IEquatable<Size>
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Size](size/#constructor)(Point) | `Size` yapısının yeni bir örneğini belirtilen Nokta'dan başlatır. |
| [Size](size/#constructor_1)(int, int) | `Size` yapısının yeni bir örneğini belirtilen boyutlardan başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Height](../../aspose.drawing/size/height/) { get; set; } | Bu Size'ın dikey bileşenini alır veya ayarlar. |
| [IsEmpty](../../aspose.drawing/size/isempty/) { get; } | Bu Size'ın genişlik ve yüksekliğinin 0 olup olmadığını gösteren bir değer alır. |
| [Width](../../aspose.drawing/size/width/) { get; set; } | Bu Size'ın yatay bileşenini alır veya ayarlar. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [Add](../../aspose.drawing/size/add/)(Size, Size) | Bir Size yapısının genişlik ve yüksekliğini başka bir Size yapısının genişlik ve yüksekliğine ekler. |
| static [Ceiling](../../aspose.drawing/size/ceiling/)(SizeF) | Belirtilen SizeF yapısını, Size yapısının değerlerini bir sonraki daha yüksek tam sayıya yuvarlayarak Size yapısına dönüştürür. |
| static [Round](../../aspose.drawing/size/round/)(SizeF) | Belirtilen SizeF yapısını, SizeF yapısının değerlerini en yakın tam sayıya yuvarlayarak Size yapısına dönüştürür. |
| static [Subtract](../../aspose.drawing/size/subtract/)(Size, Size) | Bir Size yapısının genişlik ve yüksekliğini, başka bir Size yapısının genişlik ve yüksekliğinden çıkarır. |
| static [Truncate](../../aspose.drawing/size/truncate/)(SizeF) | Belirtilen SizeF yapısını, SizeF yapısının değerlerini bir sonraki daha düşük tam sayıya kırparak Size yapısına dönüştürür. |
| override [Equals](../../aspose.drawing/size/equals/#equals_1)(object) | Belirtilen nesnenin, bu Size ile aynı boyutlara sahip bir Size olup olmadığını test eder. |
| [Equals](../../aspose.drawing/size/equals/#equals)(Size) | Diğer `Size` yapısının bu `Size` yapısıyla aynı boyuta sahip olup olmadığını test eder. |
| override [GetHashCode](../../aspose.drawing/size/gethashcode/)() | Bu Size yapısı için bir karma kodu döndürür. |
| override [ToString](../../aspose.drawing/size/tostring/)() | Bu `Size` nesnesinin özelliklerini insan tarafından okunabilir bir dizeye dönüştürür. |
| [operator +](../../aspose.drawing/size/op_addition/) | Bir Size yapısının genişlik ve yüksekliğini başka bir Size yapısının genişlik ve yüksekliğine ekler. |
| [operator /](../../aspose.drawing/size/op_division/#op_division) | `Size` değerini bir Int32 ile bölerek `Size` üretir. (2 operatör) |
| [operator ==](../../aspose.drawing/size/op_equality/) | İki Size yapısının eşit olup olmadığını test eder. |
| [explicit operator](../../aspose.drawing/size/op_explicit/) | Belirtilen Size değerini bir Point'e dönüştürür. |
| [implicit operator](../../aspose.drawing/size/op_implicit/) | Belirtilen Size değerini bir SizeF'e dönüştürür. |
| [operator !=](../../aspose.drawing/size/op_inequality/) | İki Size yapısının farklı olup olmadığını test eder. |
| [operator *](../../aspose.drawing/size/op_multiply/#op_multiply_1) | `Size` değerini bir Int32 ile çarparak `Size` üretir. (4 operatör) |
| [operator -](../../aspose.drawing/size/op_subtraction/) | Bir Size yapısının genişlik ve yüksekliğini, başka bir Size yapısının genişlik ve yüksekliğinden çıkarır. |

## Alanlar

| Ad | Açıklama |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/size/empty/) | Yükseklik ve Genişlik değeri 0 olan bir Size yapısı alır. |

### Ayrıca Bakınız

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


