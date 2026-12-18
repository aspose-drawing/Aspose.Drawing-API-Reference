---
title: "Font.Font"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Font yapıcı. Belirtilen mevcut Font ve FontStyle enum'ını kullanan Font sınıfının yeni bir örneğini başlatır"
type: docs
weight: 10
url: /tr/net/aspose.drawing/font/font/
---
## Font(Font, FontStyle) {#constructor}

[`Font`](../) sınıfının yeni bir örneğini başlatır, belirtilen mevcut Font ve FontStyle enum'ını kullanır..

```csharp
public Font(Font prototype, FontStyle newStyle)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| prototip | YazıTipi | Yeni Fontu oluşturmak için kullanılacak mevcut Font. |
| newStyle | FontStyle | Yeni Fonta uygulanacak FontStyle. FontStyle enum'ının birden fazla değeri OR operatörüyle birleştirilebilir. |

### Ayrıca Bakınız

* enum [FontStyle](../../fontstyle/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float) {#constructor_1}

Yeni bir [`Font`](../) sınıf örneği başlatır.

```csharp
public Font(FontFamily family, float emSize)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| family | FontFamily | Yeni Fontun FontFamily'si. |
| emSize | Single | Yeni fontun puan cinsinden em-boyutu. |

### Ayrıca Bakınız

* class [FontFamily](../../fontfamily/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle) {#constructor_2}

Belirtilen boyut ve stil kullanılarak yeni bir [`Font`](../) sınıf örneği başlatır.

```csharp
public Font(FontFamily family, float emSize, FontStyle style)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| family | FontFamily | Yeni Fontun FontFamily'si. |
| emSize | Single | Yeni fontun puan cinsinden em-boyutu. |
| stil | FontStyle | Yeni fontun FontStyle'ı. |

### Ayrıca Bakınız

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle, GraphicsUnit) {#constructor_3}

Belirtilen boyut, stil ve birim kullanılarak yeni bir [`Font`](../) sınıf örneği başlatır.

```csharp
public Font(FontFamily family, float emSize, FontStyle style, GraphicsUnit unit)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| family | FontFamily | Yeni Fontun FontFamily'si. |
| emSize | Single | Yeni fontun *unit* parametresiyle belirtilen birimlerdeki em-boyutu. |
| stil | FontStyle | Yeni fontun FontStyle'ı. |
| birim | GraphicsUnit | Yeni fontun GraphicsUnit'ı. |

### Ayrıca Bakınız

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle, GraphicsUnit, byte) {#constructor_4}

Belirtilen boyut, stil, birim ve karakter kümesi kullanılarak yeni bir [`Font`](../) sınıf örneği başlatır.

```csharp
public Font(FontFamily family, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| family | FontFamily | Yeni Fontun FontFamily'si. |
| emSize | Single | Yeni fontun *unit* parametresiyle belirtilen birimlerdeki em-boyutu. |
| stil | FontStyle | Yeni fontun FontStyle'ı. |
| birim | GraphicsUnit | Yeni fontun GraphicsUnit'ı. |
| gdiCharSet | Byte | Yeni font için kullanılacak GDI karakter kümesi. |

### Ayrıca Bakınız

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle, GraphicsUnit, byte, bool) {#constructor_5}

Belirtilen boyut, stil, birim ve karakter kümesi kullanılarak yeni bir [`Font`](../) sınıf örneği başlatır.

```csharp
public Font(FontFamily family, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet, 
    bool gdiVerticalFont)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| family | FontFamily | Yeni Fontun FontFamily'si. |
| emSize | Single | Yeni fontun *unit* parametresiyle belirtilen birimlerdeki em-boyutu. |
| stil | FontStyle | Yeni fontun FontStyle'ı. |
| birim | GraphicsUnit | Yeni fontun GraphicsUnit'ı. |
| gdiCharSet | Byte | Yeni font için kullanılacak GDI karakter kümesi. |
| gdiVerticalFont | Boolean | Yeni fontun bir GDI dikey fontundan türetilip türetilmediğini belirten Boolean değer. |

### Ayrıca Bakınız

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, GraphicsUnit) {#constructor_6}

Belirtilen boyut ve birim kullanılarak yeni bir [`Font`](../) sınıf örneği başlatır. Stili Regular olarak ayarlar.

```csharp
public Font(FontFamily family, float emSize, GraphicsUnit unit)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| family | FontFamily | Yeni Fontun FontFamily'si. |
| emSize | Single | Yeni fontun *unit* parametresiyle belirtilen birimlerdeki em-boyutu. |
| birim | GraphicsUnit | Yeni fontun GraphicsUnit'ı. |

### Ayrıca Bakınız

* class [FontFamily](../../fontfamily/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float) {#constructor_7}

Belirtilen boyut kullanılarak yeni bir [`Font`](../) sınıf örneği başlatır.

```csharp
public Font(string familyName, float emSize)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| familyName | String | Yeni Font için FontFamily'nin dize temsili. |
| emSize | Single | Yeni fontun puan cinsinden em-boyutu. |

### Ayrıca Bakınız

* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle) {#constructor_8}

Belirtilen boyut ve stil kullanılarak yeni bir [`Font`](../) sınıf örneği başlatır.

```csharp
public Font(string familyName, float emSize, FontStyle style)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| familyName | String | Yeni Font için FontFamily'nin dize temsili. |
| emSize | Single | Yeni fontun puan cinsinden em-boyutu. |
| stil | FontStyle | Yeni fontun FontStyle'ı. |

### Ayrıca Bakınız

* enum [FontStyle](../../fontstyle/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle, GraphicsUnit) {#constructor_9}

Belirtilen boyut, stil ve birim kullanılarak yeni bir [`Font`](../) sınıf örneği başlatır.

```csharp
public Font(string familyName, float emSize, FontStyle style, GraphicsUnit unit)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| familyName | String | Yeni Font için FontFamily'nin dize temsili. |
| emSize | Single | Yeni fontun *unit* parametresiyle belirtilen birimlerdeki em-boyutu. |
| stil | FontStyle | Yeni fontun FontStyle'ı. |
| birim | GraphicsUnit | Yeni fontun GraphicsUnit'ı. |

### Ayrıca Bakınız

* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle, GraphicsUnit, byte) {#constructor_10}

Belirtilen bir boyut, stil, birim ve karakter kümesi kullanarak [`Font`](../) sınıfının yeni bir örneğini başlatır.

```csharp
public Font(string familyName, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| familyName | String | Yeni Font için FontFamily'nin dize temsili. |
| emSize | Single | Yeni fontun *unit* parametresiyle belirtilen birimlerdeki em-boyutu. |
| stil | FontStyle | Yeni fontun FontStyle'ı. |
| birim | GraphicsUnit | Yeni fontun GraphicsUnit'ı. |
| gdiCharSet | Byte | Bu yazı tipi için kullanılacak bir GDI karakter kümesini belirten bir Byte. |

### Ayrıca Bakınız

* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle, GraphicsUnit, byte, bool) {#constructor_11}

Belirtilen boyut, stil, birim ve karakter kümesini kullanarak [`Font`](../) sınıfının yeni bir örneğini başlatır.

```csharp
public Font(string familyName, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet, 
    bool gdiVerticalFont)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| familyName | String | Yeni Font için FontFamily'nin dize temsili. |
| emSize | Single | Yeni fontun *unit* parametresiyle belirtilen birimlerdeki em-boyutu. |
| stil | FontStyle | Yeni fontun FontStyle'ı. |
| birim | GraphicsUnit | Yeni fontun GraphicsUnit'ı. |
| gdiCharSet | Byte | Bu yazı tipi için kullanılacak bir GDI karakter kümesini belirten bir Byte. |
| gdiVerticalFont | Boolean | Yeni Font'un bir GDI dikey yazı tipinden türetilip türetilmediğini gösteren bir Boolean değeri. |

### Ayrıca Bakınız

* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, GraphicsUnit) {#constructor_12}

Belirtilen bir boyut ve birim kullanarak [`Font`](../) sınıfının yeni bir örneğini başlatır. Stil Regular olarak ayarlanır.

```csharp
public Font(string familyName, float emSize, GraphicsUnit unit)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| familyName | String | Yeni Font için FontFamily'nin dize temsili. |
| emSize | Single | Yeni fontun *unit* parametresiyle belirtilen birimlerdeki em-boyutu. |
| birim | GraphicsUnit | Yeni fontun GraphicsUnit'ı. |

### Ayrıca Bakınız

* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)


