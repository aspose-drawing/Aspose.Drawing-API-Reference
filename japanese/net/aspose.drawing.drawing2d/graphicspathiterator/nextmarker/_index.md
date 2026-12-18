---
title: "GraphicsPathIterator.NextMarker"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "GraphicsPathIterator メソッド。GraphicsPathIterator をパス内の次のマーカーへ進め、開始インデックスと終了インデックスを out パラメータで返します"
type: docs
weight: 80
url: /ja/net/aspose.drawing.drawing2d/graphicspathiterator/nextmarker/
---
## NextMarker(out int, out int) {#nextmarker_1}

[`GraphicsPathIterator`](../) をパス内の次のマーカーへ進め、開始インデックスと終了インデックスを [out] パラメータで返します。

```csharp
public int NextMarker(out int startIndex, out int endIndex)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| startIndex | Int32& | [out] このパラメータに渡された整数参照は、サブパスの開始点のインデックスを受け取ります。 |
| endIndex | Int32& | [out] このパラメータに渡された整数参照は、startIndex が指すサブパスの終了点のインデックスを受け取ります。 |

### 戻り値

このマーカーと次のマーカーの間のポイント数。

### 参照

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextMarker(GraphicsPath) {#nextmarker}

この [`GraphicsPathIterator`](../) オブジェクトには関連付けられた [`GraphicsPath`](../../graphicspath/) オブジェクトがあります。このメソッドは、関連する [`GraphicsPath`](../../graphicspath/) をパス内の次のマーカーへ進め、現在のマーカーと次のマーカー（またはパスの終端）間に含まれるすべてのポイントを、パラメータとして渡された第2の [`GraphicsPath`](../../graphicspath/) オブジェクトにコピーします。

```csharp
public int NextMarker(GraphicsPath path)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| path | GraphicsPath | ポイントがコピーされる対象の[`GraphicsPath`](../../graphicspath/)オブジェクトです。 |

### 戻り値

このマーカーと次のマーカーの間のポイント数。

### 参照

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


