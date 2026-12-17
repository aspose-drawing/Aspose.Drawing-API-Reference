---
title: "Font.Font"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Font-Konstruktor. Initialisiert eine neue Instanz der Font-Klasse, die die angegebene vorhandene Schrift und die FontStyle‑Aufzählung verwendet."
type: docs
weight: 10
url: /de/net/aspose.drawing/font/font/
---
## Font(Font, FontStyle) {#constructor}

Initialisiert eine neue Instanz der [`Font`](../)-Klasse, die die angegebene vorhandene Schrift und die FontStyle‑Aufzählung verwendet.

```csharp
public Font(Font prototype, FontStyle newStyle)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Prototyp | Schriftart | Die vorhandene Font, aus der die neue Font erstellt wird. |
| newStyle | FontStyle | Der FontStyle, der auf die neue Font angewendet werden soll. Mehrere Werte der FontStyle‑Aufzählung können mit dem OR‑Operator kombiniert werden. |

### Siehe auch

* enum [FontStyle](../../fontstyle/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float) {#constructor_1}

Initialisiert eine neue Instanz der [`Font`](../)-Klasse.

```csharp
public Font(FontFamily family, float emSize)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| family | FontFamily | Die FontFamily der neuen Font. |
| emSize | Single | Die em-Größe in Punkten der neuen Font. |

### Siehe auch

* class [FontFamily](../../fontfamily/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle) {#constructor_2}

Initialisiert eine neue Instanz der [`Font`](../)-Klasse mit einer angegebenen Größe und einem Stil.

```csharp
public Font(FontFamily family, float emSize, FontStyle style)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| family | FontFamily | Die FontFamily der neuen Font. |
| emSize | Single | Die em-Größe in Punkten der neuen Font. |
| style | FontStyle | Der FontStyle der neuen Font. |

### Siehe auch

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle, GraphicsUnit) {#constructor_3}

Initialisiert eine neue Instanz der [`Font`](../)-Klasse mit einer angegebenen Größe, einem Stil und einer Einheit.

```csharp
public Font(FontFamily family, float emSize, FontStyle style, GraphicsUnit unit)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| family | FontFamily | Die FontFamily der neuen Font. |
| emSize | Single | Die em-Größe der neuen Font in den durch den *unit*-Parameter angegebenen Einheiten. |
| style | FontStyle | Der FontStyle der neuen Font. |
| unit | GraphicsUnit | Die GraphicsUnit der neuen Font. |

### Siehe auch

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle, GraphicsUnit, byte) {#constructor_4}

Initialisiert eine neue Instanz der [`Font`](../)-Klasse mit einer angegebenen Größe, Einheit und Zeichensatz.

```csharp
public Font(FontFamily family, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| family | FontFamily | Die FontFamily der neuen Font. |
| emSize | Single | Die em-Größe der neuen Font in den durch den *unit*-Parameter angegebenen Einheiten. |
| style | FontStyle | Der FontStyle der neuen Font. |
| unit | GraphicsUnit | Die GraphicsUnit der neuen Font. |
| gdiCharSet | Byte | GDI-Zeichensatz, der für die neue Font verwendet werden soll. |

### Siehe auch

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle, GraphicsUnit, byte, bool) {#constructor_5}

Initialisiert eine neue Instanz der [`Font`](../)-Klasse mit einer angegebenen Größe, Einheit und Zeichensatz.

```csharp
public Font(FontFamily family, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet, 
    bool gdiVerticalFont)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| family | FontFamily | Die FontFamily der neuen Font. |
| emSize | Single | Die em-Größe der neuen Font in den durch den *unit*-Parameter angegebenen Einheiten. |
| style | FontStyle | Der FontStyle der neuen Font. |
| unit | GraphicsUnit | Die GraphicsUnit der neuen Font. |
| gdiCharSet | Byte | GDI-Zeichensatz, der für die neue Font verwendet werden soll. |
| gdiVerticalFont | Boolean | Ein boolescher Wert, der angibt, ob die neue Font von einer GDI‑Vertikalfont abgeleitet ist. |

### Siehe auch

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, GraphicsUnit) {#constructor_6}

Initialisiert eine neue Instanz der [`Font`](../)-Klasse mit einer angegebenen Größe und Einheit. Setzt den Stil auf Regular.

```csharp
public Font(FontFamily family, float emSize, GraphicsUnit unit)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| family | FontFamily | Die FontFamily der neuen Font. |
| emSize | Single | Die em-Größe der neuen Font in den durch den *unit*-Parameter angegebenen Einheiten. |
| unit | GraphicsUnit | Die GraphicsUnit der neuen Font. |

### Siehe auch

* class [FontFamily](../../fontfamily/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float) {#constructor_7}

Initialisiert eine neue Instanz der [`Font`](../)-Klasse mit einer angegebenen Größe.

```csharp
public Font(string familyName, float emSize)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| familyName | String | Eine Zeichenkettenrepräsentation der FontFamily für die neue Font. |
| emSize | Single | Die em-Größe in Punkten der neuen Font. |

### Siehe auch

* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle) {#constructor_8}

Initialisiert eine neue Instanz der [`Font`](../)-Klasse mit einer angegebenen Größe und einem Stil.

```csharp
public Font(string familyName, float emSize, FontStyle style)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| familyName | String | Eine Zeichenkettenrepräsentation der FontFamily für die neue Font. |
| emSize | Single | Die em-Größe in Punkten der neuen Font. |
| style | FontStyle | Der FontStyle der neuen Font. |

### Siehe auch

* enum [FontStyle](../../fontstyle/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle, GraphicsUnit) {#constructor_9}

Initialisiert eine neue Instanz der [`Font`](../)-Klasse mit einer angegebenen Größe, einem Stil und einer Einheit.

```csharp
public Font(string familyName, float emSize, FontStyle style, GraphicsUnit unit)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| familyName | String | Eine Zeichenkettenrepräsentation der FontFamily für die neue Font. |
| emSize | Single | Die em-Größe der neuen Font in den durch den *unit*-Parameter angegebenen Einheiten. |
| style | FontStyle | Der FontStyle der neuen Font. |
| unit | GraphicsUnit | Die GraphicsUnit der neuen Font. |

### Siehe auch

* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle, GraphicsUnit, byte) {#constructor_10}

Initialisiert eine neue Instanz der [`Font`](../)-Klasse mit einer angegebenen Größe, einem Stil, einer Einheit und einem Zeichensatz.

```csharp
public Font(string familyName, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| familyName | String | Eine Zeichenkettenrepräsentation der FontFamily für die neue Font. |
| emSize | Single | Die em-Größe der neuen Font in den durch den *unit*-Parameter angegebenen Einheiten. |
| style | FontStyle | Der FontStyle der neuen Font. |
| unit | GraphicsUnit | Die GraphicsUnit der neuen Font. |
| gdiCharSet | Byte | Ein Byte, das einen GDI-Zeichensatz für diese Schriftart angibt. |

### Siehe auch

* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle, GraphicsUnit, byte, bool) {#constructor_11}

Initialisiert eine neue Instanz der [`Font`](../)-Klasse mit der angegebenen Größe, dem Stil, der Einheit und dem Zeichensatz.

```csharp
public Font(string familyName, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet, 
    bool gdiVerticalFont)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| familyName | String | Eine Zeichenkettenrepräsentation der FontFamily für die neue Font. |
| emSize | Single | Die em-Größe der neuen Font in den durch den *unit*-Parameter angegebenen Einheiten. |
| style | FontStyle | Der FontStyle der neuen Font. |
| unit | GraphicsUnit | Die GraphicsUnit der neuen Font. |
| gdiCharSet | Byte | Ein Byte, das einen GDI-Zeichensatz für diese Schriftart angibt. |
| gdiVerticalFont | Boolean | Ein Boolescher Wert, der angibt, ob die neue Schriftart von einer GDI‑vertikalen Schriftart abgeleitet ist. |

### Siehe auch

* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, GraphicsUnit) {#constructor_12}

Initialisiert eine neue Instanz der [`Font`](../)-Klasse mit einer angegebenen Größe und Einheit. Der Stil ist auf Regular gesetzt.

```csharp
public Font(string familyName, float emSize, GraphicsUnit unit)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| familyName | String | Eine Zeichenkettenrepräsentation der FontFamily für die neue Font. |
| emSize | Single | Die em-Größe der neuen Font in den durch den *unit*-Parameter angegebenen Einheiten. |
| unit | GraphicsUnit | Die GraphicsUnit der neuen Font. |

### Siehe auch

* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)


