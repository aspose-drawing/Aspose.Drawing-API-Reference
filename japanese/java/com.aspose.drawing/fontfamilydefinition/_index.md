---
title: "FontFamilyDefinition"
second_title: "Aspose.Drawing for Java API リファレンス"
description: "フォント ファミリの定義です。"
type: docs
weight: 25
url: /ja/java/com.aspose.drawing/fontfamilydefinition/
---
**Inheritance:**
java.lang.Object
```
public class FontFamilyDefinition
```

フォント ファミリの定義です。
## コンストラクタ

| コンストラクタ | 説明 |
| --- | --- |
| [FontFamilyDefinition()](#FontFamilyDefinition--) | 新しい [FontFamilyDefinition](../../com.aspose.drawing/fontfamilydefinition) クラスのインスタンスを初期化します。 |
## メソッド

| メソッド | 説明 |
| --- | --- |
| [addFontDefinition(int style, FontDefinitionExt fontDef)](#addFontDefinition-int-com.aspose.drawing.FontDefinitionExt-) | フォント定義をフォントファミリーに追加します。 |
| [getFontDefinition(int style)](#getFontDefinition-int-) | 特定のスタイル用にファミリーからフォント定義を取得します。 |
| [matchesLocalizedFamilyName(String localizedFamilyName)](#matchesLocalizedFamilyName-java.lang.String-) | このファミリー内のローカライズされたファミリ名と一致させます。 |
| [getFamilyName()](#getFamilyName--) | このファミリーのファミリ名を取得します。 |
### FontFamilyDefinition() {#FontFamilyDefinition--}
```
public FontFamilyDefinition()
```


新しい [FontFamilyDefinition](../../com.aspose.drawing/fontfamilydefinition) クラスのインスタンスを初期化します。

### addFontDefinition(int style, FontDefinitionExt fontDef) {#addFontDefinition-int-com.aspose.drawing.FontDefinitionExt-}
```
public final void addFontDefinition(int style, FontDefinitionExt fontDef)
```


フォント定義をフォントファミリーに追加します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| スタイル | int | スタイルです。 |
| fontDef | [FontDefinitionExt](../../com.aspose.drawing/fontdefinitionext) | フォント定義です。 |

### getFontDefinition(int style) {#getFontDefinition-int-}
```
public final FontDefinitionExt getFontDefinition(int style)
```


特定のスタイル用にファミリーからフォント定義を取得します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| スタイル | int | スタイルです。 |

**Returns:**
[FontDefinitionExt](../../com.aspose.drawing/fontdefinitionext) - Returns font definition if exist for specified style, null otherwise.
### matchesLocalizedFamilyName(String localizedFamilyName) {#matchesLocalizedFamilyName-java.lang.String-}
```
public final boolean matchesLocalizedFamilyName(String localizedFamilyName)
```


このファミリー内のローカライズされたファミリ名と一致させます。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| localizedFamilyName | java.lang.String | ローカライズされたファミリ名です。 |

**Returns:**
boolean - このファミリーがローカライズされたファミリ名を含む場合は true。
### getFamilyName() {#getFamilyName--}
```
public final String getFamilyName()
```


このファミリーのファミリ名を取得します。

**Returns:**
java.lang.String - ファミリ名、または空のファミリーの場合は null。
