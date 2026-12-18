---
title: "Graphics.MeasureString"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Método Graphics. Mide la cadena especificada cuando se dibuja con la Font especificada."
type: docs
weight: 620
url: /es/net/aspose.drawing/graphics/measurestring/
---
## MeasureString(string, Font) {#measurestring}

Mide la cadena especificada cuando se dibuja con la Font especificada.

```csharp
public SizeF MeasureString(string text, Font font)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| text | Cadena | Cadena a medir. |
| font | Font | Fuente que define el formato de texto de la cadena. |

### Valor de retorno

Este método devuelve una estructura SizeF que representa el tamaño, en las unidades especificadas por la propiedad PageUnit, de la cadena especificada por el parámetro *text* tal como se dibuja con el parámetro *font*.

### Ver también

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF) {#measurestring_2}

Mide la cadena especificada cuando se dibuja con la Font especificada.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| text | Cadena | Cadena a medir. |
| font | Font | Fuente que define el formato de texto de la cadena. |
| layoutArea | SizeF | Estructura SizeF que especifica el área máxima de diseño para el texto. |

### Valor de retorno

Este método devuelve una estructura SizeF que representa el tamaño, en las unidades especificadas por la propiedad PageUnit, de la cadena especificada por el parámetro *text* tal como se dibuja con el parámetro *font*.

### Ver también

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, int) {#measurestring_5}

Mide la cadena especificada cuando se dibuja con la Font especificada.

```csharp
public SizeF MeasureString(string text, Font font, int width)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| text | Cadena | Cadena a medir. |
| font | Font | Fuente que define el formato de texto de la cadena. |
| ancho | Int32 | Ancho máximo de la cadena en píxeles. |

### Valor de retorno

Este método devuelve una estructura SizeF que representa el tamaño, en las unidades especificadas por la propiedad PageUnit, de la cadena especificada por el parámetro *text* tal como se dibuja con el parámetro *font*.

### Ver también

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, PointF, StringFormat) {#measurestring_1}

Mide la cadena especificada cuando se dibuja con la Font especificada y se formatea con el StringFormat especificado.

```csharp
public SizeF MeasureString(string text, Font font, PointF origin, StringFormat stringFormat)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| text | Cadena | Cadena a medir. |
| font | Font | Font define el formato de texto de la cadena. |
| origin | PointF | Estructura PointF que representa la esquina superior izquierda de la cadena. |
| stringFormat | StringFormat | StringFormat que representa información de formato, como el interlineado, para la cadena. |

### Valor de retorno

Este método devuelve una estructura SizeF que representa el tamaño, en las unidades especificadas por la propiedad PageUnit, de la cadena especificada por el parámetro *text* tal como se dibuja con los parámetros *font* y *stringFormat*.

### Ver también

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* struct [PointF](../../pointf/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, int, StringFormat) {#measurestring_6}

Mide la cadena especificada cuando se dibuja con la Font especificada y se formatea con el StringFormat especificado.

```csharp
public SizeF MeasureString(string text, Font font, int width, StringFormat format)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| text | Cadena | Cadena a medir. |
| font | Font | Fuente que define el formato de texto de la cadena. |
| ancho | Int32 | Ancho máximo de la cadena. |
| format | StringFormat | StringFormat que representa información de formato, como el interlineado, para la cadena. |

### Valor de retorno

Este método devuelve una estructura SizeF que representa el tamaño, en las unidades especificadas por la propiedad PageUnit, de la cadena especificada en el parámetro *text* tal como se dibuja con el parámetro *font* y el parámetro *format*.

### Ver también

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF, StringFormat) {#measurestring_3}

Mide la cadena especificada cuando se dibuja con la Font especificada y se formatea con el StringFormat especificado.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea, StringFormat stringFormat)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| text | Cadena | Cadena a medir. |
| font | Font | Font define el formato de texto de la cadena. |
| layoutArea | SizeF | Estructura SizeF que especifica el área máxima de diseño para el texto. |
| stringFormat | StringFormat | StringFormat que representa información de formato, como el interlineado, para la cadena. |

### Valor de retorno

Este método devuelve una estructura SizeF que representa el tamaño, en las unidades especificadas por la propiedad PageUnit, de la cadena especificada en el parámetro *text* tal como se dibuja con el parámetro *font* y el parámetro *stringFormat*.

### Ver también

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF, StringFormat, out int, out int) {#measurestring_4}

Mide la cadena especificada cuando se dibuja con la Font especificada y se formatea con el StringFormat especificado.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea, StringFormat stringFormat, 
    out int charactersFitted, out int linesFilled)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| text | Cadena | Cadena a medir. |
| font | Font | Font define el formato de texto de la cadena. |
| layoutArea | SizeF | Estructura SizeF que especifica el área máxima de diseño para el texto. |
| stringFormat | StringFormat | StringFormat que representa información de formato, como el interlineado, para la cadena. |
| charactersFitted | Int32& | Número de caracteres en la cadena. |
| linesFilled | Int32& | Número de líneas de texto en la cadena. |

### Valor de retorno

Este método devuelve una estructura SizeF que representa el tamaño, en las unidades especificadas por la propiedad PageUnit, de la cadena especificada en el parámetro *text* tal como se dibuja con el parámetro *font* y el parámetro *stringFormat*.

### Ver también

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


