---
title: "열거형 ImageLockMode"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.Imaging.ImageLockMode 열거형. LockBits 메서드의 flags 매개변수에 전달되는 플래그를 지정합니다. LockBits 메서드는 이미지의 일부를 잠가 픽셀 데이터를 읽거나 쓸 수 있게 합니다."
type: docs
weight: 750
url: /ko/net/aspose.drawing.imaging/imagelockmode/
---
## ImageLockMode enumeration

`[`LockBits`](../../aspose.drawing/bitmap/lockbits/)` 메서드의 flags 매개변수에 전달되는 플래그를 지정합니다. `[`LockBits`](../../aspose.drawing/bitmap/lockbits/)` 메서드는 이미지의 일부를 잠가 픽셀 데이터를 읽거나 쓸 수 있게 합니다.

```csharp
public enum ImageLockMode
```

### 값

| Name | 값 | 설명 |
| --- | --- | --- |
| ReadOnly | `1` | 이미지의 일부가 읽기 전용으로 잠겼음을 지정합니다. |
| WriteOnly | `2` | 이미지의 일부가 쓰기 전용으로 잠겼음을 지정합니다. |
| ReadWrite | `3` | 이미지의 일부가 읽기 또는 쓰기 전용으로 잠겼음을 지정합니다. |
| UserInputBuffer | `4` | 픽셀 데이터를 읽거나 쓰는 데 사용되는 버퍼가 사용자가 할당함을 지정합니다. 이 플래그가 설정되면 `[`LockBits`](../../aspose.drawing/bitmap/lockbits/)` 메서드의 *flags* 매개변수가 입력 매개변수(그리고 경우에 따라 출력 매개변수)로 사용됩니다. 이 플래그가 해제되면 *flags* 매개변수는 출력 매개변수로만 사용됩니다. |

### See Also

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


