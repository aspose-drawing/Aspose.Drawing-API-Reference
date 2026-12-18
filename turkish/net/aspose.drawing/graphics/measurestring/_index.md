---
title: "Graphics.MeasureString"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Graphics yöntemi. Belirtilen Font ile çizildiğinde belirtilen dizeyi ölçer."
type: docs
weight: 620
url: /tr/net/aspose.drawing/graphics/measurestring/
---
## MeasureString(string, Font) {#measurestring}

Belirtilen Yazı Tipi ile çizildiğinde belirtilen dizeyi ölçer.

```csharp
public SizeF MeasureString(string text, Font font)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metin | String | Ölçülecek dize. |
| yazı tipi | YazıTipi | Dizenin metin biçimini tanımlayan yazı tipi. |

### Dönüş Değeri

Bu yöntem, *text* parametresiyle belirtilen ve *font* parametresiyle çizilen dizenin, PageUnit özelliğiyle belirtilen birimlerdeki boyutunu temsil eden bir SizeF yapısı döndürür.

### Ayrıca Bakınız

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF) {#measurestring_2}

Belirtilen Yazı Tipi ile çizildiğinde belirtilen dizeyi ölçer.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metin | String | Ölçülecek dize. |
| yazı tipi | YazıTipi | Dizenin metin biçimini tanımlayan yazı tipi. |
| layoutArea | SizeF | Metin için maksimum yerleşim alanını belirten SizeF yapısı. |

### Dönüş Değeri

Bu yöntem, *text* parametresiyle belirtilen ve *font* parametresiyle çizilen dizenin, PageUnit özelliğiyle belirtilen birimlerdeki boyutunu temsil eden bir SizeF yapısı döndürür.

### Ayrıca Bakınız

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, int) {#measurestring_5}

Belirtilen Yazı Tipi ile çizildiğinde belirtilen dizeyi ölçer.

```csharp
public SizeF MeasureString(string text, Font font, int width)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metin | String | Ölçülecek dize. |
| yazı tipi | YazıTipi | Dizenin metin biçimini tanımlayan yazı tipi. |
| genişlik | Int32 | Dizgenin piksel cinsinden maksimum genişliği. |

### Dönüş Değeri

Bu yöntem, *text* parametresiyle belirtilen ve *font* parametresiyle çizilen dizenin, PageUnit özelliğiyle belirtilen birimlerdeki boyutunu temsil eden bir SizeF yapısı döndürür.

### Ayrıca Bakınız

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, PointF, StringFormat) {#measurestring_1}

Belirtilen Yazı Tipi ile çizildiğinde ve belirtilen StringFormat ile biçimlendirildiğinde belirtilen dizeyi ölçer.

```csharp
public SizeF MeasureString(string text, Font font, PointF origin, StringFormat stringFormat)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metin | String | Ölçülecek dize. |
| yazı tipi | YazıTipi | Font, dizgenin metin biçimini tanımlar. |
| orijin | PointF | Dizgenin sol üst köşesini temsil eden PointF yapısı. |
| stringFormat | StringFormat | Dize için satır aralığı gibi biçimlendirme bilgilerini temsil eden StringFormat. |

### Dönüş Değeri

Bu yöntem, *text* parametresiyle belirtilen ve *font* parametresi ile *stringFormat* parametresi kullanılarak çizilen dizgenin, PageUnit özelliğiyle belirtilen birimlerdeki boyutunu temsil eden bir SizeF yapısı döndürür.

### Ayrıca Bakınız

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* struct [PointF](../../pointf/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, int, StringFormat) {#measurestring_6}

Belirtilen Yazı Tipi ile çizildiğinde ve belirtilen StringFormat ile biçimlendirildiğinde belirtilen dizeyi ölçer.

```csharp
public SizeF MeasureString(string text, Font font, int width, StringFormat format)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metin | String | Ölçülecek dize. |
| yazı tipi | YazıTipi | Dizenin metin biçimini tanımlayan yazı tipi. |
| genişlik | Int32 | Dizgenin maksimum genişliği. |
| biçim | StringFormat | Dize için satır aralığı gibi biçimlendirme bilgilerini temsil eden StringFormat. |

### Dönüş Değeri

Bu yöntem, *text* parametresinde belirtilen ve *font* parametresi ile *format* parametresi kullanılarak çizilen dizgenin, PageUnit özelliğiyle belirtilen birimlerdeki boyutunu temsil eden bir SizeF yapısı döndürür.

### Ayrıca Bakınız

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF, StringFormat) {#measurestring_3}

Belirtilen Yazı Tipi ile çizildiğinde ve belirtilen StringFormat ile biçimlendirildiğinde belirtilen dizeyi ölçer.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea, StringFormat stringFormat)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metin | String | Ölçülecek dize. |
| yazı tipi | YazıTipi | Font, dizgenin metin biçimini tanımlar. |
| layoutArea | SizeF | Metin için maksimum yerleşim alanını belirten SizeF yapısı. |
| stringFormat | StringFormat | Dize için satır aralığı gibi biçimlendirme bilgilerini temsil eden StringFormat. |

### Dönüş Değeri

Bu yöntem, *text* parametresiyle belirtilen ve *font* parametresi ile *stringFormat* parametresi kullanılarak çizilen dizgenin, PageUnit özelliğiyle belirtilen birimlerdeki boyutunu temsil eden bir SizeF yapısı döndürür.

### Ayrıca Bakınız

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF, StringFormat, out int, out int) {#measurestring_4}

Belirtilen Yazı Tipi ile çizildiğinde ve belirtilen StringFormat ile biçimlendirildiğinde belirtilen dizeyi ölçer.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea, StringFormat stringFormat, 
    out int charactersFitted, out int linesFilled)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metin | String | Ölçülecek dize. |
| yazı tipi | YazıTipi | Font, dizgenin metin biçimini tanımlar. |
| layoutArea | SizeF | Metin için maksimum yerleşim alanını belirten SizeF yapısı. |
| stringFormat | StringFormat | Dize için satır aralığı gibi biçimlendirme bilgilerini temsil eden StringFormat. |
| charactersFitted | Int32& | Dizgedeki karakter sayısı. |
| linesFilled | Int32& | Dizgedeki metin satır sayısı. |

### Dönüş Değeri

Bu yöntem, *text* parametresiyle belirtilen ve *font* parametresi ile *stringFormat* parametresi kullanılarak çizilen dizgenin, PageUnit özelliğiyle belirtilen birimlerdeki boyutunu temsil eden bir SizeF yapısı döndürür.

### Ayrıca Bakınız

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


