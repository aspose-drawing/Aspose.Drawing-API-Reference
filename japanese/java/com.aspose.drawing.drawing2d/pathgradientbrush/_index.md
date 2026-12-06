---
title: "PathGradientBrush"
second_title: "Aspose.Drawing for Java API リファレンス"
description: "グラデーションでオブジェクトの内部を塗りつぶすオブジェクトをカプセル化します。"
type: docs
weight: 36
url: /ja/java/com.aspose.drawing.drawing2d/pathgradientbrush/
---
**Inheritance:**
java.lang.Object, [com.aspose.drawing.Brush](../../com.aspose.drawing/brush)
```
public final class PathGradientBrush extends Brush
```

[Brush](../../com.aspose.drawing/brush) オブジェクトでグラデーションを使用して [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) オブジェクトの内部を塗りつぶすことをカプセル化します。このクラスは継承できません。
## コンストラクタ

| コンストラクタ | 説明 |
| --- | --- |
| [PathGradientBrush(PointF[] points)](#PathGradientBrush-com.aspose.drawing.PointF---) | 指定されたポイントで、[PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) クラスの新しいインスタンスを初期化します。 |
| [PathGradientBrush(PointF[] points, int wrapMode)](#PathGradientBrush-com.aspose.drawing.PointF---int-) | 指定されたポイントとラップモードで、[PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) クラスの新しいインスタンスを初期化します。 |
| [PathGradientBrush(Point[] points)](#PathGradientBrush-com.aspose.drawing.Point---) | 指定されたポイントで、[PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) クラスの新しいインスタンスを初期化します。 |
| [PathGradientBrush(Point[] points, int wrapMode)](#PathGradientBrush-com.aspose.drawing.Point---int-) | 指定されたポイントとラップモードで、[PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) クラスの新しいインスタンスを初期化します。 |
| [PathGradientBrush(GraphicsPath path)](#PathGradientBrush-com.aspose.drawing.drawing2d.GraphicsPath-) | 指定されたパスで、[PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) クラスの新しいインスタンスを初期化します。 |
## メソッド

| メソッド | 説明 |
| --- | --- |
| [getCenterColor()](#getCenterColor--) | パス グラデーションの中心の色を取得または設定します。 |
| [setCenterColor(Color value)](#setCenterColor-com.aspose.drawing.Color-) | パス グラデーションの中心の色を取得または設定します。 |
| [getSurroundColors()](#getSurroundColors--) | この [PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) が塗りつぶすパスのポイントに対応する色の配列を取得または設定します。 |
| [setSurroundColors(Color[] value)](#setSurroundColors-com.aspose.drawing.Color---) | この [PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) が塗りつぶすパスのポイントに対応する色の配列を取得または設定します。 |
| [getCenterPoint()](#getCenterPoint--) | パス グラデーションの中心点を取得または設定します。 |
| [setCenterPoint(PointF value)](#setCenterPoint-com.aspose.drawing.PointF-) | パス グラデーションの中心点を取得または設定します。 |
| [getRectangle()](#getRectangle--) | この [PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) の境界矩形を取得します。 |
| [getBlend()](#getBlend--) | グラデーションのカスタムフェールオフを定義する位置と係数を指定する `Blend`([.getBlend](../../null/\#getBlend)/[.setBlend(Blend)](../../null/\#setBlend-Blend-)) を取得または設定します。 |
| [setBlend(Blend value)](#setBlend-com.aspose.drawing.drawing2d.Blend-) | グラデーションのカスタムフェールオフを定義する位置と係数を指定する `Blend`([.getBlend](../../null/\#getBlend)/[.setBlend(Blend)](../../null/\#setBlend-Blend-)) を取得または設定します。 |
| [getInterpolationColors()](#getInterpolationColors--) | マルチカラーの線形グラデーションを定義する [ColorBlend](../../com.aspose.drawing.drawing2d/colorblend) を取得または設定します。 |
| [setInterpolationColors(ColorBlend value)](#setInterpolationColors-com.aspose.drawing.drawing2d.ColorBlend-) | マルチカラーの線形グラデーションを定義する [ColorBlend](../../com.aspose.drawing.drawing2d/colorblend) を取得または設定します。 |
| [getTransform()](#getTransform--) | この [PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) のローカル幾何変換を定義する [Matrix](../../com.aspose.drawing.drawing2d/matrix) のコピーを取得または設定します。 |
| [setTransform(Matrix value)](#setTransform-com.aspose.drawing.drawing2d.Matrix-) | この [PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) のローカル幾何変換を定義する [Matrix](../../com.aspose.drawing.drawing2d/matrix) のコピーを取得または設定します。 |
| [getFocusScales()](#getFocusScales--) | グラデーションの減衰の焦点位置を取得または設定します。 |
| [setFocusScales(PointF value)](#setFocusScales-com.aspose.drawing.PointF-) | グラデーションの減衰の焦点位置を取得または設定します。 |
| [getWrapMode()](#getWrapMode--) | この [PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) のラップモードを示す `WrapMode`([.getWrapMode](../../null/\\#getWrapMode)/[.setWrapMode(int)](../../null/\\#setWrapMode-int-)) を取得または設定します。 |
| [setWrapMode(int value)](#setWrapMode-int-) | この [PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) のラップモードを示す `WrapMode`([.getWrapMode](../../null/\\#getWrapMode)/[.setWrapMode(int)](../../null/\\#setWrapMode-int-)) を取得または設定します。 |
| [deepClone()](#deepClone--) | この [PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) の正確なコピーを作成します。 |
| [setSigmaBellShape(float focus)](#setSigmaBellShape-float-) | パスの中心から外側のパス境界まで色が変化するグラデーションブラシを作成します。 |
| [setSigmaBellShape(float focus, float scale)](#setSigmaBellShape-float-float-) | パスの中心から外側のパス境界まで色が変化するグラデーションブラシを作成します。 |
| [setBlendTriangularShape(float focus)](#setBlendTriangularShape-float-) | 中心色と周囲の1色への線形減衰を持つグラデーションを作成します。 |
| [setBlendTriangularShape(float focus, float scale)](#setBlendTriangularShape-float-float-) | 中心色と各周囲の色への線形減衰を持つグラデーションを作成します。 |
| [resetTransform()](#resetTransform--) | `PathGradientBrush.Transform` プロパティを単位行列にリセットします。 |
| [multiplyTransform(Matrix matrix)](#multiplyTransform-com.aspose.drawing.drawing2d.Matrix-) | ブラシの変換行列を、ブラシの変換行列と別の行列を掛け合わせた積で更新します。 |
| [multiplyTransform(Matrix matrix, int order)](#multiplyTransform-com.aspose.drawing.drawing2d.Matrix-int-) | ブラシの変換行列を、ブラシの変換行列と別の行列を掛け合わせた積で更新します。 |
| [translateTransform(float dx, float dy)](#translateTransform-float-float-) | 指定された平行移動をローカルジオメトリ変換に適用します。 |
| [translateTransform(float dx, float dy, int order)](#translateTransform-float-float-int-) | 指定された順序で、指定された平行移動をローカルジオメトリ変換に適用します。 |
| [scaleTransform(float sx, float sy)](#scaleTransform-float-float-) | 指定された量でローカル幾何変換を拡大縮小します。 |
| [scaleTransform(float sx, float sy, int order)](#scaleTransform-float-float-int-) | 指定された順序で指定された量によりローカル幾何変換を拡大縮小します。 |
| [rotateTransform(float angle)](#rotateTransform-float-) | 指定された量でローカル幾何変換を回転させます。 |
| [rotateTransform(float angle, int order)](#rotateTransform-float-int-) | 指定された順序で指定された量によりローカル幾何変換を回転させます。 |
### PathGradientBrush(PointF[] points) {#PathGradientBrush-com.aspose.drawing.PointF---}
```
public PathGradientBrush(PointF[] points)
```


指定されたポイントで、[PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) クラスの新しいインスタンスを初期化します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| points | [PointF\[\]](../../com.aspose.drawing/pointf) | パスの頂点を構成する点を表す [PointF](../../com.aspose.drawing/pointf) 構造体の配列です。 |

### PathGradientBrush(PointF[] points, int wrapMode) {#PathGradientBrush-com.aspose.drawing.PointF---int-}
```
public PathGradientBrush(PointF[] points, int wrapMode)
```


指定されたポイントとラップモードで、[PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) クラスの新しいインスタンスを初期化します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| points | [PointF\[\]](../../com.aspose.drawing/pointf) | パスの頂点を構成する点を表す [PointF](../../com.aspose.drawing/pointf) 構造体の配列です。 |
| wrapMode | int | `WrapMode`([.getWrapMode](../../null/\#getWrapMode)/[.setWrapMode(int)](../../null/\#setWrapMode-int-)) は、この [PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) で描画された塗りがどのようにタイル化されるかを指定します。 |

### PathGradientBrush(Point[] points) {#PathGradientBrush-com.aspose.drawing.Point---}
```
public PathGradientBrush(Point[] points)
```


指定されたポイントで、[PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) クラスの新しいインスタンスを初期化します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| points | [Point\[\]](../../com.aspose.drawing/point) | パスの頂点を構成する点を表す [Point](../../com.aspose.drawing/point) 構造体の配列です。 |

### PathGradientBrush(Point[] points, int wrapMode) {#PathGradientBrush-com.aspose.drawing.Point---int-}
```
public PathGradientBrush(Point[] points, int wrapMode)
```


指定されたポイントとラップモードで、[PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) クラスの新しいインスタンスを初期化します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| points | [Point\[\]](../../com.aspose.drawing/point) | パスの頂点を構成する点を表す [Point](../../com.aspose.drawing/point) 構造体の配列です。 |
| wrapMode | int | `WrapMode`([.getWrapMode](../../null/\#getWrapMode)/[.setWrapMode(int)](../../null/\#setWrapMode-int-)) は、この [PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) で描画された塗りがどのようにタイル化されるかを指定します。 |

### PathGradientBrush(GraphicsPath path) {#PathGradientBrush-com.aspose.drawing.drawing2d.GraphicsPath-}
```
public PathGradientBrush(GraphicsPath path)
```


指定されたパスで、[PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) クラスの新しいインスタンスを初期化します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| path | [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) | この [PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) によって塗りつぶされる領域を定義する [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) です。 |

### getCenterColor() {#getCenterColor--}
```
public Color getCenterColor()
```


パス グラデーションの中心の色を取得または設定します。

**Returns:**
[Color](../../com.aspose.drawing/color)
### setCenterColor(Color value) {#setCenterColor-com.aspose.drawing.Color-}
```
public void setCenterColor(Color value)
```


パス グラデーションの中心の色を取得または設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | [Color](../../com.aspose.drawing/color) |  |

### getSurroundColors() {#getSurroundColors--}
```
public Color[] getSurroundColors()
```


この [PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) が塗りつぶすパスのポイントに対応する色の配列を取得または設定します。

**Returns:**
com.aspose.drawing.Color[]
### setSurroundColors(Color[] value) {#setSurroundColors-com.aspose.drawing.Color---}
```
public void setSurroundColors(Color[] value)
```


この [PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) が塗りつぶすパスのポイントに対応する色の配列を取得または設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | [Color\[\]](../../com.aspose.drawing/color) |  |

### getCenterPoint() {#getCenterPoint--}
```
public PointF getCenterPoint()
```


パス グラデーションの中心点を取得または設定します。

**Returns:**
[PointF](../../com.aspose.drawing/pointf)
### setCenterPoint(PointF value) {#setCenterPoint-com.aspose.drawing.PointF-}
```
public void setCenterPoint(PointF value)
```


パス グラデーションの中心点を取得または設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | [PointF](../../com.aspose.drawing/pointf) |  |

### getRectangle() {#getRectangle--}
```
public RectangleF getRectangle()
```


この [PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) の境界矩形を取得します。

**Returns:**
[RectangleF](../../com.aspose.drawing/rectanglef)
### getBlend() {#getBlend--}
```
public Blend getBlend()
```


グラデーションのカスタムフェールオフを定義する位置と係数を指定する `Blend`([.getBlend](../../null/\#getBlend)/[.setBlend(Blend)](../../null/\#setBlend-Blend-)) を取得または設定します。

**Returns:**
[Blend](../../com.aspose.drawing.drawing2d/blend)
### setBlend(Blend value) {#setBlend-com.aspose.drawing.drawing2d.Blend-}
```
public void setBlend(Blend value)
```


グラデーションのカスタムフェールオフを定義する位置と係数を指定する `Blend`([.getBlend](../../null/\#getBlend)/[.setBlend(Blend)](../../null/\#setBlend-Blend-)) を取得または設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | [Blend](../../com.aspose.drawing.drawing2d/blend) |  |

### getInterpolationColors() {#getInterpolationColors--}
```
public ColorBlend getInterpolationColors()
```


マルチカラーの線形グラデーションを定義する [ColorBlend](../../com.aspose.drawing.drawing2d/colorblend) を取得または設定します。

**Returns:**
[ColorBlend](../../com.aspose.drawing.drawing2d/colorblend)
### setInterpolationColors(ColorBlend value) {#setInterpolationColors-com.aspose.drawing.drawing2d.ColorBlend-}
```
public void setInterpolationColors(ColorBlend value)
```


マルチカラーの線形グラデーションを定義する [ColorBlend](../../com.aspose.drawing.drawing2d/colorblend) を取得または設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | [ColorBlend](../../com.aspose.drawing.drawing2d/colorblend) |  |

### getTransform() {#getTransform--}
```
public Matrix getTransform()
```


この [PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) のローカル幾何変換を定義する [Matrix](../../com.aspose.drawing.drawing2d/matrix) のコピーを取得または設定します。

**Returns:**
[Matrix](../../com.aspose.drawing.drawing2d/matrix)
### setTransform(Matrix value) {#setTransform-com.aspose.drawing.drawing2d.Matrix-}
```
public void setTransform(Matrix value)
```


この [PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) のローカル幾何変換を定義する [Matrix](../../com.aspose.drawing.drawing2d/matrix) のコピーを取得または設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | [Matrix](../../com.aspose.drawing.drawing2d/matrix) |  |

### getFocusScales() {#getFocusScales--}
```
public PointF getFocusScales()
```


グラデーションの減衰の焦点位置を取得または設定します。

**Returns:**
[PointF](../../com.aspose.drawing/pointf)
### setFocusScales(PointF value) {#setFocusScales-com.aspose.drawing.PointF-}
```
public void setFocusScales(PointF value)
```


グラデーションの減衰の焦点位置を取得または設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | [PointF](../../com.aspose.drawing/pointf) |  |

### getWrapMode() {#getWrapMode--}
```
public int getWrapMode()
```


この [PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) のラップモードを示す `WrapMode`([.getWrapMode](../../null/\\#getWrapMode)/[.setWrapMode(int)](../../null/\\#setWrapMode-int-)) を取得または設定します。

**Returns:**
int
### setWrapMode(int value) {#setWrapMode-int-}
```
public void setWrapMode(int value)
```


この [PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) のラップモードを示す `WrapMode`([.getWrapMode](../../null/\\#getWrapMode)/[.setWrapMode(int)](../../null/\\#setWrapMode-int-)) を取得または設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | int |  |

### deepClone() {#deepClone--}
```
public Object deepClone()
```


この [PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) の正確なコピーを作成します。

**Returns:**
java.lang.Object - このメソッドが作成する [PathGradientBrush](../../com.aspose.drawing.drawing2d/pathgradientbrush) をオブジェクトとしてキャストしたものです。
### setSigmaBellShape(float focus) {#setSigmaBellShape-float-}
```
public void setSigmaBellShape(float focus)
```


パスの中心から境界へ向かって色が変化するグラデーションブラシを作成します。色の遷移は鐘形曲線に基づいています。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 焦点 | float | 0 から 1 の範囲の値で、パスの中心からパスの境界までの任意の半径に沿って、中心色が最も高い強度になる位置を指定します。デフォルトの 1 の値は、最高強度をパスの中心に配置します。 |

### setSigmaBellShape(float focus, float scale) {#setSigmaBellShape-float-float-}
```
public void setSigmaBellShape(float focus, float scale)
```


パスの中心から境界へ向かって色が変化するグラデーションブラシを作成します。色の遷移は鐘形曲線に基づいています。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 焦点 | float | 0 から 1 の範囲の値で、パスの中心からパスの境界までの任意の半径に沿って、中心色が最も高い強度になる位置を指定します。デフォルトの 1 の値は、最高強度をパスの中心に配置します。 |
| スケール | float | 0 から 1 の範囲の値で、中心色が境界色とブレンドされる際の最大強度を指定します。値が 1 の場合、中心色の可能な限り最高の強度となり、これがデフォルト値です。 |

### setBlendTriangularShape(float focus) {#setBlendTriangularShape-float-}
```
public void setBlendTriangularShape(float focus)
```


中心色と周囲の1色への線形減衰を持つグラデーションを作成します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 焦点 | float | 0 から 1 の範囲の値で、パスの中心からパスの境界までの任意の半径に沿って、中心色が最も高い強度になる位置を指定します。デフォルトの 1 の値は、最高強度をパスの中心に配置します。 |

### setBlendTriangularShape(float focus, float scale) {#setBlendTriangularShape-float-float-}
```
public void setBlendTriangularShape(float focus, float scale)
```


中心色と各周囲の色への線形減衰を持つグラデーションを作成します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 焦点 | float | 0 から 1 の範囲の値で、パスの中心からパスの境界までの任意の半径に沿って、中心色が最も高い強度になる位置を指定します。デフォルトの 1 の値は、最高強度をパスの中心に配置します。 |
| スケール | float | 0 から 1 の範囲の値で、中心色が境界色とブレンドされる際の最大強度を指定します。値が 1 の場合、中心色の可能な限り最高の強度となり、これがデフォルト値です。 |

### resetTransform() {#resetTransform--}
```
public void resetTransform()
```


`PathGradientBrush.Transform` プロパティを単位行列にリセットします。

### multiplyTransform(Matrix matrix) {#multiplyTransform-com.aspose.drawing.drawing2d.Matrix-}
```
public void multiplyTransform(Matrix matrix)
```


ブラシの変換行列を、ブラシの変換行列と別の行列を掛け合わせた積で更新します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| matrix | [Matrix](../../com.aspose.drawing.drawing2d/matrix) | ブラシの現在の変換行列と掛け合わされる [Matrix](../../com.aspose.drawing.drawing2d/matrix) です。 |

### multiplyTransform(Matrix matrix, int order) {#multiplyTransform-com.aspose.drawing.drawing2d.Matrix-int-}
```
public void multiplyTransform(Matrix matrix, int order)
```


ブラシの変換行列を、ブラシの変換行列と別の行列を掛け合わせた積で更新します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| matrix | [Matrix](../../com.aspose.drawing.drawing2d/matrix) | ブラシの現在の変換行列と掛け合わされる [Matrix](../../com.aspose.drawing.drawing2d/matrix) です。 |
| order | int | [MatrixOrder](../../com.aspose.drawing.drawing2d/matrixorder) は、2 つの行列を掛け合わせる順序を指定します。 |

### translateTransform(float dx, float dy) {#translateTransform-float-float-}
```
public void translateTransform(float dx, float dy)
```


指定された平行移動をローカルジオメトリ変換に適用します。このメソッドは変換の先頭に平行移動を追加します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| dx | float | x 方向の平行移動量です。 |
| dy | float | y 方向の平行移動量です。 |

### translateTransform(float dx, float dy, int order) {#translateTransform-float-float-int-}
```
public void translateTransform(float dx, float dy, int order)
```


指定された順序で、指定された平行移動をローカルジオメトリ変換に適用します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| dx | float | x 方向の平行移動量です。 |
| dy | float | y 方向の平行移動量です。 |
| 順序 | int | 平行移動を適用する順序（先頭に追加するか末尾に追加するか）です。 |

### scaleTransform(float sx, float sy) {#scaleTransform-float-float-}
```
public void scaleTransform(float sx, float sy)
```


指定された量でローカルの幾何変換を拡大縮小します。このメソッドは拡大縮小行列を変換の先頭に追加します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| sx | float | x 軸方向の変換スケール係数です。 |
| sy | float | y 軸方向の変換スケール係数です。 |

### scaleTransform(float sx, float sy, int order) {#scaleTransform-float-float-int-}
```
public void scaleTransform(float sx, float sy, int order)
```


指定された順序で指定された量によりローカル幾何変換を拡大縮小します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| sx | float | x 軸方向の変換スケール係数です。 |
| sy | float | y 軸方向の変換スケール係数です。 |
| order | int | 拡大縮小行列を追加するか先頭に追加するかを指定する [MatrixOrder](../../com.aspose.drawing.drawing2d/matrixorder) です。 |

### rotateTransform(float angle) {#rotateTransform-float-}
```
public void rotateTransform(float angle)
```


指定された量だけローカルの幾何変換を回転させます。このメソッドは回転行列を変換の先頭に追加します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 角度 | float | 回転の角度（範囲）です。 |

### rotateTransform(float angle, int order) {#rotateTransform-float-int-}
```
public void rotateTransform(float angle, int order)
```


指定された順序で指定された量によりローカル幾何変換を回転させます。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 角度 | float | 回転の角度（範囲）です。 |
| order | int | 回転行列を追加するか先頭に追加するかを指定する [MatrixOrder](../../com.aspose.drawing.drawing2d/matrixorder) です。 |

