---
title: "クラス Region"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.Region クラス。矩形とパスで構成されたグラフィック形状の内部を記述します。このクラスは継承できません。"
type: docs
weight: 1020
url: /ja/net/aspose.drawing/region/
---
## Region class

矩形とパスで構成されたグラフィック形状の内部を記述します。このクラスは継承できません。

```csharp
public sealed class Region : IDisposable
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Region](region/#constructor)() | `Region` クラスの新しいインスタンスを初期化します。 |
| [Region](region/#constructor_1)(GraphicsPath) | 指定された GraphicsPath を使用して `Region` クラスの新しいインスタンスを初期化します。 |
| [Region](region/#constructor_3)(Rectangle) | 指定された Rectangle 構造体から `Region` クラスの新しいインスタンスを初期化します。 |
| [Region](region/#constructor_4)(RectangleF) | 指定された RectangleF 構造体から `Region` クラスの新しいインスタンスを初期化します。 |
| [Region](region/#constructor_2)(RegionData) | 指定されたデータから `Region` クラスの新しいインスタンスを初期化します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Clone](../../aspose.drawing/region/clone/)() | この Region の正確なコピーを作成します。 |
| [Complement](../../aspose.drawing/region/complement/#complement)(GraphicsPath) | この Region を更新し、指定された GraphicsPath のうちこの Region と交差しない部分を含めます。 |
| [Complement](../../aspose.drawing/region/complement/#complement_1)(Rectangle) | この Region を更新し、指定された Rectangle 構造体のうちこの Region と交差しない部分を含めます。 |
| [Complement](../../aspose.drawing/region/complement/#complement_2)(RectangleF) | この Region を更新し、指定された RectangleF 構造体のうちこの Region と交差しない部分を含めます。 |
| [Complement](../../aspose.drawing/region/complement/#complement_3)(Region) | この Region を更新し、指定された Region のうちこの Region と交差しない部分を含めます。 |
| [Dispose](../../aspose.drawing/region/dispose/)() | この Region が使用しているすべてのリソースを解放します。 |
| [Equals](../../aspose.drawing/region/equals/#equals)(Region, Graphics) | 指定された描画サーフェス上で、指定された Region がこの Region と同一かどうかをテストします。 |
| [Exclude](../../aspose.drawing/region/exclude/#exclude)(GraphicsPath) | この Region を更新し、内部のうち指定された GraphicsPath と交差しない部分だけを含めます。 |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_1)(Rectangle) | この Region を、指定された Rectangle 構造体と交差しない内部の部分のみを含むように更新します。 |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_2)(RectangleF) | この Region を、指定された RectangleF 構造体と交差しない内部の部分のみを含むように更新します。 |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_3)(Region) | この Region を、指定された Region と交差しない内部の部分のみを含むように更新します。 |
| [GetBounds](../../aspose.drawing/region/getbounds/)(Graphics) | Graphics オブジェクトの描画面上でこの Region を囲む矩形を表す RectangleF 構造体を取得します。 |
| [GetRegionData](../../aspose.drawing/region/getregiondata/)() | この Region を記述する情報を表す RegionData を返します。 |
| [GetRegionScans](../../aspose.drawing/region/getregionscans/)(Matrix) | 指定された行列変換が適用された後のこの Region を近似する RectangleF 構造体の配列を返します。 |
| [Intersect](../../aspose.drawing/region/intersect/#intersect)(GraphicsPath) | この Region を、指定された GraphicsPath との交差に更新します。 |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_1)(Rectangle) | この Region を、指定された Rectangle 構造体との交差に更新します。 |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_2)(RectangleF) | この Region を、指定された RectangleF 構造体との交差に更新します。 |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_3)(Region) | この Region を、指定された Region との交差に更新します。 |
| [IsEmpty](../../aspose.drawing/region/isempty/)(Graphics) | 指定された描画面上でこの Region の内部が空であるかどうかをテストします。 |
| [IsInfinite](../../aspose.drawing/region/isinfinite/)(Graphics) | 指定された描画面上でこの Region の内部が無限であるかどうかをテストします。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible)(Point) | 指定された Point 構造体がこの Region に含まれているかどうかをテストします。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_2)(PointF) | 指定された PointF 構造体がこの Region に含まれているかどうかをテストします。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_4)(Rectangle) | 指定された Rectangle 構造体の任意の部分がこの Region に含まれているかどうかをテストします。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_6)(RectangleF) | 指定された RectangleF 構造体の任意の部分がこの Region に含まれているかどうかをテストします。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_11)(float, float) | 指定された点がこの Region に含まれているかどうかをテストします。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_1)(Point, Graphics) | 指定された Graphics を使用して描画した場合に、指定された Point 構造体がこの Region に含まれているかどうかをテストします。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_3)(PointF, Graphics) | 指定された Graphics を使用して描画した場合に、指定された PointF 構造体がこの Region に含まれているかどうかをテストします。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_5)(Rectangle, Graphics) | 指定された Graphics を使用して描画した場合に、指定された Rectangle 構造体の任意の部分がこの Region に含まれているかどうかをテストします。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_7)(RectangleF, Graphics) | 指定された Graphics を使用して描画した場合に、指定された RectangleF 構造体の任意の部分がこの Region に含まれているかどうかをテストします。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_12)(float, float, Graphics) | 指定された Graphics を使用して描画した場合に、指定された点がこの Region に含まれているかどうかをテストします。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_8)(int, int, Graphics) | 指定された Graphics オブジェクトを使用して描画した場合に、指定された点がこの Region オブジェクトに含まれているかどうかをテストします。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_13)(float, float, float, float) | 指定された矩形の任意の部分がこの Region に含まれているかどうかをテストします。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_9)(int, int, int, int) | 指定された矩形の任意の部分がこの Region に含まれているかどうかをテストします。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_14)(float, float, float, float, Graphics) | 指定された Graphics を使用して描画した場合に、指定された矩形の任意の部分がこの Region に含まれているかどうかをテストします。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_10)(int, int, int, int, Graphics) | 指定された Graphics を使用して描画した場合に、指定された矩形の任意の部分がこの Region に含まれているかどうかをテストします。 |
| [MakeEmpty](../../aspose.drawing/region/makeempty/)() | この Region を空の内部に初期化します。 |
| [MakeInfinite](../../aspose.drawing/region/makeinfinite/)() | この Region オブジェクトを無限の内部に初期化します。 |
| [Transform](../../aspose.drawing/region/transform/)(Matrix) | 指定された Matrix によってこの Region を変換します。 |
| [Translate](../../aspose.drawing/region/translate/#translate_1)(float, float) | 指定された量だけこの Region の座標をオフセットします。 |
| [Translate](../../aspose.drawing/region/translate/#translate)(int, int) | 指定された量だけこの Region の座標をオフセットします。 |
| [Union](../../aspose.drawing/region/union/#union)(GraphicsPath) | この Region を自身と指定された GraphicsPath の合併に更新します。 |
| [Union](../../aspose.drawing/region/union/#union_1)(Rectangle) | この Region を自身と指定された Rectangle 構造体の合併に更新します。 |
| [Union](../../aspose.drawing/region/union/#union_2)(RectangleF) | この Region を自身と指定された RectangleF 構造体の合併に更新します。 |
| [Union](../../aspose.drawing/region/union/#union_3)(Region) | この Region を自身と指定された Region の合併に更新します。 |
| [Xor](../../aspose.drawing/region/xor/#xor)(GraphicsPath) | この Region を自身と指定された GraphicsPath の交差を除いた合併に更新します。 |
| [Xor](../../aspose.drawing/region/xor/#xor_1)(Rectangle) | この Region を自身と指定された Rectangle 構造体の交差を除いた合併に更新します。 |
| [Xor](../../aspose.drawing/region/xor/#xor_2)(RectangleF) | この Region を自身と指定された RectangleF 構造体の交差を除いた合併に更新します。 |
| [Xor](../../aspose.drawing/region/xor/#xor_3)(Region) | この Region を自身と指定された Region の交差を除いた合併に更新します。 |

### 参照

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


