---
title: "Sınıf FontFamily"
second_title: "Aspose.Drawing .NET API Referansı"
description: "System.Drawing.FontFamily sınıfı. Benzer temel tasarıma ve belirli stil varyasyonlarına sahip bir grup tip yüzünü tanımlar. Bu sınıf kalıtılamaz."
type: docs
weight: 500
url: /tr/net/system.drawing/fontfamily/
---
## FontFamily class

Benzer temel tasarıma ve belirli stil varyasyonlarına sahip bir grup yazı tipini tanımlar. Bu sınıf kalıtılamaz.

```csharp
public sealed class FontFamily : IDisposable
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [FontFamily](fontfamily/#constructor)(string) | Belirtilen adla `FontFamily` sınıfının yeni bir örneğini başlatır. |
| [FontFamily](fontfamily/#constructor_1)(string, FontCollection) | `FontFamily` sınıfının yeni bir örneğini başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| static [GenericMonospace](../../system.drawing/fontfamily/genericmonospace/) { get; } | Genel bir tek aralıklı FontFamily alır. |
| static [GenericSansSerif](../../system.drawing/fontfamily/genericsansserif/) { get; } | Genel bir sans serif FontFamily nesnesi alır. |
| static [GenericSerif](../../system.drawing/fontfamily/genericserif/) { get; } | Genel bir serif FontFamily alır. |
| [Name](../../system.drawing/fontfamily/name/) { get; } | Bu FontFamily'nin adını alır. |
| static [Families](../../system.drawing/fontfamily/families/) { get; } | Geçerli grafik bağlamıyla ilişkili tüm FontFamily nesnelerini içeren bir dizi alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [Dispose](../../system.drawing/fontfamily/dispose/)() | Bu FontFamily tarafından kullanılan tüm kaynakları serbest bırakır. |
| override [Equals](../../system.drawing/fontfamily/equals/)(object) | Belirtilen nesnenin bir FontFamily olup olmadığını ve bu FontFamily ile aynı olup olmadığını gösterir. |
| [GetCellAscent](../../system.drawing/fontfamily/getcellascent/)(FontStyle) | Belirtilen stilin FontFamily'sinin tasarım birimlerindeki hücre yükselişini döndürür. |
| [GetCellDescent](../../system.drawing/fontfamily/getcelldescent/)(FontStyle) | Belirtilen stilin FontFamily'sinin tasarım birimlerindeki hücre alçalmasını döndürür. |
| [GetEmHeight](../../system.drawing/fontfamily/getemheight/)(FontStyle) | Belirtilen stil için EM karesinin, yazı tipi tasarım birimlerinde yüksekliğini alır. |
| override [GetHashCode](../../system.drawing/fontfamily/gethashcode/)() | Bu FontFamily için bir karma kodu alır. |
| [GetLineSpacing](../../system.drawing/fontfamily/getlinespacing/)(FontStyle) | Belirtilen stilin FontFamily'sinin tasarım birimlerindeki satır aralığını döndürür. Satır aralığı, iki ardışık metin satırının temel çizgileri arasındaki dikey mesafedir. |
| [GetName](../../system.drawing/fontfamily/getname/)(int) | Bu FontFamily'nin, belirtilen dildeki adını döndürür. |
| [IsStyleAvailable](../../system.drawing/fontfamily/isstyleavailable/)(FontStyle) | Belirtilen FontStyle numarasının mevcut olup olmadığını gösterir. |

### Ayrıca Bakınız

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


