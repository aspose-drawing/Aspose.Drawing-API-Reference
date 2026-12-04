---
title: "FontDefinitionExt"
second_title: "Aspose.Drawing für Java API-Referenz"
description: "Klasse enthält Schriftartdefinition"
type: docs
weight: 23
url: /de/java/com.aspose.drawing/fontdefinitionext/
---
**Inheritance:**
java.lang.Object
```
public class FontDefinitionExt
```

Klasse enthält Schriftartdefinition,
## Konstruktoren

| Konstruktor | Beschreibung |
| --- | --- |
| [FontDefinitionExt(String fontName, String familyName, List<String> localizedFamilyNames, int type, String fileName, long offset)](#FontDefinitionExt-java.lang.String-java.lang.String-java.util.List-java.lang.String--int-java.lang.String-long-) | Initialisiert eine neue Instanz der [FontDefinitionExt](../../com.aspose.drawing/fontdefinitionext)-Klasse. |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [getFamilyName()](#getFamilyName--) | Liefert den Namen der Schriftfamilie. |
| [getStyle()](#getStyle--) | Liefert den Schriftstil. |
| [getFontName()](#getFontName--) | Liefert den Namen der Schriftart. |
| [getPostscriptName()](#getPostscriptName--) | Liefert den PostScript-Namen der Schriftart. |
| [getType()](#getType--) | Liefert den Schriftarttyp. |
| [getFontFile()](#getFontFile--) | Liefert die Schriftartdatei. |
| [getFileName()](#getFileName--) | Liefert den Dateinamen. |
| [getFont()](#getFont--) | Liefert die Schriftart. |
### FontDefinitionExt(String fontName, String familyName, List<String> localizedFamilyNames, int type, String fileName, long offset) {#FontDefinitionExt-java.lang.String-java.lang.String-java.util.List-java.lang.String--int-java.lang.String-long-}
```
public FontDefinitionExt(String fontName, String familyName, List<String> localizedFamilyNames, int type, String fileName, long offset)
```


Initialisiert eine neue Instanz der [FontDefinitionExt](../../com.aspose.drawing/fontdefinitionext)-Klasse.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontName | java.lang.String | Name der Schriftart. |
| familyName | java.lang.String | Familie der Schriftart. |
| localizedFamilyNames | java.util.List<java.lang.String> | Lokalisierte Schriftfamiliennamen. |
| type | int | Der Typ. |
| fileName | java.lang.String | Name der Datei. |
| offset | long | Der Versatz. |

### getFamilyName() {#getFamilyName--}
```
public final String getFamilyName()
```


Liefert den Namen der Schriftfamilie.

Wert: Der Schriftfamilienname.

**Returns:**
java.lang.String
### getStyle() {#getStyle--}
```
public final String getStyle()
```


Liefert den Schriftstil.

Wert: Der Schriftstil.

**Returns:**
java.lang.String
### getFontName() {#getFontName--}
```
public final String getFontName()
```


Liefert den Namen der Schriftart.

Wert: Der Name der Schrift.

**Returns:**
java.lang.String
### getPostscriptName() {#getPostscriptName--}
```
public final String getPostscriptName()
```


Liefert den PostScript-Namen der Schriftart.

Wert: Der Postscript-Name der Schrift.

**Returns:**
java.lang.String
### getType() {#getType--}
```
public final int getType()
```


Liefert den Schriftarttyp.

Wert: Der Schrifttyp.

**Returns:**
int
### getFontFile() {#getFontFile--}
```
public final FontFileDefinition getFontFile()
```


Liefert die Schriftartdatei.

Wert: Die Schriftdatei.

**Returns:**
com.aspose.fonts.sources.FontFileDefinition
### getFileName() {#getFileName--}
```
public final String getFileName()
```


Liefert den Dateinamen.

Wert: Der Name der Datei.

**Returns:**
java.lang.String
### getFont() {#getFont--}
```
public final IFont getFont()
```


Liefert die Schriftart.

**Returns:**
com.aspose.fonts.IFont - Gibt die Schrift für die aktuelle Definition zurück.
