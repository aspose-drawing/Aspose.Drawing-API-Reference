---
title: "Sınıf FontFamily"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Aspose.Drawing.FontFamily class. Benzer temel tasarıma ve belirli stil varyasyonlarına sahip bir grup yazı tipini tanımlar. Bu sınıf miras alınamaz"
type: docs
weight: 480
url: /tr/net/aspose.drawing/fontfamily/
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
| static [GenericMonospace](../../aspose.drawing/fontfamily/genericmonospace/) { get; } | Genel bir tek aralıklı FontFamily alır. |
| static [GenericSansSerif](../../aspose.drawing/fontfamily/genericsansserif/) { get; } | Genel bir sans serif FontFamily nesnesi alır. |
| static [GenericSerif](../../aspose.drawing/fontfamily/genericserif/) { get; } | Genel bir serif FontFamily alır. |
| [Name](../../aspose.drawing/fontfamily/name/) { get; } | Bu FontFamily'nin adını alır. |
| static [Families](../../aspose.drawing/fontfamily/families/) { get; } | Geçerli grafik bağlamıyla ilişkili tüm FontFamily nesnelerini içeren bir dizi alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [Dispose](../../aspose.drawing/fontfamily/dispose/)() | Bu FontFamily tarafından kullanılan tüm kaynakları serbest bırakır. |
| override [Equals](../../aspose.drawing/fontfamily/equals/)(object) | Belirtilen nesnenin bir FontFamily olup olmadığını ve bu FontFamily ile aynı olup olmadığını gösterir. |
| [GetCellAscent](../../aspose.drawing/fontfamily/getcellascent/)(FontStyle) | Belirtilen stilin FontFamily'sinin tasarım birimlerindeki hücre yükselişini döndürür. |
| [GetCellDescent](../../aspose.drawing/fontfamily/getcelldescent/)(FontStyle) | Belirtilen stilin FontFamily'sinin tasarım birimlerindeki hücre alçalmasını döndürür. |
| [GetEmHeight](../../aspose.drawing/fontfamily/getemheight/)(FontStyle) | Belirtilen stil için EM karesinin, yazı tipi tasarım birimlerinde yüksekliğini alır. |
| override [GetHashCode](../../aspose.drawing/fontfamily/gethashcode/)() | Bu FontFamily için bir karma kodu alır. |
| [GetLineSpacing](../../aspose.drawing/fontfamily/getlinespacing/)(FontStyle) | Belirtilen stilin FontFamily'sinin tasarım birimlerindeki satır aralığını döndürür. Satır aralığı, iki ardışık metin satırının temel çizgileri arasındaki dikey mesafedir. |
| [GetName](../../aspose.drawing/fontfamily/getname/)(int) | Bu FontFamily'nin, belirtilen dildeki adını döndürür. |
| [IsStyleAvailable](../../aspose.drawing/fontfamily/isstyleavailable/)(FontStyle) | Belirtilen FontStyle numarasının mevcut olup olmadığını gösterir. |

### Ayrıca Bakınız

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


