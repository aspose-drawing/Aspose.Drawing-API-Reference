---
title: "Sınıf Font"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Aspose.Drawing.Font sınıfı. Yazı tipi yüzü, boyutu ve stil özellikleri dahil olmak üzere metin için belirli bir biçimi tanımlar. Bu sınıf kalıtılamaz."
type: docs
weight: 470
url: /tr/net/aspose.drawing/font/
---
## Font class

Metin için belirli bir format tanımlar; font tipi, boyutu ve stil özelliklerini içerir. Bu sınıf kalıtılamaz.

```csharp
public sealed class Font : IDisposable
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Font](font/#constructor)(Font, FontStyle) | Belirtilen mevcut Font ve FontStyle numaralandırmasını kullanan `Font` sınıfının yeni bir örneğini başlatır. |
| [Font](font/#constructor_1)(FontFamily, float) | `Font` sınıfının yeni bir örneğini başlatır. |
| [Font](font/#constructor_7)(string, float) | Belirtilen bir boyut kullanarak `Font` sınıfının yeni bir örneğini başlatır. |
| [Font](font/#constructor_2)(FontFamily, float, FontStyle) | Belirtilen bir boyut ve stil kullanarak `Font` sınıfının yeni bir örneğini başlatır. |
| [Font](font/#constructor_6)(FontFamily, float, GraphicsUnit) | Belirtilen bir boyut ve birim kullanarak `Font` sınıfının yeni bir örneğini başlatır. Stili Regular olarak ayarlar. |
| [Font](font/#constructor_8)(string, float, FontStyle) | Belirtilen bir boyut ve stil kullanarak `Font` sınıfının yeni bir örneğini başlatır. |
| [Font](font/#constructor_12)(string, float, GraphicsUnit) | Belirtilen bir boyut ve birim kullanarak `Font` sınıfının yeni bir örneğini başlatır. Stil Regular olarak ayarlanır. |
| [Font](font/#constructor_3)(FontFamily, float, FontStyle, GraphicsUnit) | Belirtilen bir boyut, stil ve birim kullanarak `Font` sınıfının yeni bir örneğini başlatır. |
| [Font](font/#constructor_9)(string, float, FontStyle, GraphicsUnit) | Belirtilen bir boyut, stil ve birim kullanarak `Font` sınıfının yeni bir örneğini başlatır. |
| [Font](font/#constructor_4)(FontFamily, float, FontStyle, GraphicsUnit, byte) | Belirtilen bir boyut, stil, birim ve karakter kümesi kullanarak `Font` sınıfının yeni bir örneğini başlatır. |
| [Font](font/#constructor_10)(string, float, FontStyle, GraphicsUnit, byte) | Belirtilen bir boyut, stil, birim ve karakter kümesi kullanarak `Font` sınıfının yeni bir örneğini başlatır. |
| [Font](font/#constructor_5)(FontFamily, float, FontStyle, GraphicsUnit, byte, bool) | Belirtilen bir boyut, stil, birim ve karakter kümesi kullanarak `Font` sınıfının yeni bir örneğini başlatır. |
| [Font](font/#constructor_11)(string, float, FontStyle, GraphicsUnit, byte, bool) | Belirtilen boyut, stil, birim ve karakter kümesini kullanarak `Font` sınıfının yeni bir örneğini başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Bold](../../aspose.drawing/font/bold/) { get; } | Bu Font'un kalın olup olmadığını gösteren bir değeri alır. |
| [FontFamily](../../aspose.drawing/font/fontfamily/) { get; } | Bu Font ile ilişkili FontFamily'yi alır. |
| [GdiCharSet](../../aspose.drawing/font/gdicharset/) { get; } | Bu Font'un kullandığı GDI karakter kümesini belirten bir bayt değerini alır. |
| [GdiVerticalFont](../../aspose.drawing/font/gdiverticalfont/) { get; } | Bu Font'un GDI dikey fontundan türetilip türetilmediğini gösteren bir değeri alır.. |
| [Height](../../aspose.drawing/font/height/) { get; } | Bu fontun satır aralığını alır. |
| [IsSystemFont](../../aspose.drawing/font/issystemfont/) { get; } | Fontun SystemFonts üyesi olup olmadığını gösteren bir değeri alır. |
| [Italic](../../aspose.drawing/font/italic/) { get; } | Bu Font'un italik olup olmadığını gösteren bir değeri alır. |
| [Name](../../aspose.drawing/font/name/) { get; } | Bu Font'un face name'ini alır. |
| [OriginalFontName](../../aspose.drawing/font/originalfontname/) { get; } | Başlangıçta belirtilen fontun adını alır. |
| [Size](../../aspose.drawing/font/size/) { get; } | Bu Font'un Unit özelliğiyle belirtilen birimlerde ölçülen em-boyutunu alır. |
| [SizeInPoints](../../aspose.drawing/font/sizeinpoints/) { get; } | Bu Font'un puan cinsinden em-boyutunu alır. |
| [Strikeout](../../aspose.drawing/font/strikeout/) { get; } | Bu Font'un font üzerinden yatay bir çizgi belirleyip belirlemediğini gösteren bir değeri alır. |
| [Style](../../aspose.drawing/font/style/) { get; } | Bu Font için stil bilgilerini alır. |
| [SystemFontName](../../aspose.drawing/font/systemfontname/) { get; } | IsSystemFont özelliği true döndürürse sistem fontunun adını alır. |
| [Underline](../../aspose.drawing/font/underline/) { get; } | Bu Font'un altı çizili olup olmadığını gösteren bir değeri alır. |
| [Unit](../../aspose.drawing/font/unit/) { get; } | Bu Font için ölçü birimini alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [Clone](../../aspose.drawing/font/clone/)() | Bu Font'un tam bir kopyasını oluşturur. |
| [Dispose](../../aspose.drawing/font/dispose/)() | Bu Font tarafından kullanılan tüm kaynakları serbest bırakır. |
| override [Equals](../../aspose.drawing/font/equals/)(object) | Belirtilen nesnenin bir Font olup olmadığını ve bu Font ile aynı FontFamily, GdiVerticalFont, GdiCharSet, Style, Size ve Unit özelliği değerlerine sahip olup olmadığını gösterir. |
| override [GetHashCode](../../aspose.drawing/font/gethashcode/)() | Bu Font için hash kodunu alır. |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight)() | Bu fontun piksel cinsinden satır aralığını döndürür. |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight_2)(float) | Belirtilen dikey çözünürlüğe sahip bir cihaza çizildiğinde bu Font'un piksel cinsinden yüksekliğini döndürür. |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight_1)(Graphics) | Belirtilen Graphics'in mevcut biriminde bu fontun satır aralığını döndürür. |
| override [ToString](../../aspose.drawing/font/tostring/)() | Bu Font'un insan tarafından okunabilir bir dize temsili döndürür. |

### Ayrıca Bakınız

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


