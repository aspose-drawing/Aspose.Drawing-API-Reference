---
title: "Enum MetafileType"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.Imaging.MetafileType enum. 메타파일 유형을 지정합니다"
type: docs
weight: 800
url: /ko/net/aspose.drawing.imaging/metafiletype/
---
## MetafileType enumeration

메타파일의 유형을 지정합니다.

```csharp
public enum MetafileType
```

### 값

| Name | 값 | 설명 |
| --- | --- | --- |
| Invalid | `0` | GDI+에서 인식되지 않는 메타파일 형식을 지정합니다. |
| Wmf | `1` | WMF(Windows Metafile) 파일을 지정합니다. 이러한 파일은 GDI 레코드만 포함합니다. |
| WmfPlaceable | `2` | 앞에 배치 가능한 메타파일 헤더가 있는 WMF(Windows Metafile) 파일을 지정합니다. |
| Emf | `3` | 향상된 메타파일(EMF) 파일을 지정합니다. 이러한 파일은 GDI 레코드만 포함합니다. |
| EmfPlusOnly | `4` | EMF+ 파일을 지정합니다. 이러한 파일은 GDI+ 레코드만 포함하며 GDI+를 사용하여 표시해야 합니다. GDI를 사용하여 레코드를 표시하면 예측할 수 없는 결과가 발생할 수 있습니다. |
| EmfPlusDual | `5` | EMF+ Dual 파일을 지정합니다. 이러한 파일은 GDI+ 레코드와 대체 GDI 레코드를 모두 포함하며 GDI 또는 GDI+를 사용하여 표시할 수 있습니다. GDI를 사용하여 레코드를 표시하면 일부 품질 저하가 발생할 수 있습니다. |

### See Also

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


