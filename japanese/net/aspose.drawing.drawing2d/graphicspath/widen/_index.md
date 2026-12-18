---
title: "GraphicsPath.Widen"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "GraphicsPath メソッド。パスに追加のアウトラインを加えます。"
type: docs
weight: 360
url: /ja/net/aspose.drawing.drawing2d/graphicspath/widen/
---
## Widen(Pen) {#widen}

パスに追加のアウトラインを追加します。

```csharp
public void Widen(Pen pen)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| ペン | Pen | このメソッドが作成する新しいアウトラインと、パスの元のアウトラインとの間の幅を指定する Pen。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| NotImplementedException | メソッドは実装されていません。 |

### 参照

* class [Pen](../../../aspose.drawing/pen/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix) {#widen_1}

GraphicsPath に追加のアウトラインを追加します。

```csharp
public void Widen(Pen pen, Matrix matrix)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| ペン | Pen | このメソッドが作成する新しいアウトラインと、パスの元のアウトラインとの間の幅を指定する Pen。 |
| matrix | Matrix | 拡張前にパスに適用する変換を指定する Matrix。 |

### 参照

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix, float) {#widen_2}

この GraphicsPath を、指定されたペンで描画されたときに塗りつぶされる領域を囲む曲線に置き換えます。

```csharp
public void Widen(Pen pen, Matrix matrix, float flatness)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| ペン | Pen | このメソッドが作成する新しいアウトラインと、パスの元のアウトラインとの間の幅を指定する Pen。 |
| matrix | Matrix | 拡張前にパスに適用する変換を指定する Matrix。 |
| flatness | Single | 曲線の平坦度を指定する値。 |

## 備考

MS System.Drawing の実装は Widen() 内で Flatten() を呼び出すか、同じアルゴリズムを使用します。Aspose.Drawing の実装は曲線を線分に置き換えることなく Skia アルゴリズムを使用します。`flatness` パラメータは無視されます。

### 参照

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


