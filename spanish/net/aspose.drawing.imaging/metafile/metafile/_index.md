---
title: "Metafile.Metafile"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Constructor Metafile. Inicializa una nueva instancia de la clase Metafile a partir del handle especificado."
type: docs
weight: 10
url: /es/net/aspose.drawing.imaging/metafile/metafile/
---
## Metafile(IntPtr, bool) {#constructor_1}

Inicializa una nueva instancia de la clase [`Metafile`](../) a partir del handle especificado.

```csharp
public Metafile(IntPtr henhmetafile, bool deleteEmf)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| henhmetafile | IntPtr | Un handle a un enhanced metafile. |
| deleteEmf | Boolean | true para eliminar el handle del enhanced metafile cuando se elimina el Metafile; de lo contrario, false. |

### Ver también

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(IntPtr, EmfType) {#constructor}

Inicializa una nueva instancia de la clase [`Metafile`](../) a partir del handle especificado a un contexto de dispositivo y una enumeración EmfType que especifica el formato del Metafile.

```csharp
public Metafile(IntPtr referenceHdc, EmfType emfType)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| referenceHdc | IntPtr | El handle a un contexto de dispositivo. |
| emfType | EmfType | Un EmfType que especifica el formato del Metafile. |

### Ver también

* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(string) {#constructor_6}

Inicializa una nueva instancia de la clase [`Metafile`](../) a partir del nombre de archivo especificado.

```csharp
public Metafile(string filename)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| filename | Cadena | Una cadena que representa el nombre de archivo desde el cual crear el nuevo Metafile. |

### Ver también

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(string, IntPtr) {#constructor_7}

Inicializa una nueva instancia de la clase [`Metafile`](../) a partir del nombre de archivo especificado.

```csharp
public Metafile(string filename, IntPtr referenceHdc)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| filename | Cadena | Una cadena que representa el nombre de archivo desde el cual crear el nuevo Metafile. |
| referenceHdc | IntPtr | Un handle de Windows a un contexto de dispositivo. |

### Ver también

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream) {#constructor_2}

Inicializa una nueva instancia de la clase [`Metafile`](../) a partir del flujo de datos especificado.

```csharp
public Metafile(Stream stream)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| stream | Stream | El Stream desde el cual crear el nuevo Metafile. |

### Ver también

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr) {#constructor_3}

Inicializa una nueva instancia de la clase [`Metafile`](../) a partir del flujo de datos especificado y un identificador de Windows a un contexto de dispositivo. /&gt;.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| stream | Stream | Un flujo que contiene los datos para este Metafile. |
| referenceHdc | IntPtr | Un identificador de Windows a un contexto de dispositivo del objeto Metafile. |

### Ver también

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr, EmfType) {#constructor_4}

Inicializa una nueva instancia de la clase [`Metafile`](../) a partir del flujo de datos especificado, un identificador de Windows a un contexto de dispositivo y una enumeración EmfType que especifica el formato del Metafile.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc, EmfType type)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| stream | Stream | Un flujo que contiene los datos para este Metafile. |
| referenceHdc | IntPtr | Un handle de Windows a un contexto de dispositivo. |
| tipo | EmfType | Un EmfType que especifica el formato del Metafile. |

### Ver también

* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) {#constructor_5}

Inicializa una nueva instancia de la clase [`Metafile`](../) a partir del flujo de datos especificado, un identificador de Windows a un contexto de dispositivo y una enumeración EmfType que especifica el formato del Metafile.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc, RectangleF frameRect, 
    MetafileFrameUnit frameUnit, EmfType type)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| stream | Stream | Un flujo que contiene los datos para este Metafile. |
| referenceHdc | IntPtr | Un handle de Windows a un contexto de dispositivo. |
| frameRect | RectangleF | Un rectángulo que representa el rectángulo que delimita el nuevo Metafile. |
| frameUnit | MetafileFrameUnit | Un MetafileFrameUnit que especifica la unidad de medida para frameRect. |
| tipo | EmfType | Un EmfType que especifica el formato del Metafile. |

### Ver también

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* enum [MetafileFrameUnit](../../metafileframeunit/)
* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)


