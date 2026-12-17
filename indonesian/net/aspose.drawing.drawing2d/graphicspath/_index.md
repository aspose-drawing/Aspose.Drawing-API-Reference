---
title: "Class GraphicsPath"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Aspose.Drawing.Drawing2D.GraphicsPath class. Mewakili serangkaian garis dan kurva yang terhubung"
type: docs
weight: 230
url: /id/net/aspose.drawing.drawing2d/graphicspath/
---
## GraphicsPath class

Mewakili serangkaian garis dan kurva yang terhubung.

```csharp
public class GraphicsPath : IDisposable
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [GraphicsPath](graphicspath/#constructor)() | Menginisialisasi instance baru dari kelas GraphicsPath dengan nilai FillMode Alternate. |
| [GraphicsPath](graphicspath/#constructor_1)(FillMode) | Menginisialisasi instance baru dari kelas `GraphicsPath` dengan enumerasi FillMode yang ditentukan. |
| [GraphicsPath](graphicspath/#constructor_2)(PointF[], byte[]) | Menginisialisasi instance baru dari kelas `GraphicsPath` dengan [`PathPointType`](../pathpointtype/) dan array PointF yang ditentukan. |
| [GraphicsPath](graphicspath/#constructor_4)(Point[], byte[]) | Menginisialisasi instance baru dari kelas `GraphicsPath` dengan [`PathPointType`](../pathpointtype/) yang ditentukan dan array Point. |
| [GraphicsPath](graphicspath/#constructor_3)(PointF[], byte[], FillMode) | Menginisialisasi instance baru dari kelas `GraphicsPath` dengan PathPointType dan array PointF yang ditentukan serta dengan elemen enumerasi FillMode yang ditentukan.. |
| [GraphicsPath](graphicspath/#constructor_5)(Point[], byte[], FillMode) | Menginisialisasi instance baru dari kelas `GraphicsPath` dengan PathPointType dan array Point yang ditentukan serta dengan elemen enumerasi FillMode yang ditentukan.. |

## Properti

| Nama | Description |
| --- | --- |
| [FillMode](../../aspose.drawing.drawing2d/graphicspath/fillmode/) { get; set; } | Mendapatkan atau mengatur enumerasi FillMode yang menentukan bagaimana interior bentuk dalam GraphicsPath ini diisi. |
| [PathData](../../aspose.drawing.drawing2d/graphicspath/pathdata/) { get; } | Mendapatkan PathData yang mengenkapsulasi array titik dan tipe untuk GraphicsPath ini |
| [PathPoints](../../aspose.drawing.drawing2d/graphicspath/pathpoints/) { get; } | Mendapatkan titik-titik dalam jalur. |
| [PathTypes](../../aspose.drawing.drawing2d/graphicspath/pathtypes/) { get; } | Mendapatkan tipe-tipe titik yang bersesuaian dalam array PathPoints. |
| [PointCount](../../aspose.drawing.drawing2d/graphicspath/pointcount/) { get; } | Mendapatkan jumlah elemen dalam array PathPoints atau PathTypes. |

## Metode

| Nama | Description |
| --- | --- |
| [AddArc](../../aspose.drawing.drawing2d/graphicspath/addarc/#addarc)(RectangleF, float, float) | Menambahkan busur elips ke figure saat ini. |
| [AddArc](../../aspose.drawing.drawing2d/graphicspath/addarc/#addarc_1)(float, float, float, float, float, float) | Menambahkan busur elips ke figure saat ini. |
| [AddBezier](../../aspose.drawing.drawing2d/graphicspath/addbezier/#addbezier)(PointF, PointF, PointF, PointF) | Menambahkan kurva Bézier kubik ke figure saat ini. |
| [AddBezier](../../aspose.drawing.drawing2d/graphicspath/addbezier/#addbezier_1)(float, float, float, float, float, float, float, float) | Menambahkan kurva Bézier kubik ke figure saat ini. |
| [AddBeziers](../../aspose.drawing.drawing2d/graphicspath/addbeziers/#addbeziers)(PointF[]) | Menambahkan urutan kurva Bézier kubik yang terhubung ke figure saat ini. |
| [AddBeziers](../../aspose.drawing.drawing2d/graphicspath/addbeziers/#addbeziers_1)(Point[]) | Menambahkan urutan kurva Bézier kubik yang terhubung ke figure saat ini. |
| [AddClosedCurve](../../aspose.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve)(PointF[]) | Menambahkan kurva tertutup ke jalur ini. Kurva spline kardinal digunakan karena kurva melewati setiap titik dalam array. |
| [AddClosedCurve](../../aspose.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve_1)(PointF[], float) | Menambahkan kurva tertutup ke jalur ini. Kurva spline kardinal digunakan karena kurva melewati setiap titik dalam array. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve)(PointF[]) | Menambahkan kurva spline ke figure saat ini. Kurva spline kardinal digunakan karena kurva melewati setiap titik dalam array. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_3)(Point[]) | Menambahkan kurva spline ke figure saat ini. Kurva spline kardinal digunakan karena kurva melewati setiap titik dalam array. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_2)(PointF[], float) | Menambahkan kurva spline ke figure saat ini. |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_1)(PointF[], int, int, float) | Menambahkan kurva spline ke figure saat ini. |
| [AddEllipse](../../aspose.drawing.drawing2d/graphicspath/addellipse/#addellipse)(RectangleF) | Menambahkan elips ke jalur saat ini. |
| [AddEllipse](../../aspose.drawing.drawing2d/graphicspath/addellipse/#addellipse_1)(float, float, float, float) | Menambahkan elips ke jalur saat ini. |
| [AddLine](../../aspose.drawing.drawing2d/graphicspath/addline/#addline)(PointF, PointF) | Menambahkan segmen garis ke GraphicsPath ini. |
| [AddLine](../../aspose.drawing.drawing2d/graphicspath/addline/#addline_1)(float, float, float, float) | Menambahkan segmen garis ke GraphicsPath ini. |
| [AddLines](../../aspose.drawing.drawing2d/graphicspath/addlines/#addlines)(PointF[]) | Menambahkan serangkaian segmen garis yang terhubung ke akhir GraphicsPath ini. |
| [AddLines](../../aspose.drawing.drawing2d/graphicspath/addlines/#addlines_1)(Point[]) | Menambahkan serangkaian segmen garis yang terhubung ke akhir GraphicsPath ini. |
| [AddPath](../../aspose.drawing.drawing2d/graphicspath/addpath/)(GraphicsPath, bool) | Menambahkan GraphicsPath yang ditentukan ke jalur ini. |
| [AddPie](../../aspose.drawing.drawing2d/graphicspath/addpie/#addpie)(Rectangle, float, float) | Menambahkan kontur bentuk pai ke jalur ini. |
| [AddPie](../../aspose.drawing.drawing2d/graphicspath/addpie/#addpie_1)(float, float, float, float, float, float) | Menambahkan kontur bentuk pai ke jalur ini. |
| [AddPolygon](../../aspose.drawing.drawing2d/graphicspath/addpolygon/#addpolygon)(PointF[]) | Menambahkan poligon ke jalur ini. |
| [AddPolygon](../../aspose.drawing.drawing2d/graphicspath/addpolygon/#addpolygon_1)(Point[]) | Menambahkan poligon ke jalur ini. |
| [AddRectangle](../../aspose.drawing.drawing2d/graphicspath/addrectangle/#addrectangle)(Rectangle) | Menambahkan persegi panjang ke jalur ini. |
| [AddRectangle](../../aspose.drawing.drawing2d/graphicspath/addrectangle/#addrectangle_1)(RectangleF) | Menambahkan persegi panjang ke jalur ini. |
| [AddRectangles](../../aspose.drawing.drawing2d/graphicspath/addrectangles/#addrectangles)(RectangleF[]) | Menambahkan serangkaian persegi panjang ke jalur ini. |
| [AddRectangles](../../aspose.drawing.drawing2d/graphicspath/addrectangles/#addrectangles_1)(Rectangle[]) | Menambahkan serangkaian persegi panjang ke jalur ini. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring)(string, FontFamily, int, float, Point, StringFormat) | Menambahkan string teks ke jalur ini. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_1)(string, FontFamily, int, float, PointF, StringFormat) | Menambahkan string teks ke jalur ini. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_2)(string, FontFamily, int, float, Rectangle, StringFormat) | Menambahkan string teks ke jalur ini. |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_3)(string, FontFamily, int, float, RectangleF, StringFormat) | Menambahkan string teks ke jalur ini. |
| [Clone](../../aspose.drawing.drawing2d/graphicspath/clone/)() | Membuat salinan objek jalur saat ini. |
| [CloseAllFigures](../../aspose.drawing.drawing2d/graphicspath/closeallfigures/)() | Menutup semua figure terbuka dalam jalur ini dan memulai figure baru. Ia menutup setiap figure terbuka dengan menghubungkan garis dari titik akhir ke titik awalnya. |
| [CloseFigure](../../aspose.drawing.drawing2d/graphicspath/closefigure/)() | Menutup gambar saat ini dan memulai gambar baru. Jika gambar saat ini berisi rangkaian garis dan kurva yang terhubung, metode ini menutup lingkaran dengan menghubungkan sebuah garis dari titik akhir ke titik awal. |
| [Dispose](../../aspose.drawing.drawing2d/graphicspath/dispose/)() | Melepaskan semua sumber daya yang digunakan oleh GraphicsPath ini. |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten)() | Mengonversi setiap kurva dalam jalur ini menjadi urutan segmen garis yang terhubung. |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten_1)(Matrix) | Menerapkan transformasi yang ditentukan lalu mengonversi setiap kurva dalam GraphicsPath ini. |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten_2)(Matrix, float) | Mengonversi setiap kurva dalam GraphicsPath ini menjadi urutan segmen garis yang terhubung. |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds)() | Mengembalikan sebuah persegi panjang yang membatasi GraphicsPath ini. |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds_1)(Matrix) | Mengembalikan sebuah persegi panjang yang membatasi GraphicsPath ini ketika jalur ini ditransformasikan oleh Matrix yang ditentukan. |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds_2)(Matrix, Pen) | Mengembalikan sebuah persegi panjang yang membatasi GraphicsPath ini ketika jalur saat ini ditransformasikan oleh Matrix yang ditentukan dan digambar dengan Pen yang ditentukan. |
| [GetLastPoint](../../aspose.drawing.drawing2d/graphicspath/getlastpoint/)() | Mengambil titik terakhir dalam array PathPoints dari `GraphicsPath` ini. |
| [IsOutlineVisible](../../aspose.drawing.drawing2d/graphicspath/isoutlinevisible/)(PointF, Pen) | Menunjukkan apakah titik yang ditentukan berada di dalam (di bawah) kontur GraphicsPath ini ketika digambar dengan Pen yang ditentukan. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible)(Point) | Menunjukkan apakah titik yang ditentukan berada di dalam GraphicsPath ini. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_2)(PointF) | Menunjukkan apakah titik yang ditentukan berada di dalam GraphicsPath ini. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_6)(float, float) | Menunjukkan apakah titik yang ditentukan berada di dalam GraphicsPath ini. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_4)(int, int) | Menunjukkan apakah titik yang ditentukan berada di dalam GraphicsPath ini. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_1)(Point, Graphics) | Menunjukkan apakah titik yang ditentukan berada di dalam GraphicsPath ini, menggunakan Graphics yang ditentukan. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_3)(PointF, Graphics) | Menunjukkan apakah titik yang ditentukan berada di dalam GraphicsPath ini, menggunakan Graphics yang ditentukan. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_7)(float, float, Graphics) | Menunjukkan apakah titik yang ditentukan berada di dalam GraphicsPath ini, menggunakan Graphics yang ditentukan. |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_5)(int, int, Graphics) | Menunjukkan apakah titik yang ditentukan berada di dalam GraphicsPath ini, menggunakan Graphics yang ditentukan. |
| [Reset](../../aspose.drawing.drawing2d/graphicspath/reset/)() | Mengosongkan array [`PathPoints`](./pathpoints/) dan [`PathTypes`](./pathtypes/) serta mengatur [`FillMode`](../fillmode/) ke Alternate. |
| [Reverse](../../aspose.drawing.drawing2d/graphicspath/reverse/)() | Membalik urutan titik dalam array [`PathPoints`](./pathpoints/) dari `GraphicsPath` ini. |
| [SetMarkers](../../aspose.drawing.drawing2d/graphicspath/setmarkers/)() | Mengatur penanda pada `GraphicsPath` ini. |
| [StartFigure](../../aspose.drawing.drawing2d/graphicspath/startfigure/)() | Memulai gambar baru tanpa menutup gambar saat ini. Semua titik berikutnya yang ditambahkan ke jalur akan ditambahkan ke gambar baru ini. |
| [Transform](../../aspose.drawing.drawing2d/graphicspath/transform/)(Matrix) | Menerapkan matriks transformasi ke GraphicsPath ini. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp)(PointF[], RectangleF) | Menerapkan transformasi warp, yang didefinisikan oleh sebuah persegi panjang dan sebuah paralelogram, ke `GraphicsPath` ini. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_1)(PointF[], RectangleF, Matrix) | Menerapkan transformasi warp, yang didefinisikan oleh sebuah persegi panjang dan sebuah paralelogram, ke `GraphicsPath` ini. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_2)(PointF[], RectangleF, Matrix, WarpMode) | Menerapkan transformasi warp, yang didefinisikan oleh sebuah persegi panjang dan sebuah paralelogram, ke `GraphicsPath` ini. |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_3)(PointF[], RectangleF, Matrix, WarpMode, float) | Menerapkan transformasi warp, yang didefinisikan oleh sebuah persegi panjang dan sebuah paralelogram, ke `GraphicsPath` ini. |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen)(Pen) | Menambahkan kontur tambahan ke jalur. |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen_1)(Pen, Matrix) | Menambahkan kontur tambahan ke GraphicsPath. |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen_2)(Pen, Matrix, float) | Mengganti GraphicsPath ini dengan kurva yang melingkupi area yang diisi ketika jalur ini digambar dengan pen yang ditentukan. |

### Lihat Juga

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


