---
title: "Sınıf EncoderParameter"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Aspose.Drawing.Imaging.EncoderParameter class. Bir görüntü kodlayıcıya bir değer veya değerler dizisi geçirmek için kullanılır."
type: docs
weight: 670
url: /tr/net/aspose.drawing.imaging/encoderparameter/
---
## EncoderParameter class

Bir görüntü kodlayıcıya bir değer veya değerler dizisi geçirmek için kullanılır.

```csharp
public sealed class EncoderParameter : IDisposable
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [EncoderParameter](encoderparameter/#constructor)(Encoder, byte) | `EncoderParameter` sınıfının yeni bir örneğini belirtilen Encoder nesnesi ve bir adet işaretsiz 8-bit tam sayı ile başlatır. ValueType özelliğini ValueTypeByte olarak ayarlar ve NumberOfValues özelliğini 1 olarak belirler. |
| [EncoderParameter](encoderparameter/#constructor_2)(Encoder, byte[]) | `EncoderParameter` sınıfının yeni bir örneğini belirtilen Encoder nesnesi ve işaretsiz 8-bit tam sayılardan oluşan bir dizi ile başlatır. ValueType özelliğini ValueTypeByte olarak ayarlar ve NumberOfValues özelliğini dizideki eleman sayısına göre belirler. |
| [EncoderParameter](encoderparameter/#constructor_11)(Encoder, long) | `EncoderParameter` sınıfının yeni bir örneğini belirtilen Encoder nesnesi ve bir 64-bit tam sayı ile başlatır. ValueType özelliğini ValueTypeLong (32 bit) olarak ayarlar ve NumberOfValues özelliğini 1 olarak belirler. |
| [EncoderParameter](encoderparameter/#constructor_13)(Encoder, long[]) | `EncoderParameter` sınıfının yeni bir örneğini belirtilen Encoder nesnesi ve 64-bit tam sayılardan oluşan bir dizi ile başlatır. ValueType özelliğini ValueTypeLong (32-bit) olarak ayarlar ve NumberOfValues özelliğini dizideki eleman sayısına göre belirler. |
| [EncoderParameter](encoderparameter/#constructor_4)(Encoder, short) | `EncoderParameter` sınıfının yeni bir örneğini belirtilen Encoder nesnesi ve bir 16-bit tam sayı ile başlatır. ValueType özelliğini ValueTypeShort olarak ayarlar ve NumberOfValues özelliğini 1 olarak belirler. |
| [EncoderParameter](encoderparameter/#constructor_5)(Encoder, short[]) | `EncoderParameter` sınıfının yeni bir örneğini belirtilen Encoder nesnesi ve 16-bit tam sayılardan oluşan bir dizi ile başlatır. ValueType özelliğini ValueTypeShort olarak ayarlar ve NumberOfValues özelliğini dizideki eleman sayısına göre belirler. |
| [EncoderParameter](encoderparameter/#constructor_15)(Encoder, string) | `EncoderParameter` sınıfının yeni bir örneğini belirtilen Encoder nesnesi ve bir karakter dizesi ile başlatır. Dize, EncoderParameter nesnesine kaydedilmeden önce null ile sonlandırılmış bir ASCII dizesine dönüştürülür. ValueType özelliğini ValueTypeAscii olarak ayarlar ve NumberOfValues özelliğini NULL sonlandırıcı dahil ASCII dizesinin uzunluğu olarak belirler. |
| [EncoderParameter](encoderparameter/#constructor_1)(Encoder, byte, bool) | `EncoderParameter` sınıfının yeni bir örneğini belirtilen Encoder nesnesi ve bir 8-bit değer ile başlatır. ValueType özelliğini ValueTypeUndefined veya ValueTypeByte olarak ayarlar ve NumberOfValues özelliğini 1 olarak belirler. |
| [EncoderParameter](encoderparameter/#constructor_3)(Encoder, byte[], bool) | `EncoderParameter` sınıfının yeni bir örneğini belirtilen Encoder nesnesi ve bayt dizisi ile başlatır. ValueType özelliğini ValueTypeUndefined veya ValueTypeByte olarak ayarlar ve NumberOfValues özelliğini dizideki eleman sayısına göre belirler. |
| [EncoderParameter](encoderparameter/#constructor_6)(Encoder, int, int) | `EncoderParameter` sınıfının yeni bir örneğini belirtilen Encoder nesnesi ve bir çift 32-bit tam sayı ile başlatır. Bu çift tam sayı bir kesri temsil eder; ilk tam sayı pay, ikinci tam sayı payda olur. ValueType özelliğini ValueTypeRational olarak ayarlar ve NumberOfValues özelliğini 1 olarak belirler. |
| [EncoderParameter](encoderparameter/#constructor_9)(Encoder, int[], int[]) | Belirtilen Encoder nesnesi ve iki 32-bit tamsayı dizisiyle `EncoderParameter` sınıfının yeni bir örneğini başlatır. İki dizi bir kesir dizisini temsil eder. ValueType özelliğini ValueTypeRational olarak ayarlar ve NumberOfValues özelliğini *numerator* dizisindeki öğe sayısına, ki bu da *denominator* dizisindeki öğe sayısıyla aynı olmalıdır, olarak ayarlar. |
| [EncoderParameter](encoderparameter/#constructor_12)(Encoder, long, long) | Belirtilen Encoder nesnesi ve bir çift 64-bit tamsayıyla `EncoderParameter` sınıfının yeni bir örneğini başlatır. Bu çift tamsayı bir tamsayı aralığını temsil eder; ilk tamsayı aralıktaki en küçük sayı, ikinci tamsayı ise en büyük sayıdır. ValueType özelliğini ValueTypeLongRange olarak ayarlar ve NumberOfValues özelliğini 1 olarak ayarlar. |
| [EncoderParameter](encoderparameter/#constructor_14)(Encoder, long[], long[]) | Belirtilen Encoder nesnesi ve iki 64-bit tamsayı dizisiyle `EncoderParameter` sınıfının yeni bir örneğini başlatır. İki dizi bir tamsayı aralıkları dizisini temsil eder. ValueType özelliğini ValueTypeLongRange olarak ayarlar ve NumberOfValues özelliğini *rangebegin* dizisindeki öğe sayısına, ki bu da *rangeend* dizisindeki öğe sayısıyla aynı olmalıdır, olarak ayarlar. |
| [EncoderParameter](encoderparameter/#constructor_7)(Encoder, int, int, int) | Belirtilen Encoder nesnesi ve değer sayısını, değerlerin veri tipini ve EncoderParameter nesnesinde depolanan değerlere işaretçi belirten üç tamsayıyla `EncoderParameter` sınıfının yeni bir örneğini başlatır. |
| [EncoderParameter](encoderparameter/#constructor_8)(Encoder, int, int, int, int) | Belirtilen Encoder nesnesi ve dört 32-bit tamsayıyla `EncoderParameter` sınıfının yeni bir örneğini başlatır. Dört tamsayı bir kesir aralığını temsil eder. İlk iki tamsayı aralıktaki en küçük kesiri, kalan iki tamsayı ise en büyük kesiri temsil eder. ValueType özelliğini ValueTypeRationalRange olarak ayarlar ve NumberOfValues özelliğini 1 olarak ayarlar. |
| [EncoderParameter](encoderparameter/#constructor_10)(Encoder, int[], int[], int[], int[]) | Belirtilen Encoder nesnesi ve dört 32-bit tamsayı dizisiyle `EncoderParameter` sınıfının yeni bir örneğini başlatır. Dört dizi bir rasyonel aralıklar dizisini temsil eder. Rasyonel bir aralık, minimum kesir değerinden maksimum kesir değerine kadar olan tüm kesirlerin kümesidir. ValueType özelliğini ValueTypeRationalRange olarak ayarlar ve NumberOfValues özelliğini *numerator1* dizisindeki öğe sayısına, ki bu diğer üç dizideki öğe sayısıyla aynı olmalıdır, olarak ayarlar. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Encoder](../../aspose.drawing.imaging/encoderparameter/encoder/) { get; set; } | Bu EncoderParameter nesnesiyle ilişkili Encoder nesnesini alır veya ayarlar. Encoder nesnesi, bu EncoderParameter nesnesinde depolanan parametrenin kategorisini (örneğin Quality, ColorDepth veya Compression) belirten küresel benzersiz tanımlayıcıyı (GUID) kapsar. |
| [NumberOfValues](../../aspose.drawing.imaging/encoderparameter/numberofvalues/) { get; } | Bu EncoderParameter nesnesinde depolanan değer dizisindeki öğe sayısını alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [Dispose](../../aspose.drawing.imaging/encoderparameter/dispose/)() | Bu EncoderParameter nesnesi tarafından kullanılan tüm kaynakları serbest bırakır. |

### Ayrıca Bakınız

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


