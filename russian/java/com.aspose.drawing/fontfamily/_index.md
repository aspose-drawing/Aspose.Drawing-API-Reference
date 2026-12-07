---
title: "FontFamily"
second_title: "Справочник API Aspose.Drawing for Java"
description: "Определяет группу гарнитур, имеющих схожий базовый дизайн и определённые вариации в стилях."
type: docs
weight: 24
url: /ru/java/com.aspose.drawing/fontfamily/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable
```
public final class FontFamily implements System.IDisposable
```

Определяет группу шрифтов с похожим базовым дизайном и некоторыми вариациями стилей. Этот класс не может быть наследован.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [FontFamily(String name)](#FontFamily-java.lang.String-) | Инициализирует новый экземпляр класса [FontFamily](../../com.aspose.drawing/fontfamily) с указанным именем. |
| [FontFamily(String name, FontCollection fontCollection)](#FontFamily-java.lang.String-com.aspose.drawing.FontCollection-) | Инициализирует новый экземпляр класса [FontFamily](../../com.aspose.drawing/fontfamily). |
| [FontFamily(String name, FontFamilyDefinition definition)](#FontFamily-java.lang.String-com.aspose.drawing.FontFamilyDefinition-) | Инициализирует новый экземпляр класса [FontFamily](../../com.aspose.drawing/fontfamily). |
## Методы

| Метод | Описание |
| --- | --- |
| [getFamilies()](#getFamilies--) | Возвращает массив, содержащий все объекты [FontFamily](../../com.aspose.drawing/fontfamily), связанные с текущим графическим контекстом. |
| [getGenericSansSerif()](#getGenericSansSerif--) | Возвращает общий без засечек объект [FontFamily](../../com.aspose.drawing/fontfamily). |
| [getGenericSerif()](#getGenericSerif--) | Возвращает общий с засечками объект [FontFamily](../../com.aspose.drawing/fontfamily). |
| [getGenericMonospace()](#getGenericMonospace--) | Возвращает общий моноширинный объект [FontFamily](../../com.aspose.drawing/fontfamily). |
| [getName()](#getName--) | Возвращает имя этого [FontFamily](../../com.aspose.drawing/fontfamily). |
| [dispose()](#dispose--) | Освобождает все ресурсы, используемые этим [FontFamily](../../com.aspose.drawing/fontfamily). |
| [getName(int language)](#getName-int-) | Возвращает имя этого [FontFamily](../../com.aspose.drawing/fontfamily) на указанном языке. |
| [isStyleAvailable(int style)](#isStyleAvailable-int-) | Указывает, доступно ли указанное перечисление [FontStyle](../../com.aspose.drawing/fontstyle). |
| [getEmHeight(int style)](#getEmHeight-int-) | Возвращает высоту, в единицах дизайна шрифта, квадрата EM для указанного стиля. |
| [getCellAscent(int style)](#getCellAscent-int-) | Возвращает подъем ячейки, в единицах дизайна, семейства шрифтов [FontFamily](../../com.aspose.drawing/fontfamily) для указанного стиля. |
| [getCellDescent(int style)](#getCellDescent-int-) | Возвращает спуск ячейки, в единицах дизайна, семейства шрифтов [FontFamily](../../com.aspose.drawing/fontfamily) для указанного стиля. |
| [hashCode()](#hashCode--) | Возвращает код хеша для этого [FontFamily](../../com.aspose.drawing/fontfamily). |
| [equals(Object obj)](#equals-java.lang.Object-) | Указывает, является ли указанный объект [FontFamily](../../com.aspose.drawing/fontfamily) и идентичен этому [FontFamily](../../com.aspose.drawing/fontfamily). |
| [getLineSpacing(int style)](#getLineSpacing-int-) | Возвращает межстрочный интервал, в единицах дизайна, семейства шрифтов [FontFamily](../../com.aspose.drawing/fontfamily) для указанного стиля. |
### FontFamily(String name) {#FontFamily-java.lang.String-}
```
public FontFamily(String name)
```


Инициализирует новый экземпляр класса [FontFamily](../../com.aspose.drawing/fontfamily) с указанным именем.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| name | java.lang.String | Имя нового [FontFamily](../../com.aspose.drawing/fontfamily). |

### FontFamily(String name, FontCollection fontCollection) {#FontFamily-java.lang.String-com.aspose.drawing.FontCollection-}
```
public FontFamily(String name, FontCollection fontCollection)
```


Инициализирует новый экземпляр класса [FontFamily](../../com.aspose.drawing/fontfamily).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя семейства шрифтов. |
| fontCollection | [FontCollection](../../com.aspose.drawing/fontcollection) | Коллекция шрифтов. |

### FontFamily(String name, FontFamilyDefinition definition) {#FontFamily-java.lang.String-com.aspose.drawing.FontFamilyDefinition-}
```
public FontFamily(String name, FontFamilyDefinition definition)
```


Инициализирует новый экземпляр класса [FontFamily](../../com.aspose.drawing/fontfamily).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя семейства шрифтов. |
| definition | [FontFamilyDefinition](../../com.aspose.drawing/fontfamilydefinition) | Определение. |

### getFamilies() {#getFamilies--}
```
public static FontFamily[] getFamilies()
```


Возвращает массив, содержащий все объекты [FontFamily](../../com.aspose.drawing/fontfamily), связанные с текущим графическим контекстом.

**Returns:**
com.aspose.drawing.FontFamily[] - массив объектов [FontFamily](../../com.aspose.drawing/fontfamily), связанных с текущим графическим контекстом.
### getGenericSansSerif() {#getGenericSansSerif--}
```
public static FontFamily getGenericSansSerif()
```


Возвращает общий без засечек объект [FontFamily](../../com.aspose.drawing/fontfamily).

**Returns:**
[FontFamily](../../com.aspose.drawing/fontfamily) - A [FontFamily](../../com.aspose.drawing/fontfamily) object that represents a generic sans serif font.
### getGenericSerif() {#getGenericSerif--}
```
public static FontFamily getGenericSerif()
```


Возвращает общий с засечками объект [FontFamily](../../com.aspose.drawing/fontfamily).

**Returns:**
[FontFamily](../../com.aspose.drawing/fontfamily) - A [FontFamily](../../com.aspose.drawing/fontfamily) that represents a generic serif font.
### getGenericMonospace() {#getGenericMonospace--}
```
public static FontFamily getGenericMonospace()
```


Возвращает общий моноширинный объект [FontFamily](../../com.aspose.drawing/fontfamily).

**Returns:**
[FontFamily](../../com.aspose.drawing/fontfamily) - A [FontFamily](../../com.aspose.drawing/fontfamily) that represents a generic monospace font.
### getName() {#getName--}
```
public String getName()
```


Возвращает имя этого [FontFamily](../../com.aspose.drawing/fontfamily).

**Returns:**
java.lang.String - Строка, представляющая имя этого [FontFamily](../../com.aspose.drawing/fontfamily).
### dispose() {#dispose--}
```
public void dispose()
```


Освобождает все ресурсы, используемые этим [FontFamily](../../com.aspose.drawing/fontfamily).

### getName(int language) {#getName-int-}
```
public String getName(int language)
```


Возвращает имя этого [FontFamily](../../com.aspose.drawing/fontfamily) на указанном языке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| язык | int | Язык, на котором возвращается имя. |

**Returns:**
java.lang.String - Строка, представляющая имя, на указанном языке, этого [FontFamily](../../com.aspose.drawing/fontfamily).
### isStyleAvailable(int style) {#isStyleAvailable-int-}
```
public boolean isStyleAvailable(int style)
```


Указывает, доступно ли указанное перечисление [FontStyle](../../com.aspose.drawing/fontstyle).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| style | int | Тестируемый [FontStyle](../../com.aspose.drawing/fontstyle). |

**Returns:**
boolean - `true`, если указанный [FontStyle](../../com.aspose.drawing/fontstyle) доступен; иначе `false`.
### getEmHeight(int style) {#getEmHeight-int-}
```
public int getEmHeight(int style)
```


Возвращает высоту, в единицах дизайна шрифта, квадрата EM для указанного стиля.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| style | int | Тот [FontStyle](../../com.aspose.drawing/fontstyle), для которого нужно получить высоту EM. |

**Returns:**
int - Высота квадрата EM.
### getCellAscent(int style) {#getCellAscent-int-}
```
public int getCellAscent(int style)
```


Возвращает подъем ячейки, в единицах дизайна, семейства шрифтов [FontFamily](../../com.aspose.drawing/fontfamily) для указанного стиля.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| style | int | [FontStyle](../../com.aspose.drawing/fontstyle), содержащий информацию о стиле шрифта. |

**Returns:**
int - Подъём ячейки для этого [FontFamily](../../com.aspose.drawing/fontfamily), использующего указанный [FontStyle](../../com.aspose.drawing/fontstyle).
### getCellDescent(int style) {#getCellDescent-int-}
```
public int getCellDescent(int style)
```


Возвращает спуск ячейки, в единицах дизайна, семейства шрифтов [FontFamily](../../com.aspose.drawing/fontfamily) для указанного стиля.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| style | int | [FontStyle](../../com.aspose.drawing/fontstyle), содержащий информацию о стиле шрифта. |

**Returns:**
int - Метрика спуска ячейки для этого [FontFamily](../../com.aspose.drawing/fontfamily), использующего указанный [FontStyle](../../com.aspose.drawing/fontstyle).
### hashCode() {#hashCode--}
```
public int hashCode()
```


Возвращает код хеша для этого [FontFamily](../../com.aspose.drawing/fontfamily).

**Returns:**
int - Хеш-код этого [FontFamily](../../com.aspose.drawing/fontfamily).
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Указывает, является ли указанный объект [FontFamily](../../com.aspose.drawing/fontfamily) и идентичен этому [FontFamily](../../com.aspose.drawing/fontfamily).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| obj | java.lang.Object | Объект для тестирования. |

**Returns:**
boolean - `true`, если `obj` является [FontFamily](../../com.aspose.drawing/fontfamily) и идентичен этому [FontFamily](../../com.aspose.drawing/fontfamily); иначе `false`.
### getLineSpacing(int style) {#getLineSpacing-int-}
```
public int getLineSpacing(int style)
```


Возвращает межстрочный интервал в единицах дизайна для [FontFamily](../../com.aspose.drawing/fontfamily) указанного стиля. Межстрочный интервал — это вертикальное расстояние между базовыми линиями двух последовательных строк текста.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| style | int | Применяемый [FontStyle](../../com.aspose.drawing/fontstyle). |

**Returns:**
int - Расстояние между двумя последовательными строками текста.
