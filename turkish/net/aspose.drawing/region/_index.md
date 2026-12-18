---
title: "Sınıf Region"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Aspose.Drawing.Region class. Dikdörtgenler ve yollarla oluşturulmuş bir grafik şeklinin içini tanımlar. Bu sınıf miras alınamaz"
type: docs
weight: 1020
url: /tr/net/aspose.drawing/region/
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
| [Clone](../../aspose.drawing/region/clone/)() | Bu Region'ın tam bir kopyasını oluşturur. |
| [Complement](../../aspose.drawing/region/complement/#complement)(GraphicsPath) | Bu Region'ı, bu Region ile kesişmeyen belirtilen GraphicsPath'in bölümünü içerecek şekilde günceller. |
| [Complement](../../aspose.drawing/region/complement/#complement_1)(Rectangle) | Bu Region'ı, bu Region ile kesişmeyen belirtilen Rectangle yapısının bölümünü içerecek şekilde günceller. |
| [Complement](../../aspose.drawing/region/complement/#complement_2)(RectangleF) | Bu Region'ı, bu Region ile kesişmeyen belirtilen RectangleF yapısının bölümünü içerecek şekilde günceller. |
| [Complement](../../aspose.drawing/region/complement/#complement_3)(Region) | Bu Region'ı, bu Region ile kesişmeyen belirtilen Region'ın bölümünü içerecek şekilde günceller. |
| [Dispose](../../aspose.drawing/region/dispose/)() | Bu Region tarafından kullanılan tüm kaynakları serbest bırakır. |
| [Equals](../../aspose.drawing/region/equals/#equals)(Region, Graphics) | Belirtilen Region'ın, belirtilen çizim yüzeyinde bu Region ile aynı olup olmadığını test eder. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude)(GraphicsPath) | Bu Region'ı, belirtilen GraphicsPath ile kesişmeyen yalnızca iç kısmının bölümünü içerecek şekilde günceller. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_1)(Rectangle) | Bu Region'ı, belirtilen Rectangle yapısı ile kesişmeyen yalnızca iç kısmının bölümünü içerecek şekilde günceller. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_2)(RectangleF) | Bu Region'ı, belirtilen RectangleF yapısı ile kesişmeyen yalnızca iç kısmının bölümünü içerecek şekilde günceller. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_3)(Region) | Bu Region'ı, belirtilen Region ile kesişmeyen yalnızca iç kısmının bölümünü içerecek şekilde günceller. |
| [GetBounds](../../aspose.drawing/region/getbounds/)(Graphics) | Bir Graphics nesnesinin çizim yüzeyinde bu Region'ı sınırlayan bir dikdörtgeni temsil eden RectangleF yapısını alır. |
| [GetRegionData](../../aspose.drawing/region/getregiondata/)() | Bu Region'ı tanımlayan bilgileri temsil eden bir RegionData döndürür. |
| [GetRegionScans](../../aspose.drawing/region/getregionscans/)(Matrix) | Belirtilen matris dönüşümü uygulandıktan sonra bu Region'ı yaklaşık olarak temsil eden RectangleF yapılarının bir dizisini döndürür. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect)(GraphicsPath) | Bu Region'ı, belirtilen GraphicsPath ile kesişimi olacak şekilde günceller. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_1)(Rectangle) | Bu Region'ı, belirtilen Rectangle yapısı ile kesişimi olacak şekilde günceller. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_2)(RectangleF) | Bu Region'ı, belirtilen RectangleF yapısı ile kesişimi olacak şekilde günceller. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_3)(Region) | Bu Region'ı, belirtilen Region ile kesişimi olacak şekilde günceller. |
| [IsEmpty](../../aspose.drawing/region/isempty/)(Graphics) | Bu Region'ın, belirtilen çizim yüzeyinde boş bir iç kısmı olup olmadığını test eder. |
| [IsInfinite](../../aspose.drawing/region/isinfinite/)(Graphics) | Bu Region'ın, belirtilen çizim yüzeyinde sonsuz bir iç kısmı olup olmadığını test eder. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible)(Point) | Belirtilen Point yapısının bu Region içinde olup olmadığını test eder. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_2)(PointF) | Belirtilen PointF yapısının bu Region içinde bulunup bulunmadığını test eder. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_4)(Rectangle) | Belirtilen Rectangle yapısının herhangi bir bölümünün bu Region içinde bulunup bulunmadığını test eder. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_6)(RectangleF) | Belirtilen RectangleF yapısının herhangi bir bölümünün bu Region içinde bulunup bulunmadığını test eder. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_11)(float, float) | Belirtilen noktanın bu Region içinde bulunup bulunmadığını test eder. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_1)(Point, Graphics) | Belirtilen Graphics kullanılarak çizildiğinde, belirtilen Point yapısının bu Region içinde bulunup bulunmadığını test eder. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_3)(PointF, Graphics) | Belirtilen Graphics kullanılarak çizildiğinde, belirtilen PointF yapısının bu Region içinde bulunup bulunmadığını test eder. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_5)(Rectangle, Graphics) | Belirtilen Graphics kullanılarak çizildiğinde, belirtilen Rectangle yapısının herhangi bir bölümünün bu Region içinde bulunup bulunmadığını test eder. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_7)(RectangleF, Graphics) | Belirtilen Graphics kullanılarak çizildiğinde, belirtilen RectangleF yapısının herhangi bir bölümünün bu Region içinde bulunup bulunmadığını test eder. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_12)(float, float, Graphics) | Belirtilen Graphics kullanılarak çizildiğinde, belirtilen noktanın bu Region içinde bulunup bulunmadığını test eder. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_8)(int, int, Graphics) | Belirtilen Graphics nesnesi kullanılarak çizildiğinde, belirtilen noktanın bu Region nesnesi içinde bulunup bulunmadığını test eder. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_13)(float, float, float, float) | Belirtilen dikdörtgenin herhangi bir bölümünün bu Region içinde bulunup bulunmadığını test eder. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_9)(int, int, int, int) | Belirtilen dikdörtgenin herhangi bir bölümünün bu Region içinde bulunup bulunmadığını test eder. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_14)(float, float, float, float, Graphics) | Belirtilen Graphics kullanılarak çizildiğinde, belirtilen dikdörtgenin herhangi bir bölümünün bu Region içinde bulunup bulunmadığını test eder. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_10)(int, int, int, int, Graphics) | Belirtilen Graphics kullanılarak çizildiğinde, belirtilen dikdörtgenin herhangi bir bölümünün bu Region içinde bulunup bulunmadığını test eder. |
| [MakeEmpty](../../aspose.drawing/region/makeempty/)() | Bu Region'ı boş bir iç bölgeye başlatır. |
| [MakeInfinite](../../aspose.drawing/region/makeinfinite/)() | Bu Region nesnesini sonsuz bir iç bölgeye başlatır. |
| [Transform](../../aspose.drawing/region/transform/)(Matrix) | Bu Region'ı belirtilen Matrix ile dönüştürür. |
| [Translate](../../aspose.drawing/region/translate/#translate_1)(float, float) | Bu Region'ın koordinatlarını belirtilen miktarda kaydırır. |
| [Translate](../../aspose.drawing/region/translate/#translate)(int, int) | Bu Region'ın koordinatlarını belirtilen miktarda kaydırır. |
| [Union](../../aspose.drawing/region/union/#union)(GraphicsPath) | Bu Region'ı kendisi ile belirtilen GraphicsPath'in birleşimine günceller. |
| [Union](../../aspose.drawing/region/union/#union_1)(Rectangle) | Bu Region'ı kendisi ile belirtilen Rectangle yapısının birleşimine günceller. |
| [Union](../../aspose.drawing/region/union/#union_2)(RectangleF) | Bu Region'ı kendisi ile belirtilen RectangleF yapısının birleşimine günceller. |
| [Union](../../aspose.drawing/region/union/#union_3)(Region) | Bu Region'ı kendisi ile belirtilen Region'un birleşimine günceller. |
| [Xor](../../aspose.drawing/region/xor/#xor)(GraphicsPath) | Bu Region'ı kendisi ile belirtilen GraphicsPath'in kesişimini çıkararak birleşime günceller. |
| [Xor](../../aspose.drawing/region/xor/#xor_1)(Rectangle) | Bu Region'ı kendisi ile belirtilen Rectangle yapısının kesişimini çıkararak birleşime günceller. |
| [Xor](../../aspose.drawing/region/xor/#xor_2)(RectangleF) | Bu Region'ı kendisi ile belirtilen RectangleF yapısının kesişimini çıkararak birleşime günceller. |
| [Xor](../../aspose.drawing/region/xor/#xor_3)(Region) | Bu Region'ı kendisi ile belirtilen Region'un kesişimini çıkararak birleşime günceller. |

### Ayrıca Bakınız

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


