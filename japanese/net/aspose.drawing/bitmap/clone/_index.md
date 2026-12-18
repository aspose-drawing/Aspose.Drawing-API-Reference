---
title: "Bitmap.Clone"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Bitmap メソッド。Rectangle 構造体で定義されたこの Bitmap のセクションのコピーを、指定された PixelFormat 列挙体で作成します。"
type: docs
weight: 100
url: /ja/net/aspose.drawing/bitmap/clone/
---
## Clone(Rectangle, PixelFormat) {#clone}

Rectangle 構造体で定義され、指定された PixelFormat 列挙体を使用したこの Bitmap のセクションのコピーを作成します。

```csharp
public Bitmap Clone(Rectangle rect, PixelFormat format)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| rect | Rectangle | コピーするこの Bitmap の領域を定義します。座標はこの Bitmap を基準とします。 |
| format | PixelFormat | 宛先 Bitmap の PixelFormat 列挙体を指定します。 |

### 戻り値

このメソッドが作成する新しい Bitmap。

### 参照

* struct [Rectangle](../../rectangle/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Clone(RectangleF, PixelFormat) {#clone_1}

指定された PixelFormat 列挙体で定義されたこの Bitmap のセクションのコピーを作成します。

```csharp
public Bitmap Clone(RectangleF rect, PixelFormat format)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| rect | RectangleF | コピーするこの Bitmap の領域を定義します。 |
| format | PixelFormat | 宛先 Bitmap の PixelFormat 列挙体を指定します。 |

### 戻り値

このメソッドが作成する Bitmap。

### 例外

| 例外 | 条件 |
| --- | --- |
| OutOfMemoryException | *rect* はソースビットマップの境界外です。 |
| ArgumentException | *rect* の高さまたは幅が 0 です。 |

### 参照

* struct [RectangleF](../../rectanglef/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


