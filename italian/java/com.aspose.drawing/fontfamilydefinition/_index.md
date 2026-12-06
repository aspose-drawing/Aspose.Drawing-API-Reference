---
title: "FontFamilyDefinition"
second_title: "Riferimento API di Aspose.Drawing per Java"
description: "La definizione della famiglia di font."
type: docs
weight: 25
url: /it/java/com.aspose.drawing/fontfamilydefinition/
---
**Inheritance:**
java.lang.Object
```
public class FontFamilyDefinition
```

La definizione della famiglia di font.
## Costruttori

| Costruttore | Descrizione |
| --- | --- |
| [FontFamilyDefinition()](#FontFamilyDefinition--) | Inizializza una nuova istanza della classe [FontFamilyDefinition](../../com.aspose.drawing/fontfamilydefinition). |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [addFontDefinition(int style, FontDefinitionExt fontDef)](#addFontDefinition-int-com.aspose.drawing.FontDefinitionExt-) | Aggiunge la definizione del font alla famiglia di font. |
| [getFontDefinition(int style)](#getFontDefinition-int-) | Recupera la definizione del font dalla famiglia per uno stile specifico. |
| [matchesLocalizedFamilyName(String localizedFamilyName)](#matchesLocalizedFamilyName-java.lang.String-) | Corrisponde ai nomi di famiglia localizzati in questa famiglia. |
| [getFamilyName()](#getFamilyName--) | Ottiene il nome della famiglia di questa famiglia. |
### FontFamilyDefinition() {#FontFamilyDefinition--}
```
public FontFamilyDefinition()
```


Inizializza una nuova istanza della classe [FontFamilyDefinition](../../com.aspose.drawing/fontfamilydefinition).

### addFontDefinition(int style, FontDefinitionExt fontDef) {#addFontDefinition-int-com.aspose.drawing.FontDefinitionExt-}
```
public final void addFontDefinition(int style, FontDefinitionExt fontDef)
```


Aggiunge la definizione del font alla famiglia di font.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| stile | int | Lo stile. |
| fontDef | [FontDefinitionExt](../../com.aspose.drawing/fontdefinitionext) | La definizione del carattere. |

### getFontDefinition(int style) {#getFontDefinition-int-}
```
public final FontDefinitionExt getFontDefinition(int style)
```


Recupera la definizione del font dalla famiglia per uno stile specifico.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| stile | int | Lo stile. |

**Returns:**
[FontDefinitionExt](../../com.aspose.drawing/fontdefinitionext) - Returns font definition if exist for specified style, null otherwise.
### matchesLocalizedFamilyName(String localizedFamilyName) {#matchesLocalizedFamilyName-java.lang.String-}
```
public final boolean matchesLocalizedFamilyName(String localizedFamilyName)
```


Corrisponde ai nomi di famiglia localizzati in questa famiglia.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| localizedFamilyName | java.lang.String | Il nome della famiglia localizzato. |

**Returns:**
boolean - true se questa famiglia include il nome della famiglia localizzato.
### getFamilyName() {#getFamilyName--}
```
public final String getFamilyName()
```


Ottiene il nome della famiglia di questa famiglia.

**Returns:**
java.lang.String - Il nome della famiglia, o null per una famiglia vuota.
