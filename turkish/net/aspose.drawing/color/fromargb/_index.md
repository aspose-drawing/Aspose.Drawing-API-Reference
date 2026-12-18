---
title: "Color.FromArgb"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Color yöntemi. 32 bit ARGB değerinden bir Color yapısı oluşturur"
type: docs
weight: 1430
url: /tr/net/aspose.drawing/color/fromargb/
---
## FromArgb(int) {#fromargb}

32 bitlik bir ARGB değerinden bir Color yapısı oluşturur.

```csharp
public static Color FromArgb(int argb)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| argb | Int32 | 32-bit ARGB değerini belirten bir değer. |

### Dönüş Değeri

Bu yöntemin oluşturduğu Color yapısı.

### Ayrıca Bakınız

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, Color) {#fromargb_1}

Belirtilen Color yapısından, ancak yeni belirtilen alfa değeriyle bir Color yapısı oluşturur. Bu yöntem alfa değeri için 32 bitlik bir değer almasına izin verse de, değer 8 bit ile sınırlıdır.

```csharp
public static Color FromArgb(int alpha, Color baseColor)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| alpha | Int32 | Yeni Color için alfa değeri. Geçerli değerler 0 ile 255 arasındadır. |
| baseColor | Renk | Yeni Color'ı oluşturmak için kullanılacak Color. |

### Dönüş Değeri

Bu yöntemin oluşturduğu Color.

### Ayrıca Bakınız

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, int, int) {#fromargb_2}

Belirtilen 8 bitlik renk değerlerinden (kırmızı, yeşil ve mavi) bir Color yapısı oluşturur. Alfa değeri varsayılan olarak 255'tir (tamamen opak). Bu yöntem her renk bileşeni için 32 bitlik bir değer almasına izin verse de, her bileşenin değeri 8 bit ile sınırlıdır.

```csharp
public static Color FromArgb(int red, int green, int blue)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| kırmızı | Int32 | Yeni Color için kırmızı bileşen değeri. Geçerli değerler 0 ile 255 arasındadır. |
| yeşil | Int32 | Yeni Color için yeşil bileşen değeri. Geçerli değerler 0 ile 255 arasındadır. |
| mavi | Int32 | Yeni Color için mavi bileşen değeri. Geçerli değerler 0 ile 255 arasındadır. |

### Dönüş Değeri

Bu yöntemin oluşturduğu Color.

### Ayrıca Bakınız

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, int, int, int) {#fromargb_3}

Dört ARGB bileşen (alfa, kırmızı, yeşil ve mavi) değerlerinden bir Color yapısı oluşturur. Bu yöntem her bileşen için 32-bit bir değer alabilse de, her bileşenin değeri 8 bit ile sınırlıdır.

```csharp
public static Color FromArgb(int alpha, int red, int green, int blue)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| alpha | Int32 | Alfa bileşeni. Geçerli değerler 0 ile 255 arasındadır. |
| kırmızı | Int32 | Kırmızı bileşen. Geçerli değerler 0 ile 255 arasındadır. |
| yeşil | Int32 | Yeşil bileşen. Geçerli değerler 0 ile 255 arasındadır. |
| mavi | Int32 | Mavi bileşen. Geçerli değerler 0 ile 255 arasındadır. |

### Dönüş Değeri

Bu yöntemin oluşturduğu Color.

### Ayrıca Bakınız

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)


