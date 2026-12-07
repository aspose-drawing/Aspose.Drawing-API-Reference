---
title: "FontDefinitionExt"
second_title: "Справочник API Aspose.Drawing for Java"
description: "Класс содержит определение шрифта"
type: docs
weight: 23
url: /ru/java/com.aspose.drawing/fontdefinitionext/
---
**Inheritance:**
java.lang.Object
```
public class FontDefinitionExt
```

Класс содержит определение шрифта,
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [FontDefinitionExt(String fontName, String familyName, List<String> localizedFamilyNames, int type, String fileName, long offset)](#FontDefinitionExt-java.lang.String-java.lang.String-java.util.List-java.lang.String--int-java.lang.String-long-) | Инициализирует новый экземпляр класса [FontDefinitionExt](../../com.aspose.drawing/fontdefinitionext). |
## Методы

| Метод | Описание |
| --- | --- |
| [getFamilyName()](#getFamilyName--) | Возвращает имя семейства шрифта. |
| [getStyle()](#getStyle--) | Возвращает стиль шрифта. |
| [getFontName()](#getFontName--) | Возвращает имя шрифта. |
| [getPostscriptName()](#getPostscriptName--) | Получает postscript‑имя шрифта. |
| [getType()](#getType--) | Получает тип шрифта. |
| [getFontFile()](#getFontFile--) | Получает файл шрифта. |
| [getFileName()](#getFileName--) | Получает имя файла. |
| [getFont()](#getFont--) | Получает шрифт. |
### FontDefinitionExt(String fontName, String familyName, List<String> localizedFamilyNames, int type, String fileName, long offset) {#FontDefinitionExt-java.lang.String-java.lang.String-java.util.List-java.lang.String--int-java.lang.String-long-}
```
public FontDefinitionExt(String fontName, String familyName, List<String> localizedFamilyNames, int type, String fileName, long offset)
```


Инициализирует новый экземпляр класса [FontDefinitionExt](../../com.aspose.drawing/fontdefinitionext).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fontName | java.lang.String | Имя шрифта. |
| familyName | java.lang.String | Семейство шрифта. |
| localizedFamilyNames | java.util.List<java.lang.String> | Локализованные имена семейств шрифтов. |
| тип | int | Тип. |
| fileName | java.lang.String | Имя файла. |
| offset | long | Смещение. |

### getFamilyName() {#getFamilyName--}
```
public final String getFamilyName()
```


Возвращает имя семейства шрифта.

Значение: Имя семейства шрифта.

**Returns:**
java.lang.String
### getStyle() {#getStyle--}
```
public final String getStyle()
```


Возвращает стиль шрифта.

Значение: Стиль шрифта.

**Returns:**
java.lang.String
### getFontName() {#getFontName--}
```
public final String getFontName()
```


Возвращает имя шрифта.

Значение: Имя шрифта.

**Returns:**
java.lang.String
### getPostscriptName() {#getPostscriptName--}
```
public final String getPostscriptName()
```


Получает postscript‑имя шрифта.

Значение: Postscript‑имя шрифта.

**Returns:**
java.lang.String
### getType() {#getType--}
```
public final int getType()
```


Получает тип шрифта.

Значение: Тип шрифта.

**Returns:**
int
### getFontFile() {#getFontFile--}
```
public final FontFileDefinition getFontFile()
```


Получает файл шрифта.

Значение: Файл шрифта.

**Returns:**
com.aspose.fonts.sources.FontFileDefinition
### getFileName() {#getFileName--}
```
public final String getFileName()
```


Получает имя файла.

Значение: Имя файла.

**Returns:**
java.lang.String
### getFont() {#getFont--}
```
public final IFont getFont()
```


Получает шрифт.

**Returns:**
com.aspose.fonts.IFont - Возвращает шрифт для текущего определения.
