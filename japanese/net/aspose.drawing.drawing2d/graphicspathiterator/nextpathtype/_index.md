---
title: "GraphicsPathIterator.NextPathType"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "GraphicsPathIterator メソッド。 同じタイプを持つ次のデータポイント群の開始インデックスと終了インデックスを取得します"
type: docs
weight: 90
url: /ja/net/aspose.drawing.drawing2d/graphicspathiterator/nextpathtype/
---
## GraphicsPathIterator.NextPathType method

同じタイプを持つ次のデータポイント群の開始インデックスと終了インデックスを取得します。

```csharp
public int NextPathType(out byte pathType, out int startIndex, out int endIndex)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| pathType | Byte& | [out] グループ内のすべてのポイントが共有するポイントタイプを受け取ります。可能なタイプは PathPointType 列挙体から取得できます。 |
| startIndex | Int32& | [out] ポイント群の開始インデックスを受け取ります。 |
| endIndex | Int32& | [out] ポイント群の終了インデックスを受け取ります。 |

### 戻り値

このメソッドはグループ内のデータポイント数を返します。パスにこれ以上グループがない場合、このメソッドは 0 を返します。

### 参照

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


