---
title: "TextureBrush"
second_title: "Aspose.Drawing for Java API リファレンス"
description: "TextureBrush クラスの各プロパティは、画像を使用して形状の内部を塗りつぶす Brush オブジェクトです。"
type: docs
weight: 53
url: /ja/java/com.aspose.drawing/texturebrush/
---
**Inheritance:**
java.lang.Object, [com.aspose.drawing.Brush](../../com.aspose.drawing/brush)
```
public final class TextureBrush extends Brush
```

TextureBrush クラスの各プロパティは、画像を使用して形状の内部を塗りつぶす Brush オブジェクトです。このクラスは継承できません。
## コンストラクタ

| コンストラクタ | 説明 |
| --- | --- |
| [TextureBrush(Image bitmap)](#TextureBrush-com.aspose.drawing.Image-) | 指定された画像を使用する [TextureBrush](../../com.aspose.drawing/texturebrush) クラスの新しいインスタンスを初期化します。 |
| [TextureBrush(Image image, int wrapMode)](#TextureBrush-com.aspose.drawing.Image-int-) | 指定された画像とラップモードを使用する [TextureBrush](../../com.aspose.drawing/texturebrush) クラスの新しいインスタンスを初期化します。 |
| [TextureBrush(Image image, int wrapMode, RectangleF dstRect)](#TextureBrush-com.aspose.drawing.Image-int-com.aspose.drawing.RectangleF-) | 指定された画像、ラップモード、およびバウンディング矩形を使用する [TextureBrush](../../com.aspose.drawing/texturebrush) クラスの新しいインスタンスを初期化します。 |
| [TextureBrush(Image image, RectangleF dstRect)](#TextureBrush-com.aspose.drawing.Image-com.aspose.drawing.RectangleF-) | 指定された画像とバウンディング矩形を使用する [TextureBrush](../../com.aspose.drawing/texturebrush) クラスの新しいインスタンスを初期化します。 |
| [TextureBrush(Image image, RectangleF dstRect, ImageAttributes imageAttr)](#TextureBrush-com.aspose.drawing.Image-com.aspose.drawing.RectangleF-com.aspose.drawing.imaging.ImageAttributes-) | 指定された画像、バウンディング矩形、および画像属性を使用する [TextureBrush](../../com.aspose.drawing/texturebrush) クラスの新しいインスタンスを初期化します。 |
## メソッド

| メソッド | 説明 |
| --- | --- |
| [getImage()](#getImage--) | この TextureBrush オブジェクトに関連付けられた Image オブジェクトを取得します。 |
| [getTransform()](#getTransform--) | この TextureBrush オブジェクトに関連付けられた画像のローカル幾何変換を定義する Matrix オブジェクトのコピーを取得します。 |
| [setTransform(Matrix value)](#setTransform-com.aspose.drawing.drawing2d.Matrix-) | この TextureBrush オブジェクトに関連付けられた画像のローカル幾何変換を定義する Matrix オブジェクトのコピーを設定します。 |
| [getWrapMode()](#getWrapMode--) | この TextureBrush オブジェクトのラップモードを示す WrapMode 列挙体を取得します。 |
| [setWrapMode(int value)](#setWrapMode-int-) | この TextureBrush オブジェクトのラップモードを示す WrapMode 列挙体を設定します。 |
| [deepClone()](#deepClone--) | この [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトの正確なコピーを作成します。 |
| [resetTransform()](#resetTransform--) | この [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトの Transform プロパティを単位行列にリセットします。 |
| [multiplyTransform(Matrix matrix)](#multiplyTransform-com.aspose.drawing.drawing2d.Matrix-) | この [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトのローカル幾何変換を表す [Matrix](../../com.aspose.drawing.drawing2d/matrix) オブジェクトに、指定された [Matrix](../../com.aspose.drawing.drawing2d/matrix) オブジェクトを前置して乗算します。 |
| [multiplyTransform(Matrix matrix, int order)](#multiplyTransform-com.aspose.drawing.drawing2d.Matrix-int-) | この [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトのローカル幾何変換を表す [Matrix](../../com.aspose.drawing.drawing2d/matrix) オブジェクトに、指定された順序で指定された [Matrix](../../com.aspose.drawing.drawing2d/matrix) オブジェクトを乗算します。 |
| [translateTransform(float dx, float dy)](#translateTransform-float-float-) | 指定された寸法でこの [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトのローカル幾何変換を平行移動します。 |
| [translateTransform(float dx, float dy, int order)](#translateTransform-float-float-int-) | 指定された順序で指定された寸法により、この [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトのローカル幾何変換を平行移動します。 |
| [scaleTransform(float sx, float sy)](#scaleTransform-float-float-) | 指定された量でこの [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトのローカル幾何変換を拡大縮小します。 |
| [scaleTransform(float sx, float sy, int order)](#scaleTransform-float-float-int-) | 指定された順序で指定された量により、この [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトのローカル幾何変換を拡大縮小します。 |
| [rotateTransform(float angle)](#rotateTransform-float-) | 指定された量でこの [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトのローカル幾何変換を回転させます。 |
| [rotateTransform(float angle, int order)](#rotateTransform-float-int-) | 指定された順序で指定された量により、この [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトのローカル幾何変換を回転させます。 |
### TextureBrush(Image bitmap) {#TextureBrush-com.aspose.drawing.Image-}
```
public TextureBrush(Image bitmap)
```


指定された画像を使用する [TextureBrush](../../com.aspose.drawing/texturebrush) クラスの新しいインスタンスを初期化します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| bitmap | [Image](../../com.aspose.drawing/image) | この [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトが内部を塗りつぶす際に使用する `Image`([.getImage](../../null/\#getImage)) オブジェクト。 |

### TextureBrush(Image image, int wrapMode) {#TextureBrush-com.aspose.drawing.Image-int-}
```
public TextureBrush(Image image, int wrapMode)
```


指定された画像とラップモードを使用する [TextureBrush](../../com.aspose.drawing/texturebrush) クラスの新しいインスタンスを初期化します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| image | [Image](../../com.aspose.drawing/image) | 画像。 |
| wrapMode | int | この [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトのタイル方式を指定する `WrapMode`([.getWrapMode](../../null/\#getWrapMode)/[.setWrapMode(int)](../../null/\#setWrapMode-int-)) 列挙体。 |

### TextureBrush(Image image, int wrapMode, RectangleF dstRect) {#TextureBrush-com.aspose.drawing.Image-int-com.aspose.drawing.RectangleF-}
```
public TextureBrush(Image image, int wrapMode, RectangleF dstRect)
```


指定された画像、ラップモード、およびバウンディング矩形を使用する [TextureBrush](../../com.aspose.drawing/texturebrush) クラスの新しいインスタンスを初期化します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| image | [Image](../../com.aspose.drawing/image) | 画像。 |
| wrapMode | int | この [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトのタイル方式を指定する `WrapMode`([.getWrapMode](../../null/\#getWrapMode)/[.setWrapMode(int)](../../null/\#setWrapMode-int-)) 列挙体。 |
| dstRect | [RectangleF](../../com.aspose.drawing/rectanglef) | この [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトの境界矩形を表す [RectangleF](../../com.aspose.drawing/rectanglef) 構造体。 |

### TextureBrush(Image image, RectangleF dstRect) {#TextureBrush-com.aspose.drawing.Image-com.aspose.drawing.RectangleF-}
```
public TextureBrush(Image image, RectangleF dstRect)
```


指定された画像とバウンディング矩形を使用する [TextureBrush](../../com.aspose.drawing/texturebrush) クラスの新しいインスタンスを初期化します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| image | [Image](../../com.aspose.drawing/image) | この [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトが内部を塗りつぶす際に使用する `Image`([.getImage](../../null/\#getImage)) オブジェクト。 |
| dstRect | [RectangleF](../../com.aspose.drawing/rectanglef) | この [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトの境界矩形を表す [RectangleF](../../com.aspose.drawing/rectanglef) 構造体。 |

### TextureBrush(Image image, RectangleF dstRect, ImageAttributes imageAttr) {#TextureBrush-com.aspose.drawing.Image-com.aspose.drawing.RectangleF-com.aspose.drawing.imaging.ImageAttributes-}
```
public TextureBrush(Image image, RectangleF dstRect, ImageAttributes imageAttr)
```


指定された画像、バウンディング矩形、および画像属性を使用する [TextureBrush](../../com.aspose.drawing/texturebrush) クラスの新しいインスタンスを初期化します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| image | [Image](../../com.aspose.drawing/image) | この TextureBrush オブジェクトが内部を塗りつぶす際に使用する Image オブジェクト。 |
| dstRect | [RectangleF](../../com.aspose.drawing/rectanglef) | この TextureBrush オブジェクトの境界矩形を表す RectangleF 構造体。 |
| imageAttr | [ImageAttributes](../../com.aspose.drawing.imaging/imageattributes) | この TextureBrush オブジェクトで使用される画像に関する追加情報を含む ImageAttributes オブジェクト。 |

### getImage() {#getImage--}
```
public Image getImage()
```


この TextureBrush オブジェクトに関連付けられた Image オブジェクトを取得します。

**Returns:**
[Image](../../com.aspose.drawing/image) - the Image object associated with this TextureBrush object.
### getTransform() {#getTransform--}
```
public Matrix getTransform()
```


この TextureBrush オブジェクトに関連付けられた画像のローカル幾何変換を定義する Matrix オブジェクトのコピーを取得します。

**Returns:**
[Matrix](../../com.aspose.drawing.drawing2d/matrix) - a copy of the Matrix object that defines a local geometric transformation for the image associated with this TextureBrush object.
### setTransform(Matrix value) {#setTransform-com.aspose.drawing.drawing2d.Matrix-}
```
public void setTransform(Matrix value)
```


この TextureBrush オブジェクトに関連付けられた画像のローカル幾何変換を定義する Matrix オブジェクトのコピーを設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | [Matrix](../../com.aspose.drawing.drawing2d/matrix) | この TextureBrush オブジェクトに関連付けられた画像のローカル幾何変換を定義する Matrix オブジェクトのコピー。 |

### getWrapMode() {#getWrapMode--}
```
public int getWrapMode()
```


この TextureBrush オブジェクトのラップモードを示す WrapMode 列挙体を取得します。

**Returns:**
int - この TextureBrush オブジェクトのラップモードを示す WrapMode 列挙体。
### setWrapMode(int value) {#setWrapMode-int-}
```
public void setWrapMode(int value)
```


この TextureBrush オブジェクトのラップモードを示す WrapMode 列挙体を設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | int | この TextureBrush オブジェクトのラップモードを示す WrapMode 列挙体。 |

### deepClone() {#deepClone--}
```
public Object deepClone()
```


この [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトの正確なコピーを作成します。

**Returns:**
java.lang.Object - このメソッドが作成する [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトを Object としてキャストしたもの。
### resetTransform() {#resetTransform--}
```
public void resetTransform()
```


この [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトの Transform プロパティを単位行列にリセットします。

### multiplyTransform(Matrix matrix) {#multiplyTransform-com.aspose.drawing.drawing2d.Matrix-}
```
public void multiplyTransform(Matrix matrix)
```


この [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトのローカル幾何変換を表す [Matrix](../../com.aspose.drawing.drawing2d/matrix) オブジェクトに、指定された [Matrix](../../com.aspose.drawing.drawing2d/matrix) オブジェクトを前置して乗算します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| matrix | [Matrix](../../com.aspose.drawing.drawing2d/matrix) | 幾何変換に掛け合わせるための [Matrix](../../com.aspose.drawing.drawing2d/matrix) オブジェクト。 |

### multiplyTransform(Matrix matrix, int order) {#multiplyTransform-com.aspose.drawing.drawing2d.Matrix-int-}
```
public void multiplyTransform(Matrix matrix, int order)
```


この [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトのローカル幾何変換を表す [Matrix](../../com.aspose.drawing.drawing2d/matrix) オブジェクトに、指定された順序で指定された [Matrix](../../com.aspose.drawing.drawing2d/matrix) オブジェクトを乗算します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| matrix | [Matrix](../../com.aspose.drawing.drawing2d/matrix) | 幾何変換に掛け合わせるための [Matrix](../../com.aspose.drawing.drawing2d/matrix) オブジェクト。 |
| order | int | 二つの行列を掛け合わせる順序を指定する [MatrixOrder](../../com.aspose.drawing.drawing2d/matrixorder) 列挙体。 |

### translateTransform(float dx, float dy) {#translateTransform-float-float-}
```
public void translateTransform(float dx, float dy)
```


指定された寸法でこの [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトのローカル幾何変換を平行移動します。このメソッドは変換の先頭に平行移動を追加します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| dx | float | x 方向に変換を平行移動させる寸法。 |
| dy | float | y 方向に変換を平行移動させる寸法。 |

### translateTransform(float dx, float dy, int order) {#translateTransform-float-float-int-}
```
public void translateTransform(float dx, float dy, int order)
```


指定された順序で指定された寸法により、この [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトのローカル幾何変換を平行移動します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| dx | float | x 方向に変換を平行移動させる寸法。 |
| dy | float | y 方向に変換を平行移動させる寸法。 |
| 順序 | int | 平行移動を適用する順序（先頭に追加するか末尾に追加するか）です。 |

### scaleTransform(float sx, float sy) {#scaleTransform-float-float-}
```
public void scaleTransform(float sx, float sy)
```


指定された量でこの [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトのローカル幾何変換を拡大縮小します。このメソッドは変換の先頭に拡大縮小行列を追加します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| sx | float | x 方向に変換を拡大縮小させる量。 |
| sy | float | y 方向に変換を拡大縮小させる量。 |

### scaleTransform(float sx, float sy, int order) {#scaleTransform-float-float-int-}
```
public void scaleTransform(float sx, float sy, int order)
```


指定された順序で指定された量により、この [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトのローカル幾何変換を拡大縮小します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| sx | float | x 方向に変換を拡大縮小させる量。 |
| sy | float | y 方向に変換を拡大縮小させる量。 |
| order | int | 拡大縮小行列を追加するか先頭に付加するかを指定する [MatrixOrder](../../com.aspose.drawing.drawing2d/matrixorder) 列挙体。 |

### rotateTransform(float angle) {#rotateTransform-float-}
```
public void rotateTransform(float angle)
```


指定された量でこの [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトのローカル幾何変換を回転させます。このメソッドは変換の先頭に回転を追加します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 角度 | float | 回転角度。 |

### rotateTransform(float angle, int order) {#rotateTransform-float-int-}
```
public void rotateTransform(float angle, int order)
```


指定された順序で指定された量により、この [TextureBrush](../../com.aspose.drawing/texturebrush) オブジェクトのローカル幾何変換を回転させます。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 角度 | float | 回転角度。 |
| order | int | 回転行列を追加するか先頭に付加するかを指定する [MatrixOrder](../../com.aspose.drawing.drawing2d/matrixorder) 列挙体。 |

