---
title: "Font.Font"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Font コンストラクター。指定された既存の Font と FontStyle 列挙体を使用して Font クラスの新しいインスタンスを初期化します"
type: docs
weight: 10
url: /ja/net/aspose.drawing/font/font/
---
## Font(Font, FontStyle) {#constructor}

指定された既存の Font と FontStyle 列挙体を使用して [`Font`](../) クラスの新しいインスタンスを初期化します..

```csharp
public Font(Font prototype, FontStyle newStyle)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| prototype | Font | 新しい Font を作成する元となる既存の Font。 |
| newStyle | FontStyle | 新しい Font に適用する FontStyle。FontStyle 列挙体の複数の値は OR 演算子で組み合わせることができます。 |

### 参照

* enum [FontStyle](../../fontstyle/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float) {#constructor_1}

[`Font`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Font(FontFamily family, float emSize)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| family | FontFamily | 新しい Font の FontFamilyです。 |
| emSize | Single | 新しいフォントの em-size（ポイント）です。 |

### 参照

* class [FontFamily](../../fontfamily/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle) {#constructor_2}

指定されたサイズとスタイルを使用して、[`Font`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Font(FontFamily family, float emSize, FontStyle style)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| family | FontFamily | 新しい Font の FontFamilyです。 |
| emSize | Single | 新しいフォントの em-size（ポイント）です。 |
| style | FontStyle | 新しいフォントの FontStyleです。 |

### 参照

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle, GraphicsUnit) {#constructor_3}

指定されたサイズ、スタイル、ユニットを使用して、[`Font`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Font(FontFamily family, float emSize, FontStyle style, GraphicsUnit unit)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| family | FontFamily | 新しい Font の FontFamilyです。 |
| emSize | Single | *unit* パラメータで指定された単位での新しいフォントの em-sizeです。 |
| style | FontStyle | 新しいフォントの FontStyleです。 |
| unit | GraphicsUnit | 新しいフォントの GraphicsUnitです。 |

### 参照

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle, GraphicsUnit, byte) {#constructor_4}

指定されたサイズ、スタイル、ユニット、文字セットを使用して、[`Font`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Font(FontFamily family, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| family | FontFamily | 新しい Font の FontFamilyです。 |
| emSize | Single | *unit* パラメータで指定された単位での新しいフォントの em-sizeです。 |
| style | FontStyle | 新しいフォントの FontStyleです。 |
| unit | GraphicsUnit | 新しいフォントの GraphicsUnitです。 |
| gdiCharSet | Byte | 新しいフォントで使用する GDI 文字セットです。 |

### 参照

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle, GraphicsUnit, byte, bool) {#constructor_5}

指定されたサイズ、スタイル、ユニット、文字セットを使用して、[`Font`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Font(FontFamily family, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet, 
    bool gdiVerticalFont)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| family | FontFamily | 新しい Font の FontFamilyです。 |
| emSize | Single | *unit* パラメータで指定された単位での新しいフォントの em-sizeです。 |
| style | FontStyle | 新しいフォントの FontStyleです。 |
| unit | GraphicsUnit | 新しいフォントの GraphicsUnitです。 |
| gdiCharSet | Byte | 新しいフォントで使用する GDI 文字セットです。 |
| gdiVerticalFont | Boolean | 新しいフォントが GDI 垂直フォントから派生しているかどうかを示す Boolean 値です。 |

### 参照

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, GraphicsUnit) {#constructor_6}

指定されたサイズとユニットを使用して、[`Font`](../) クラスの新しいインスタンスを初期化します。スタイルは Regular に設定されます。

```csharp
public Font(FontFamily family, float emSize, GraphicsUnit unit)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| family | FontFamily | 新しい Font の FontFamilyです。 |
| emSize | Single | *unit* パラメータで指定された単位での新しいフォントの em-sizeです。 |
| unit | GraphicsUnit | 新しいフォントの GraphicsUnitです。 |

### 参照

* class [FontFamily](../../fontfamily/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float) {#constructor_7}

指定されたサイズを使用して、[`Font`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Font(string familyName, float emSize)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| familyName | String | 新しい Font の FontFamily の文字列表現です。 |
| emSize | Single | 新しいフォントの em-size（ポイント）です。 |

### 参照

* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle) {#constructor_8}

指定されたサイズとスタイルを使用して、[`Font`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Font(string familyName, float emSize, FontStyle style)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| familyName | String | 新しい Font の FontFamily の文字列表現です。 |
| emSize | Single | 新しいフォントの em-size（ポイント）です。 |
| style | FontStyle | 新しいフォントの FontStyleです。 |

### 参照

* enum [FontStyle](../../fontstyle/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle, GraphicsUnit) {#constructor_9}

指定されたサイズ、スタイル、ユニットを使用して、[`Font`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Font(string familyName, float emSize, FontStyle style, GraphicsUnit unit)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| familyName | String | 新しい Font の FontFamily の文字列表現です。 |
| emSize | Single | *unit* パラメータで指定された単位での新しいフォントの em-sizeです。 |
| style | FontStyle | 新しいフォントの FontStyleです。 |
| unit | GraphicsUnit | 新しいフォントの GraphicsUnitです。 |

### 参照

* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle, GraphicsUnit, byte) {#constructor_10}

指定されたサイズ、スタイル、ユニット、文字セットを使用して、[`Font`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Font(string familyName, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| familyName | String | 新しい Font の FontFamily の文字列表現です。 |
| emSize | Single | *unit* パラメータで指定された単位での新しいフォントの em-sizeです。 |
| style | FontStyle | 新しいフォントの FontStyleです。 |
| unit | GraphicsUnit | 新しいフォントの GraphicsUnitです。 |
| gdiCharSet | Byte | このフォントで使用する GDI 文字セットを指定する Byte です。 |

### 参照

* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle, GraphicsUnit, byte, bool) {#constructor_11}

指定されたサイズ、スタイル、ユニット、文字セットを使用して、[`Font`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Font(string familyName, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet, 
    bool gdiVerticalFont)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| familyName | String | 新しい Font の FontFamily の文字列表現です。 |
| emSize | Single | *unit* パラメータで指定された単位での新しいフォントの em-sizeです。 |
| style | FontStyle | 新しいフォントの FontStyleです。 |
| unit | GraphicsUnit | 新しいフォントの GraphicsUnitです。 |
| gdiCharSet | Byte | このフォントで使用する GDI 文字セットを指定する Byte です。 |
| gdiVerticalFont | Boolean | 新しい Font が GDI 垂直フォントから派生しているかどうかを示す Boolean 値です。 |

### 参照

* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, GraphicsUnit) {#constructor_12}

指定されたサイズとユニットを使用して、[`Font`](../) クラスの新しいインスタンスを初期化します。スタイルは Regular に設定されます。

```csharp
public Font(string familyName, float emSize, GraphicsUnit unit)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| familyName | String | 新しい Font の FontFamily の文字列表現です。 |
| emSize | Single | *unit* パラメータで指定された単位での新しいフォントの em-sizeです。 |
| unit | GraphicsUnit | 新しいフォントの GraphicsUnitです。 |

### 参照

* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)


