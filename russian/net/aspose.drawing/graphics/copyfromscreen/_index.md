---
title: "Graphics.CopyFromScreen"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Метод Graphics. Выполняет поблочный перенос цветовых данных, соответствующих прямоугольнику пикселей, с экрана на поверхность рисования объекта Graphics."
type: docs
weight: 240
url: /ru/net/aspose.drawing/graphics/copyfromscreen/
---
## CopyFromScreen(Point, Point, Size) {#copyfromscreen}

Выполняет побитовый перенос цветовых данных, соответствующих прямоугольнику пикселей, с экрана на поверхность рисования Graphics.

```csharp
public void CopyFromScreen(Point upperLeftSource, Point upperLeftDestination, Size blockRegionSize)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| upperLeftSource | Point | Точка в левом верхнем углу исходного прямоугольника. |
| upperLeftDestination | Point | Точка в левом верхнем углу целевого прямоугольника. |
| blockRegionSize | Size | Размер области, которую нужно передать. |

### См. также

* struct [Point](../../point/)
* struct [Size](../../size/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## CopyFromScreen(int, int, int, int, Size, CopyPixelOperation) {#copyfromscreen_2}

Выполняет побитовый перенос цветовых данных, соответствующих прямоугольнику пикселей, с экрана на поверхность рисования Graphics.

```csharp
public void CopyFromScreen(int sourceX, int sourceY, int destinationX, int destinationY, 
    Size blockRegionSize, CopyPixelOperation copyPixelOperation)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourceX | Int32 | Координата x точки в левом верхнем углу исходного прямоугольника. |
| sourceY | Int32 | Координата y точки в левом верхнем углу исходного прямоугольника. |
| destinationX | Int32 | Координата x точки в левом верхнем углу целевого прямоугольника. |
| destinationY | Int32 | Координата y точки в левом верхнем углу целевого прямоугольника. |
| blockRegionSize | Size | Размер области, которую нужно передать. |
| copyPixelOperation | CopyPixelOperation | Одно из значений [`CopyPixelOperation`](../../copypixeloperation/). |

### См. также

* struct [Size](../../size/)
* enum [CopyPixelOperation](../../copypixeloperation/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## CopyFromScreen(Point, Point, Size, CopyPixelOperation) {#copyfromscreen_1}

Выполняет побитовый перенос цветовых данных, соответствующих прямоугольнику пикселей, с экрана на поверхность рисования Graphics.

```csharp
public void CopyFromScreen(Point upperLeftSource, Point upperLeftDestination, Size blockRegionSize, 
    CopyPixelOperation copyPixelOperation)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| upperLeftSource | Point | Точка в левом верхнем углу исходного прямоугольника. |
| upperLeftDestination | Point | Точка в левом верхнем углу целевого прямоугольника. |
| blockRegionSize | Size | Размер области, которую нужно передать.. |
| copyPixelOperation | CopyPixelOperation | ne из значений [`CopyPixelOperation`](../../copypixeloperation/). |

### См. также

* struct [Point](../../point/)
* struct [Size](../../size/)
* enum [CopyPixelOperation](../../copypixeloperation/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


