---
title: "Yapı RectangleF"
second_title: "Aspose.Drawing .NET API Referansı"
description: "System.Drawing.RectangleF yapısı. Bir dikdörtgenin konumunu ve boyutunu temsil eden dört kayan nokta sayısını depolar. Daha gelişmiş bölge işlevleri için bir Region nesnesi kullanın"
type: docs
weight: 1010
url: /tr/net/system.drawing/rectanglef/
---
## RectangleF structure

Bir dikdörtgenin konumunu ve boyutunu temsil eden dört kayan nokta sayısını depolar. Daha gelişmiş bölge işlevleri için bir Region nesnesi kullanın.

```csharp
public struct RectangleF : IEquatable<RectangleF>
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [RectangleF](rectanglef/#constructor_1)(PointF, SizeF) | Belirtilen konum ve boyutla RectangleF yapısının yeni bir örneğini başlatır. |
| [RectangleF](rectanglef/#constructor)(float, float, float, float) | Belirtilen konum ve boyutla RectangleF yapısının yeni bir örneğini başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Bottom](../../system.drawing/rectanglef/bottom/) { get; } | Bu RectangleF yapısının Y ve Height toplamı olan y koordinatını alır. |
| [Height](../../system.drawing/rectanglef/height/) { get; set; } | Bu RectangleF yapısının yüksekliğini alır veya ayarlar. |
| [IsEmpty](../../system.drawing/rectanglef/isempty/) { get; } | Bu RectangleF'nin Width veya Height özelliğinin sıfır olup olmadığını gösteren bir değer alır. |
| [Left](../../system.drawing/rectanglef/left/) { get; } | Bu RectangleF yapısının sol kenarının x koordinatını alır. |
| [Location](../../system.drawing/rectanglef/location/) { get; set; } | Bu RectangleF yapısının sol üst köşesinin koordinatlarını alır veya ayarlar. |
| [Right](../../system.drawing/rectanglef/right/) { get; } | Bu RectangleF yapısının X ve Width toplamı olan x koordinatını alır. |
| [Size](../../system.drawing/rectanglef/size/) { get; set; } | Bu RectangleF'nin boyutunu alır veya ayarlar. |
| [Top](../../system.drawing/rectanglef/top/) { get; } | Bu RectangleF yapısının üst kenarının y koordinatını alır. |
| [Width](../../system.drawing/rectanglef/width/) { get; set; } | Bu RectangleF yapısının genişliğini alır veya ayarlar. |
| [X](../../system.drawing/rectanglef/x/) { get; set; } | Bu RectangleF yapısının sol üst köşesinin x koordinatını alır veya ayarlar. |
| [Y](../../system.drawing/rectanglef/y/) { get; set; } | Bu RectangleF yapısının sol üst köşesinin x koordinatını alır veya ayarlar. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [FromLTRB](../../system.drawing/rectanglef/fromltrb/)(float, float, float, float) | Belirtilen konumlardaki sol üst ve sağ alt köşelerle bir RectangleF yapısı oluşturur. |
| static [Inflate](../../system.drawing/rectanglef/inflate/)(RectangleF, float, float) | Belirtilen RectangleF yapısının şişirilmiş bir kopyasını oluşturur ve döndürür. Kopya belirtilen miktarda şişirilir. Orijinal dikdörtgen değişmeden kalır. |
| static [Intersect](../../system.drawing/rectanglef/intersect/)(RectangleF, RectangleF) | İki dikdörtgenin kesişimini temsil eden bir RectangleF yapısı döndürür. Eğer kesişim yoksa, boş bir RectangleF döndürülür. |
| static [Union](../../system.drawing/rectanglef/union/)(RectangleF, RectangleF) | Birleşim oluşturan iki dikdörtgeni de içerebilecek en küçük üçüncü dikdörtgeni oluşturur. |
| [Contains](../../system.drawing/rectanglef/contains/#contains_1)(PointF) | Belirtilen noktanın bu RectangleF yapısı içinde bulunup bulunmadığını belirler. |
| [Contains](../../system.drawing/rectanglef/contains/#contains_2)(RectangleF) | Bu RectangleF yapısı içinde *rect* tarafından temsil edilen dikdörtgen bölgenin tamamen bulunup bulunmadığını belirler. |
| [Contains](../../system.drawing/rectanglef/contains/#contains)(float, float) | Belirtilen noktanın bu RectangleF yapısı içinde bulunup bulunmadığını belirler. |
| override [Equals](../../system.drawing/rectanglef/equals/#equals_1)(object) | Belirtilen Object'in bu örnekle eşit olup olmadığını belirler. |
| [Equals](../../system.drawing/rectanglef/equals/#equals)(RectangleF) | Diğer `RectangleF` yapısının bu `RectangleF` yapısıyla aynı konuma ve boyuta sahip olup olmadığını test eder. |
| override [GetHashCode](../../system.drawing/rectanglef/gethashcode/)() | Bu örnek için bir hash kodu döndürür. |
| [Inflate](../../system.drawing/rectanglef/inflate/#inflate_1)(SizeF) | Bu RectangleF'yi belirtilen miktarda genişletir. |
| [Inflate](../../system.drawing/rectanglef/inflate/#inflate)(float, float) | Bu RectangleF yapısını belirtilen miktarda genişletir. |
| [Intersect](../../system.drawing/rectanglef/intersect/)(RectangleF) | Bu RectangleF yapısını, kendisi ile belirtilen RectangleF yapısının kesişimiyle değiştirir. |
| [IntersectsWith](../../system.drawing/rectanglef/intersectswith/)(RectangleF) | Bu dikdörtgenin *rect* ile kesişip kesişmediğini belirler. |
| [Offset](../../system.drawing/rectanglef/offset/#offset_1)(PointF) | Bu dikdörtgenin konumunu belirtilen miktarda ayarlar. |
| [Offset](../../system.drawing/rectanglef/offset/#offset)(float, float) | Bu dikdörtgenin konumunu belirtilen miktarda ayarlar. |
| override [ToString](../../system.drawing/rectanglef/tostring/)() | Bu [`Rectangle`](../rectangle/) özniteliklerini insan tarafından okunabilir bir dizeye dönüştürür. |
| [operator ==](../../system.drawing/rectanglef/op_equality/) | İki RectangleF yapısının aynı konuma ve boyuta sahip olup olmadığını test eder. |
| [implicit operator](../../system.drawing/rectanglef/op_implicit/) | Belirtilen Rectangle yapısını RectangleF yapısına dönüştürür. |
| [operator !=](../../system.drawing/rectanglef/op_inequality/) | İki RectangleF yapısının konum veya boyut açısından farklı olup olmadığını test eder. |

## Alanlar

| Ad | Açıklama |
| --- | --- |
| static readonly [Empty](../../system.drawing/rectanglef/empty/) | Üyeleri başlatılmamış RectangleF sınıfının bir örneğini temsil eder. |

### Ayrıca Bakınız

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


