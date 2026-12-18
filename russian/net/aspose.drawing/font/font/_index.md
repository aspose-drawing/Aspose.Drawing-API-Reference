---
title: "Font.Font"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Конструктор Font. Инициализирует новый экземпляр класса Font, используя указанный существующий Font и перечисление FontStyle."
type: docs
weight: 10
url: /ru/net/aspose.drawing/font/font/
---
## Font(Font, FontStyle) {#constructor}

Инициализирует новый экземпляр класса [`Font`](../), используя указанный существующий Font и перечисление FontStyle..

```csharp
public Font(Font prototype, FontStyle newStyle)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| prototype | Font | Существующий Font, из которого создаётся новый Font. |
| newStyle | FontStyle | FontStyle, который следует применить к новому Font. Несколько значений перечисления FontStyle можно комбинировать с помощью оператора OR. |

### См. также

* enum [FontStyle](../../fontstyle/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float) {#constructor_1}

Инициализирует новый экземпляр класса [`Font`](../).

```csharp
public Font(FontFamily family, float emSize)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| family | FontFamily | FontFamily нового Font. |
| emSize | Single | em-size, в пунктах, нового шрифта. |

### См. также

* class [FontFamily](../../fontfamily/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle) {#constructor_2}

Инициализирует новый экземпляр класса [`Font`](../), используя указанный размер и стиль..

```csharp
public Font(FontFamily family, float emSize, FontStyle style)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| family | FontFamily | FontFamily нового Font. |
| emSize | Single | em-size, в пунктах, нового шрифта. |
| стиль | FontStyle | FontStyle нового шрифта. |

### См. также

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle, GraphicsUnit) {#constructor_3}

Инициализирует новый экземпляр класса [`Font`](../), используя указанный размер, стиль и единицу измерения.

```csharp
public Font(FontFamily family, float emSize, FontStyle style, GraphicsUnit unit)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| family | FontFamily | FontFamily нового Font. |
| emSize | Single | em-size нового шрифта в единицах, указанных параметром *unit*. |
| стиль | FontStyle | FontStyle нового шрифта. |
| unit | GraphicsUnit | GraphicsUnit нового шрифта. |

### См. также

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle, GraphicsUnit, byte) {#constructor_4}

Инициализирует новый экземпляр класса [`Font`](../), используя указанный размер, стиль, единицу измерения и набор символов..

```csharp
public Font(FontFamily family, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| family | FontFamily | FontFamily нового Font. |
| emSize | Single | em-size нового шрифта в единицах, указанных параметром *unit*. |
| стиль | FontStyle | FontStyle нового шрифта. |
| unit | GraphicsUnit | GraphicsUnit нового шрифта. |
| gdiCharSet | Byte | Набор символов GDI, используемый для нового шрифта. |

### См. также

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle, GraphicsUnit, byte, bool) {#constructor_5}

Инициализирует новый экземпляр класса [`Font`](../), используя указанный размер, стиль, единицу измерения и набор символов..

```csharp
public Font(FontFamily family, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet, 
    bool gdiVerticalFont)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| family | FontFamily | FontFamily нового Font. |
| emSize | Single | em-size нового шрифта в единицах, указанных параметром *unit*. |
| стиль | FontStyle | FontStyle нового шрифта. |
| unit | GraphicsUnit | GraphicsUnit нового шрифта. |
| gdiCharSet | Byte | Набор символов GDI, используемый для нового шрифта. |
| gdiVerticalFont | Boolean | Булево значение, указывающее, является ли новый шрифт производным от вертикального шрифта GDI. |

### См. также

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, GraphicsUnit) {#constructor_6}

Инициализирует новый экземпляр класса [`Font`](../) с указанным размером и единицей измерения. Устанавливает стиль в Regular.

```csharp
public Font(FontFamily family, float emSize, GraphicsUnit unit)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| family | FontFamily | FontFamily нового Font. |
| emSize | Single | em-size нового шрифта в единицах, указанных параметром *unit*. |
| unit | GraphicsUnit | GraphicsUnit нового шрифта. |

### См. также

* class [FontFamily](../../fontfamily/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float) {#constructor_7}

Инициализирует новый экземпляр класса [`Font`](../) с указанным размером.

```csharp
public Font(string familyName, float emSize)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| familyName | String | Строковое представление FontFamily для нового Font. |
| emSize | Single | em-size, в пунктах, нового шрифта. |

### См. также

* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle) {#constructor_8}

Инициализирует новый экземпляр класса [`Font`](../) с указанным размером и стилем.

```csharp
public Font(string familyName, float emSize, FontStyle style)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| familyName | String | Строковое представление FontFamily для нового Font. |
| emSize | Single | em-size, в пунктах, нового шрифта. |
| стиль | FontStyle | FontStyle нового шрифта. |

### См. также

* enum [FontStyle](../../fontstyle/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle, GraphicsUnit) {#constructor_9}

Инициализирует новый экземпляр класса [`Font`](../), используя указанный размер, стиль и единицу измерения.

```csharp
public Font(string familyName, float emSize, FontStyle style, GraphicsUnit unit)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| familyName | String | Строковое представление FontFamily для нового Font. |
| emSize | Single | em-size нового шрифта в единицах, указанных параметром *unit*. |
| стиль | FontStyle | FontStyle нового шрифта. |
| unit | GraphicsUnit | GraphicsUnit нового шрифта. |

### См. также

* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle, GraphicsUnit, byte) {#constructor_10}

Инициализирует новый экземпляр класса [`Font`](../) с указанным размером, стилем, единицей измерения и набором символов.

```csharp
public Font(string familyName, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| familyName | String | Строковое представление FontFamily для нового Font. |
| emSize | Single | em-size нового шрифта в единицах, указанных параметром *unit*. |
| стиль | FontStyle | FontStyle нового шрифта. |
| unit | GraphicsUnit | GraphicsUnit нового шрифта. |
| gdiCharSet | Byte | Byte, указывающий набор символов GDI, используемый для этого шрифта. |

### См. также

* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle, GraphicsUnit, byte, bool) {#constructor_11}

Инициализирует новый экземпляр класса [`Font`](../) с указанными размером, стилем, единицей измерения и набором символов.

```csharp
public Font(string familyName, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet, 
    bool gdiVerticalFont)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| familyName | String | Строковое представление FontFamily для нового Font. |
| emSize | Single | em-size нового шрифта в единицах, указанных параметром *unit*. |
| стиль | FontStyle | FontStyle нового шрифта. |
| unit | GraphicsUnit | GraphicsUnit нового шрифта. |
| gdiCharSet | Byte | Byte, указывающий набор символов GDI, используемый для этого шрифта. |
| gdiVerticalFont | Boolean | Boolean, указывающий, является ли новый Font производным от вертикального шрифта GDI. |

### См. также

* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, GraphicsUnit) {#constructor_12}

Инициализирует новый экземпляр класса [`Font`](../) с указанным размером и единицей измерения. Стиль установлен в Regular.

```csharp
public Font(string familyName, float emSize, GraphicsUnit unit)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| familyName | String | Строковое представление FontFamily для нового Font. |
| emSize | Single | em-size нового шрифта в единицах, указанных параметром *unit*. |
| unit | GraphicsUnit | GraphicsUnit нового шрифта. |

### См. также

* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)


