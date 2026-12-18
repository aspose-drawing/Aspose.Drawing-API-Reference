---
title: "Color.FromArgb"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Метод Color. Создаёт структуру Color из 32‑битного ARGB‑значения"
type: docs
weight: 1430
url: /ru/net/aspose.drawing/color/fromargb/
---
## FromArgb(int) {#fromargb}

Создает структуру Color из 32‑битного значения ARGB.

```csharp
public static Color FromArgb(int argb)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| argb | Int32 | Значение, указывающее 32‑битное ARGB‑значение. |

### Возвращаемое значение

Структура Color, которую создаёт этот метод.

### См. также

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, Color) {#fromargb_1}

Создает структуру Color из указанной структуры Color, но с новым указанным альфа‑значением. Хотя этот метод позволяет передавать 32‑битное значение для альфа‑компонента, значение ограничено 8 битами.

```csharp
public static Color FromArgb(int alpha, Color baseColor)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| alpha | Int32 | Значение альфа‑канала для нового Color. Допустимые значения от 0 до 255. |
| baseColor | Color | Color, из которого создаётся новый Color. |

### Возвращаемое значение

Color, создаваемый этим методом.

### См. также

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, int, int) {#fromargb_2}

Создает структуру Color из указанных 8‑битных значений цвета (красный, зеленый и синий). Значение альфа подразумевается как 255 (полностью непрозрачное). Хотя этот метод позволяет передавать 32‑битное значение для каждого цветового компонента, значение каждого компонента ограничено 8 битами.

```csharp
public static Color FromArgb(int red, int green, int blue)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| red | Int32 | Значение красного компонента для нового Color. Допустимые значения от 0 до 255. |
| зеленый | Int32 | Значение зеленого компонента для нового Color. Допустимые значения от 0 до 255. |
| синий | Int32 | Значение синего компонента для нового Color. Допустимые значения от 0 до 255. |

### Возвращаемое значение

Color, создаваемый этим методом.

### См. также

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, int, int, int) {#fromargb_3}

Создает структуру Color из четырёх значений компонентов ARGB (альфа, красный, зеленый и синий). Хотя этот метод позволяет передавать 32‑битное значение для каждого компонента, значение каждого компонента ограничено 8 битами.

```csharp
public static Color FromArgb(int alpha, int red, int green, int blue)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| alpha | Int32 | Альфа‑компонент. Допустимые значения от 0 до 255. |
| red | Int32 | Красный компонент. Допустимые значения от 0 до 255. |
| зеленый | Int32 | Зеленый компонент. Допустимые значения от 0 до 255. |
| синий | Int32 | Синий компонент. Допустимые значения от 0 до 255. |

### Возвращаемое значение

Color, создаваемый этим методом.

### См. также

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)


