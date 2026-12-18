---
title: "GraphicsPathIterator.CopyData"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "GraphicsPathIterator メソッド。関連付けられたGraphicsPathのGraphicsPath.PathPointsプロパティとGraphicsPath.PathTypesプロパティの配列を、指定された2つの配列にコピーします。"
type: docs
weight: 40
url: /ja/net/aspose.drawing.drawing2d/graphicspathiterator/copydata/
---
## GraphicsPathIterator.CopyData method

関連付けられた[`GraphicsPath`](../../graphicspath/)のGraphicsPath.PathPointsプロパティとGraphicsPath.PathTypesプロパティの配列を、指定された2つの配列にコピーします。

```csharp
public int CopyData(ref PointF[] points, ref byte[] types, int startIndex, int endIndex)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| points | PointF[]& | 戻り時に、パス内のポイントを表すSystem.Drawing.PointF構造体の配列が含まれます。 |
| タイプ | Byte[]& | 戻り時に、パス内のポイントの種類を表すバイト配列が含まれます。 |
| startIndex | Int32 | 配列の開始インデックスを指定します。 |
| endIndex | Int32 | 配列の終了インデックスを指定します。 |

### 戻り値

コピーされたポイント数です。

### 参照

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


