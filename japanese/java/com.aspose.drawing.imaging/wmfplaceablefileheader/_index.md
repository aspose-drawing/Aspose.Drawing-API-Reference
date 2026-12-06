---
title: "WmfPlaceableFileHeader"
second_title: "Aspose.Drawing for Java API リファレンス"
description: "配置可能なメタファイルを定義します。"
type: docs
weight: 37
url: /ja/java/com.aspose.drawing.imaging/wmfplaceablefileheader/
---
**Inheritance:**
java.lang.Object
```
public final class WmfPlaceableFileHeader
```

配置可能メタファイルを定義します。継承できません。
## コンストラクタ

| コンストラクタ | 説明 |
| --- | --- |
| [WmfPlaceableFileHeader()](#WmfPlaceableFileHeader--) |  |
## メソッド

| メソッド | 説明 |
| --- | --- |
| [getKey()](#getKey--) | 配置可能メタファイルヘッダーの存在を示す値を取得します。 |
| [setKey(int value)](#setKey-int-) | 配置可能メタファイルヘッダーの存在を示す値を設定します。 |
| [getHmf()](#getHmf--) | メモリ内のメタファイルのハンドルを取得します。 |
| [setHmf(short value)](#setHmf-short-) | メモリ内のメタファイルのハンドルを設定します。 |
| [getBboxLeft()](#getBboxLeft--) | 出力デバイス上のメタファイル画像のバウンディング矩形の左上隅の x 座標を取得します。 |
| [setBboxLeft(short value)](#setBboxLeft-short-) | 出力デバイス上のメタファイル画像のバウンディング矩形の左上隅の x 座標を設定します。 |
| [getBboxTop()](#getBboxTop--) | 出力デバイス上のメタファイル画像のバウンディング矩形の左上隅の y 座標を取得します。 |
| [setBboxTop(short value)](#setBboxTop-short-) | 出力デバイス上のメタファイル画像のバウンディング矩形の左上隅の y 座標を設定します。 |
| [getBboxRight()](#getBboxRight--) | 出力デバイス上のメタファイル画像のバウンディング矩形の右下隅の x 座標を取得します。 |
| [setBboxRight(short value)](#setBboxRight-short-) | 出力デバイス上のメタファイル画像のバウンディング矩形の右下隅の x 座標を設定します。 |
| [getBboxBottom()](#getBboxBottom--) | 出力デバイス上のメタファイル画像のバウンディング矩形の右下隅の y 座標を取得します。 |
| [setBboxBottom(short value)](#setBboxBottom-short-) | 出力デバイス上のメタファイル画像のバウンディング矩形の右下隅の y 座標を設定します。 |
| [getInch()](#getInch--) | インチあたりの twip 数を取得します。 |
| [setInch(short value)](#setInch-short-) | インチあたりの twip 数を設定します。 |
| [getReserved()](#getReserved--) | 予約済み。 |
| [setReserved(int value)](#setReserved-int-) | 予約済み。 |
| [getChecksum()](#getChecksum--) | ヘッダー内の前の 10 個の WORD のチェックサム値を取得します。 |
| [setChecksum(short value)](#setChecksum-short-) | ヘッダー内の前の 10 個の WORD のチェックサム値を設定します。 |
### WmfPlaceableFileHeader() {#WmfPlaceableFileHeader--}
```
public WmfPlaceableFileHeader()
```


### getKey() {#getKey--}
```
public int getKey()
```


配置可能メタファイルヘッダーの存在を示す値を取得します。

**Returns:**
int - 配置可能メタファイルヘッダーの存在を示す値。
### setKey(int value) {#setKey-int-}
```
public void setKey(int value)
```


配置可能メタファイルヘッダーの存在を示す値を設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | int | 配置可能メタファイルヘッダーの存在を示す値。 |

### getHmf() {#getHmf--}
```
public short getHmf()
```


メモリ内のメタファイルのハンドルを取得します。

**Returns:**
short - メモリ内のメタファイルのハンドル。
### setHmf(short value) {#setHmf-short-}
```
public void setHmf(short value)
```


メモリ内のメタファイルのハンドルを設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | short | メモリ内のメタファイルのハンドルです。 |

### getBboxLeft() {#getBboxLeft--}
```
public short getBboxLeft()
```


出力デバイス上のメタファイル画像のバウンディング矩形の左上隅の x 座標を取得します。

**Returns:**
short - 出力デバイス上のメタファイル画像の境界矩形の左上隅の x 座標です。
### setBboxLeft(short value) {#setBboxLeft-short-}
```
public void setBboxLeft(short value)
```


出力デバイス上のメタファイル画像のバウンディング矩形の左上隅の x 座標を設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | short | 出力デバイス上のメタファイル画像の境界矩形の左上隅の x 座標です。 |

### getBboxTop() {#getBboxTop--}
```
public short getBboxTop()
```


出力デバイス上のメタファイル画像のバウンディング矩形の左上隅の y 座標を取得します。

**Returns:**
short - 出力デバイス上のメタファイル画像の境界矩形の左上隅の y 座標です。
### setBboxTop(short value) {#setBboxTop-short-}
```
public void setBboxTop(short value)
```


出力デバイス上のメタファイル画像のバウンディング矩形の左上隅の y 座標を設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | short | 出力デバイス上のメタファイル画像の境界矩形の左上隅の y 座標です。 |

### getBboxRight() {#getBboxRight--}
```
public short getBboxRight()
```


出力デバイス上のメタファイル画像のバウンディング矩形の右下隅の x 座標を取得します。

**Returns:**
short - 出力デバイス上のメタファイル画像の境界矩形の右下隅の x 座標です。
### setBboxRight(short value) {#setBboxRight-short-}
```
public void setBboxRight(short value)
```


出力デバイス上のメタファイル画像のバウンディング矩形の右下隅の x 座標を設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | short | 出力デバイス上のメタファイル画像の境界矩形の右下隅の x 座標です。 |

### getBboxBottom() {#getBboxBottom--}
```
public short getBboxBottom()
```


出力デバイス上のメタファイル画像のバウンディング矩形の右下隅の y 座標を取得します。

**Returns:**
short - 出力デバイス上のメタファイル画像の境界矩形の右下隅の y 座標です。
### setBboxBottom(short value) {#setBboxBottom-short-}
```
public void setBboxBottom(short value)
```


出力デバイス上のメタファイル画像のバウンディング矩形の右下隅の y 座標を設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | short | 出力デバイス上のメタファイル画像の境界矩形の右下隅の y 座標です。 |

### getInch() {#getInch--}
```
public short getInch()
```


インチあたりの twip 数を取得します。

**Returns:**
short - 1インチあたりのツイップ数です。
### setInch(short value) {#setInch-short-}
```
public void setInch(short value)
```


インチあたりの twip 数を設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | short | 1インチあたりのツイップ数です。 |

### getReserved() {#getReserved--}
```
public int getReserved()
```


予約されています。使用しないでください。

**Returns:**
int - 予約されています。使用しないでください。
### setReserved(int value) {#setReserved-int-}
```
public void setReserved(int value)
```


予約されています。使用しないでください。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | int |  |

### getChecksum() {#getChecksum--}
```
public short getChecksum()
```


ヘッダー内の前の 10 個の WORD のチェックサム値を取得します。

**Returns:**
short - ヘッダー内の前の10個の WORD のチェックサム値です。
### setChecksum(short value) {#setChecksum-short-}
```
public void setChecksum(short value)
```


ヘッダー内の前の 10 個の WORD のチェックサム値を設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | short | ヘッダー内の前の10個の WORD のチェックサム値です。 |

