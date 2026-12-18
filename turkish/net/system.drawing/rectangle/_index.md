---
title: "Yapı Rectangle"
second_title: "Aspose.Drawing .NET API Referansı"
description: "System.Drawing.Rectangle yapısı. Bir dikdörtgenin konum ve boyutunu temsil eden dört tam sayı saklar"
type: docs
weight: 1000
url: /tr/net/system.drawing/rectangle/
---
## Rectangle structure

Bir dikdörtgenin konumunu ve boyutunu temsil eden dört tamsayıdan oluşan bir küme depolar.

```csharp
public struct Rectangle : IEquatable<Rectangle>
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Rectangle](rectangle/#constructor_1)(Point, Size) | Belirtilen konum ve boyutla `Rectangle` yapısının yeni bir örneğini başlatır. |
| [Rectangle](rectangle/#constructor)(int, int, int, int) | Belirtilen konum ve boyutla yeni bir Rectangle yapısı örneği başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Bottom](../../system.drawing/rectangle/bottom/) { get; } | Bu Rectangle yapısının Y ve Height özellik değerlerinin toplamı olan y koordinatını alır. |
| [Height](../../system.drawing/rectangle/height/) { get; set; } | Bu Rectangle yapısının yüksekliğini alır veya ayarlar. |
| [IsEmpty](../../system.drawing/rectangle/isempty/) { get; } | Bu `Rectangle`'ın tüm sayısal özelliklerinin sıfır olup olmadığını gösteren bir değer alır. |
| [Left](../../system.drawing/rectangle/left/) { get; } | Bu Rectangle yapısının sol kenarının x koordinatını alır. |
| [Location](../../system.drawing/rectangle/location/) { get; set; } | Bu Rectangle yapısının sol üst köşesinin koordinatlarını alır veya ayarlar. |
| [Right](../../system.drawing/rectangle/right/) { get; } | Bu Rectangle yapısının X ve Width özellik değerlerinin toplamı olan x koordinatını alır. |
| [Size](../../system.drawing/rectangle/size/) { get; set; } | Bu Rectangle'ın boyutunu alır veya ayarlar. |
| [Top](../../system.drawing/rectangle/top/) { get; } | Bu Rectangle yapısının üst kenarının y koordinatını alır. |
| [Width](../../system.drawing/rectangle/width/) { get; set; } | Bu Rectangle yapısının genişliğini alır veya ayarlar. |
| [X](../../system.drawing/rectangle/x/) { get; set; } | Bu Rectangle yapısının sol üst köşesinin x koordinatını alır veya ayarlar. |
| [Y](../../system.drawing/rectangle/y/) { get; set; } | Bu Rectangle yapısının sol üst köşesinin y koordinatını alır veya ayarlar. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [Ceiling](../../system.drawing/rectangle/ceiling/)(RectangleF) | Belirtilen RectangleF yapısını, RectangleF değerlerini bir sonraki üst tam sayıya yuvarlayarak Rectangle yapısına dönüştürür. |
| static [FromLTRB](../../system.drawing/rectangle/fromltrb/)(int, int, int, int) | Belirtilen kenar konumlarıyla bir Rectangle yapısı oluşturur. |
| static [Inflate](../../system.drawing/rectangle/inflate/)(Rectangle, int, int) | Belirtilen miktar kadar şişirilmiş bir `Rectangle` oluşturur. |
| static [Intersect](../../system.drawing/rectangle/intersect/)(Rectangle, Rectangle) | İki diğer Rectangle yapısının kesişimini temsil eden üçüncü bir Rectangle yapısı döndürür. Kesişme yoksa, boş bir Rectangle döndürülür. |
| static [Round](../../system.drawing/rectangle/round/)(RectangleF) | Belirtilen RectangleF'yi, RectangleF değerlerini en yakın tam sayıya yuvarlayarak Rectangle'a dönüştürür. |
| static [Truncate](../../system.drawing/rectangle/truncate/)(RectangleF) | Belirtilen RectangleF'yi, RectangleF değerlerini kırparak Rectangle'a dönüştürür. |
| static [Union](../../system.drawing/rectangle/union/)(Rectangle, Rectangle) | İki Rectangle yapısının birleşimini içeren bir Rectangle yapısı alır. |
| [Contains](../../system.drawing/rectangle/contains/#contains_1)(Point) | Belirtilen noktanın bu Rectangle yapısı içinde olup olmadığını belirler. |
| [Contains](../../system.drawing/rectangle/contains/#contains_2)(Rectangle) | Bu `Rectangle` tarafından temsil edilen dikdörtgen bölgenin, *rect* tarafından temsil edilen dikdörtgen bölge içinde tamamen yer alıp almadığını belirler. |
| [Contains](../../system.drawing/rectangle/contains/#contains)(int, int) | Belirtilen noktanın bu Rectangle yapısı içinde olup olmadığını belirler. |
| override [Equals](../../system.drawing/rectangle/equals/#equals_1)(object) | objenin bu Rectangle yapısı ile aynı konuma ve boyuta sahip bir Rectangle yapısı olup olmadığını test eder. |
| [Equals](../../system.drawing/rectangle/equals/#equals)(Rectangle) | Diğer `Rectangle` yapısının bu `Rectangle` yapısı ile aynı konuma ve boyuta sahip olup olmadığını test eder. |
| override [GetHashCode](../../system.drawing/rectangle/gethashcode/)() | Bu Rectangle yapısı için hash kodunu döndürür. Hash kodlarının kullanımı hakkında bilgi için GetHashCode'a bakın. |
| [Inflate](../../system.drawing/rectangle/inflate/#inflate_1)(Size) | Bu Rectangle'ı belirtilen miktarda büyütür. |
| [Inflate](../../system.drawing/rectangle/inflate/#inflate)(int, int) | Bu Rectangle'ı belirtilen miktarda büyütür. |
| [Intersect](../../system.drawing/rectangle/intersect/)(Rectangle) | Bu Rectangle'ı kendisi ile belirtilen Rectangle'ın kesişimiyle değiştirir. |
| [IntersectsWith](../../system.drawing/rectangle/intersectswith/)(Rectangle) | Bu dikdörtgenin *rect* ile kesişip kesişmediğini belirler. |
| [Offset](../../system.drawing/rectangle/offset/#offset_1)(Point) | Bu dikdörtgenin konumunu belirtilen miktarda ayarlar. |
| [Offset](../../system.drawing/rectangle/offset/#offset)(int, int) | Bu dikdörtgenin konumunu belirtilen miktarda ayarlar. |
| override [ToString](../../system.drawing/rectangle/tostring/)() | Bu `Rectangle`'ın özniteliklerini insan tarafından okunabilir bir dizeye dönüştürür. |
| [operator ==](../../system.drawing/rectangle/op_equality/) | İki Rectangle yapısının aynı konuma ve boyuta sahip olup olmadığını test eder. |
| [operator !=](../../system.drawing/rectangle/op_inequality/) | İki Rectangle yapısının konum veya boyut açısından farklı olup olmadığını test eder. |

## Alanlar

| Ad | Açıklama |
| --- | --- |
| static readonly [Empty](../../system.drawing/rectangle/empty/) | Özellikleri başlatılmamış bir Rectangle yapısını temsil eder. |

### Ayrıca Bakınız

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


