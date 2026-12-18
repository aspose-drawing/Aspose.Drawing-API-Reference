---
title: "Sınıf Region"
second_title: "Aspose.Drawing .NET API Referansı"
description: "System.Drawing.Region sınıfı. Dikdörtgenler ve yollarla oluşan bir grafik şeklinin içini tanımlar. Bu sınıf kalıtılamaz."
type: docs
weight: 1020
url: /tr/net/system.drawing/region/
---
## Region class

Dikdörtgenler ve yollarla oluşturulmuş bir grafik şeklinin iç kısmını tanımlar. Bu sınıf kalıtılamaz.

```csharp
public sealed class Region : IDisposable
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Region](region/#constructor)() | `Region` sınıfının yeni bir örneğini başlatır. |
| [Region](region/#constructor_1)(GraphicsPath) | Belirtilen GraphicsPath ile `Region` sınıfının yeni bir örneğini başlatır. |
| [Region](region/#constructor_3)(Rectangle) | Belirtilen Rectangle yapısından `Region` sınıfının yeni bir örneğini başlatır. |
| [Region](region/#constructor_4)(RectangleF) | Belirtilen RectangleF yapısından `Region` sınıfının yeni bir örneğini başlatır. |
| [Region](region/#constructor_2)(RegionData) | Belirtilen veriden `Region` sınıfının yeni bir örneğini başlatır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [Clone](../../system.drawing/region/clone/)() | Bu Region'ın tam bir kopyasını oluşturur. |
| [Complement](../../system.drawing/region/complement/#complement)(GraphicsPath) | Bu Region'ı, bu Region ile kesişmeyen belirtilen GraphicsPath'in bölümünü içerecek şekilde günceller. |
| [Complement](../../system.drawing/region/complement/#complement_1)(Rectangle) | Bu Region'ı, bu Region ile kesişmeyen belirtilen Rectangle yapısının bölümünü içerecek şekilde günceller. |
| [Complement](../../system.drawing/region/complement/#complement_2)(RectangleF) | Bu Region'ı, bu Region ile kesişmeyen belirtilen RectangleF yapısının bölümünü içerecek şekilde günceller. |
| [Complement](../../system.drawing/region/complement/#complement_3)(Region) | Bu Region'ı, bu Region ile kesişmeyen belirtilen Region'ın bölümünü içerecek şekilde günceller. |
| [Dispose](../../system.drawing/region/dispose/)() | Bu Region tarafından kullanılan tüm kaynakları serbest bırakır. |
| [Equals](../../system.drawing/region/equals/#equals)(Region, Graphics) | Belirtilen Region'ın, belirtilen çizim yüzeyinde bu Region ile aynı olup olmadığını test eder. |
| [Exclude](../../system.drawing/region/exclude/#exclude)(GraphicsPath) | Bu Region'ı, belirtilen GraphicsPath ile kesişmeyen yalnızca iç kısmının bölümünü içerecek şekilde günceller. |
| [Exclude](../../system.drawing/region/exclude/#exclude_1)(Rectangle) | Bu Region'ı, belirtilen Rectangle yapısı ile kesişmeyen yalnızca iç kısmının bölümünü içerecek şekilde günceller. |
| [Exclude](../../system.drawing/region/exclude/#exclude_2)(RectangleF) | Bu Region'ı, belirtilen RectangleF yapısı ile kesişmeyen yalnızca iç kısmının bölümünü içerecek şekilde günceller. |
| [Exclude](../../system.drawing/region/exclude/#exclude_3)(Region) | Bu Region'ı, belirtilen Region ile kesişmeyen yalnızca iç kısmının bölümünü içerecek şekilde günceller. |
| [GetBounds](../../system.drawing/region/getbounds/)(Graphics) | Bir Graphics nesnesinin çizim yüzeyinde bu Region'ı sınırlayan bir dikdörtgeni temsil eden RectangleF yapısını alır. |
| [GetRegionData](../../system.drawing/region/getregiondata/)() | Bu Region'ı tanımlayan bilgileri temsil eden bir RegionData döndürür. |
| [GetRegionScans](../../system.drawing/region/getregionscans/)(Matrix) | Belirtilen matris dönüşümü uygulandıktan sonra bu Region'ı yaklaşık olarak temsil eden RectangleF yapılarının bir dizisini döndürür. |
| [Intersect](../../system.drawing/region/intersect/#intersect)(GraphicsPath) | Bu Region'ı, belirtilen GraphicsPath ile kesişimi olacak şekilde günceller. |
| [Intersect](../../system.drawing/region/intersect/#intersect_1)(Rectangle) | Bu Region'ı, belirtilen Rectangle yapısı ile kesişimi olacak şekilde günceller. |
| [Intersect](../../system.drawing/region/intersect/#intersect_2)(RectangleF) | Bu Region'ı, belirtilen RectangleF yapısı ile kesişimi olacak şekilde günceller. |
| [Intersect](../../system.drawing/region/intersect/#intersect_3)(Region) | Bu Region'ı, belirtilen Region ile kesişimi olacak şekilde günceller. |
| [IsEmpty](../../system.drawing/region/isempty/)(Graphics) | Bu Region'ın, belirtilen çizim yüzeyinde boş bir iç kısmı olup olmadığını test eder. |
| [IsInfinite](../../system.drawing/region/isinfinite/)(Graphics) | Bu Region'ın, belirtilen çizim yüzeyinde sonsuz bir iç kısmı olup olmadığını test eder. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_7)(Point) | Belirtilen Point yapısının bu Region içinde olup olmadığını test eder. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_9)(PointF) | Belirtilen PointF yapısının bu Region içinde bulunup bulunmadığını test eder. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_11)(Rectangle) | Belirtilen Rectangle yapısının herhangi bir bölümünün bu Region içinde bulunup bulunmadığını test eder. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_13)(RectangleF) | Belirtilen RectangleF yapısının herhangi bir bölümünün bu Region içinde bulunup bulunmadığını test eder. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_3)(float, float) | Belirtilen noktanın bu Region içinde bulunup bulunmadığını test eder. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_8)(Point, Graphics) | Belirtilen Graphics kullanılarak çizildiğinde, belirtilen Point yapısının bu Region içinde bulunup bulunmadığını test eder. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_10)(PointF, Graphics) | Belirtilen Graphics kullanılarak çizildiğinde, belirtilen PointF yapısının bu Region içinde bulunup bulunmadığını test eder. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_12)(Rectangle, Graphics) | Belirtilen Graphics kullanılarak çizildiğinde, belirtilen Rectangle yapısının herhangi bir bölümünün bu Region içinde bulunup bulunmadığını test eder. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_14)(RectangleF, Graphics) | Belirtilen Graphics kullanılarak çizildiğinde, belirtilen RectangleF yapısının herhangi bir bölümünün bu Region içinde bulunup bulunmadığını test eder. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_6)(float, float, Graphics) | Belirtilen Graphics kullanılarak çizildiğinde, belirtilen noktanın bu Region içinde bulunup bulunmadığını test eder. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_2)(int, int, Graphics) | Belirtilen Graphics nesnesi kullanılarak çizildiğinde, belirtilen noktanın bu Region nesnesi içinde bulunup bulunmadığını test eder. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_4)(float, float, float, float) | Belirtilen dikdörtgenin herhangi bir bölümünün bu Region içinde bulunup bulunmadığını test eder. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible)(int, int, int, int) | Belirtilen dikdörtgenin herhangi bir bölümünün bu Region içinde bulunup bulunmadığını test eder. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_5)(float, float, float, float, Graphics) | Belirtilen Graphics kullanılarak çizildiğinde, belirtilen dikdörtgenin herhangi bir bölümünün bu Region içinde bulunup bulunmadığını test eder. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_1)(int, int, int, int, Graphics) | Belirtilen Graphics kullanılarak çizildiğinde, belirtilen dikdörtgenin herhangi bir bölümünün bu Region içinde bulunup bulunmadığını test eder. |
| [MakeEmpty](../../system.drawing/region/makeempty/)() | Bu Region'ı boş bir iç bölgeye başlatır. |
| [MakeInfinite](../../system.drawing/region/makeinfinite/)() | Bu Region nesnesini sonsuz bir iç bölgeye başlatır. |
| [Transform](../../system.drawing/region/transform/)(Matrix) | Bu Region'ı belirtilen Matrix ile dönüştürür. |
| [Translate](../../system.drawing/region/translate/#translate_1)(float, float) | Bu Region'ın koordinatlarını belirtilen miktarda kaydırır. |
| [Translate](../../system.drawing/region/translate/#translate)(int, int) | Bu Region'ın koordinatlarını belirtilen miktarda kaydırır. |
| [Union](../../system.drawing/region/union/#union)(GraphicsPath) | Bu Region'ı kendisi ile belirtilen GraphicsPath'in birleşimine günceller. |
| [Union](../../system.drawing/region/union/#union_1)(Rectangle) | Bu Region'ı kendisi ile belirtilen Rectangle yapısının birleşimine günceller. |
| [Union](../../system.drawing/region/union/#union_2)(RectangleF) | Bu Region'ı kendisi ile belirtilen RectangleF yapısının birleşimine günceller. |
| [Union](../../system.drawing/region/union/#union_3)(Region) | Bu Region'ı kendisi ile belirtilen Region'un birleşimine günceller. |
| [Xor](../../system.drawing/region/xor/#xor)(GraphicsPath) | Bu Region'ı kendisi ile belirtilen GraphicsPath'in kesişimini çıkararak birleşime günceller. |
| [Xor](../../system.drawing/region/xor/#xor_1)(Rectangle) | Bu Region'ı kendisi ile belirtilen Rectangle yapısının kesişimini çıkararak birleşime günceller. |
| [Xor](../../system.drawing/region/xor/#xor_2)(RectangleF) | Bu Region'ı kendisi ile belirtilen RectangleF yapısının kesişimini çıkararak birleşime günceller. |
| [Xor](../../system.drawing/region/xor/#xor_3)(Region) | Bu Region'ı kendisi ile belirtilen Region'un kesişimini çıkararak birleşime günceller. |

### Ayrıca Bakınız

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


