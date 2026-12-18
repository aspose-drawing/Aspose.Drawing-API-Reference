---
title: "Bitmap.Bitmap"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Constructor Bitmap. Inicializa una nueva instancia de la clase Bitmap con el tamaño especificado."
type: docs
weight: 10
url: /es/net/aspose.drawing/bitmap/bitmap/
---
## Bitmap(int, int) {#constructor_3}

Inicializa una nueva instancia de la clase [`Bitmap`](../) con el tamaño especificado.

```csharp
public Bitmap(int width, int height)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ancho | Int32 | El ancho, en píxeles, del nuevo Bitmap. |
| alto | Int32 | La altura, en píxeles, del nuevo Bitmap. |

## Observaciones

El único formato interno de bitmap compatible en este momento es equivalente a `PixelFormat.Format32bppPArgb`.

### Ver también

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string) {#constructor_8}

Inicializa una nueva instancia de la clase [`Bitmap`](../) a partir del archivo especificado.

```csharp
public Bitmap(string filename)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| filename | Cadena | El nombre del archivo bitmap. |

### Ver también

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string, bool) {#constructor_9}

Inicializa una nueva instancia de la clase [`Bitmap`](../) a partir del archivo especificado.

```csharp
public Bitmap(string filename, bool useIcm)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| filename | Cadena | El nombre del archivo bitmap. |
| useIcm | Boolean | true para usar corrección de color para este Bitmap; de lo contrario, false. |

### Ver también

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream) {#constructor_6}

Inicializa una nueva instancia de la clase [`Bitmap`](../) a partir del flujo de datos especificado.

```csharp
public Bitmap(Stream stream)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| stream | Stream | El flujo de datos utilizado para cargar la imagen. |

### Ver también

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream, bool) {#constructor_7}

Inicializa una nueva instancia de la clase [`Bitmap`](../) a partir del flujo de datos especificado.

```csharp
public Bitmap(Stream stream, bool useIcm)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| stream | Stream | El flujo de datos utilizado para cargar la imagen. |
| useIcm | Boolean | `true` para usar corrección de color para este Bitmap; de lo contrario, `false`. |

### Ver también

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, PixelFormat) {#constructor_4}

Inicializa una nueva instancia de la clase [`Bitmap`](../) con el tamaño y formato especificados.

```csharp
public Bitmap(int width, int height, PixelFormat format)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ancho | Int32 | El ancho, en píxeles, del nuevo Bitmap. |
| alto | Int32 | La altura, en píxeles, del nuevo Bitmap. |
| format | PixelFormat | La enumeración PixelFormat para el nuevo Bitmap. |

### Ver también

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, int, PixelFormat, int[]) {#constructor_5}

Inicializa una nueva instancia de la clase [`Bitmap`](../) con el tamaño y los datos de píxeles especificados.

```csharp
public Bitmap(int width, int height, int stride, PixelFormat format, int[] data)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ancho | Int32 | El ancho, en píxeles, del nuevo Bitmap. |
| alto | Int32 | La altura, en píxeles, del nuevo Bitmap. |
| stride | Int32 | El desplazamiento de bytes entre el comienzo de una línea de escaneo y la siguiente, debe ser múltiplo de cuatro. |
| format | PixelFormat | La enumeración PixelFormat para el nuevo Bitmap. |
| data | Int32[] | Los datos de píxeles. |

### Ver también

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image) {#constructor}

Inicializa una nueva instancia de la clase [`Bitmap`](../) a partir de la imagen existente especificada.

```csharp
public Bitmap(Image original)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| original | Image | La Imagen desde la cual crear el nuevo Bitmap. |

### Ver también

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, Size) {#constructor_1}

Inicializa una nueva instancia de la clase [`Bitmap`](../) a partir de la imagen existente especificada, escalada al tamaño especificado.

```csharp
public Bitmap(Image original, Size newSize)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| original | Image | La Imagen desde la cual crear el nuevo Bitmap |
| newSize | Size | La estructura Size que representa el tamaño del nuevo Bitmap. |

### Ver también

* class [Image](../../image/)
* struct [Size](../../size/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, int, int) {#constructor_2}

Inicializa una nueva instancia de la clase [`Bitmap`](../) a partir de la imagen existente especificada, escalada al tamaño especificado.

```csharp
public Bitmap(Image original, int width, int height)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| original | Image | La Imagen desde la cual crear el nuevo Bitmap. |
| ancho | Int32 | El ancho, en píxeles, del nuevo Bitmap. |
| alto | Int32 | La altura, en píxeles, del nuevo Bitmap. |

### Ver también

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


