---
title: "Metafile.Metafile"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Конструктор Metafile. Инициализирует новый экземпляр класса Metafile из указанного дескриптора."
type: docs
weight: 10
url: /ru/net/aspose.drawing.imaging/metafile/metafile/
---
## Metafile(IntPtr, bool) {#constructor_1}

Инициализирует новый экземпляр класса [`Metafile`](../) из указанного дескриптора.

```csharp
public Metafile(IntPtr henhmetafile, bool deleteEmf)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| henhmetafile | IntPtr | Дескриптор расширенного метафайла. |
| deleteEmf | Boolean | true, чтобы удалить дескриптор расширенного метафайла при удалении Metafile; иначе false. |

### См. также

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(IntPtr, EmfType) {#constructor}

Инициализирует новый экземпляр класса [`Metafile`](../) из указанного дескриптора контекста устройства и перечисления EmfType, которое определяет формат Metafile.

```csharp
public Metafile(IntPtr referenceHdc, EmfType emfType)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| referenceHdc | IntPtr | Дескриптор контекста устройства. |
| emfType | EmfType | EmfType, определяющий формат Metafile. |

### См. также

* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(string) {#constructor_6}

Инициализирует новый экземпляр класса [`Metafile`](../) из указанного имени файла.

```csharp
public Metafile(string filename)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filename | String | Строка, представляющая имя файла, из которого будет создан новый Metafile. |

### См. также

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(string, IntPtr) {#constructor_7}

Инициализирует новый экземпляр класса [`Metafile`](../) из указанного имени файла.

```csharp
public Metafile(string filename, IntPtr referenceHdc)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filename | String | Строка, представляющая имя файла, из которого будет создан новый Metafile. |
| referenceHdc | IntPtr | Дескриптор Windows контекста устройства. |

### См. также

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream) {#constructor_2}

Инициализирует новый экземпляр класса [`Metafile`](../) из указанного потока данных.

```csharp
public Metafile(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | Stream | Поток, из которого будет создан новый Metafile. |

### См. также

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr) {#constructor_3}

Инициализирует новый экземпляр класса [`Metafile`](../) из указанного потока данных и дескриптора Windows к контексту устройства. /&gt;.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | Stream | Поток, содержащий данные для этого Metafile. |
| referenceHdc | IntPtr | Дескриптор Windows к контексту устройства объекта Metafile. |

### См. также

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr, EmfType) {#constructor_4}

Инициализирует новый экземпляр класса [`Metafile`](../) из указанного потока данных, дескриптора Windows к контексту устройства и перечисления EmfType, которое указывает формат Metafile.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc, EmfType type)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | Stream | Поток, содержащий данные для этого Metafile. |
| referenceHdc | IntPtr | Дескриптор Windows контекста устройства. |
| тип | EmfType | EmfType, определяющий формат Metafile. |

### См. также

* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) {#constructor_5}

Инициализирует новый экземпляр класса [`Metafile`](../) из указанного потока данных, дескриптора Windows к контексту устройства и перечисления EmfType, которое указывает формат Metafile.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc, RectangleF frameRect, 
    MetafileFrameUnit frameUnit, EmfType type)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | Stream | Поток, содержащий данные для этого Metafile. |
| referenceHdc | IntPtr | Дескриптор Windows контекста устройства. |
| frameRect | RectangleF | Rectangle, представляющий прямоугольник, ограничивающий новый Metafile. |
| frameUnit | MetafileFrameUnit | MetafileFrameUnit, указывающий единицу измерения для frameRect. |
| тип | EmfType | EmfType, определяющий формат Metafile. |

### См. также

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* enum [MetafileFrameUnit](../../metafileframeunit/)
* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)


