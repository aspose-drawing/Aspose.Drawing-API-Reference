---
title: "Graphics.MeasureString"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Metodo Graphics. Misura la stringa specificata quando viene disegnata con il Font specificato."
type: docs
weight: 620
url: /it/net/aspose.drawing/graphics/measurestring/
---
## MeasureString(string, Font) {#measurestring}

Misura la stringa specificata quando disegnata con il Font specificato.

```csharp
public SizeF MeasureString(string text, Font font)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| text | String | Stringa da misurare. |
| font | Font | Font che definisce il formato del testo della stringa. |

### Valore di ritorno

Questo metodo restituisce una struttura SizeF che rappresenta le dimensioni, nelle unità specificate dalla proprietà PageUnit, della stringa specificata dal parametro *text* così disegnata con il parametro *font*.

### Vedi anche

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF) {#measurestring_2}

Misura la stringa specificata quando disegnata con il Font specificato.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| text | String | Stringa da misurare. |
| font | Font | Font che definisce il formato del testo della stringa. |
| layoutArea | SizeF | Struttura SizeF che specifica l'area di layout massima per il testo. |

### Valore di ritorno

Questo metodo restituisce una struttura SizeF che rappresenta le dimensioni, nelle unità specificate dalla proprietà PageUnit, della stringa specificata dal parametro *text* così disegnata con il parametro *font*.

### Vedi anche

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, int) {#measurestring_5}

Misura la stringa specificata quando disegnata con il Font specificato.

```csharp
public SizeF MeasureString(string text, Font font, int width)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| text | String | Stringa da misurare. |
| font | Font | Font che definisce il formato del testo della stringa. |
| larghezza | Int32 | Larghezza massima della stringa in pixel. |

### Valore di ritorno

Questo metodo restituisce una struttura SizeF che rappresenta le dimensioni, nelle unità specificate dalla proprietà PageUnit, della stringa specificata dal parametro *text* così disegnata con il parametro *font*.

### Vedi anche

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, PointF, StringFormat) {#measurestring_1}

Misura la stringa specificata quando disegnata con il Font specificato e formattata con il StringFormat specificato.

```csharp
public SizeF MeasureString(string text, Font font, PointF origin, StringFormat stringFormat)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| text | String | Stringa da misurare. |
| font | Font | Font definisce il formato del testo della stringa. |
| origin | PointF | Struttura PointF che rappresenta l'angolo in alto a sinistra della stringa. |
| stringFormat | StringFormat | StringFormat che rappresenta le informazioni di formattazione, come l'interlinea, per la stringa. |

### Valore di ritorno

Questo metodo restituisce una struttura SizeF che rappresenta le dimensioni, nelle unità specificate dalla proprietà PageUnit, della stringa specificata dal parametro *text* così disegnata con il parametro *font* e il parametro *stringFormat*.

### Vedi anche

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* struct [PointF](../../pointf/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, int, StringFormat) {#measurestring_6}

Misura la stringa specificata quando disegnata con il Font specificato e formattata con il StringFormat specificato.

```csharp
public SizeF MeasureString(string text, Font font, int width, StringFormat format)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| text | String | Stringa da misurare. |
| font | Font | Font che definisce il formato del testo della stringa. |
| larghezza | Int32 | Larghezza massima della stringa. |
| formato | StringFormat | StringFormat che rappresenta le informazioni di formattazione, come l'interlinea, per la stringa. |

### Valore di ritorno

Questo metodo restituisce una struttura SizeF che rappresenta la dimensione, nelle unità specificate dalla proprietà PageUnit, della stringa specificata nel parametro *text* così disegnata con il parametro *font* e il parametro *format*.

### Vedi anche

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF, StringFormat) {#measurestring_3}

Misura la stringa specificata quando disegnata con il Font specificato e formattata con il StringFormat specificato.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea, StringFormat stringFormat)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| text | String | Stringa da misurare. |
| font | Font | Font definisce il formato del testo della stringa. |
| layoutArea | SizeF | Struttura SizeF che specifica l'area di layout massima per il testo. |
| stringFormat | StringFormat | StringFormat che rappresenta le informazioni di formattazione, come l'interlinea, per la stringa. |

### Valore di ritorno

Questo metodo restituisce una struttura SizeF che rappresenta la dimensione, nelle unità specificate dalla proprietà PageUnit, della stringa specificata nel parametro *text* così disegnata con il parametro *font* e il parametro *stringFormat*.

### Vedi anche

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF, StringFormat, out int, out int) {#measurestring_4}

Misura la stringa specificata quando disegnata con il Font specificato e formattata con il StringFormat specificato.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea, StringFormat stringFormat, 
    out int charactersFitted, out int linesFilled)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| text | String | Stringa da misurare. |
| font | Font | Font definisce il formato del testo della stringa. |
| layoutArea | SizeF | Struttura SizeF che specifica l'area di layout massima per il testo. |
| stringFormat | StringFormat | StringFormat che rappresenta le informazioni di formattazione, come l'interlinea, per la stringa. |
| charactersFitted | Int32& | Numero di caratteri nella stringa. |
| linesFilled | Int32& | Numero di righe di testo nella stringa. |

### Valore di ritorno

Questo metodo restituisce una struttura SizeF che rappresenta la dimensione, nelle unità specificate dalla proprietà PageUnit, della stringa specificata nel parametro *text* così disegnata con il parametro *font* e il parametro *stringFormat*.

### Vedi anche

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


