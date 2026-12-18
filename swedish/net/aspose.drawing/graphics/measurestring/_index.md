---
title: "Graphics.MeasureString"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Graphics‑metod. Mäter den angivna strängen när den ritas med den angivna Font"
type: docs
weight: 620
url: /sv/net/aspose.drawing/graphics/measurestring/
---
## MeasureString(string, Font) {#measurestring}

Mäter den angivna strängen när den ritas med den angivna Font.

```csharp
public SizeF MeasureString(string text, Font font)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| text | String | Sträng att mäta. |
| teckensnitt | Teckensnitt | Teckensnitt som definierar textformatet för strängen. |

### Returvärde

Denna metod returnerar en SizeF‑struktur som representerar storleken, i de enheter som anges av egenskapen PageUnit, av den sträng som anges av *text*-parametern när den ritas med *font*-parametern.

### Se även

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF) {#measurestring_2}

Mäter den angivna strängen när den ritas med den angivna Font.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| text | String | Sträng att mäta. |
| teckensnitt | Teckensnitt | Teckensnitt som definierar textformatet för strängen. |
| layoutArea | SizeF | SizeF‑struktur som specificerar det maximala layoutområdet för texten. |

### Returvärde

Denna metod returnerar en SizeF‑struktur som representerar storleken, i de enheter som anges av egenskapen PageUnit, av den sträng som anges av *text*-parametern när den ritas med *font*-parametern.

### Se även

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, int) {#measurestring_5}

Mäter den angivna strängen när den ritas med den angivna Font.

```csharp
public SizeF MeasureString(string text, Font font, int width)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| text | String | Sträng att mäta. |
| teckensnitt | Teckensnitt | Teckensnitt som definierar textformatet för strängen. |
| bredd | Int32 | Maximal bredd på strängen i pixlar. |

### Returvärde

Denna metod returnerar en SizeF‑struktur som representerar storleken, i de enheter som anges av egenskapen PageUnit, av den sträng som anges av *text*-parametern när den ritas med *font*-parametern.

### Se även

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, PointF, StringFormat) {#measurestring_1}

Mäter den angivna strängen när den ritas med den angivna Font och formateras med den angivna StringFormat.

```csharp
public SizeF MeasureString(string text, Font font, PointF origin, StringFormat stringFormat)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| text | String | Sträng att mäta. |
| teckensnitt | Teckensnitt | Font definierar textformatet för strängen. |
| origin | PointF | PointF‑struktur som representerar det övre vänstra hörnet av strängen. |
| stringFormat | StringFormat | StringFormat som representerar formateringsinformation, såsom radavstånd, för strängen. |

### Returvärde

Denna metod returnerar en SizeF‑struktur som representerar storleken, i de enheter som anges av egenskapen PageUnit, av den sträng som anges av *text*-parametern när den ritas med *font*-parametern och *stringFormat*-parametern.

### Se även

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* struct [PointF](../../pointf/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, int, StringFormat) {#measurestring_6}

Mäter den angivna strängen när den ritas med den angivna Font och formateras med den angivna StringFormat.

```csharp
public SizeF MeasureString(string text, Font font, int width, StringFormat format)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| text | String | Sträng att mäta. |
| teckensnitt | Teckensnitt | Teckensnitt som definierar textformatet för strängen. |
| bredd | Int32 | Maximal bredd på strängen. |
| format | StringFormat | StringFormat som representerar formateringsinformation, såsom radavstånd, för strängen. |

### Returvärde

Denna metod returnerar en SizeF‑struktur som representerar storleken, i de enheter som anges av egenskapen PageUnit, av den sträng som anges i *text*-parametern när den ritas med *font*-parametern och *format*-parametern.

### Se även

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF, StringFormat) {#measurestring_3}

Mäter den angivna strängen när den ritas med den angivna Font och formateras med den angivna StringFormat.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea, StringFormat stringFormat)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| text | String | Sträng att mäta. |
| teckensnitt | Teckensnitt | Font definierar textformatet för strängen. |
| layoutArea | SizeF | SizeF‑struktur som specificerar det maximala layoutområdet för texten. |
| stringFormat | StringFormat | StringFormat som representerar formateringsinformation, såsom radavstånd, för strängen. |

### Returvärde

Denna metod returnerar en SizeF‑struktur som representerar storleken, i de enheter som anges av egenskapen PageUnit, av den sträng som anges i *text*-parametern när den ritas med *font*-parametern och *stringFormat*-parametern.

### Se även

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF, StringFormat, out int, out int) {#measurestring_4}

Mäter den angivna strängen när den ritas med den angivna Font och formateras med den angivna StringFormat.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea, StringFormat stringFormat, 
    out int charactersFitted, out int linesFilled)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| text | String | Sträng att mäta. |
| teckensnitt | Teckensnitt | Font definierar textformatet för strängen. |
| layoutArea | SizeF | SizeF‑struktur som specificerar det maximala layoutområdet för texten. |
| stringFormat | StringFormat | StringFormat som representerar formateringsinformation, såsom radavstånd, för strängen. |
| charactersFitted | Int32& | Antal tecken i strängen. |
| linesFilled | Int32& | Antal textrader i strängen. |

### Returvärde

Denna metod returnerar en SizeF‑struktur som representerar storleken, i de enheter som anges av egenskapen PageUnit, av den sträng som anges i *text*-parametern när den ritas med *font*-parametern och *stringFormat*-parametern.

### Se även

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


