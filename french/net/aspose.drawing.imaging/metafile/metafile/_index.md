---
title: "Metafile.Metafile"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Constructeur Metafile. Initialise une nouvelle instance de la classe Metafile à partir du handle spécifié."
type: docs
weight: 10
url: /fr/net/aspose.drawing.imaging/metafile/metafile/
---
## Metafile(IntPtr, bool) {#constructor_1}

Initialise une nouvelle instance de la classe [`Metafile`](../) à partir du handle spécifié.

```csharp
public Metafile(IntPtr henhmetafile, bool deleteEmf)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| henhmetafile | IntPtr | Un handle vers un métafichier amélioré. |
| deleteEmf | Boolean | true pour supprimer le handle du métafichier amélioré lorsque le Metafile est supprimé ; sinon, false. |

### Voir aussi

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(IntPtr, EmfType) {#constructor}

Initialise une nouvelle instance de la classe [`Metafile`](../) à partir du handle spécifié vers un contexte de périphérique et d'une énumération EmfType qui spécifie le format du Metafile.

```csharp
public Metafile(IntPtr referenceHdc, EmfType emfType)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| referenceHdc | IntPtr | Le handle vers un contexte de périphérique. |
| emfType | EmfType | Un EmfType qui spécifie le format du Metafile. |

### Voir aussi

* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(string) {#constructor_6}

Initialise une nouvelle instance de la classe [`Metafile`](../) à partir du nom de fichier spécifié.

```csharp
public Metafile(string filename)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| filename | String | Une chaîne qui représente le nom de fichier à partir duquel créer le nouveau Metafile. |

### Voir aussi

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(string, IntPtr) {#constructor_7}

Initialise une nouvelle instance de la classe [`Metafile`](../) à partir du nom de fichier spécifié.

```csharp
public Metafile(string filename, IntPtr referenceHdc)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| filename | String | Une chaîne qui représente le nom de fichier à partir duquel créer le nouveau Metafile. |
| referenceHdc | IntPtr | Un handle Windows vers un contexte de périphérique. |

### Voir aussi

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream) {#constructor_2}

Initialise une nouvelle instance de la classe [`Metafile`](../) à partir du flux de données spécifié.

```csharp
public Metafile(Stream stream)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| flux | Flux | Le flux à partir duquel créer le nouveau Metafile. |

### Voir aussi

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr) {#constructor_3}

Initialise une nouvelle instance de la classe [`Metafile`](../) à partir du flux de données spécifié et d'un handle Windows vers un contexte de périphérique. /&gt;.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| flux | Flux | Un flux qui contient les données de ce Metafile. |
| referenceHdc | IntPtr | Un handle Windows vers un contexte de périphérique de l'objet Metafile. |

### Voir aussi

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr, EmfType) {#constructor_4}

Initialise une nouvelle instance de la classe [`Metafile`](../) à partir du flux de données spécifié, d'un handle Windows vers un contexte de périphérique, et d'une énumération EmfType qui spécifie le format du Metafile.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc, EmfType type)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| flux | Flux | Un flux qui contient les données de ce Metafile. |
| referenceHdc | IntPtr | Un handle Windows vers un contexte de périphérique. |
| type | EmfType | Un EmfType qui spécifie le format du Metafile. |

### Voir aussi

* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) {#constructor_5}

Initialise une nouvelle instance de la classe [`Metafile`](../) à partir du flux de données spécifié, d'un handle Windows vers un contexte de périphérique, et d'une énumération EmfType qui spécifie le format du Metafile.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc, RectangleF frameRect, 
    MetafileFrameUnit frameUnit, EmfType type)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| flux | Flux | Un flux qui contient les données de ce Metafile. |
| referenceHdc | IntPtr | Un handle Windows vers un contexte de périphérique. |
| frameRect | RectangleF | Un rectangle qui représente le rectangle qui délimite le nouveau Metafile. |
| frameUnit | MetafileFrameUnit | Un MetafileFrameUnit qui spécifie l'unité de mesure pour frameRect. |
| type | EmfType | Un EmfType qui spécifie le format du Metafile. |

### Voir aussi

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* enum [MetafileFrameUnit](../../metafileframeunit/)
* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)


