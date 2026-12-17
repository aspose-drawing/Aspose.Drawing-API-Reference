---
title: "Bitmap.Bitmap"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Bitmap 构造函数。使用指定的大小初始化 Bitmap 类的新实例。"
type: docs
weight: 10
url: /zh/net/aspose.drawing/bitmap/bitmap/
---
## Bitmap(int, int) {#constructor_3}

使用指定的大小初始化 [`Bitmap`](../) 类的新实例。

```csharp
public Bitmap(int width, int height)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| width | Int32 | 新 Bitmap 的宽度（以像素为单位）。 |
| height | Int32 | 新 Bitmap 的高度（以像素为单位）。 |

## 备注

目前唯一受支持的内部位图格式等同于 `PixelFormat.Format32bppPArgb`。

### 另请参阅

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string) {#constructor_8}

从指定的文件初始化一个新的 [`Bitmap`](../) 类实例。

```csharp
public Bitmap(string filename)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件名 | 字符串 | 位图文件的名称。 |

### 另请参阅

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string, bool) {#constructor_9}

从指定的文件初始化一个新的 [`Bitmap`](../) 类实例。

```csharp
public Bitmap(string filename, bool useIcm)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件名 | 字符串 | 位图文件的名称。 |
| useIcm | Boolean | `true` 表示对该 Bitmap 使用颜色校正；否则为 `false`。 |

### 另请参阅

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream) {#constructor_6}

从指定的数据流初始化一个新的 [`Bitmap`](../) 类实例。

```csharp
public Bitmap(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 流 | 流 | 用于加载图像的数据流。 |

### 另请参阅

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream, bool) {#constructor_7}

从指定的数据流初始化一个新的 [`Bitmap`](../) 类实例。

```csharp
public Bitmap(Stream stream, bool useIcm)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 流 | 流 | 用于加载图像的数据流。 |
| useIcm | Boolean | `true` 表示对该 Bitmap 使用颜色校正；否则为 `false`。 |

### 另请参阅

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, PixelFormat) {#constructor_4}

使用指定的尺寸和格式初始化一个新的 [`Bitmap`](../) 类实例。

```csharp
public Bitmap(int width, int height, PixelFormat format)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| width | Int32 | 新 Bitmap 的宽度（以像素为单位）。 |
| height | Int32 | 新 Bitmap 的高度（以像素为单位）。 |
| 格式 | PixelFormat | 新 Bitmap 的 PixelFormat 枚举。 |

### 另请参阅

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, int, PixelFormat, int[]) {#constructor_5}

使用指定的尺寸和像素数据初始化一个新的 [`Bitmap`](../) 类实例。

```csharp
public Bitmap(int width, int height, int stride, PixelFormat format, int[] data)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| width | Int32 | 新 Bitmap 的宽度（以像素为单位）。 |
| height | Int32 | 新 Bitmap 的高度（以像素为单位）。 |
| stride | Int32 | 每条扫描线起始之间的字节偏移量，必须是四的倍数。 |
| 格式 | PixelFormat | 新 Bitmap 的 PixelFormat 枚举。 |
| data | Int32[] | 像素数据。 |

### 另请参阅

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image) {#constructor}

从指定的现有图像初始化一个新的 [`Bitmap`](../) 类实例。

```csharp
public Bitmap(Image original)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| original | Image | 用于创建新 Bitmap 的 Image。 |

### 另请参阅

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, Size) {#constructor_1}

从指定的现有图像（按指定尺寸缩放）初始化一个新的 [`Bitmap`](../) 类实例。

```csharp
public Bitmap(Image original, Size newSize)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| original | Image | 用于创建新 Bitmap 的 Image |
| newSize | Size | 表示新 Bitmap 大小的 Size 结构。 |

### 另请参阅

* class [Image](../../image/)
* struct [Size](../../size/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, int, int) {#constructor_2}

从指定的现有图像（按指定尺寸缩放）初始化一个新的 [`Bitmap`](../) 类实例。

```csharp
public Bitmap(Image original, int width, int height)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| original | Image | 用于创建新 Bitmap 的 Image。 |
| width | Int32 | 新 Bitmap 的宽度（以像素为单位）。 |
| height | Int32 | 新 Bitmap 的高度（以像素为单位）。 |

### 另请参阅

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


