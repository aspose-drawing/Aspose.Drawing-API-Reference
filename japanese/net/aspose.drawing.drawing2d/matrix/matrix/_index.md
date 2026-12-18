---
title: "Matrix.Matrix"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Matrix コンストラクタ。Matrix クラスの新しいインスタンスを単位行列として初期化します"
type: docs
weight: 10
url: /ja/net/aspose.drawing.drawing2d/matrix/matrix/
---
## Matrix() {#constructor}

Matrix クラスの新しいインスタンスを単位行列として初期化します。

```csharp
public Matrix()
```

### 参照

* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(float, float, float, float, float, float) {#constructor_3}

指定された要素で Matrix クラスの新しいインスタンスを初期化します。

```csharp
public Matrix(float m11, float m12, float m21, float m22, float dx, float dy)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| m11 | Single | 新しい Matrix の第1行第1列の値です。 |
| m12 | Single | 新しい Matrix の第1行第2列の値です。 |
| m21 | Single | 新しい Matrix の第2行第1列の値です。 |
| m22 | Single | 新しい Matrix の第2行第2列の値です。 |
| dx | Single | 新しい Matrix の第3行第1列の値です。 |
| dy | Single | 新しい Matrix の第3行第2列の値です。 |

### 参照

* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(Rectangle, Point[]) {#constructor_1}

指定された矩形とポイントの配列で定義された幾何変換に対して、[`Matrix`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Matrix(Rectangle rect, Point[] plgpts)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| rect | Rectangle | 変換対象の矩形を表す Rectangle 構造体です。 |
| plgpts | Point[] | 矩形の左上、右上、左下の各コーナーが変換される平行四辺形の点を表す、3 つの Point 構造体の配列です。平行四辺形の右下コーナーは最初の 3 つのコーナーから暗黙的に決定されます。 |

### 参照

* struct [Rectangle](../../../aspose.drawing/rectangle/)
* struct [Point](../../../aspose.drawing/point/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(RectangleF, PointF[]) {#constructor_2}

指定された矩形とポイントの配列で定義された幾何変換に対して、[`Matrix`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Matrix(RectangleF rect, PointF[] plgpts)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| rect | RectangleF | 変換対象の矩形を表す RectangleF 構造体です。 |
| plgpts | PointF[] | 矩形の左上、右上、左下の各コーナーが変換される平行四辺形の点を表す、3 つの PointF 構造体の配列です。平行四辺形の右下コーナーは最初の 3 つのコーナーから暗黙的に決定されます。 |

### 参照

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* struct [PointF](../../../aspose.drawing/pointf/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)


