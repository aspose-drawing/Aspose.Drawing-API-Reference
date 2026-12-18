---
title: "Region.IsVisible"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Region メソッド。 指定された点がこの領域に含まれているかテストします"
type: docs
weight: 130
url: /ja/net/aspose.drawing/region/isvisible/
---
## IsVisible(float, float) {#isvisible_11}

指定された点がこの Region に含まれているかどうかをテストします。

```csharp
public bool IsVisible(float x, float y)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| x | Single | テストする点の x 座標。 |
| y | Single | テストする点の y 座標。 |

### 戻り値

指定された点がこの領域に含まれている場合は true、そうでない場合は false。

### 参照

* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(PointF) {#isvisible_2}

指定された PointF 構造体がこの Region に含まれているかどうかをテストします。

```csharp
public bool IsVisible(PointF point)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 点 | PointF | テスト対象の PointF 構造体。 |

### 戻り値

*point* がこの領域に含まれている場合は true、そうでない場合は false。

### 参照

* struct [PointF](../../pointf/)
* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(float, float, Graphics) {#isvisible_12}

指定された Graphics を使用して描画した場合に、指定された点がこの Region に含まれているかどうかをテストします。

```csharp
public bool IsVisible(float x, float y, Graphics g)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| x | Single | テストする点の x 座標。 |
| y | Single | テストする点の y 座標。 |
| g | Graphics | グラフィックス コンテキストを表す Graphics。 |

### 戻り値

指定された点がこの領域に含まれている場合は true、そうでない場合は false。

### 参照

* class [Graphics](../../graphics/)
* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(PointF, Graphics) {#isvisible_3}

指定された Graphics を使用して描画した場合に、指定された PointF 構造体がこの Region に含まれているかどうかをテストします。

```csharp
public bool IsVisible(PointF point, Graphics g)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 点 | PointF | テスト対象の PointF 構造体。 |
| g | Graphics | グラフィックス コンテキストを表す Graphics。 |

### 戻り値

*point* がこの領域に含まれている場合は true、そうでない場合は false。

### 参照

* struct [PointF](../../pointf/)
* class [Graphics](../../graphics/)
* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(float, float, float, float) {#isvisible_13}

指定された矩形の任意の部分がこの Region に含まれているかどうかをテストします。

```csharp
public bool IsVisible(float x, float y, float width, float height)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| x | Single | テスト対象の矩形の左上隅の x 座標。 |
| y | Single | テスト対象の矩形の左上隅の y 座標。 |
| 幅 | Single | テスト対象の矩形の幅。 |
| 高さ | Single | テスト対象の矩形の高さ。 |

### 戻り値

指定された矩形の一部でもこの Region オブジェクトに含まれている場合は true、そうでない場合は false。

### 参照

* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(RectangleF) {#isvisible_6}

指定された RectangleF 構造体の任意の部分がこの Region に含まれているかどうかをテストします。

```csharp
public bool IsVisible(RectangleF rect)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| rect | RectangleF | テスト対象の RectangleF 構造体。 |

### 戻り値

*rect* の一部でもこの領域に含まれている場合は true、そうでない場合は false。

### 参照

* struct [RectangleF](../../rectanglef/)
* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(float, float, float, float, Graphics) {#isvisible_14}

指定された Graphics を使用して描画した場合に、指定された矩形の任意の部分がこの Region に含まれているかどうかをテストします。

```csharp
public bool IsVisible(float x, float y, float width, float height, Graphics g)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| x | Single | テスト対象の矩形の左上隅の x 座標。 |
| y | Single | テスト対象の矩形の左上隅の y 座標。 |
| 幅 | Single | テスト対象の矩形の幅。 |
| 高さ | Single | テスト対象の矩形の高さ。 |
| g | Graphics | グラフィックス コンテキストを表す Graphics。 |

### 戻り値

指定された矩形の一部でもこの領域に含まれている場合は true、そうでない場合は false。

### 参照

* class [Graphics](../../graphics/)
* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(RectangleF, Graphics) {#isvisible_7}

指定された Graphics を使用して描画した場合に、指定された RectangleF 構造体の任意の部分がこの Region に含まれているかどうかをテストします。

```csharp
public bool IsVisible(RectangleF rect, Graphics g)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| rect | RectangleF | テスト対象の RectangleF 構造体。 |
| g | Graphics | グラフィックス コンテキストを表す Graphics。 |

### 戻り値

*rect* がこの領域に含まれている場合は true、そうでない場合は false。

### 参照

* struct [RectangleF](../../rectanglef/)
* class [Graphics](../../graphics/)
* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(int, int, Graphics) {#isvisible_8}

指定された Graphics オブジェクトを使用して描画した場合に、指定された点がこの Region オブジェクトに含まれているかどうかをテストします。

```csharp
public bool IsVisible(int x, int y, Graphics g)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| x | Int32 | テストする点の x 座標。 |
| y | Int32 | テストする点の y 座標。 |
| g | Graphics | グラフィックス コンテキストを表す Graphics。 |

### 戻り値

指定された点がこの領域に含まれている場合は true、そうでない場合は false。

### 参照

* class [Graphics](../../graphics/)
* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(Point) {#isvisible}

指定された Point 構造体がこの Region に含まれているかどうかをテストします。

```csharp
public bool IsVisible(Point point)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 点 | Point | テスト対象の Point 構造体。 |

### 戻り値

*point* がこの領域に含まれている場合は true、そうでない場合は false。

### 参照

* struct [Point](../../point/)
* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(Point, Graphics) {#isvisible_1}

指定された Graphics を使用して描画した場合に、指定された Point 構造体がこの Region に含まれているかどうかをテストします。

```csharp
public bool IsVisible(Point point, Graphics g)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 点 | Point | テスト対象の Point 構造体。 |
| g | Graphics | グラフィックス コンテキストを表す Graphics。 |

### 戻り値

*point* がこの領域に含まれている場合は true、そうでない場合は false。

### 参照

* struct [Point](../../point/)
* class [Graphics](../../graphics/)
* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(int, int, int, int) {#isvisible_9}

指定された矩形の任意の部分がこの Region に含まれているかどうかをテストします。

```csharp
public bool IsVisible(int x, int y, int width, int height)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| x | Int32 | テスト対象の矩形の左上隅の x 座標。 |
| y | Int32 | テスト対象の矩形の左上隅の y 座標。 |
| 幅 | Int32 | テスト対象の矩形の幅。 |
| 高さ | Int32 | テスト対象の矩形の高さ。 |

### 戻り値

指定された矩形の一部でもこの領域に含まれている場合は true、そうでない場合は false。

### 参照

* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(Rectangle) {#isvisible_4}

指定された Rectangle 構造体の任意の部分がこの Region に含まれているかどうかをテストします。

```csharp
public bool IsVisible(Rectangle rect)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| rect | Rectangle | テスト対象の Rectangle 構造体。 |

### 戻り値

このメソッドは、*rect* の一部でもこの領域に含まれている場合に true を返し、そうでない場合は false を返します。

### 参照

* struct [Rectangle](../../rectangle/)
* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(int, int, int, int, Graphics) {#isvisible_10}

指定された Graphics を使用して描画した場合に、指定された矩形の任意の部分がこの Region に含まれているかどうかをテストします。

```csharp
public bool IsVisible(int x, int y, int width, int height, Graphics g)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| x | Int32 | テスト対象の矩形の左上隅の x 座標。 |
| y | Int32 | テスト対象の矩形の左上隅の y 座標。 |
| 幅 | Int32 | テスト対象の矩形の幅。 |
| 高さ | Int32 | テスト対象の矩形の高さ。 |
| g | Graphics | グラフィックス コンテキストを表す Graphics。 |

### 戻り値

指定された矩形の一部でもこの領域に含まれている場合は true、そうでない場合は false。

### 参照

* class [Graphics](../../graphics/)
* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(Rectangle, Graphics) {#isvisible_5}

指定された Graphics を使用して描画した場合に、指定された Rectangle 構造体の任意の部分がこの Region に含まれているかどうかをテストします。

```csharp
public bool IsVisible(Rectangle rect, Graphics g)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| rect | Rectangle | テスト対象の Rectangle 構造体。 |
| g | Graphics | グラフィックス コンテキストを表す Graphics。 |

### 戻り値

*rect* の一部でもこの領域に含まれている場合は true、そうでない場合は false。

### 参照

* struct [Rectangle](../../rectangle/)
* class [Graphics](../../graphics/)
* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)


