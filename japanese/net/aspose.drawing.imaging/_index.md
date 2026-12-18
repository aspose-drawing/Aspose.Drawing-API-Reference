---
title: "Aspose.Drawing.Imaging"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: 
type: docs
weight: 3
url: /ja/net/aspose.drawing.imaging/
---


## クラス

| クラス | 説明 |
| --- | --- |
| [BitmapData](./bitmapdata/) | ビットマップ画像の属性を指定します。BitmapData クラスは Bitmap クラスの LockBits および UnlockBits メソッドで使用されます。継承できません。 |
| [ColorMap](./colormap/) | 色変換のマップを定義します。ImageAttributes クラスのいくつかのメソッドは、ColorMap 構造体の配列であるカラーマップテーブルを使用して画像の色を調整します。継承できません。 |
| [ColorMatrix](./colormatrix/) | RGBA 空間の座標を含む 5 x 5 行列を定義します。ImageAttributes クラスのいくつかのメソッドは、カラーマトリックスを使用して画像の色を調整します。このクラスは継承できません。 |
| [ColorPalette](./colorpalette/) | カラーパレットを構成する色の配列を定義します。これらの色は 32 ビット ARGB カラーです。継承できません。 |
| [Encoder](./encoder/) | Encoder オブジェクトは、画像エンコーダーパラメータのカテゴリを識別するグローバル一意識別子 (GUID) をカプセル化します。 |
| [EncoderParameter](./encoderparameter/) | 画像エンコーダーに値または値の配列を渡すために使用されます。 |
| [EncoderParameters](./encoderparameters/) | EncoderParameter オブジェクトの配列をカプセル化します。 |
| [FrameDimension](./framedimension/) | 画像のフレーム寸法を取得するプロパティを提供します。継承できません。 |
| [ImageAttributes](./imageattributes/) | レンダリング中にビットマップとメタファイルの色がどのように操作されるかに関する情報を含みます。 |
| [ImageCodecInfo](./imagecodecinfo/) | ImageCodecInfo クラスは、インストールされた画像エンコーダーおよびデコーダー（コーデックと呼ばれる）に関するすべての関連情報を取得するために必要なストレージ メンバーとメソッドを提供します。継承できません。 |
| [ImageFormat](./imageformat/) | 画像のファイル形式を指定します。継承できません。 |
| [Metafile](./metafile/) | グラフィック メタファイルを定義します。メタファイルは、記録（構築）および再生（表示）できる一連のグラフィック操作を記述するレコードを含みます。このクラスは継承できません。 |
| [MetafileHeader](./metafileheader/) | 関連付けられた Metafile の属性を含みます。継承できません。 |
| [MetaHeader](./metaheader/) | Windows 形式（WMF）のメタファイルに関する情報を含みます。 |
| [PlayRecordCallback](./playrecordcallback/) | このデリゲートは使用されません。メタファイルのレコードを列挙する例については、[`EnumerateMetafile`](../aspose.drawing/graphics/enumeratemetafile/) を参照してください。 |
| [PropertyItem](./propertyitem/) | 画像ファイルに含めるメタデータ プロパティをカプセル化します。継承できません。 |
| [WmfPlaceableFileHeader](./wmfplaceablefileheader/) | 配置可能なメタファイルを定義します。継承できません。 |
## 列挙型

| 列挙型 | 説明 |
| --- | --- |
| [ColorAdjustType](./coloradjusttype/) | どの GDI+ オブジェクトがカラー調整情報を使用するかを指定します。 |
| [ColorChannelFlag](./colorchannelflag/) | CMYK（シアン、マゼンタ、イエロー、ブラック）カラースペースの個々のチャンネルを指定します。この列挙は[`SetOutputChannel`](../aspose.drawing.imaging/imageattributes/setoutputchannel/)メソッドで使用されます。 |
| [ColorMatrixFlag](./colormatrixflag/) | ImageAttributes のカラーおよびグレースケール調整設定の影響を受ける画像と色のタイプを指定します。 |
| [EmfPlusRecordType](./emfplusrecordtype/) | メタファイルで使用できる、グラフィックコマンドの読み書きに利用できるメソッドを指定します。 |
| [EmfType](./emftype/) | 拡張メタファイル (EMF) に配置されるレコードの性質を指定します。この列挙体は Metafile クラスの複数のコンストラクタで使用されます。 |
| [EncoderValue](./encodervalue/) | JPEG または TIFF 画像エンコーダに渡すパラメータ値を、EncoderParameters) または EncoderParameters) メソッドを使用する際に指定します。 |
| [ImageFlags](./imageflags/) | [`Image`](../aspose.drawing/image/) オブジェクトに含まれるピクセルデータの属性を指定します。Flags プロパティはこの列挙のメンバーを返します。この列挙は FlagsAttribute 属性を持ち、メンバー値のビット単位の組み合わせを可能にします。 |
| [ImageLockMode](./imagelockmode/) | [`LockBits`](../aspose.drawing/bitmap/lockbits/) メソッドの flags パラメータに渡されるフラグを指定します。[`LockBits`](../aspose.drawing/bitmap/lockbits/) メソッドは画像の一部をロックし、ピクセルデータを読み書きできるようにします。 |
| [MetafileFrameUnit](./metafileframeunit/) | メタファイルのサイズ設定および位置決めに使用される矩形の測定単位を指定します。これは Metafile オブジェクトの作成時に指定されます。 |
| [MetafileType](./metafiletype/) | メタファイルの種類を指定します。 |
| [PixelFormat](./pixelformat/) | 画像内の各ピクセルのカラー データ形式を指定します。 |


