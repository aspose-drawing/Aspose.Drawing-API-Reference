---
title: "ImageAttributes.SetWrapMode"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Метод ImageAttributes. Устанавливает режим обтекания, который используется для определения способа наложения текстуры на форму или её границы. Текстура повторяется по форме, чтобы заполнить её, когда текстура меньше формы."
type: docs
weight: 240
url: /ru/net/system.drawing.imaging/imageattributes/setwrapmode/
---
## SetWrapMode(WrapMode) {#setwrapmode}

Устанавливает режим обтекания, который используется для определения того, как заполнять текстуру по поверхности формы или на границах формы. Текстура заполняет форму, когда её размер меньше размера заполняемой формы.

```csharp
public void SetWrapMode(WrapMode mode)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| режим | WrapMode | Элемент WrapMode, указывающий, как повторяющиеся копии изображения используются для заполнения области. |

### См. также

* enum [WrapMode](../../../system.drawing.drawing2d/wrapmode/)
* class [ImageAttributes](../)
* namespace [System.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing](../../../)

---

## SetWrapMode(WrapMode, Color) {#setwrapmode_1}

Устанавливает режим обтекания и цвет, используемые для определения того, как заполнять текстуру по поверхности формы или на границах формы. Текстура заполняет форму, когда её размер меньше размера заполняемой формы.

```csharp
public void SetWrapMode(WrapMode mode, Color color)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| режим | WrapMode | Элемент WrapMode, указывающий, как повторяющиеся копии изображения используются для заполнения области. |
| color | Color | Объект Color, определяющий цвет пикселей за пределами отрисованного изображения. Этот цвет виден, если параметр mode установлен в Clamp и исходный прямоугольник, переданный в [`DrawImage`](../../../system.drawing/graphics/drawimage/), больше самого изображения. |

### См. также

* enum [WrapMode](../../../system.drawing.drawing2d/wrapmode/)
* struct [Color](../../../system.drawing/color/)
* class [ImageAttributes](../)
* namespace [System.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing](../../../)

---

## SetWrapMode(WrapMode, Color, bool) {#setwrapmode_2}

Устанавливает режим обтекания и цвет, используемые для определения того, как заполнять текстуру по поверхности формы или на границах формы. Текстура заполняет форму, когда её размер меньше размера заполняемой формы.

```csharp
public void SetWrapMode(WrapMode mode, Color color, bool clamp)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| режим | WrapMode | Элемент WrapMode, указывающий, как повторяющиеся копии изображения используются для заполнения области. |
| color | Color | Объект Color, определяющий цвет пикселей за пределами отрисованного изображения. Этот цвет виден, если параметр mode установлен в Clamp и исходный прямоугольник, переданный в [`DrawImage`](../../../system.drawing/graphics/drawimage/), больше самого изображения. |
| Clamp | Boolean | Этот параметр не оказывает влияния. Установите его в false. |

### См. также

* enum [WrapMode](../../../system.drawing.drawing2d/wrapmode/)
* struct [Color](../../../system.drawing/color/)
* class [ImageAttributes](../)
* namespace [System.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing](../../../)


