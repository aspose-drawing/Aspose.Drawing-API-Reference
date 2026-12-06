---
title: "Size"
second_title: "Aspose.Drawing for Java API リファレンス"
description: "通常は矩形の幅と高さを表す、整数の順序付きペアを格納します。"
type: docs
weight: 42
url: /ja/java/com.aspose.drawing/size/
---
**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.lang.Struct

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable, java.lang.Cloneable
```
public class Size extends Struct<Size> implements System.IEquatable<Size>, Cloneable
```

通常は矩形の幅と高さを表す整数の順序付きペアを格納します。
## コンストラクタ

| コンストラクタ | 説明 |
| --- | --- |
| [Size()](#Size--) |  |
| [Size(Point pt)](#Size-com.aspose.drawing.Point-) | 指定された [Point](../../com.aspose.drawing/point) から新しい [Size](../../com.aspose.drawing/size) 構造体のインスタンスを初期化します。 |
| [Size(int width, int height)](#Size-int-int-) | 指定された寸法から [Size](../../com.aspose.drawing/size) 構造体の新しいインスタンスを初期化します。 |
## メソッド

| メソッド | 説明 |
| --- | --- |
| [to_SizeF(Size p)](#to-SizeF-com.aspose.drawing.Size-) | 指定された [Size](../../com.aspose.drawing/size) を [SizeF](../../com.aspose.drawing/sizef) に変換します。 |
| [op_Addition(Size sz1, Size sz2)](#op-Addition-com.aspose.drawing.Size-com.aspose.drawing.Size-) | ある [Size](../../com.aspose.drawing/size) 構造体の幅と高さを別の [Size](../../com.aspose.drawing/size) 構造体の幅と高さに加算します。 |
| [op_Subtraction(Size sz1, Size sz2)](#op-Subtraction-com.aspose.drawing.Size-com.aspose.drawing.Size-) | ある [Size](../../com.aspose.drawing/size) 構造体の幅と高さを別の [Size](../../com.aspose.drawing/size) 構造体の幅と高さから減算します。 |
| [op_Multiply(int left, Size right)](#op-Multiply-int-com.aspose.drawing.Size-) | `int` によって [Size](../../com.aspose.drawing/size) を乗算し、[Size](../../com.aspose.drawing/size) を生成します。 |
| [op_Multiply(Size left, int right)](#op-Multiply-com.aspose.drawing.Size-int-) | [Size](../../com.aspose.drawing/size) を `int` で乗算し、[Size](../../com.aspose.drawing/size) を生成します。 |
| [op_Division(Size left, int right)](#op-Division-com.aspose.drawing.Size-int-) | [Size](../../com.aspose.drawing/size) を `int` で除算し、[Size](../../com.aspose.drawing/size) を生成します。 |
| [op_Multiply(float left, Size right)](#op-Multiply-float-com.aspose.drawing.Size-) | [Size](../../com.aspose.drawing/size) を `float` で乗算し、[SizeF](../../com.aspose.drawing/sizef) を生成します。 |
| [op_Multiply(Size left, float right)](#op-Multiply-com.aspose.drawing.Size-float-) | [Size](../../com.aspose.drawing/size) を `float` で乗算し、[SizeF](../../com.aspose.drawing/sizef) を生成します。 |
| [op_Division(Size left, float right)](#op-Division-com.aspose.drawing.Size-float-) | [Size](../../com.aspose.drawing/size) を `float` で除算し、[SizeF](../../com.aspose.drawing/sizef) を生成します。 |
| [op_Equality(Size sz1, Size sz2)](#op-Equality-com.aspose.drawing.Size-com.aspose.drawing.Size-) | 2つの [Size](../../com.aspose.drawing/size) 構造体が等しいかどうかをテストします。 |
| [op_Inequality(Size sz1, Size sz2)](#op-Inequality-com.aspose.drawing.Size-com.aspose.drawing.Size-) | 2つの [Size](../../com.aspose.drawing/size) 構造体が異なるかどうかをテストします。 |
| [to_Point(Size size)](#to-Point-com.aspose.drawing.Size-) | 指定された [Size](../../com.aspose.drawing/size) を [Point](../../com.aspose.drawing/point) に変換します。 |
| [add(Size sz1, Size sz2)](#add-com.aspose.drawing.Size-com.aspose.drawing.Size-) | ある [Size](../../com.aspose.drawing/size) 構造体の幅と高さを別の [Size](../../com.aspose.drawing/size) 構造体の幅と高さに加算します。 |
| [ceiling(SizeF value)](#ceiling-com.aspose.drawing.SizeF-) | 指定された [SizeF](../../com.aspose.drawing/sizef) 構造体を、[Size](../../com.aspose.drawing/size) 構造体に変換します。この際、[Size](../../com.aspose.drawing/size) の値は次の整数に切り上げられます。 |
| [subtract(Size sz1, Size sz2)](#subtract-com.aspose.drawing.Size-com.aspose.drawing.Size-) | ある [Size](../../com.aspose.drawing/size) 構造体の幅と高さを別の [Size](../../com.aspose.drawing/size) 構造体の幅と高さから減算します。 |
| [truncate(SizeF value)](#truncate-com.aspose.drawing.SizeF-) | 指定された [SizeF](../../com.aspose.drawing/sizef) 構造体を、[Size](../../com.aspose.drawing/size) 構造体に変換します。この際、[SizeF](../../com.aspose.drawing/sizef) の値は次の整数に切り捨てられます。 |
| [round(SizeF value)](#round-com.aspose.drawing.SizeF-) | 指定された [SizeF](../../com.aspose.drawing/sizef) 構造体を、[Size](../../com.aspose.drawing/size) 構造体に変換します。この際、[SizeF](../../com.aspose.drawing/sizef) の値は最も近い整数に丸められます。 |
| [isEquals(Size obj1, Size obj2)](#isEquals-com.aspose.drawing.Size-com.aspose.drawing.Size-) |  |
| [getEmpty()](#getEmpty--) |  |
| [isEmpty()](#isEmpty--) | この [Size](../../com.aspose.drawing/size) の幅と高さが 0 であるかどうかを示す値を取得します。 |
| [getWidth()](#getWidth--) | この [Size](../../com.aspose.drawing/size) の水平成分を取得します。 |
| [setWidth(int value)](#setWidth-int-) | この [Size](../../com.aspose.drawing/size) の水平成分を設定します。 |
| [getHeight()](#getHeight--) | この [Size](../../com.aspose.drawing/size) の垂直成分を取得します。 |
| [setHeight(int value)](#setHeight-int-) | この [Size](../../com.aspose.drawing/size) の垂直成分を設定します。 |
| [equals(Object obj)](#equals-java.lang.Object-) | 指定されたオブジェクトがこの [Size](../../com.aspose.drawing/size) と同じ寸法の [Size](../../com.aspose.drawing/size) であるかどうかをテストします。 |
| [hashCode()](#hashCode--) | この [Size](../../com.aspose.drawing/size) 構造体のハッシュコードを返します。 |
| [toString()](#toString--) |  |
| [equals(Size other)](#equals-com.aspose.drawing.Size-) | 他の [Size](../../com.aspose.drawing/size) 構造体がこの [Size](../../com.aspose.drawing/size) 構造体と同じサイズかどうかをテストします。 |
| [CloneTo(Size that)](#CloneTo-com.aspose.drawing.Size-) |  |
| [Clone()](#Clone--) |  |
| [clone()](#clone--) |  |
### Size() {#Size--}
```
public Size()
```


### Size(Point pt) {#Size-com.aspose.drawing.Point-}
```
public Size(Point pt)
```


指定された [Point](../../com.aspose.drawing/point) から新しい [Size](../../com.aspose.drawing/size) 構造体のインスタンスを初期化します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| pt | [Point](../../com.aspose.drawing/point) | この [Size](../../com.aspose.drawing/size) を初期化するための [Point](../../com.aspose.drawing/point)。 |

### Size(int width, int height) {#Size-int-int-}
```
public Size(int width, int height)
```


指定された寸法から [Size](../../com.aspose.drawing/size) 構造体の新しいインスタンスを初期化します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| width | int | 新しい [Size](../../com.aspose.drawing/size) の幅成分。 |
| height | int | 新しい [Size](../../com.aspose.drawing/size) の高さコンポーネント。 |

### to_SizeF(Size p) {#to-SizeF-com.aspose.drawing.Size-}
```
public static SizeF to_SizeF(Size p)
```


指定された [Size](../../com.aspose.drawing/size) を [SizeF](../../com.aspose.drawing/sizef) に変換します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| p | [Size](../../com.aspose.drawing/size) | 変換する [Size](../../com.aspose.drawing/size)。 |

**Returns:**
[SizeF](../../com.aspose.drawing/sizef) - The [SizeF](../../com.aspose.drawing/sizef) structure to which this operator converts.
### op_Addition(Size sz1, Size sz2) {#op-Addition-com.aspose.drawing.Size-com.aspose.drawing.Size-}
```
public static Size op_Addition(Size sz1, Size sz2)
```


ある [Size](../../com.aspose.drawing/size) 構造体の幅と高さを別の [Size](../../com.aspose.drawing/size) 構造体の幅と高さに加算します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| sz1 | [Size](../../com.aspose.drawing/size) | 追加する最初の [Size](../../com.aspose.drawing/size)。 |
| sz2 | [Size](../../com.aspose.drawing/size) | 追加する2番目の [Size](../../com.aspose.drawing/size)。 |

**Returns:**
[Size](../../com.aspose.drawing/size) - A [Size](../../com.aspose.drawing/size) structure that is the result of the addition operation.
### op_Subtraction(Size sz1, Size sz2) {#op-Subtraction-com.aspose.drawing.Size-com.aspose.drawing.Size-}
```
public static Size op_Subtraction(Size sz1, Size sz2)
```


ある [Size](../../com.aspose.drawing/size) 構造体の幅と高さを別の [Size](../../com.aspose.drawing/size) 構造体の幅と高さから減算します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| sz1 | [Size](../../com.aspose.drawing/size) | 減算演算子の左側にある [Size](../../com.aspose.drawing/size) 構造体。 |
| sz2 | [Size](../../com.aspose.drawing/size) | 減算演算子の右側にある [Size](../../com.aspose.drawing/size) 構造体。 |

**Returns:**
[Size](../../com.aspose.drawing/size) - A [Size](../../com.aspose.drawing/size) structure that is the result of the subtraction operation.
### op_Multiply(int left, Size right) {#op-Multiply-int-com.aspose.drawing.Size-}
```
public static Size op_Multiply(int left, Size right)
```


`int` によって [Size](../../com.aspose.drawing/size) を乗算し、[Size](../../com.aspose.drawing/size) を生成します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| left | int | `int` 型の乗数。 |
| right | [Size](../../com.aspose.drawing/size) | [Size](../../com.aspose.drawing/size) 型の被乗数。 |

**Returns:**
[Size](../../com.aspose.drawing/size) - Product of type [Size](../../com.aspose.drawing/size).
### op_Multiply(Size left, int right) {#op-Multiply-com.aspose.drawing.Size-int-}
```
public static Size op_Multiply(Size left, int right)
```


[Size](../../com.aspose.drawing/size) を `int` で乗算し、[Size](../../com.aspose.drawing/size) を生成します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| left | [Size](../../com.aspose.drawing/size) | [Size](../../com.aspose.drawing/size) 型の被乗数。 |
| 右 | int | `int` 型の乗数。 |

**Returns:**
[Size](../../com.aspose.drawing/size) - Product of type [Size](../../com.aspose.drawing/size).
### op_Division(Size left, int right) {#op-Division-com.aspose.drawing.Size-int-}
```
public static Size op_Division(Size left, int right)
```


[Size](../../com.aspose.drawing/size) を `int` で除算し、[Size](../../com.aspose.drawing/size) を生成します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| left | [Size](../../com.aspose.drawing/size) | [Size](../../com.aspose.drawing/size) 型の被除数。 |
| 右 | int | `int` 型の除数。 |

**Returns:**
[Size](../../com.aspose.drawing/size) - Result of type [Size](../../com.aspose.drawing/size).
### op_Multiply(float left, Size right) {#op-Multiply-float-com.aspose.drawing.Size-}
```
public static SizeF op_Multiply(float left, Size right)
```


[Size](../../com.aspose.drawing/size) を `float` で乗算し、[SizeF](../../com.aspose.drawing/sizef) を生成します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| left | float | `float` 型の乗数。 |
| right | [Size](../../com.aspose.drawing/size) | [Size](../../com.aspose.drawing/size) 型の被乗数。 |

**Returns:**
[SizeF](../../com.aspose.drawing/sizef) - Product of type [SizeF](../../com.aspose.drawing/sizef).
### op_Multiply(Size left, float right) {#op-Multiply-com.aspose.drawing.Size-float-}
```
public static SizeF op_Multiply(Size left, float right)
```


[Size](../../com.aspose.drawing/size) を `float` で乗算し、[SizeF](../../com.aspose.drawing/sizef) を生成します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| left | [Size](../../com.aspose.drawing/size) | [Size](../../com.aspose.drawing/size) 型の被乗数。 |
| 右 | float | `float` 型の乗数。 |

**Returns:**
[SizeF](../../com.aspose.drawing/sizef) - Product of type [SizeF](../../com.aspose.drawing/sizef).
### op_Division(Size left, float right) {#op-Division-com.aspose.drawing.Size-float-}
```
public static SizeF op_Division(Size left, float right)
```


[Size](../../com.aspose.drawing/size) を `float` で除算し、[SizeF](../../com.aspose.drawing/sizef) を生成します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| left | [Size](../../com.aspose.drawing/size) | [Size](../../com.aspose.drawing/size) 型の被除数。 |
| 右 | float | `int` 型の除数。 |

**Returns:**
[SizeF](../../com.aspose.drawing/sizef) - Result of type [SizeF](../../com.aspose.drawing/sizef).
### op_Equality(Size sz1, Size sz2) {#op-Equality-com.aspose.drawing.Size-com.aspose.drawing.Size-}
```
public static boolean op_Equality(Size sz1, Size sz2)
```


2つの [Size](../../com.aspose.drawing/size) 構造体が等しいかどうかをテストします。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| sz1 | [Size](../../com.aspose.drawing/size) | 等価演算子の左側にある [Size](../../com.aspose.drawing/size) 構造体。 |
| sz2 | [Size](../../com.aspose.drawing/size) | 等価演算子の右側にある [Size](../../com.aspose.drawing/size) 構造体。 |

**Returns:**
boolean - `sz1` と `sz2` の幅と高さが等しい場合は true、そうでない場合は false。
### op_Inequality(Size sz1, Size sz2) {#op-Inequality-com.aspose.drawing.Size-com.aspose.drawing.Size-}
```
public static boolean op_Inequality(Size sz1, Size sz2)
```


2つの [Size](../../com.aspose.drawing/size) 構造体が異なるかどうかをテストします。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| sz1 | [Size](../../com.aspose.drawing/size) | 不等価演算子の左側にある [Size](../../com.aspose.drawing/size) 構造体。 |
| sz2 | [Size](../../com.aspose.drawing/size) | 不等価演算子の右側にある [Size](../../com.aspose.drawing/size) 構造体。 |

**Returns:**
boolean - `sz1` と `sz2` が幅または高さのいずれかで異なる場合は true、等しい場合は false。
### to_Point(Size size) {#to-Point-com.aspose.drawing.Size-}
```
public static Point to_Point(Size size)
```


指定された [Size](../../com.aspose.drawing/size) を [Point](../../com.aspose.drawing/point) に変換します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| size | [Size](../../com.aspose.drawing/size) | 変換する [Size](../../com.aspose.drawing/size)。 |

**Returns:**
[Point](../../com.aspose.drawing/point) - The [Point](../../com.aspose.drawing/point) structure to which this operator converts.
### add(Size sz1, Size sz2) {#add-com.aspose.drawing.Size-com.aspose.drawing.Size-}
```
public static Size add(Size sz1, Size sz2)
```


ある [Size](../../com.aspose.drawing/size) 構造体の幅と高さを別の [Size](../../com.aspose.drawing/size) 構造体の幅と高さに加算します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| sz1 | [Size](../../com.aspose.drawing/size) | 追加する最初の [Size](../../com.aspose.drawing/size)。 |
| sz2 | [Size](../../com.aspose.drawing/size) | 追加する2番目の [Size](../../com.aspose.drawing/size)。 |

**Returns:**
[Size](../../com.aspose.drawing/size) - A [Size](../../com.aspose.drawing/size) structure that is the result of the addition operation.
### ceiling(SizeF value) {#ceiling-com.aspose.drawing.SizeF-}
```
public static Size ceiling(SizeF value)
```


指定された [SizeF](../../com.aspose.drawing/sizef) 構造体を、[Size](../../com.aspose.drawing/size) 構造体に変換します。この際、[Size](../../com.aspose.drawing/size) の値は次の整数に切り上げられます。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | [SizeF](../../com.aspose.drawing/sizef) | 変換する [SizeF](../../com.aspose.drawing/sizef) 構造体。 |

**Returns:**
[Size](../../com.aspose.drawing/size) - The [Size](../../com.aspose.drawing/size) structure this method converts to.
### subtract(Size sz1, Size sz2) {#subtract-com.aspose.drawing.Size-com.aspose.drawing.Size-}
```
public static Size subtract(Size sz1, Size sz2)
```


ある [Size](../../com.aspose.drawing/size) 構造体の幅と高さを別の [Size](../../com.aspose.drawing/size) 構造体の幅と高さから減算します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| sz1 | [Size](../../com.aspose.drawing/size) | 減算演算子の左側にある [Size](../../com.aspose.drawing/size) 構造体。 |
| sz2 | [Size](../../com.aspose.drawing/size) | 減算演算子の右側にある [Size](../../com.aspose.drawing/size) 構造体。 |

**Returns:**
[Size](../../com.aspose.drawing/size) - The [Size](../../com.aspose.drawing/size) that is a result of the subtraction operation.
### truncate(SizeF value) {#truncate-com.aspose.drawing.SizeF-}
```
public static Size truncate(SizeF value)
```


指定された [SizeF](../../com.aspose.drawing/sizef) 構造体を、[Size](../../com.aspose.drawing/size) 構造体に変換します。この際、[SizeF](../../com.aspose.drawing/sizef) の値は次の整数に切り捨てられます。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | [SizeF](../../com.aspose.drawing/sizef) | 変換する [SizeF](../../com.aspose.drawing/sizef) 構造体。 |

**Returns:**
[Size](../../com.aspose.drawing/size) - The [Size](../../com.aspose.drawing/size) structure this method converts to.
### round(SizeF value) {#round-com.aspose.drawing.SizeF-}
```
public static Size round(SizeF value)
```


指定された [SizeF](../../com.aspose.drawing/sizef) 構造体を、[Size](../../com.aspose.drawing/size) 構造体に変換します。この際、[SizeF](../../com.aspose.drawing/sizef) の値は最も近い整数に丸められます。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | [SizeF](../../com.aspose.drawing/sizef) | 変換する [SizeF](../../com.aspose.drawing/sizef) 構造体。 |

**Returns:**
[Size](../../com.aspose.drawing/size) - The [Size](../../com.aspose.drawing/size) structure this method converts to.
### isEquals(Size obj1, Size obj2) {#isEquals-com.aspose.drawing.Size-com.aspose.drawing.Size-}
```
public static boolean isEquals(Size obj1, Size obj2)
```




**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| obj1 | [Size](../../com.aspose.drawing/size) |  |
| obj2 | [Size](../../com.aspose.drawing/size) |  |

**Returns:**
boolean
### getEmpty() {#getEmpty--}
```
public static Size getEmpty()
```




**Returns:**
[Size](../../com.aspose.drawing/size)
### isEmpty() {#isEmpty--}
```
public final boolean isEmpty()
```


この [Size](../../com.aspose.drawing/size) の幅と高さが 0 であるかどうかを示す値を取得します。

**Returns:**
boolean - この [Size](../../com.aspose.drawing/size) の幅と高さが 0 であるかどうかを示す値。
### getWidth() {#getWidth--}
```
public final int getWidth()
```


この [Size](../../com.aspose.drawing/size) の水平成分を取得します。

**Returns:**
int - この [Size](../../com.aspose.drawing/size) の水平コンポーネント。
### setWidth(int value) {#setWidth-int-}
```
public final void setWidth(int value)
```


この [Size](../../com.aspose.drawing/size) の水平成分を設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | int | この [Size](../../com.aspose.drawing/size) の水平コンポーネント。 |

### getHeight() {#getHeight--}
```
public final int getHeight()
```


この [Size](../../com.aspose.drawing/size) の垂直成分を取得します。

**Returns:**
int - この [Size](../../com.aspose.drawing/size) の垂直コンポーネント。
### setHeight(int value) {#setHeight-int-}
```
public final void setHeight(int value)
```


この [Size](../../com.aspose.drawing/size) の垂直成分を設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | int | この [Size](../../com.aspose.drawing/size) の垂直コンポーネント。 |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


指定されたオブジェクトがこの [Size](../../com.aspose.drawing/size) と同じ寸法の [Size](../../com.aspose.drawing/size) であるかどうかをテストします。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| obj | java.lang.Object | テスト対象の Object。 |

**Returns:**
boolean - `obj` が [Size](../../com.aspose.drawing/size) であり、この [Size](../../com.aspose.drawing/size) と幅と高さが同じ場合は true、そうでない場合は false。
### hashCode() {#hashCode--}
```
public int hashCode()
```


この [Size](../../com.aspose.drawing/size) 構造体のハッシュコードを返します。

**Returns:**
int - この [Size](../../com.aspose.drawing/size) 構造体のハッシュ値を指定する整数値です。
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### equals(Size other) {#equals-com.aspose.drawing.Size-}
```
public final boolean equals(Size other)
```


他の [Size](../../com.aspose.drawing/size) 構造体がこの [Size](../../com.aspose.drawing/size) 構造体と同じサイズかどうかをテストします。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| other | [Size](../../com.aspose.drawing/size) | テスト用の他のサイズ |

**Returns:**
boolean - 他の [Size](../../com.aspose.drawing/size) 構造体とその Width と Height プロパティがこの [Size](../../com.aspose.drawing/size) 構造体の対応するプロパティと等しい場合は `true` を返し、そうでなければ `false` を返します。
### CloneTo(Size that) {#CloneTo-com.aspose.drawing.Size-}
```
public void CloneTo(Size that)
```




**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| that | [Size](../../com.aspose.drawing/size) |  |

### Clone() {#Clone--}
```
public Size Clone()
```




**Returns:**
[Size](../../com.aspose.drawing/size)
### clone() {#clone--}
```
public Size clone()
```




**Returns:**
[Size](../../com.aspose.drawing/size)
