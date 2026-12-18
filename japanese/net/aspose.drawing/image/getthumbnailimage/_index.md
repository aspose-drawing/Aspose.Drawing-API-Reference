---
title: "Image.GetThumbnailImage"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Image メソッド。この Image のサムネイルを返します"
type: docs
weight: 230
url: /ja/net/aspose.drawing/image/getthumbnailimage/
---
## Image.GetThumbnailImage method

この Image のサムネイルを返します。

```csharp
public Image GetThumbnailImage(int thumbWidth, int thumbHeight, GetThumbnailImageAbort callback, 
    IntPtr callbackData)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| thumbWidth | Int32 | 要求されたサムネイル画像の幅（ピクセル単位）。 |
| thumbHeight | Int32 | 要求されたサムネイル画像の高さ（ピクセル単位）。 |
| callback | GetThumbnailImageAbort | 1つの [`GetThumbnailImageAbort`](../../image.getthumbnailimageabort/) デリゲートです。注意: デリゲートを作成し、*callback* パラメータとしてデリゲートへの参照を渡す必要がありますが、デリゲートは使用されません。 |
| callbackData | IntPtr | ゼロである必要があります。 |

### 戻り値

サムネイルを表す Image。

### 参照

* delegate [GetThumbnailImageAbort](../../image.getthumbnailimageabort/)
* class [Image](../)
* namespace [Aspose.Drawing](../../image/)
* assembly [Aspose.Drawing.Common](../../../)


