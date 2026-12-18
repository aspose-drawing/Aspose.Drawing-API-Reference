---
title: "Enum CopyPixelOperation"
second_title: "Aspose.Drawing .NET API Referansı"
description: "System.Drawing.CopyPixelOperation sayımı. Bir kopya piksel işleminde kaynak rengin hedef renk ile nasıl birleştirileceğini ve nihai bir renk elde edilmesini belirler."
type: docs
weight: 120
url: /tr/net/system.drawing/copypixeloperation/
---
## CopyPixelOperation enumeration

Kopya piksel işleminde kaynak rengin hedef renk ile nasıl birleştirileceğini ve nihai rengi oluşturacağını belirler.

```csharp
public enum CopyPixelOperation
```

### Değerler

| Ad | Değer | Açıklama |
| --- | --- | --- |
| NoMirrorBitmap | `-2147483648` | Bitmap yansıtılmamış. |
| Blackness | `66` | Hedef alan, fiziksel palet içinde indeks 0 ile ilişkili renk kullanılarak doldurulur. (Bu renk, varsayılan fiziksel palet için siyahtır.) |
| NotSourceErase | `1114278` | Kaynak ve hedef renkler, Boolean `OR` operatörü kullanılarak birleştirilir ve ardından ortaya çıkan renk ters çevrilir. |
| NotSourceCopy | `3342344` | Ters çevrilmiş kaynak alan hedefe kopyalanır. |
| SourceErase | `4457256` | Hedef alanın ters çevrilmiş renkleri, Boolean `AND` operatörü kullanılarak kaynak alanın renkleriyle birleştirilir. |
| DestinationInvert | `5570569` | Hedef alan ters çevrilir. |
| PatInvert | `5898313` | Hedef cihaz bağlamında şu anda seçili fırçanın renkleri, Boolean `XOR` operatörü kullanılarak hedefin renkleriyle birleştirilir. |
| SourceInvert | `6684742` | Kaynak ve hedef alanların renkleri, Boolean `XOR` operatörü kullanılarak birleştirilir. |
| SourceAnd | `8913094` | Kaynak ve hedef alanların renkleri, Boolean `AND` operatörü kullanılarak birleştirilir. |
| MergePaint | `12255782` | Ters çevrilmiş kaynak alanın renkleri, Boolean `OR` operatörü kullanılarak hedef alanın renkleriyle birleştirilir. |
| MergeCopy | `12583114` | Kaynak alanın renkleri, hedef cihaz bağlamında seçili fırçanın renkleriyle Boolean `AND` operatörü kullanılarak birleştirilir. |
| SourceCopy | `13369376` | Kaynak alan doğrudan hedef alana kopyalanır. |
| SourcePaint | `15597702` | Kaynak ve hedef alanların renkleri, Boolean `OR` operatörü kullanılarak birleştirilir. |
| PatCopy | `15728673` | Hedef cihaz bağlamında şu anda seçili fırça hedef bitmap'e kopyalanır. |
| PatPaint | `16452105` | Hedef cihaz bağlamında şu anda seçili fırçanın renkleri, Boolean `OR` operatörü kullanılarak ters çevrilmiş kaynak alanın renkleriyle birleştirilir. Bu işlemin sonucu, Boolean `OR` operatörü kullanılarak hedef alanın renkleriyle birleştirilir. |
| Whiteness | `16711778` | Hedef alan, fiziksel palet içinde indeks 1 ile ilişkili renk kullanılarak doldurulur. (Bu renk, varsayılan fiziksel palet için beyazdır.) |
| CaptureBlt | `1073741824` | Pencerenizin üzerine katmanlanan pencereler sonuç görüntüye dahil edilir. Varsayılan olarak, görüntü yalnızca pencerenizi içerir. Bunun genellikle yazdırma cihaz bağlamları için kullanılamayacağını unutmayın. |

### Ayrıca Bakınız

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


