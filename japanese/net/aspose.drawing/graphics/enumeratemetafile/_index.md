---
title: "Graphics メソッド。指定された Metafile のレコードを 1 つずつ、指定された画像属性を使用して指定されたポイントに表示するコールバック メソッドに送信します。"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された画像属性を使用して指定されたポイントに表示するコールバック メソッドに送信します。"
type: docs
weight: 460
url: /ja/net/aspose.drawing/graphics/enumeratemetafile/
---
## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_11}

指定された [`Metafile`](../../../aspose.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された画像属性を使用して指定された点に表示するコールバックメソッドに送ります。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoint | PointF | メタファイルのレコードが送られるメソッドを指定する [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) デリゲート。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |
| imageAttr | ImageAttributes | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_10}

指定された [`Metafile`](../../../aspose.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された点に表示するコールバックメソッドに送ります。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoint | PointF | メタファイルのレコードが送られるメソッドを指定する [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) デリゲート。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc) {#enumeratemetafile_15}

指定された [`Metafile`](../../../aspose.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された平行四辺形に表示するコールバックメソッドに送ります。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoints | PointF[] | 描画されたメタファイルの左上隅の位置を指定する [`Point`](../../point/) 構造体。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc) {#enumeratemetafile_3}

指定された [`Metafile`](../../../aspose.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された点に表示するコールバックメソッドに送ります。

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoint | Point | 指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された矩形に表示するコールバック メソッドに送信します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_4}

指定された [`Metafile`](../../../aspose.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された点に表示するコールバックメソッドに送ります。

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoint | Point | 指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された矩形に表示するコールバック メソッドに送信します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_5}

指定された [`Metafile`](../../../aspose.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された画像属性を使用して指定された点に表示するコールバックメソッドに送ります。

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoint | Point | 指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された矩形に表示するコールバック メソッドに送信します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |
| imageAttr | ImageAttributes | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc) {#enumeratemetafile_33}

指定された [`Metafile`](../../../aspose.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された矩形に表示するコールバックメソッドに送ります。

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、描画されたメタファイルの位置とサイズを指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_34}

指定された [`Metafile`](../../../aspose.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された矩形に表示するコールバックメソッドに送ります。

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、描画されたメタファイルの位置とサイズを指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_35}

指定された [`Metafile`](../../../aspose.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された画像属性を使用して指定された矩形に表示するコールバックメソッドに送ります。

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、描画されたメタファイルの位置とサイズを指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |
| imageAttr | ImageAttributes | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc) {#enumeratemetafile_27}

指定された [`Metafile`](../../../aspose.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された矩形に表示するコールバックメソッドに送ります。

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, EnumerateMetafileProc callback)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、描画されたメタファイルの位置とサイズを指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc) {#enumeratemetafile_9}

指定された [`Metafile`](../../../aspose.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された点に表示するコールバックメソッドに送ります。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoint | PointF | メタファイルのレコードが送られるメソッドを指定する [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) デリゲート。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_16}

指定された [`Metafile`](../../../aspose.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された平行四辺形に表示するコールバックメソッドに送ります。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoints | PointF[] | 描画されたメタファイルの左上隅の位置を指定する [`Point`](../../point/) 構造体。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_22}

指定された [`Metafile`](../../../aspose.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された平行四辺形に表示するコールバックメソッドに送ります。

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoints | Point[] | 描画されたメタファイルのサイズと位置を決定する平行四辺形を定義する、3 つの [`Point`](../../point/) 構造体の配列。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc) {#enumeratemetafile_21}

指定された [`Metafile`](../../../aspose.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された平行四辺形に表示するコールバックメソッドに送ります。

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, EnumerateMetafileProc callback)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoints | Point[] | 描画されたメタファイルのサイズと位置を決定する平行四辺形を定義する、3 つの [`Point`](../../point/) 構造体の配列。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_20}

[`Metafile`](../../../aspose.drawing.imaging/metafile/) から選択された矩形のレコードを 1 つずつ、指定された画像属性を使用して指定された平行四辺形に表示するコールバックメソッドに送ります。

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoints | Point[] | 描画されたメタファイルのサイズと位置を決定する平行四辺形を定義する、3 つの [`Point`](../../point/) 構造体の配列。 |
| srcRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| unit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |
| imageAttr | ImageAttributes | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_19}

[`Metafile`](../../../aspose.drawing.imaging/metafile/) から選択された矩形のレコードを 1 つずつ、指定された平行四辺形に表示するコールバックメソッドに送ります。

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoints | Point[] | 描画されたメタファイルのサイズと位置を決定する平行四辺形を定義する、3 つの [`Point`](../../point/) 構造体の配列。 |
| srcRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| srcUnit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_18}

[`Metafile`](../../../aspose.drawing.imaging/metafile/) から選択された矩形のレコードを 1 つずつ、指定された平行四辺形に表示するコールバックメソッドに送ります。

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoints | Point[] | 描画されたメタファイルのサイズと位置を決定する平行四辺形を定義する、3 つの [`Point`](../../point/) 構造体の配列。 |
| srcRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| srcUnit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_14}

[`Metafile`](../../../aspose.drawing.imaging/metafile/) から選択された矩形のレコードを 1 つずつ、指定された画像属性を使用して指定された平行四辺形に表示するコールバックメソッドに送ります。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoints | PointF[] | 描画されたメタファイルの左上隅の位置を指定する [`Point`](../../point/) 構造体。 |
| srcRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| unit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |
| imageAttr | ImageAttributes | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_13}

[`Metafile`](../../../aspose.drawing.imaging/metafile/) から選択された矩形のレコードを 1 つずつ、指定された平行四辺形に表示するコールバックメソッドに送ります。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoints | PointF[] | 描画されたメタファイルの左上隅の位置を指定する [`Point`](../../point/) 構造体。 |
| srcRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| srcUnit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_12}

選択された矩形のレコードを S[`Metafile`](../../../aspose.drawing.imaging/metafile/) から 1 つずつ、指定された平行四辺形に表示するコールバックメソッドに送ります。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoints | PointF[] | 描画されたメタファイルの左上隅の位置を指定する [`Point`](../../point/) 構造体。 |
| srcRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| srcUnit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_26}

[`Metafile`](../../../aspose.drawing.imaging/metafile/) から選択された矩形のレコードを 1 つずつ、指定された画像属性を使用して指定された矩形に表示するコールバックメソッドに送ります。

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、描画されたメタファイルの位置とサイズを指定します。 |
| srcRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| unit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |
| imageAttr | ImageAttributes | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_25}

選択された矩形のレコードを [`Metafile`](../../../aspose.drawing.imaging/metafile/) から、1 回ずつ、コールバック メソッドに送信して、指定された矩形に表示します。

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、描画されたメタファイルの位置とサイズを指定します。 |
| srcRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| srcUnit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_24}

選択された矩形のレコードを [`Metafile`](../../../aspose.drawing.imaging/metafile/) から、1 回ずつ、コールバック メソッドに送信して、指定された矩形に表示します。

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、描画されたメタファイルの位置とサイズを指定します。 |
| srcRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| srcUnit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_17}

指定された [`Metafile`](../../../aspose.drawing.imaging/metafile/) のレコードを 1 つずつ コールバック メソッドに送信し、指定された平行四辺形に、指定された画像属性を使用して表示します。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoints | PointF[] | 描画されたメタファイルの左上隅の位置を指定する [`Point`](../../point/) 構造体。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |
| imageAttr | ImageAttributes | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_32}

[`Metafile`](../../../aspose.drawing.imaging/metafile/) から選択された矩形のレコードを 1 つずつ、指定された画像属性を使用して指定された矩形に表示するコールバックメソッドに送ります。

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、描画されたメタファイルの位置とサイズを指定します。 |
| srcRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| unit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |
| imageAttr | ImageAttributes | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_30}

選択された矩形のレコードを [`Metafile`](../../../aspose.drawing.imaging/metafile/) から、1 回ずつ、コールバック メソッドに送信して、指定された矩形に表示します。

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、描画されたメタファイルの位置とサイズを指定します。 |
| srcRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| srcUnit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_2}

選択された矩形のレコードを [`Metafile`](../../../aspose.drawing.imaging/metafile/) から 1 つずつ コールバック メソッドに送信し、指定されたポイントに、指定された画像属性を使用して表示します。

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoint | Point | 指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された矩形に表示するコールバック メソッドに送信します。 |
| srcRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| unit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |
| imageAttr | ImageAttributes | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_1}

選択された矩形のレコードを [`Metafile`](../../../aspose.drawing.imaging/metafile/) から 1 つずつ コールバック メソッドに送信し、指定されたポイントに表示します。

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoint | Point | 指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された矩形に表示するコールバック メソッドに送信します。 |
| srcRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| srcUnit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile}

選択された矩形のレコードを [`Metafile`](../../../aspose.drawing.imaging/metafile/) から 1 つずつ コールバック メソッドに送信し、指定されたポイントに表示します。

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoint | Point | 指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された矩形に表示するコールバック メソッドに送信します。 |
| srcRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| srcUnit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_28}

指定された [`Metafile`](../../../aspose.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された矩形に表示するコールバックメソッドに送ります。

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destRect | Rectangle | `[`RectangleF`](../../rectanglef/)` 構造体は、描画されたメタファイルの位置とサイズを指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_8}

選択された矩形のレコードを [`Metafile`](../../../aspose.drawing.imaging/metafile/) から 1 つずつ コールバック メソッドに送信し、指定されたポイントに、指定された画像属性を使用して表示します。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoint | PointF | メタファイルのレコードが送られるメソッドを指定する [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) デリゲート。 |
| srcRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| unit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |
| imageAttr | ImageAttributes | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_7}

選択された矩形のレコードを [`Metafile`](../../../aspose.drawing.imaging/metafile/) から 1 つずつ コールバック メソッドに送信し、指定されたポイントに表示します。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoint | PointF | メタファイルのレコードが送られるメソッドを指定する [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) デリゲート。 |
| srcRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| srcUnit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_6}

選択された矩形のレコードを [`Metafile`](../../../aspose.drawing.imaging/metafile/) から 1 つずつ コールバック メソッドに送信し、指定されたポイントに表示します。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoint | PointF | メタファイルのレコードが送られるメソッドを指定する [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) デリゲート。 |
| srcRect | RectangleF | System.Drawing.RectangleF 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| srcUnit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_23}

指定された [`Metafile`](../../../aspose.drawing.imaging/metafile/) のレコードを 1 つずつ コールバック メソッドに送信し、指定された平行四辺形に、指定された画像属性を使用して表示します。

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destPoints | Point[] | 描画されたメタファイルのサイズと位置を決定する平行四辺形を定義する、3 つの [`Point`](../../point/) 構造体の配列。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |
| imageAttr | ImageAttributes | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_31}

選択された矩形のレコードを [`Metafile`](../../../aspose.drawing.imaging/metafile/) から、1 回ずつ、コールバック メソッドに送信して、指定された矩形に表示します。

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、描画されたメタファイルの位置とサイズを指定します。 |
| srcRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| srcUnit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_29}

指定された [`Metafile`](../../../aspose.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された画像属性を使用して指定された矩形に表示するコールバックメソッドに送ります。

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 列挙する [`Metafile`](../../../aspose.drawing.imaging/metafile/)。 |
| destRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、描画されたメタファイルの位置とサイズを指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |
| imageAttr | ImageAttributes | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


