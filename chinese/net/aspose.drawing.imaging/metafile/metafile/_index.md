---
title: "Metafile.Metafile"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Metafile 构造函数。从指定的句柄初始化 Metafile 类的新实例。"
type: docs
weight: 10
url: /zh/net/aspose.drawing.imaging/metafile/metafile/
---
## Metafile(IntPtr, bool) {#constructor_1}

从指定的句柄初始化 [`Metafile`](../) 类的新实例。

```csharp
public Metafile(IntPtr henhmetafile, bool deleteEmf)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| henhmetafile | IntPtr | 指向增强型 metafile 的句柄。 |
| deleteEmf | Boolean | 当 Metafile 被删除时，若为 true 则删除增强型 metafile 句柄；否则为 false。 |

### 另请参阅

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(IntPtr, EmfType) {#constructor}

从指定的设备上下文句柄和指定的 EmfType 枚举（用于指定 Metafile 的格式）初始化 [`Metafile`](../) 类的新实例。

```csharp
public Metafile(IntPtr referenceHdc, EmfType emfType)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| referenceHdc | IntPtr | 指向设备上下文的句柄。 |
| emfType | EmfType | 指定 Metafile 格式的 EmfType。 |

### 另请参阅

* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(string) {#constructor_6}

从指定的文件名初始化 [`Metafile`](../) 类的新实例。

```csharp
public Metafile(string filename)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件名 | 字符串 | 表示用于创建新 Metafile 的文件名的 String。 |

### 另请参阅

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(string, IntPtr) {#constructor_7}

从指定的文件名初始化 [`Metafile`](../) 类的新实例。

```csharp
public Metafile(string filename, IntPtr referenceHdc)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件名 | 字符串 | 表示用于创建新 Metafile 的文件名的 String。 |
| referenceHdc | IntPtr | 指向设备上下文的 Windows 句柄。 |

### 另请参阅

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream) {#constructor_2}

从指定的数据流初始化一个新的 [`Metafile`](../) 类实例。

```csharp
public Metafile(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 流 | 流 | 用于创建新 Metafile 的流。 |

### 另请参阅

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr) {#constructor_3}

从指定的数据流和指向设备上下文的 Windows 句柄初始化一个新的 [`Metafile`](../) 类实例。 /&gt;。

```csharp
public Metafile(Stream stream, IntPtr referenceHdc)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 流 | 流 | 包含此 Metafile 数据的流。 |
| referenceHdc | IntPtr | 指向 Metafile 对象的设备上下文的 Windows 句柄。 |

### 另请参阅

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr, EmfType) {#constructor_4}

从指定的数据流、指向设备上下文的 Windows 句柄以及指定 Metafile 格式的 EmfType 枚举初始化一个新的 [`Metafile`](../) 类实例。

```csharp
public Metafile(Stream stream, IntPtr referenceHdc, EmfType type)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 流 | 流 | 包含此 Metafile 数据的流。 |
| referenceHdc | IntPtr | 指向设备上下文的 Windows 句柄。 |
| 类型 | EmfType | 指定 Metafile 格式的 EmfType。 |

### 另请参阅

* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) {#constructor_5}

从指定的数据流、指向设备上下文的 Windows 句柄以及指定 Metafile 格式的 EmfType 枚举初始化一个新的 [`Metafile`](../) 类实例。

```csharp
public Metafile(Stream stream, IntPtr referenceHdc, RectangleF frameRect, 
    MetafileFrameUnit frameUnit, EmfType type)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 流 | 流 | 包含此 Metafile 数据的流。 |
| referenceHdc | IntPtr | 指向设备上下文的 Windows 句柄。 |
| frameRect | RectangleF | 表示界定新 Metafile 的矩形的 Rectangle。 |
| frameUnit | MetafileFrameUnit | 指定 frameRect 测量单位的 MetafileFrameUnit。 |
| 类型 | EmfType | 指定 Metafile 格式的 EmfType。 |

### 另请参阅

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* enum [MetafileFrameUnit](../../metafileframeunit/)
* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)


