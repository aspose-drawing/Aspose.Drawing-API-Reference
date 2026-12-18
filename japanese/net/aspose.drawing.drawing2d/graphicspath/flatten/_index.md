---
title: "GraphicsPath.Flatten"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "GraphicsPath メソッド。このパス内の各曲線を連続した線分のシーケンスに変換します"
type: docs
weight: 250
url: /ja/net/aspose.drawing.drawing2d/graphicspath/flatten/
---
## Flatten() {#flatten}

このパス内の各曲線を接続された線分のシーケンスに変換します。

```csharp
public void Flatten()
```

### 参照

* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix) {#flatten_1}

指定された変換を適用し、次にこの GraphicsPath の各曲線を変換します。

```csharp
public void Flatten(Matrix matrix)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| matrix | Matrix | 平坦化する前にこの GraphicsPath を変換するための Matrix |

### 参照

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix, float) {#flatten_2}

この GraphicsPath の各曲線を接続された線分のシーケンスに変換します。

```csharp
public void Flatten(Matrix matrix, float flatness)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| matrix | Matrix | 平坦化する前にこの GraphicsPath を変換するための Matrix |
| flatness | Single | 曲線とその平坦化された近似との間の許容最大誤差を指定します。デフォルト値は 0.25 です。フラットネス値を小さくすると、近似における線分の数が増加します |

### 参照

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


