---
title: "Sınıf Icon"
second_title: "Aspose.Drawing .NET API Referansı"
description: "System.Drawing.Icon sınıfı. Bir nesneyi temsil etmek için kullanılan küçük bir bitmap görüntüsü olan Windows simgesini temsil eder. Simge, boyutu sistem tarafından belirlense de şeffaf bitmapler gibi düşünülebilir."
type: docs
weight: 560
url: /tr/net/system.drawing/icon/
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
| [Icon](icon/#constructor_1)(Icon, Size) | `Icon` sınıfının yeni bir örneğini başlatır ve istenen boyuta uyan bir simge sürümünü bulmaya çalışır. |
| [Icon](icon/#constructor_4)(Stream, Size) | Belirtilen akıştan belirtilen boyutta `Icon` sınıfının yeni bir örneğini başlatır. |
| [Icon](icon/#constructor_7)(string, Size) | Belirtilen dosyadan belirtilen boyutta `Icon` sınıfının yeni bir örneğini başlatır. |
| [Icon](icon/#constructor_8)(Type, string) | Belirtilen derlemedeki bir kaynaktan `Icon` sınıfının yeni bir örneğini başlatır. |
| [Icon](icon/#constructor)(Icon, int, int) | `Icon` sınıfının yeni bir örneğini başlatır ve istenen boyuta uyan bir simge sürümünü bulmaya çalışır.. |
| [Icon](icon/#constructor_3)(Stream, int, int) | Belirtilen veri akışından ve belirtilen genişlik ve yükseklik ile `Icon` sınıfının yeni bir örneğini başlatır. |
| [Icon](icon/#constructor_6)(string, int, int) | Belirtilen dosyadan belirtilen genişlik ve yükseklik ile `Icon` sınıfının yeni bir örneğini başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Handle](../../system.drawing/icon/handle/) { get; } | Bu Icon için tutamağı alır. Bu, tutamağın bir kopyası değildir; serbest bırakmayın. |
| [Height](../../system.drawing/icon/height/) { get; } | Bu Icon'un yüksekliğini alır. |
| [Size](../../system.drawing/icon/size/) { get; } | Bu Icon'un boyutunu alır. |
| [Width](../../system.drawing/icon/width/) { get; } | Bu Icon'un genişliğini alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [ExtractAssociatedIcon](../../system.drawing/icon/extractassociatedicon/)(string) | Belirtilen dosyada bulunan bir görüntünün simge temsili döndürür. |
| static [FromHandle](../../system.drawing/icon/fromhandle/)(IntPtr) | Belirtilen Windows tutamacından bir simge (HICON) oluşturmak için GDI+ Icon oluşturur. |
| [Clone](../../system.drawing/icon/clone/)() | Icon'u klonlar, bir kopya görüntü oluşturur. |
| [Dispose](../../system.drawing/icon/dispose/)() | Yönetilmeyen kaynakların serbest bırakılması, bırakılması veya sıfırlanmasıyla ilgili uygulama tanımlı görevleri yürütür. |
| [Save](../../system.drawing/icon/save/)(Stream) | Bu Icon'u belirtilen çıktı Stream'ine kaydeder. |
| [ToBitmap](../../system.drawing/icon/tobitmap/)() | Bu Icon'u GDI+ Bitmap'e dönüştürür. |
| override [ToString](../../system.drawing/icon/tostring/)() | Icon'u tanımlayan insan tarafından okunabilir bir dize alır. |

### Ayrıca Bakınız

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


