---
title: "デリゲート Graphics.DrawImageAbort"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "DrawImage メソッドを早期にキャンセルし、画像の描画を停止すべきタイミングを決定するコールバック メソッドを提供します"
type: docs
weight: 510
url: /ja/net/aspose.drawing/graphics.drawimageabort/
---
## Graphics.DrawImageAbort delegate

[`DrawImage`](../graphics/drawimage/) メソッドを早期にキャンセルし、画像の描画を停止すべきタイミングを決定するコールバック メソッドを提供します。

```csharp
public delegate bool DrawImageAbort(IntPtr callbackdata);
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| callbackdata | IntPtr | コールバック メソッド用のデータを指定する内部ポインタです。このパラメータはすべての [`DrawImage`](../graphics/drawimage/) オーバーロードで渡されるわけではありません。値が Zero であるか確認することで、存在しないことをテストできます。 |

### 戻り値

このメソッドは、[`DrawImage`](../graphics/drawimage/) メソッドを早期に停止すべきと判断した場合に true を返します。そうでない場合は、[`DrawImage`](../graphics/drawimage/) メソッドを継続すべきことを示す false を返します。

### 参照

* class [Graphics](../graphics/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


