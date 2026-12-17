---
title: "Graphics.MeasureString"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Graphics-Methode. Misst die angegebene Zeichenfolge, wenn sie mit der angegebenen Font gezeichnet wird."
type: docs
weight: 620
url: /de/net/aspose.drawing/graphics/measurestring/
---
## MeasureString(string, Font) {#measurestring}

Misst die angegebene Zeichenkette, wenn sie mit der angegebenen Schriftart gezeichnet wird.

```csharp
public SizeF MeasureString(string text, Font font)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| text | String | Zu messende Zeichenfolge. |
| font | Schriftart | Schriftart, die das Textformat der Zeichenkette definiert. |

### Rückgabewert

Diese Methode gibt eine SizeF-Struktur zurück, die die Größe, in den durch die PageUnit-Eigenschaft angegebenen Einheiten, der durch den *text*-Parameter angegebenen Zeichenfolge darstellt, wie sie mit dem *font*-Parameter gezeichnet wird.

### Siehe auch

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF) {#measurestring_2}

Misst die angegebene Zeichenkette, wenn sie mit der angegebenen Schriftart gezeichnet wird.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| text | String | Zu messende Zeichenfolge. |
| font | Schriftart | Schriftart, die das Textformat der Zeichenkette definiert. |
| layoutArea | SizeF | SizeF-Struktur, die den maximalen Layoutbereich für den Text angibt. |

### Rückgabewert

Diese Methode gibt eine SizeF-Struktur zurück, die die Größe, in den durch die PageUnit-Eigenschaft angegebenen Einheiten, der durch den *text*-Parameter angegebenen Zeichenfolge darstellt, wie sie mit dem *font*-Parameter gezeichnet wird.

### Siehe auch

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, int) {#measurestring_5}

Misst die angegebene Zeichenkette, wenn sie mit der angegebenen Schriftart gezeichnet wird.

```csharp
public SizeF MeasureString(string text, Font font, int width)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| text | String | Zu messende Zeichenfolge. |
| font | Schriftart | Schriftart, die das Textformat der Zeichenkette definiert. |
| width | Int32 | Maximale Breite der Zeichenfolge in Pixeln. |

### Rückgabewert

Diese Methode gibt eine SizeF-Struktur zurück, die die Größe, in den durch die PageUnit-Eigenschaft angegebenen Einheiten, der durch den *text*-Parameter angegebenen Zeichenfolge darstellt, wie sie mit dem *font*-Parameter gezeichnet wird.

### Siehe auch

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, PointF, StringFormat) {#measurestring_1}

Misst die angegebene Zeichenkette, wenn sie mit der angegebenen Schriftart gezeichnet und mit dem angegebenen StringFormat formatiert wird.

```csharp
public SizeF MeasureString(string text, Font font, PointF origin, StringFormat stringFormat)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| text | String | Zu messende Zeichenfolge. |
| font | Schriftart | Font definiert das Textformat der Zeichenfolge. |
| origin | PointF | PointF-Struktur, die die obere linke Ecke der Zeichenfolge darstellt. |
| stringFormat | StringFormat | StringFormat, das Formatierungsinformationen, wie Zeilenabstand, für die Zeichenkette darstellt. |

### Rückgabewert

Diese Methode gibt eine SizeF-Struktur zurück, die die Größe, in den durch die PageUnit-Eigenschaft angegebenen Einheiten, der durch den *text*-Parameter angegebenen Zeichenfolge darstellt, wie sie mit dem *font*-Parameter und dem *stringFormat*-Parameter gezeichnet wird.

### Siehe auch

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* struct [PointF](../../pointf/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, int, StringFormat) {#measurestring_6}

Misst die angegebene Zeichenkette, wenn sie mit der angegebenen Schriftart gezeichnet und mit dem angegebenen StringFormat formatiert wird.

```csharp
public SizeF MeasureString(string text, Font font, int width, StringFormat format)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| text | String | Zu messende Zeichenfolge. |
| font | Schriftart | Schriftart, die das Textformat der Zeichenkette definiert. |
| width | Int32 | Maximale Breite der Zeichenfolge. |
| Format | StringFormat | StringFormat, das Formatierungsinformationen, wie Zeilenabstand, für die Zeichenkette darstellt. |

### Rückgabewert

Diese Methode gibt eine SizeF-Struktur zurück, die die Größe, in den durch die PageUnit-Eigenschaft angegebenen Einheiten, der im *text*-Parameter angegebenen Zeichenfolge darstellt, wie sie mit dem *font*-Parameter und dem *format*-Parameter gezeichnet wird.

### Siehe auch

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF, StringFormat) {#measurestring_3}

Misst die angegebene Zeichenkette, wenn sie mit der angegebenen Schriftart gezeichnet und mit dem angegebenen StringFormat formatiert wird.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea, StringFormat stringFormat)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| text | String | Zu messende Zeichenfolge. |
| font | Schriftart | Font definiert das Textformat der Zeichenfolge. |
| layoutArea | SizeF | SizeF-Struktur, die den maximalen Layoutbereich für den Text angibt. |
| stringFormat | StringFormat | StringFormat, das Formatierungsinformationen, wie Zeilenabstand, für die Zeichenkette darstellt. |

### Rückgabewert

Diese Methode gibt eine SizeF-Struktur zurück, die die Größe, in den durch die PageUnit-Eigenschaft angegebenen Einheiten, der im *text*-Parameter angegebenen Zeichenfolge darstellt, wie sie mit dem *font*-Parameter und dem *stringFormat*-Parameter gezeichnet wird.

### Siehe auch

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF, StringFormat, out int, out int) {#measurestring_4}

Misst die angegebene Zeichenkette, wenn sie mit der angegebenen Schriftart gezeichnet und mit dem angegebenen StringFormat formatiert wird.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea, StringFormat stringFormat, 
    out int charactersFitted, out int linesFilled)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| text | String | Zu messende Zeichenfolge. |
| font | Schriftart | Font definiert das Textformat der Zeichenfolge. |
| layoutArea | SizeF | SizeF-Struktur, die den maximalen Layoutbereich für den Text angibt. |
| stringFormat | StringFormat | StringFormat, das Formatierungsinformationen, wie Zeilenabstand, für die Zeichenkette darstellt. |
| charactersFitted | Int32& | Anzahl der Zeichen in der Zeichenfolge. |
| linesFilled | Int32& | Anzahl der Textzeilen in der Zeichenfolge. |

### Rückgabewert

Diese Methode gibt eine SizeF-Struktur zurück, die die Größe, in den durch die PageUnit-Eigenschaft angegebenen Einheiten, der im *text*-Parameter angegebenen Zeichenfolge darstellt, wie sie mit dem *font*-Parameter und dem *stringFormat*-Parameter gezeichnet wird.

### Siehe auch

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


