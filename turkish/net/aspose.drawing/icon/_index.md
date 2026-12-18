---
title: "Sınıf Icon"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Aspose.Drawing.Icon sınıfı. Bir nesneyi temsil etmek için kullanılan küçük bir bitmap görüntüsü olan Windows simgesini temsil eder. Simge, sistem tarafından belirlenen boyuta sahip olmasına rağmen şeffaf bitmapler gibi düşünülebilir."
type: docs
weight: 540
url: /tr/net/aspose.drawing/icon/
---
## Icon class

Bir Windows simgesini temsil eder; bu, bir nesneyi temsil etmek için kullanılan küçük bir bitmap görüntüsüdür. Simgeler, boyutları sistem tarafından belirlense de, şeffaf bitmapler olarak düşünülebilir.

```csharp
public sealed class Icon : ICloneable, IDisposable, ISerializable
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Icon](icon/#constructor_2)(Stream) | Belirtilen veri akışından `Icon` sınıfının yeni bir örneğini başlatır. |
| [Icon](icon/#constructor_5)(string) | Belirtilen dosya adından `Icon` sınıfının yeni bir örneğini başlatır. |
| [Icon](icon/#constructor)(Icon, Size) | `Icon` sınıfının yeni bir örneğini başlatır ve istenen boyuta uyan bir simge sürümünü bulmaya çalışır. |
| [Icon](icon/#constructor_3)(Stream, Size) | Belirtilen akıştan belirtilen boyutta `Icon` sınıfının yeni bir örneğini başlatır. |
| [Icon](icon/#constructor_6)(string, Size) | Belirtilen dosyadan belirtilen boyutta `Icon` sınıfının yeni bir örneğini başlatır. |
| [Icon](icon/#constructor_8)(Type, string) | Belirtilen derlemedeki bir kaynaktan `Icon` sınıfının yeni bir örneğini başlatır. |
| [Icon](icon/#constructor_1)(Icon, int, int) | `Icon` sınıfının yeni bir örneğini başlatır ve istenen boyuta uyan bir simge sürümünü bulmaya çalışır.. |
| [Icon](icon/#constructor_4)(Stream, int, int) | Belirtilen veri akışından ve belirtilen genişlik ve yükseklik ile `Icon` sınıfının yeni bir örneğini başlatır. |
| [Icon](icon/#constructor_7)(string, int, int) | Belirtilen dosyadan belirtilen genişlik ve yükseklik ile `Icon` sınıfının yeni bir örneğini başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Handle](../../aspose.drawing/icon/handle/) { get; } | Bu Icon için tutamağı alır. Bu, tutamağın bir kopyası değildir; serbest bırakmayın. |
| [Height](../../aspose.drawing/icon/height/) { get; } | Bu Icon'un yüksekliğini alır. |
| [Size](../../aspose.drawing/icon/size/) { get; } | Bu Icon'un boyutunu alır. |
| [Width](../../aspose.drawing/icon/width/) { get; } | Bu Icon'un genişliğini alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [ExtractAssociatedIcon](../../aspose.drawing/icon/extractassociatedicon/)(string) | Belirtilen dosyada bulunan bir görüntünün simge temsili döndürür. |
| static [FromHandle](../../aspose.drawing/icon/fromhandle/)(IntPtr) | Belirtilen Windows tutamacından bir simge (HICON) oluşturmak için GDI+ Icon oluşturur. |
| [Clone](../../aspose.drawing/icon/clone/)() | Icon'u klonlar, bir kopya görüntü oluşturur. |
| [Dispose](../../aspose.drawing/icon/dispose/)() | Yönetilmeyen kaynakların serbest bırakılması, bırakılması veya sıfırlanmasıyla ilgili uygulama tanımlı görevleri yürütür. |
| [Save](../../aspose.drawing/icon/save/)(Stream) | Bu Icon'u belirtilen çıktı Stream'ine kaydeder. |
| [ToBitmap](../../aspose.drawing/icon/tobitmap/)() | Bu Icon'u GDI+ Bitmap'e dönüştürür. |
| override [ToString](../../aspose.drawing/icon/tostring/)() | Icon'u tanımlayan insan tarafından okunabilir bir dize alır. |

### Ayrıca Bakınız

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


