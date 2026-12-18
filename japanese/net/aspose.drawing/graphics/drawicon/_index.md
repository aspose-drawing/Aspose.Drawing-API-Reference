---
title: "Graphics.DrawIcon"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Graphics メソッド。指定された座標に、指定された Icon が表す画像を描画します。"
type: docs
weight: 320
url: /ja/net/aspose.drawing/graphics/drawicon/
---
## DrawIcon(Icon, int, int) {#drawicon_1}

指定された Icon が表す画像を、指定された座標に描画します。

```csharp
public void DrawIcon(Icon icon, int x, int y)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| icon | Icon | 描画する Icon。 |
| x | Int32 | 描画された画像の左上隅の x 座標。 |
| y | Int32 | 描画された画像の左上隅の y 座標。 |

### 参照

* class [Icon](../../icon/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## DrawIcon(Icon, Rectangle) {#drawicon}

指定された Icon が表す画像を、Rectangle 構造体で指定された領域内に描画します。

```csharp
public void DrawIcon(Icon icon, Rectangle targetRect)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| icon | Icon | 描画する Icon。 |
| targetRect | Rectangle | 表示サーフェス上に結果画像の位置とサイズを指定する Rectangle 構造体。*icon* パラメーターに含まれる画像は、この矩形領域の寸法に合わせてスケーリングされます。 |

### 参照

* class [Icon](../../icon/)
* struct [Rectangle](../../rectangle/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


