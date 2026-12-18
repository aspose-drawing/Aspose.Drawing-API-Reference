---
title: "Sınıf CustomLineCap"
second_title: "Aspose.Drawing .NET API Referansı"
description: "System.Drawing.Drawing2D.CustomLineCap sınıfı. Özel bir kullanıcı tanımlı çizgi ucunu kapsüller"
type: docs
weight: 200
url: /tr/net/system.drawing.drawing2d/customlinecap/
---
## CustomLineCap class

Özel kullanıcı tanımlı bir çizgi ucunu kapsüller.

```csharp
public class CustomLineCap : ICloneable, IDisposable
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [CustomLineCap](customlinecap/#constructor)(GraphicsPath, GraphicsPath) | Belirtilen dış hat ve dolgu ile `CustomLineCap` sınıfının yeni bir örneğini başlatır. |
| [CustomLineCap](customlinecap/#constructor_1)(GraphicsPath, GraphicsPath, LineCap) | Belirtilen mevcut LineCap sayımından, belirtilen dış hat ve dolgu ile `CustomLineCap` sınıfının yeni bir örneğini başlatır. |
| [CustomLineCap](customlinecap/#constructor_2)(GraphicsPath, GraphicsPath, LineCap, float) | Belirtilen mevcut LineCap sayımından, belirtilen dış hat, dolgu ve iç boşluk ile `CustomLineCap` sınıfının yeni bir örneğini başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [BaseCap](../../system.drawing.drawing2d/customlinecap/basecap/) { get; set; } | Bu CustomLineCap'in dayandığı LineCap sayımını alır veya ayarlar. |
| [BaseInset](../../system.drawing.drawing2d/customlinecap/baseinset/) { get; set; } | Kap ile çizgi arasındaki mesafeyi alır veya ayarlar. |
| [StrokeJoin](../../system.drawing.drawing2d/customlinecap/strokejoin/) { get; set; } | Bu CustomLineCap nesnesini oluşturan çizgilerin nasıl birleştirileceğini belirleyen LineJoin sayımını alır veya ayarlar. |
| [WidthScale](../../system.drawing.drawing2d/customlinecap/widthscale/) { get; set; } | Pen nesnesinin genişliğine göre bu CustomLineCap Sınıfı nesnesinin ölçekleneceği miktarı alır veya ayarlar. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [Clone](../../system.drawing.drawing2d/customlinecap/clone/)() | Bu CustomLineCap'in tam bir kopyasını oluşturur. |
| [Dispose](../../system.drawing.drawing2d/customlinecap/dispose/)() | Bu CustomLineCap nesnesi tarafından kullanılan tüm kaynakları serbest bırakır. |
| [GetStrokeCaps](../../system.drawing.drawing2d/customlinecap/getstrokecaps/)(out LineCap, out LineCap) | Bu özel kapağı oluşturan çizgileri başlatmak ve bitirmek için kullanılan kapları alır. |
| [SetStrokeCaps](../../system.drawing.drawing2d/customlinecap/setstrokecaps/)(LineCap, LineCap) | Bu özel kapağı oluşturan çizgileri başlatmak ve bitirmek için kullanılan kapları ayarlar. |

### Ayrıca Bakınız

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


