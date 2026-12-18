---
title: "Yapı Rectangle"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Aspose.Drawing.Rectangle struct. Bir dikdörtgenin konum ve boyutunu temsil eden dört tam sayı setini saklar"
type: docs
weight: 1000
url: /tr/net/aspose.drawing/rectangle/
---
## Rectangle structure

Bir dikdörtgenin konumunu ve boyutunu temsil eden dört tamsayıdan oluşan bir küme depolar.

```csharp
public struct Rectangle : IEquatable<Rectangle>
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Rectangle](rectangle/#constructor)(Point, Size) | Belirtilen konum ve boyutla `Rectangle` yapısının yeni bir örneğini başlatır. |
| [Rectangle](rectangle/#constructor_1)(int, int, int, int) | Belirtilen konum ve boyutla yeni bir Rectangle yapısı örneği başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Bottom](../../aspose.drawing/rectangle/bottom/) { get; } | Bu Rectangle yapısının Y ve Height özellik değerlerinin toplamı olan y koordinatını alır. |
| [Height](../../aspose.drawing/rectangle/height/) { get; set; } | Bu Rectangle yapısının yüksekliğini alır veya ayarlar. |
| [IsEmpty](../../aspose.drawing/rectangle/isempty/) { get; } | Bu `Rectangle`'ın tüm sayısal özelliklerinin sıfır olup olmadığını gösteren bir değer alır. |
| [Left](../../aspose.drawing/rectangle/left/) { get; } | Bu Rectangle yapısının sol kenarının x koordinatını alır. |
| [Location](../../aspose.drawing/rectangle/location/) { get; set; } | Bu Rectangle yapısının sol üst köşesinin koordinatlarını alır veya ayarlar. |
| [Right](../../aspose.drawing/rectangle/right/) { get; } | Bu Rectangle yapısının X ve Width özellik değerlerinin toplamı olan x koordinatını alır. |
| [Size](../../aspose.drawing/rectangle/size/) { get; set; } | Bu Rectangle'ın boyutunu alır veya ayarlar. |
| [Top](../../aspose.drawing/rectangle/top/) { get; } | Bu Rectangle yapısının üst kenarının y koordinatını alır. |
| [Width](../../aspose.drawing/rectangle/width/) { get; set; } | Bu Rectangle yapısının genişliğini alır veya ayarlar. |
| [X](../../aspose.drawing/rectangle/x/) { get; set; } | Bu Rectangle yapısının sol üst köşesinin x koordinatını alır veya ayarlar. |
| [Y](../../aspose.drawing/rectangle/y/) { get; set; } | Bu Rectangle yapısının sol üst köşesinin y koordinatını alır veya ayarlar. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [Ceiling](../../aspose.drawing/rectangle/ceiling/)(RectangleF) | Belirtilen RectangleF yapısını, RectangleF değerlerini bir sonraki üst tam sayıya yuvarlayarak Rectangle yapısına dönüştürür. |
| static [FromLTRB](../../aspose.drawing/rectangle/fromltrb/)(int, int, int, int) | Belirtilen kenar konumlarıyla bir Rectangle yapısı oluşturur. |
| static [Inflate](../../aspose.drawing/rectangle/inflate/)(Rectangle, int, int) | Belirtilen miktar kadar şişirilmiş bir `Rectangle` oluşturur. |
| static [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle, Rectangle) | İki diğer Rectangle yapısının kesişimini temsil eden üçüncü bir Rectangle yapısı döndürür. Kesişme yoksa, boş bir Rectangle döndürülür. |
| static [Round](../../aspose.drawing/rectangle/round/)(RectangleF) | Belirtilen RectangleF'yi, RectangleF değerlerini en yakın tam sayıya yuvarlayarak Rectangle'a dönüştürür. |
| static [Truncate](../../aspose.drawing/rectangle/truncate/)(RectangleF) | Belirtilen RectangleF'yi, RectangleF değerlerini kırparak Rectangle'a dönüştürür. |
| static [Union](../../aspose.drawing/rectangle/union/)(Rectangle, Rectangle) | İki Rectangle yapısının birleşimini içeren bir Rectangle yapısı alır. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains)(Point) | Belirtilen noktanın bu Rectangle yapısı içinde olup olmadığını belirler. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_1)(Rectangle) | Bu `Rectangle` tarafından temsil edilen dikdörtgen bölgenin, *rect* tarafından temsil edilen dikdörtgen bölge içinde tamamen yer alıp almadığını belirler. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_2)(int, int) | Belirtilen noktanın bu Rectangle yapısı içinde olup olmadığını belirler. |
| override [Equals](../../aspose.drawing/rectangle/equals/#equals_1)(object) | objenin bu Rectangle yapısı ile aynı konuma ve boyuta sahip bir Rectangle yapısı olup olmadığını test eder. |
| [Equals](../../aspose.drawing/rectangle/equals/#equals)(Rectangle) | Diğer `Rectangle` yapısının bu `Rectangle` yapısı ile aynı konuma ve boyuta sahip olup olmadığını test eder. |
| override [GetHashCode](../../aspose.drawing/rectangle/gethashcode/)() | Bu Rectangle yapısı için hash kodunu döndürür. Hash kodlarının kullanımı hakkında bilgi için GetHashCode'a bakın. |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate)(Size) | Bu Rectangle'ı belirtilen miktarda büyütür. |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate_1)(int, int) | Bu Rectangle'ı belirtilen miktarda büyütür. |
| [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle) | Bu Rectangle'ı kendisi ile belirtilen Rectangle'ın kesişimiyle değiştirir. |
| [IntersectsWith](../../aspose.drawing/rectangle/intersectswith/)(Rectangle) | Bu dikdörtgenin *rect* ile kesişip kesişmediğini belirler. |
| [Offset](../../aspose.drawing/rectangle/offset/#offset)(Point) | Bu dikdörtgenin konumunu belirtilen miktarda ayarlar. |
| [Offset](../../aspose.drawing/rectangle/offset/#offset_1)(int, int) | Bu dikdörtgenin konumunu belirtilen miktarda ayarlar. |
| override [ToString](../../aspose.drawing/rectangle/tostring/)() | Bu `Rectangle`'ın özniteliklerini insan tarafından okunabilir bir dizeye dönüştürür. |
| [operator ==](../../aspose.drawing/rectangle/op_equality/) | İki Rectangle yapısının aynı konuma ve boyuta sahip olup olmadığını test eder. |
| [operator !=](../../aspose.drawing/rectangle/op_inequality/) | İki Rectangle yapısının konum veya boyut açısından farklı olup olmadığını test eder. |

## Alanlar

| Ad | Açıklama |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectangle/empty/) | Özellikleri başlatılmamış bir Rectangle yapısını temsil eder. |

### Ayrıca Bakınız

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


