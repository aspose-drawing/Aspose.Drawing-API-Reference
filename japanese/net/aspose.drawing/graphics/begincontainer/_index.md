---
title: "Graphics.BeginContainer"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Graphics メソッド。現在のこの Graphics の状態を保持したグラフィックス コンテナを保存し、新しいグラフィックス コンテナを開いて使用します。"
type: docs
weight: 220
url: /ja/net/aspose.drawing/graphics/begincontainer/
---
## BeginContainer() {#begincontainer}

この Graphics の現在の状態でグラフィック コンテナを保存し、新しいグラフィック コンテナを開いて使用します。

```csharp
public GraphicsContainer BeginContainer()
```

### 戻り値

このメソッドは、呼び出し時点でのこの Graphics の状態を表す GraphicsContainer を返します。

### 参照

* class [GraphicsContainer](../../../aspose.drawing.drawing2d/graphicscontainer/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## BeginContainer(Rectangle, Rectangle, GraphicsUnit) {#begincontainer_1}

この Graphics の現在の状態でグラフィック コンテナを保存し、指定されたスケール変換を持つ新しいグラフィック コンテナを開いて使用します。

```csharp
public GraphicsContainer BeginContainer(Rectangle dstrect, Rectangle srcrect, GraphicsUnit unit)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| dstrect | Rectangle | srcrect パラメータと組み合わせて、コンテナのスケール変換を指定する Rectangle 構造体。 |
| srcrect | Rectangle | dstrect パラメータと組み合わせて、コンテナのスケール変換を指定する Rectangle 構造体。 |
| unit | GraphicsUnit | コンテナの測定単位を指定する GraphicsUnit 列挙体のメンバー。 |

### 戻り値

このメソッドは、呼び出し時点でのこの Graphics の状態を表す GraphicsContainer を返します。

### 参照

* class [GraphicsContainer](../../../aspose.drawing.drawing2d/graphicscontainer/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## BeginContainer(RectangleF, RectangleF, GraphicsUnit) {#begincontainer_2}

この Graphics の現在の状態でグラフィック コンテナを保存し、指定されたスケール変換を持つ新しいグラフィック コンテナを開いて使用します。

```csharp
public GraphicsContainer BeginContainer(RectangleF dstrect, RectangleF srcrect, GraphicsUnit unit)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| dstrect | RectangleF | srcrect パラメータと組み合わせて、コンテナのスケール変換を指定する RectangleF 構造体。 |
| srcrect | RectangleF | dstrect パラメータと組み合わせて、コンテナのスケール変換を指定する RectangleF 構造体。 |
| unit | GraphicsUnit | コンテナの測定単位を指定する GraphicsUnit 列挙体のメンバー。 |

### 戻り値

このメソッドは、呼び出し時点でのこの Graphics の状態を表す GraphicsContainer を返します。

### 参照

* class [GraphicsContainer](../../../aspose.drawing.drawing2d/graphicscontainer/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


