---
title: "GraphicsPathIterator.NextSubpath"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "GraphicsPathIterator メソッド。GraphicsPathIterator をパス内の次のサブパスへ移動します。次のサブパスの開始インデックスと終了インデックスは out パラメータに格納されます"
type: docs
weight: 100
url: /ja/net/aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/
---
## NextSubpath(out int, out int, out bool) {#nextsubpath_1}

[`GraphicsPathIterator`](../) をパス内の次のサブパスへ移動します。次のサブパスの開始インデックスと終了インデックスは [out] パラメータに格納されます。

```csharp
public int NextSubpath(out int startIndex, out int endIndex, out bool isClosed)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| startIndex | Int32& | [out] 次のサブパスの開始インデックスを受け取ります。 |
| endIndex | Int32& | [out] 次のサブパスの終了インデックスを受け取ります。 |
| isClosed | Boolean& | [out] サブパスが閉じているかどうかを示します。 |

### 戻り値

取得した図形（サブパス）のデータポイント数です。取得すべき図形がなくなった場合は 0 が返されます。

### 参照

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextSubpath(GraphicsPath, out bool) {#nextsubpath}

この [`GraphicsPathIterator`](../) の関連パスから次の図形（サブパス）を取得します。

```csharp
public int NextSubpath(GraphicsPath path, out bool isClosed)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| path | GraphicsPath | このイテレータが取得した図形（サブパス）のデータポイントに合わせてデータポイントが設定されるべき [`GraphicsPath`](../../graphicspath/)。 |
| isClosed | Boolean& | [out] 現在のサブパスが閉じているかどうかを示します。図形が閉じている場合は true、そうでない場合は false です。 |

### 戻り値

取得した図形（サブパス）のデータポイント数です。取得すべき図形がなくなった場合は 0 が返されます。

### 参照

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


