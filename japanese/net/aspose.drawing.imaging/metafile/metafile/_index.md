---
title: "Metafile.Metafile"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Metafile コンストラクタ。指定されたハンドルから Metafile クラスの新しいインスタンスを初期化します。"
type: docs
weight: 10
url: /ja/net/aspose.drawing.imaging/metafile/metafile/
---
## Metafile(IntPtr, bool) {#constructor_1}

指定されたハンドルから [`Metafile`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Metafile(IntPtr henhmetafile, bool deleteEmf)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| henhmetafile | IntPtr | 拡張メタファイルへのハンドル。 |
| deleteEmf | Boolean | Metafile が削除されるときに拡張メタファイルのハンドルを削除する場合は true、そうでない場合は false。 |

### 参照

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(IntPtr, EmfType) {#constructor}

指定されたデバイスコンテキストへのハンドルと、Metafile の形式を指定する EmfType 列挙体から、[`Metafile`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Metafile(IntPtr referenceHdc, EmfType emfType)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| referenceHdc | IntPtr | デバイスコンテキストへのハンドルです。 |
| emfType | EmfType | Metafile の形式を指定する EmfType です。 |

### 参照

* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(string) {#constructor_6}

指定されたファイル名から、[`Metafile`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Metafile(string filename)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| filename | String | 新しい Metafile を作成するファイル名を表す文字列です。 |

### 参照

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(string, IntPtr) {#constructor_7}

指定されたファイル名から、[`Metafile`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Metafile(string filename, IntPtr referenceHdc)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| filename | String | 新しい Metafile を作成するファイル名を表す文字列です。 |
| referenceHdc | IntPtr | デバイスコンテキストへの Windows ハンドルです。 |

### 参照

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream) {#constructor_2}

指定されたデータストリームから、[`Metafile`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Metafile(Stream stream)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| stream | Stream | 新しい Metafile を作成する元となるストリームです。 |

### 参照

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr) {#constructor_3}

指定されたデータストリームとデバイスコンテキストへの Windows ハンドルから、[`Metafile`](../) クラスの新しいインスタンスを初期化します。 /&gt;.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| stream | Stream | この Metafile のデータを含むストリームです。 |
| referenceHdc | IntPtr | Metafile オブジェクトのデバイスコンテキストへの Windows ハンドルです。 |

### 参照

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr, EmfType) {#constructor_4}

指定されたデータストリーム、デバイスコンテキストへの Windows ハンドル、および Metafile の形式を指定する EmfType 列挙体から、[`Metafile`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Metafile(Stream stream, IntPtr referenceHdc, EmfType type)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| stream | Stream | この Metafile のデータを含むストリームです。 |
| referenceHdc | IntPtr | デバイスコンテキストへの Windows ハンドルです。 |
| type | EmfType | Metafile の形式を指定する EmfType です。 |

### 参照

* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) {#constructor_5}

指定されたデータストリーム、デバイスコンテキストへの Windows ハンドル、および Metafile の形式を指定する EmfType 列挙体から、[`Metafile`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Metafile(Stream stream, IntPtr referenceHdc, RectangleF frameRect, 
    MetafileFrameUnit frameUnit, EmfType type)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| stream | Stream | この Metafile のデータを含むストリームです。 |
| referenceHdc | IntPtr | デバイスコンテキストへの Windows ハンドルです。 |
| frameRect | RectangleF | 新しい Metafile を囲む矩形を表す Rectangle です。 |
| frameUnit | MetafileFrameUnit | frameRect の測定単位を指定する MetafileFrameUnit です。 |
| type | EmfType | Metafile の形式を指定する EmfType です。 |

### 参照

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* enum [MetafileFrameUnit](../../metafileframeunit/)
* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)


