---
title: "Bitmap.LockBits"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Bitmap method. Bitmap をシステムメモリにロックします。"
type: docs
weight: 130
url: /ja/net/aspose.drawing/bitmap/lockbits/
---
## Bitmap.LockBits method

Bitmap をシステムメモリにロックします。

```csharp
public BitmapData LockBits(Rectangle rect, ImageLockMode flags, PixelFormat format)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| rect | Rectangle | ロックする Bitmap の領域を指定する Rectangle 構造体です。 |
| フラグ | ImageLockMode | Bitmap のアクセスレベル（読み取り/書き込み）を指定する ImageLockMode 列挙体です。 |
| format | PixelFormat | この Bitmap のデータ形式を指定する PixelFormat 列挙体です。 |

### 戻り値

このロック操作に関する情報を含む BitmapData です。

### 参照

* class [BitmapData](../../../aspose.drawing.imaging/bitmapdata/)
* struct [Rectangle](../../rectangle/)
* enum [ImageLockMode](../../../aspose.drawing.imaging/imagelockmode/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


