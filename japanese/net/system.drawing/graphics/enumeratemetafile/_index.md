---
title: "Graphics メソッド。指定された Metafile のレコードを 1 つずつ、指定された画像属性を使用して指定されたポイントに表示するコールバック メソッドに送信します。"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された画像属性を使用して指定されたポイントに表示するコールバック メソッドに送信します。"
type: docs
weight: 460
url: /ja/net/system.drawing/graphics/enumeratemetafile/
---
## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_8}

列挙するための [`Metafile`](../../../system.drawing.imaging/metafile/)。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destPoint | PointF | メタファイルのレコードが送られるメソッドを指定する [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) デリゲート。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |
| imageAttr | ImageAttributes | 指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定されたポイントに表示するコールバック メソッドに送信します。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_7}

指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された平行四辺形に表示するコールバック メソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destPoint | PointF | メタファイルのレコードが送られるメソッドを指定する [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) デリゲート。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc) {#enumeratemetafile_12}

描画されたメタファイルのサイズと位置を決定する平行四辺形を定義する 3 つの [`PointF`](../../pointf/) 構造体の配列。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destPoints | PointF[] | 描画されたメタファイルの左上隅の位置を指定する [`Point`](../../point/) 構造体。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc) {#enumeratemetafile}

指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された平行四辺形に表示するコールバック メソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destPoint | Point | 指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された矩形に表示するコールバック メソッドに送信します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_1}

指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された平行四辺形に表示するコールバック メソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destPoint | Point | 指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された矩形に表示するコールバック メソッドに送信します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_2}

列挙するための [`Metafile`](../../../system.drawing.imaging/metafile/)。

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destPoint | Point | 指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された矩形に表示するコールバック メソッドに送信します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |
| imageAttr | ImageAttributes | 指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定されたポイントに表示するコールバック メソッドに送信します。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc) {#enumeratemetafile_30}

指定された[`Metafile`](../../../system.drawing.imaging/metafile/)のレコードを1つずつ、指定された矩形に表示するためのコールバックメソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、描画されたメタファイルの位置とサイズを指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_31}

指定された[`Metafile`](../../../system.drawing.imaging/metafile/)のレコードを1つずつ、指定された矩形に表示するためのコールバックメソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、描画されたメタファイルの位置とサイズを指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_32}

指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを、1 つずつ、指定された画像属性を使用して指定された矩形に表示するコールバック メソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、描画されたメタファイルの位置とサイズを指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |
| imageAttr | ImageAttributes | 指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定されたポイントに表示するコールバック メソッドに送信します。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc) {#enumeratemetafile_24}

指定された[`Metafile`](../../../system.drawing.imaging/metafile/)のレコードを1つずつ、指定された矩形に表示するためのコールバックメソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, EnumerateMetafileProc callback)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、描画されたメタファイルの位置とサイズを指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc) {#enumeratemetafile_6}

指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された平行四辺形に表示するコールバック メソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destPoint | PointF | メタファイルのレコードが送られるメソッドを指定する [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) デリゲート。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_13}

描画されたメタファイルのサイズと位置を決定する平行四辺形を定義する 3 つの [`PointF`](../../pointf/) 構造体の配列。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destPoints | PointF[] | 描画されたメタファイルの左上隅の位置を指定する [`Point`](../../point/) 構造体。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_19}

描画されたメタファイルのサイズと位置を決定する平行四辺形を定義する 3 つの [`PointF`](../../pointf/) 構造体の配列。

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destPoints | Point[] | 描画されたメタファイルのサイズと位置を決定する平行四辺形を定義する、3 つの [`Point`](../../point/) 構造体の配列。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc) {#enumeratemetafile_18}

描画されたメタファイルのサイズと位置を決定する平行四辺形を定義する 3 つの [`PointF`](../../pointf/) 構造体の配列。

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, EnumerateMetafileProc callback)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destPoints | Point[] | 描画されたメタファイルのサイズと位置を決定する平行四辺形を定義する、3 つの [`Point`](../../point/) 構造体の配列。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_23}

選択された矩形内のレコードを、[`Metafile`](../../../system.drawing.imaging/metafile/) から 1 つずつ、指定された画像属性を使用して指定された平行四辺形に表示するコールバック メソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destPoints | Point[] | 描画されたメタファイルのサイズと位置を決定する平行四辺形を定義する、3 つの [`Point`](../../point/) 構造体の配列。 |
| srcRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| unit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |
| imageAttr | ImageAttributes | 指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定されたポイントに表示するコールバック メソッドに送信します。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_22}

選択された矩形内のレコードを、[`Metafile`](../../../system.drawing.imaging/metafile/) から 1 つずつ、指定された平行四辺形に表示するコールバック メソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destPoints | Point[] | 描画されたメタファイルのサイズと位置を決定する平行四辺形を定義する、3 つの [`Point`](../../point/) 構造体の配列。 |
| srcRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| srcUnit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_21}

選択された矩形内のレコードを、[`Metafile`](../../../system.drawing.imaging/metafile/) から 1 つずつ、指定された平行四辺形に表示するコールバック メソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destPoints | Point[] | 描画されたメタファイルのサイズと位置を決定する平行四辺形を定義する、3 つの [`Point`](../../point/) 構造体の配列。 |
| srcRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| srcUnit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_17}

選択された矩形内のレコードを、[`Metafile`](../../../system.drawing.imaging/metafile/) から 1 つずつ、指定された画像属性を使用して指定された平行四辺形に表示するコールバック メソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destPoints | PointF[] | 描画されたメタファイルの左上隅の位置を指定する [`Point`](../../point/) 構造体。 |
| srcRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| unit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |
| imageAttr | ImageAttributes | 指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定されたポイントに表示するコールバック メソッドに送信します。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_16}

選択された矩形内のレコードを、[`Metafile`](../../../system.drawing.imaging/metafile/) から 1 つずつ、指定された平行四辺形に表示するコールバック メソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destPoints | PointF[] | 描画されたメタファイルの左上隅の位置を指定する [`Point`](../../point/) 構造体。 |
| srcRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| srcUnit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_15}

選択された矩形内のレコードを、S[`Metafile`](../../../system.drawing.imaging/metafile/) から 1 つずつ、指定された平行四辺形に表示するコールバック メソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destPoints | PointF[] | 描画されたメタファイルの左上隅の位置を指定する [`Point`](../../point/) 構造体。 |
| srcRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| srcUnit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_29}

選択された矩形からのレコードを、[`Metafile`](../../../system.drawing.imaging/metafile/) で 1 つずつ、指定された画像属性を使用して指定された矩形に表示するコールバック メソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、描画されたメタファイルの位置とサイズを指定します。 |
| srcRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| unit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |
| imageAttr | ImageAttributes | 指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定されたポイントに表示するコールバック メソッドに送信します。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_28}

選択された矩形からのレコードを、[`Metafile`](../../../system.drawing.imaging/metafile/) で 1 つずつ、指定された矩形に表示するコールバック メソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、描画されたメタファイルの位置とサイズを指定します。 |
| srcRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| srcUnit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_27}

選択された矩形からのレコードを、[`Metafile`](../../../system.drawing.imaging/metafile/) で 1 つずつ、指定された矩形に表示するコールバック メソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、描画されたメタファイルの位置とサイズを指定します。 |
| srcRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| srcUnit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_14}

指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを、1 つずつ、指定された画像属性を使用して指定された平行四辺形に表示するコールバック メソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destPoints | PointF[] | 描画されたメタファイルの左上隅の位置を指定する [`Point`](../../point/) 構造体。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |
| imageAttr | ImageAttributes | 指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定されたポイントに表示するコールバック メソッドに送信します。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_35}

選択された矩形からのレコードを、[`Metafile`](../../../system.drawing.imaging/metafile/) で 1 つずつ、指定された画像属性を使用して指定された矩形に表示するコールバック メソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、描画されたメタファイルの位置とサイズを指定します。 |
| srcRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| unit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |
| imageAttr | ImageAttributes | 指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定されたポイントに表示するコールバック メソッドに送信します。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_33}

選択された矩形からのレコードを、[`Metafile`](../../../system.drawing.imaging/metafile/) で 1 つずつ、指定された矩形に表示するコールバック メソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、描画されたメタファイルの位置とサイズを指定します。 |
| srcRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| srcUnit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_5}

選択された矩形からのレコードを、[`Metafile`](../../../system.drawing.imaging/metafile/) で 1 つずつ、指定された画像属性を使用して指定されたポイントに表示するコールバック メソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destPoint | Point | 指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された矩形に表示するコールバック メソッドに送信します。 |
| srcRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| unit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |
| imageAttr | ImageAttributes | 指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定されたポイントに表示するコールバック メソッドに送信します。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_4}

選択された矩形からのレコードを、[`Metafile`](../../../system.drawing.imaging/metafile/) で 1 つずつ、指定されたポイントに表示するコールバック メソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destPoint | Point | 指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された矩形に表示するコールバック メソッドに送信します。 |
| srcRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| srcUnit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_3}

選択された矩形からのレコードを、[`Metafile`](../../../system.drawing.imaging/metafile/) で 1 つずつ、指定されたポイントに表示するコールバック メソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destPoint | Point | 指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定された矩形に表示するコールバック メソッドに送信します。 |
| srcRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| srcUnit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_25}

指定された[`Metafile`](../../../system.drawing.imaging/metafile/)のレコードを1つずつ、指定された矩形に表示するためのコールバックメソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destRect | Rectangle | `[`RectangleF`](../../rectanglef/)` 構造体は、描画されたメタファイルの位置とサイズを指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_11}

選択された矩形からのレコードを、[`Metafile`](../../../system.drawing.imaging/metafile/) で 1 つずつ、指定された画像属性を使用して指定されたポイントに表示するコールバック メソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destPoint | PointF | メタファイルのレコードが送られるメソッドを指定する [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) デリゲート。 |
| srcRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| unit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |
| imageAttr | ImageAttributes | 指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定されたポイントに表示するコールバック メソッドに送信します。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_10}

選択された矩形からのレコードを、[`Metafile`](../../../system.drawing.imaging/metafile/) で 1 つずつ、指定されたポイントに表示するコールバック メソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destPoint | PointF | メタファイルのレコードが送られるメソッドを指定する [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) デリゲート。 |
| srcRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| srcUnit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_9}

選択された矩形からのレコードを、[`Metafile`](../../../system.drawing.imaging/metafile/) で 1 つずつ、指定されたポイントに表示するコールバック メソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destPoint | PointF | メタファイルのレコードが送られるメソッドを指定する [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) デリゲート。 |
| srcRect | RectangleF | System.Drawing.RectangleF 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| srcUnit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_20}

指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを、1 つずつ、指定された画像属性を使用して指定された平行四辺形に表示するコールバック メソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destPoints | Point[] | 描画されたメタファイルのサイズと位置を決定する平行四辺形を定義する、3 つの [`Point`](../../point/) 構造体の配列。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |
| imageAttr | ImageAttributes | 指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定されたポイントに表示するコールバック メソッドに送信します。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_34}

選択された矩形からのレコードを、[`Metafile`](../../../system.drawing.imaging/metafile/) で 1 つずつ、指定された矩形に表示するコールバック メソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、描画されたメタファイルの位置とサイズを指定します。 |
| srcRect | RectangleF | `[`RectangleF`](../../rectanglef/)` 構造体は、メタファイルの左上隅を基準として描画する領域を指定します。 |
| srcUnit | GraphicsUnit | `[`GraphicsUnit`](../../graphicsunit/)` 列挙体のメンバーで、*srcRect* パラメータで指定された矩形が含むメタファイルの部分を決定するために使用される測定単位を指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_26}

指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを、1 つずつ、指定された画像属性を使用して指定された矩形に表示するコールバック メソッドに送信します。

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| metafile | Metafile | 描画されたメタファイルの左上隅の位置を指定する [`PointF`](../../pointf/) 構造体。 |
| destRect | Rectangle | `[`Rectangle`](../../rectangle/)` 構造体は、描画されたメタファイルの位置とサイズを指定します。 |
| callback | EnumerateMetafileProc | 必要だが無視される内部ポインタ。このパラメータには Zero を渡すことができます。 |
| callbackData | IntPtr | 描画された画像の画像属性情報を指定する [`ImageAttributes`](../../../system.drawing.imaging/imageattributes/)。 |
| imageAttr | ImageAttributes | 指定された [`Metafile`](../../../system.drawing.imaging/metafile/) のレコードを 1 つずつ、指定されたポイントに表示するコールバック メソッドに送信します。 |

### 参照

* class [Metafile](../../../system.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../system.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)


