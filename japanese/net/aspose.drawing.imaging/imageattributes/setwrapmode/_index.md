---
title: "ImageAttributes.SetWrapMode"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "ImageAttributes メソッド。テクスチャを形状全体または形状の境界にタイル配置する方法を決定するために使用されるラップモードを設定します。テクスチャが対象の形状より小さい場合、テクスチャは形状全体にタイル配置されて埋められます。"
type: docs
weight: 240
url: /ja/net/aspose.drawing.imaging/imageattributes/setwrapmode/
---
## SetWrapMode(WrapMode) {#setwrapmode}

テクスチャを形状全体または形状の境界でタイル配置する方法を決定するために使用されるラップモードを設定します。テクスチャが対象の形状より小さい場合、テクスチャは形状全体にタイル配置されて埋められます。

```csharp
public void SetWrapMode(WrapMode mode)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| モード | WrapMode | WrapMode の要素で、画像の繰り返しコピーを領域にタイル配置する方法を指定します。 |

### 参照

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetWrapMode(WrapMode, Color) {#setwrapmode_1}

テクスチャを形状全体または形状の境界でタイル配置する方法を決定するために使用されるラップモードとカラーを設定します。テクスチャが対象の形状より小さい場合、テクスチャは形状全体にタイル配置されて埋められます。

```csharp
public void SetWrapMode(WrapMode mode, Color color)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| モード | WrapMode | WrapMode の要素で、画像の繰り返しコピーを領域にタイル配置する方法を指定します。 |
| color | Color | レンダリングされた画像の外側のピクセルの色を指定する Color オブジェクトです。mode パラメータが Clamp に設定され、[`DrawImage`](../../../aspose.drawing/graphics/drawimage/) に渡されるソース矩形が画像自体より大きい場合にこの色が表示されます。 |

### 参照

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* struct [Color](../../../aspose.drawing/color/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetWrapMode(WrapMode, Color, bool) {#setwrapmode_2}

テクスチャを形状全体または形状の境界でタイル配置する方法を決定するために使用されるラップモードとカラーを設定します。テクスチャが対象の形状より小さい場合、テクスチャは形状全体にタイル配置されて埋められます。

```csharp
public void SetWrapMode(WrapMode mode, Color color, bool clamp)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| モード | WrapMode | WrapMode の要素で、画像の繰り返しコピーを領域にタイル配置する方法を指定します。 |
| color | Color | レンダリングされた画像の外側のピクセルの色を指定するカラー オブジェクトです。mode パラメータが Clamp に設定され、[`DrawImage`](../../../aspose.drawing/graphics/drawimage/) に渡されるソース矩形が画像自体より大きい場合にこの色が表示されます。 |
| Clamp | Boolean | このパラメーターは効果がありません。false に設定してください。 |

### 参照

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* struct [Color](../../../aspose.drawing/color/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)


