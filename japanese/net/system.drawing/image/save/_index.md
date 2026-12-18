---
title: "Image.Save"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Image メソッド。指定されたファイルまたはストリームにこの Image を保存します。"
type: docs
weight: 260
url: /ja/net/system.drawing/image/save/
---
## Save(string) {#save_2}

この Image を指定されたファイルまたはストリームに保存します。

```csharp
public void Save(string filename)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| filename | String | この Image を保存するファイル名を含む文字列です。 |

### 参照

* class [Image](../)
* namespace [System.Drawing](../../image/)
* assembly [Aspose.Drawing](../../../)

---

## Save(string, ImageFormat) {#save_4}

この Image を指定された形式で指定されたファイルに保存します。

```csharp
public void Save(string filename, ImageFormat format)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| filename | String | この Image を保存するファイル名を含む文字列です。 |
| format | ImageFormat | この Image の ImageFormat です。 |

### 参照

* class [ImageFormat](../../../system.drawing.imaging/imageformat/)
* class [Image](../)
* namespace [System.Drawing](../../image/)
* assembly [Aspose.Drawing](../../../)

---

## Save(string, ImageCodecInfo, EncoderParameters) {#save_3}

この Image を指定されたファイルに、指定されたエンコーダーと画像エンコーダーパラメータを使用して保存します。

```csharp
public void Save(string filename, ImageCodecInfo encoder, EncoderParameters encoderParams)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| filename | String | この Image を保存するファイル名を含む文字列です。 |
| encoder | ImageCodecInfo | この Image の ImageCodecInfo です。 |
| encoderParams | EncoderParameters | この Image に使用する EncoderParameters です。 |

### 参照

* class [ImageCodecInfo](../../../system.drawing.imaging/imagecodecinfo/)
* class [EncoderParameters](../../../system.drawing.imaging/encoderparameters/)
* class [Image](../)
* namespace [System.Drawing](../../image/)
* assembly [Aspose.Drawing](../../../)

---

## Save(Stream, ImageFormat) {#save_1}

この image を指定された形式で指定されたストリームに保存します。

```csharp
public void Save(Stream stream, ImageFormat format)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| stream | Stream | 画像が保存される Stream です。 |
| format | ImageFormat | 保存される画像の形式を指定する ImageFormat です。 |

### 参照

* class [ImageFormat](../../../system.drawing.imaging/imageformat/)
* class [Image](../)
* namespace [System.Drawing](../../image/)
* assembly [Aspose.Drawing](../../../)

---

## Save(Stream, ImageCodecInfo, EncoderParameters) {#save}

この image を指定されたストリームに、指定されたエンコーダーと画像エンコーダーパラメータを使用して保存します。

```csharp
public void Save(Stream stream, ImageCodecInfo encoder, EncoderParameters encoderParams)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| stream | Stream | 画像が保存される Stream です。 |
| encoder | ImageCodecInfo | この Image の ImageCodecInfo です。 |
| encoderParams | EncoderParameters | 画像エンコーダが使用するパラメータを指定する EncoderParameters です。 |

### 参照

* class [ImageCodecInfo](../../../system.drawing.imaging/imagecodecinfo/)
* class [EncoderParameters](../../../system.drawing.imaging/encoderparameters/)
* class [Image](../)
* namespace [System.Drawing](../../image/)
* assembly [Aspose.Drawing](../../../)


