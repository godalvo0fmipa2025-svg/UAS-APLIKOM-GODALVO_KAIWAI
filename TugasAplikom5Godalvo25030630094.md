# Visualisasi grafik tiga dimensi

**Tugas 5 · Aplikasi Komputer**  
Godalvo Hendrison Kaiwai · NIM 25030630094 · Matematika F, Universitas Negeri Yogyakarta

Menggambarkan permukaan dan kurva ruang dari persamaan atau data. Sudut pandang, warna, garis kontur, dan irisan membantu membandingkan bentuk permukaan.

[Buka PDF](../docs/TugasAplikom5Godalvo25030630094.pdf) · [Notebook EMT](../EMT/TugasAplikom5Godalvo25030630094.en) · [Sumber LaTeX](../LaTeX/TugasAplikom5Godalvo25030630094.tex)

Mata kuliah : Aplikasi Komputer (visualisasi 3D dengan EMT)

Berkas : Notebook EMT (.en), disunting dari EMT4Plot3D.en

Bahasa : Indonesia

TUJUAN Menjelaskan teori, memformulasikan masalah, membuat grafik, dan menafsirkan output EMT pada 15 kemampuan pembelajaran yang tercantum di tugas.

PETA ISI

BAGIAN A : 15 topik wajib disertai teori, soal, kode, dan interpretasi.

BAGIAN B : Praktikum lanjutan dengan contoh-contoh dari notebook dosen.

BAGIAN C : Catatan pemeriksaan, latihan, dan referensi materi.

LANDASAN TEORI UMUM

Grafik fungsi dua variabel z=f(x,y) adalah himpunan titik (x,y,f(x,y)).

Domain D menentukan bagian bidang xy yang dapat dipetakan ke ruang 3D.

Kurva tingkat f(x,y)=k menghubungkan titik yang mempunyai tinggi sama.

Permukaan parametrik ditulis r(u,v)=(x(u,v),y(u,v),z(u,v)).

Permukaan implisit diberikan F(x,y,z)=0 tanpa harus menyatakan z=f(x,y).

Ketelitian visual ditentukan oleh resolusi sampel, bukan pembuktian analitis.

$$
S = \{(x,y,f(x,y)):(x,y)\in D\}
$$

$$
C_k = \{(x,y):f(x,y)=k\}
$$

$$
\mathbf{r}(u,v)=\bigl(x(u,v),y(u,v),z(u,v)\bigr)
$$

$$
F(x,y,z)=0
$$

## Bagian a - pembahasan 15 topik wajib

## 01. Fungsi Dua Variabel dalam Bentuk Ekspresi Langsung

Teori: z=f(x,y) menggambarkan ketinggian di setiap titik domain xy. Paraboloid eliptik z=x^2+y^2 mempunyai titik minimum di (0,0,0). Sebaliknya z=x^2-y^2 adalah paraboloid hiperbolik (permukaan pelana).

SOAL 01A (Kalkulus multivariabel): Gambar z=x^2+y^2 untuk -2\<=x,y\<=2.

$$
z=x^2+y^2,\qquad -2\leq x,y\leq 2
$$

```text
>plot3d("x^2+y^2",r=2,n=60,>hue,grid=12,angle=45°,height=25°):
```

![01. Fungsi Dua Variabel dalam Bentuk Ekspresi Langsung](../EMT/Images/TugasAplikom5Godalvo25030630094-001.png)

HASIL: Permukaan berbentuk mangkuk; semua z\>=0 dan minimum z=0 terjadi hanya pada titik asal. Irisan z=k (k\>0) berupa lingkaran berjari-jari sqrt(k).

SOAL 01B: Bandingkan dengan permukaan pelana z=x^2-y^2.

$$
z=x^2-y^2
$$

```text
>plot3d("x^2-y^2",r=2,>spectral,>contour,angle=45°):
```

![01. Fungsi Dua Variabel dalam Bentuk Ekspresi Langsung](../EMT/Images/TugasAplikom5Godalvo25030630094-002.png)

HASIL: Sepanjang sumbu x grafik naik, tetapi sepanjang sumbu y turun; (0,0,0) merupakan titik pelana, bukan minimum ataupun maksimum lokal.

## 02. Fungsi Dua Variabel Disimpan sebagai Variabel Ekspresi

Teori: ekspresi disimpan sebagai string agar dapat dipakai berulang. Ini memudahkan perbandingan gaya, domain dan sudut tanpa mengetik ulang rumus.

SOAL 02: Simpan fungsi gelombang dan visualisasikan pada domain \[-pi,pi\]^2.

$$
z=\sin(x)\cos(y)+\frac{xy}{5}
$$

```text
>gelombang3d="sin(x)*cos(y)+x*y/5";
>plot3d(gelombang3d,r=pi,n=65,>spectral,>contour,angle=35°):
```

![02. Fungsi Dua Variabel Disimpan sebagai Variabel Ekspresi](../EMT/Images/TugasAplikom5Godalvo25030630094-003.png)

HASIL: Suku trigonometri menghasilkan puncak/lembah periodik, sedangkan xy/5 memiringkan permukaan di empat kuadran. String gelombang3d dapat diedit.

```text
>plot3d(gelombang3d,r=pi,>hue,grid=14,angle=115°,height=25°):
```

![02. Fungsi Dua Variabel Disimpan sebagai Variabel Ekspresi](../EMT/Images/TugasAplikom5Godalvo25030630094-004.png)

HASIL: Bentuk matematis sama; perbedaan hanya arah pandang dan cara pewarnaan.

## 03. Fungsi Dua Variabel yang Didefinisikan sebagai Fungsi Numerik

Teori: function dengan := menghitung nilai numerik f(x,y) saat dipanggil. Hasil numerik digunakan EMT untuk merakit permukaan dari titik sampel.

SOAL 03: Plot fungsi Gaussian yang berosilasi sepanjang arah x.

$$
f(x,y)=e^{-(x^2+y^2)}\cos(3x)
$$

```text
>function numerik3d(x,y) := exp(-(x^2+y^2))*cos(3*x);
>plot3d("numerik3d(x,y)",r=2,n=80,>spectral,>contour):
```

![03. Fungsi Dua Variabel yang Didefinisikan sebagai Fungsi Numerik](../EMT/Images/TugasAplikom5Godalvo25030630094-005.png)

HASIL: Amplitudo mengecil saat (x,y) menjauh dari pusat karena faktor eksponensial; gelombang searah x berasal dari cos(3x).

## 04. Fungsi Dua Variabel yang Didefinisikan sebagai Fungsi Simbolik

Teori: operator &= menghubungkan fungsi dengan komputasi simbolik Maxima. Bentuk kuadrat positif definit mempunyai minimum di titik asal jika matriks kuadratiknya positif definit. Pada soal ini 1\*3-1^2=2\>0.

SOAL 04: Definisikan q(x,y) secara simbolik dan tampilkan grafiknya.

$$
q(x,y)=x^2+2xy+3y^2=(x+y)^2+2y^2
$$

```text
>function simbolik3d(x,y) &= x^2+2*x*y+3*y^2;
>plot3d("simbolik3d(x,y)",r=2,n=65,>spectral,>contour):
```

![04. Fungsi Dua Variabel yang Didefinisikan sebagai Fungsi Simbolik](../EMT/Images/TugasAplikom5Godalvo25030630094-006.png)

HASIL: Paraboloid miring namun tetap terbuka ke atas; satu-satunya minimum global berada pada (0,0) dengan q=0. Bentuk terurai membuktikannya.

## 05. Data x, y, z dalam Ruang Tiga Dimensi

Teori: koordinat x, y, z dapat dibentuk oleh matriks pada kisi parameter. Vektor baris dan vektor kolom menghasilkan kisi kombinasi dua parameter.

SOAL 05: Plot permukaan z=xy dari tabel koordinat \[-1,1\]^2.

$$
(x,y,z)=(u,v,uv),\quad -1\leq u,v\leq1
$$

```text
>u=-1:0.05:1; v=(-1:0.05:1)';
>plot3d(u,v,u*v,grid=10,>hue,angle=35°):
```

![05. Data x, y, z dalam Ruang Tiga Dimensi](../EMT/Images/TugasAplikom5Godalvo25030630094-007.png)

HASIL: Keempat sudut domain membentuk pergantian tanda tinggi; tampilan menunjukkan bentuk pelana. Data matriks eksplisit tidak memerlukan string rumus.

## 06. Grafik 3D Interaktif dan Animasi

Teori: interaksi \>user dapat memutar tampilan dengan tombol arah; +/- memperbesar/memperkecil, SPACE mengatur ulang, ENTER mengakhiri.

SOAL 06A: Jelajahi visual permukaan Gaussian secara interaktif.

```text
>plot3d("exp(-x^2-y^2)",r=2,>spectral,>user, ...
> title="Putar dengan tombol arah; ENTER untuk selesai"):
```

![Putar dengan tombol arah; ENTER untuk selesai](../EMT/Images/TugasAplikom5Godalvo25030630094-008.png)

HASIL: Puncak tetap berada di (0,0,1) walaupun perspektif diubah.

SOAL 06B: Buat animasi putaran grafik yang sama. Fungsi rotate membuat rangkaian frame; proses dapat memerlukan waktu.

```text
>function demonstrasiRotasi() := plot3d("x^2+y^2",r=2,>hue);
>rotate("demonstrasiRotasi"); demonstrasiRotasi():
```

![06. Grafik 3D Interaktif dan Animasi](../EMT/Images/TugasAplikom5Godalvo25030630094-009.png)

HASIL: Perspektif berputar, tetapi nilai z dan domain tidak berubah. Perhatikan perbedaan perubahan objek dengan perubahan kamera.

## 07. Fungsi/Kurva Parametrik 3D

Teori: satu parameter t membentuk kurva ruang; dua parameter (u,v) membentuk permukaan ruang. Perubahan parameter mengubah titik-titik gambar.

SOAL 07A (Trigonometri): Gambar heliks yang mengelilingi sumbu z.

$$
\mathbf r(t)=(\cos t,\sin t,t/(2\pi)),\quad 0\leq t\leq4\pi
$$

```text
>t=linspace(0,4*pi,500);
>plot3d(cos(t),sin(t),t/(2*pi),>wire,linewidth=3,wirecolor=blue):
```

![07. Fungsi/Kurva Parametrik 3D](../EMT/Images/TugasAplikom5Godalvo25030630094-010.png)

HASIL: Jari-jari heliks sama dengan 1 dan tinggi naik 1 tiap satu putaran; dua putaran menghasilkan interval z dari 0 sampai 2.

SOAL 07B (Geometri): Gambar torus menggunakan dua parameter.

$$
x=(R+r\cos v)\cos u,\ y=(R+r\cos v)\sin u,\ z=r\sin v
$$

```text
>u=linspace(0,2*pi,100); v=linspace(0,2*pi,75)';
>R=2; r=0.6;
>plot3d((R+r*cos(v))*cos(u),(R+r*cos(v))*sin(u),r*sin(v), ...
> >hue,<frame,grid=[14,10],zoom=4):
```

![07. Fungsi/Kurva Parametrik 3D](../EMT/Images/TugasAplikom5Godalvo25030630094-011.png)

HASIL: Permukaan menyerupai donat dengan jari-jari pusat R=2 dan jari-jari penampang r=0.6. Karena R\>r, lubang tengah tetap terbuka.

## 08. Fungsi Implisit Tiga Dimensi

Teori: F(x,y,z)=0 tidak harus dapat diubah menjadi satu fungsi z=f(x,y). Pada EMT, \>implicit memperlihatkan irisan permukaan dalam tiga arah.

SOAL 08: Visualisasikan himpunan penyelesaian persamaan bola.

$$
x^2+y^2+z^2=4
$$

```text
>plot3d("x^2+y^2+z^2-4",r=2.2,>implicit,zoom=3):
```

![08. Fungsi Implisit Tiga Dimensi](../EMT/Images/TugasAplikom5Godalvo25030630094-012.png)

HASIL: Irisan bidang koordinat menunjukkan penampang lingkaran bola berpusat di (0,0,0) dengan jari-jari 2; mode implicit bukan solid tertutup.

## 09. Titik dan Awan Titik 3D

Teori: tiga vektor dengan panjang sama menentukan koordinat tiap titik. Parameter points=true dan style="." menampilkan titik tanpa garis penghubung.

SOAL 09: Gambarkan lima titik hasil pengukuran hipotetis.

$$
P_i=(x_i,y_i,z_i),\qquad i=1,\ldots,5
$$

```text
>xp=[-2,-1,0,1,2]; yp=[1,-1,0,2,-2]; zp=[1,2,0,3,1];
>plot3d(xp,yp,zp,points=true,style=".",zoom=3):
```

![09. Titik dan Awan Titik 3D](../EMT/Images/TugasAplikom5Godalvo25030630094-013.png)

HASIL: Lima titik terpisah di ruang; susunan tidak membentuk bidang halus.

## 10. Pengaturan Tampilan, Warna, dan Sudut Pandang

Teori: angle mengendalikan orientasi horizontal, height elevasi pandangan, zoom pembesaran, spectral peta warna, light arah sinar, amb cahaya lingkungan.

SOAL 10: Bandingkan perspektif berbeda pada permukaan yang sama.

```text
>plot3d("sin(x)*cos(y)",r=pi,angle=35°,height=30°,>spectral,grid=10):
```

![10. Pengaturan Tampilan, Warna, dan Sudut Pandang](../EMT/Images/TugasAplikom5Godalvo25030630094-014.png)

```text
>plot3d("sin(x)*cos(y)",r=pi,angle=120°,height=15°, ...
> hue=true,light=[1,1,2],amb=0.3,grid=12):
```

![10. Pengaturan Tampilan, Warna, dan Sudut Pandang](../EMT/Images/TugasAplikom5Godalvo25030630094-015.png)

HASIL: Tinggi puncak dan lembah matematis sama; bayangan, arah pandang, dan warna menonjolkan bagian permukaan yang berbeda.

## 11. Garis Kontur dan Bidang Kontur

Teori: garis kontur f(x,y)=k menyatakan elevasi k yang konstan. \>cp memproyeksikan kontur ke bidang datar di bawah permukaan.

SOAL 11: Gambar bukit Gaussian beserta peta ketinggiannya.

$$
z=e^{-x^2-y^2},\quad z=k\Rightarrow x^2+y^2=-\ln k
$$

```text
>plot3d("exp(-x^2-y^2)",r=2,>spectral,>contour,>cp, ...
> cpcolor=green,n=80,zoom=3.5):
```

![11. Garis Kontur dan Bidang Kontur](../EMT/Images/TugasAplikom5Godalvo25030630094-016.png)

HASIL: Garis tingkat konsentris; jaraknya bergantung besar gradien. Untuk 0\<k\<=1, setiap kontur merupakan lingkaran radius sqrt(-ln k).

## 12. Grafik 3D dalam Modus Anaglif (Anaglyph)

Teori: anaglyph membedakan posisi kamera kiri/kanan dan memadukan warna merah-sian. Efek kedalaman sebaiknya dilihat memakai kacamata merah-sian.

SOAL 12: Ubah permukaan paraboloid menjadi gambar anaglif.

```text
>plot3d("x^2+y^2",r=2,>anaglyph,angle=30°,height=20°):
```

![12. Grafik 3D dalam Modus Anaglif (Anaglyph)](../EMT/Images/TugasAplikom5Godalvo25030630094-017.png)

HASIL: Pemisahan warna menciptakan kesan stereoskopis saat memakai kacamata yang sesuai. Rumus dan nilai permukaan tidak berubah.

## 13. Diagram Batang Tiga Dimensi

Teori: bar=true menggunakan vektor batas sel x,y (masing-masing n+1) dan matriks z berukuran n x n sebagai ketinggian batang.

SOAL 13: Tampilkan tinggi z=x^2+y^2 pada kisi teratur.

```text
>xb=-1:0.2:1; yb=xb'; zb=xb^2+yb^2;
>xbatas=(xb|1.2)-0.1; ybatas=(yb_1.2)-0.1;
>plot3d(xbatas,ybatas,zb,bar=true):
```

![13. Diagram Batang Tiga Dimensi](../EMT/Images/TugasAplikom5Godalvo25030630094-018.png)

HASIL: Setiap sel kisi dinyatakan sebagai batang. Batang di tepi domain lebih tinggi daripada batang mendekati (0,0).

## 14. Permukaan Benda Putar

Teori: memutar kurva r=f(z) terhadap sumbu z menghasilkan (r(z)cos t,r(z)sin t,z), dengan sudut t dari 0 hingga 2pi.

SOAL 14A: Buat permukaan dengan memutar y=1+x^2 pada sumbu x.

```text
>plot3d("1+x^2",a=-2,b=2,rotate=1,grid=10):
```

![14. Permukaan Benda Putar](../EMT/Images/TugasAplikom5Godalvo25030630094-019.png)

HASIL: Permukaan mempunyai penampang lingkaran; jari-jarinya mengikuti fungsi 1+x^2 dan membesar saat |x| meningkat.

SOAL 14B: Nyatakan benda putar secara parametrik mengitari sumbu z.

$$
(x,y,z)=((1+z^2)\cos t,(1+z^2)\sin t,z)
$$

```text
>zz=linspace(-2,2,80); tt=linspace(0,2*pi,100)';
>jari=1+zz^2;
>plot3d(jari*cos(tt),jari*sin(tt),zz,>hue,grid=[10,12],zoom=4):
```

![14. Permukaan Benda Putar](../EMT/Images/TugasAplikom5Godalvo25030630094-020.png)

HASIL: Lingkaran horizontal menyempit pada z=0 dan melebar menuju kedua ujung; permukaan simetris terhadap bidang z=0.

## 15. Grafik 3D dengan POV-Ray di EMT

Teori: POV-Ray melakukan ray tracing dengan material, pencahayaan dan bayangan realistis. Instalasi POV-Ray bukan bagian dari EMT standar. Langkah: instal POV-Ray; pastikan executable ada di PATH atau set defaultpovray sesuai komputer; jalankan load povray; lalu pov3d(...). PERINGATAN: perintah berikut hanya dijalankan jika POV-Ray sudah terpasang.

SOAL 15: Bandingkan plot standar dengan render ray tracing.

$$
z=x^2+y^2,\quad -1\leq x,y\leq1
$$

```text
>plot3d("x^2+y^2",r=1,>hue,zoom=3):
```

![15. Grafik 3D dengan POV-Ray di EMT](../EMT/Images/TugasAplikom5Godalvo25030630094-021.png)

HASIL: plot standar EMT cepat, cukup untuk melihat bentuk paraboloid. Contoh PERLU POV-RAY: pilih dan jalankan kedua perintah di bawah secara manual hanya setelah pengaturan instalasi selesai. \>load povray; \>pov3d("x^2+y^2",r=1,zoom=3);

HASIL YANG DIHARAPKAN: Bentuk paraboloid tetap sama, sedangkan bayangan, gradasi dan kualitas permukaan tergantung mesin ray tracing.

## Latihan terapan - talang bergelombang melengkung (dari notebook asli)

SOAL: Modifikasi talang lurus menjadi talang berbelok mendatar, lalu menjadi talang melingkar yang semakin turun sepanjang lintasan. Gunakan u sebagai koordinat melintang dan v sebagai sudut lintasan.

$$
X=(R+u)\cos v,\quad Y=(R+u)\sin v,\quad Z=u^2+0.15\sin(4v)
$$

```text
>u=linspace(-0.6,0.6,65); v=linspace(0,1.5*pi,180)';
>R=3;
>Xtal=(R+u)*cos(v); Ytal=(R+u)*sin(v);
>Ztal=u^2+0.15*sin(4*v);
>plot3d(Xtal,Ytal,Ztal,>hue,grid=[8,18],<frame,zoom=3.5):
```

![Latihan terapan - talang bergelombang melengkung (dari notebook asli)](../EMT/Images/TugasAplikom5Godalvo25030630094-022.png)

HASIL: Dasar talang melingkari pusat lintasan pada bidang xy; profil cekung melintang berasal dari u^2, gelombang berasal dari sin(4v).

SOAL LANJUTAN: Tambah penurunan elevasi seiring bertambahnya sudut v.

$$
Z(u,v)=u^2-0.25v+0.15\sin(4v)
$$

```text
>Zturun=u^2-0.25*v+0.15*sin(4*v);
>plot3d(Xtal,Ytal,Zturun,>hue,grid=[8,18],<frame,zoom=3.5):
```

![Latihan terapan - talang bergelombang melengkung (dari notebook asli)](../EMT/Images/TugasAplikom5Godalvo25030630094-023.png)

HASIL: Bentuk melingkar tidak berubah secara horizontal, tetapi setiap pertambahan sudut menyebabkan elevasi rata-rata berkurang sebesar 0.25v. Ini menyerupai jalur seluncur spiral dengan sisi cekung.

## BAGIAN B - PRAKTIKUM LANJUTAN DARI NOTEBOOK EMT4Plot3D.en

Bagian ini membahas 84 ilustrasi dari sumber dalam urutan semula. Catatan naratif berbahasa Inggris diganti catatan bahasa Indonesia. Sebagian besar kode asli dipertahankan; contoh yang diketahui bermasalah diberi tanda tidak aktif agar tidak mengulang error. Keluaran lama dan rujukan PNG dilepas karena gambar pendamping tidak disertakan. Jalankan kode plot ulang. Rumus Latex pada soal dipertahankan. Tanda \[Axx\] adalah penanda ilustrasi asal.

## B.01. Menggambar Plot 3D dengan EMT

Pengantar proyeksi sentral dan grafik z=f(x,y). EMT menyembunyikan sisi permukaan yang tertutup menggunakan pemilahan bidang.

```text
>aspect(1.5); plot3d("x^2+sin(y)",-5,5,0,6*pi):
```

![B.01. Menggambar Plot 3D dengan EMT](../EMT/Images/TugasAplikom5Godalvo25030630094-024.png)

ANALISIS CONTOH ASAL \[A01\]: Permukaan talang z=x^2+sin(y) cekung ke atas pada arah x dan berombak pada arah y.

```text
>plot3d("x^2+x*sin(y)",-5,5,0,6*pi):
```

![B.01. Menggambar Plot 3D dengan EMT](../EMT/Images/TugasAplikom5Godalvo25030630094-025.png)

ANALISIS CONTOH ASAL \[A02\]: Pada z=x^2+x sin(y), amplitudo ombak dipengaruhi x; bentuk cekungan menjadi tidak seragam.

Tantangan talang melingkar dari file asal SUDAH DIKERJAKAN pada Bagian A, setelah subtopik 15. Dua solusi parametrik diberikan lengkap.

## B.02. Fungsi Dua Variabel (Pendalaman)

Fungsi dua variabel dapat berupa ekspresi, nama fungsi, atau matriks. n mengatur jumlah sampel; grid mengatur tampilan kisi. Parameter r membatasi daerah simetris, sedangkan a,b,c,d memberi batas terpisah.

```text
>plot3d("x^2+y^2"):
```

![B.02. Fungsi Dua Variabel (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-026.png)

ANALISIS CONTOH ASAL \[A03\]: Paraboloid z=x^2+y^2, minimum di pusat; lingkaran merupakan garis ketinggian tetap.

```text
>plot3d("exp(-x^2+y^2)",>user, ...
>  title="Tombol arah untuk memutar, ENTER untuk selesai"):
```

![Tombol arah untuk memutar, ENTER untuk selesai](../EMT/Images/TugasAplikom5Godalvo25030630094-027.png)

ANALISIS CONTOH ASAL \[A04\]: Interaksi keyboard mengubah perspektif, bukan rumus permukaan z=exp(-x^2+y^2).

```text
>plot3d("exp(-(x^2+y^2)/5)",r=10,n=80,fscale=4,scale=1.2,frame=3,>user):
```

![B.02. Fungsi Dua Variabel (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-028.png)

ANALISIS CONTOH ASAL \[A05\]: n=80 memperhalus sampling; fscale, scale, frame, dan user mengubah presentasi.

```text
>view
```

```text
[5,  2.6,  2,  0.4]
```

```text
>plot3d("x^2+y",distance=3,zoom=1,angle=pi/2,height=0):
```

![B.02. Fungsi Dua Variabel (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-029.png)

ANALISIS CONTOH ASAL \[A06\]: distance, zoom, angle, height mengendalikan perspektif; tidak mengubah fungsi x^2+y.

```text
>plot3d("x^4+y^2",a=0,b=1,c=-1,d=1,angle=-20°,height=20°, ...
>  center=[0.4,0,0],zoom=5):
```

![B.02. Fungsi Dua Variabel (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-030.png)

ANALISIS CONTOH ASAL \[A07\]: Domain x=\[0,1\] dan y=\[-1,1\]; center memindahkan titik yang menjadi pusat pandangan.

```text
>plot3d("5*exp(-x^2-y^2)",r=2,<fscale,<scale,distance=13,height=50°, ...
>  center=[0,0,-2],frame=3):
```

![B.02. Fungsi Dua Variabel (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-031.png)

ANALISIS CONTOH ASAL \[A08\]: Menonaktifkan penskalaan otomatis mewajibkan pengaturan jarak dan pusat secara manual.

```text
>plot3d("1/(x^2+y^2+1)",r=5,>polar, ...
>fscale=2,>hue,n=100,zoom=4,>contour,color=blue):
```

![B.02. Fungsi Dua Variabel (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-032.png)

ANALISIS CONTOH ASAL \[A09\]: Mode polar menekankan koordinat radial pada fungsi 1/(x^2+y^2+1).

```text
>function f(r) := exp(-r/2)*cos(r); ...
>plot3d("f(x^2+y^2)",>polar,scale=[1,1,0.4],r=pi,frame=3,zoom=4):
```

![B.02. Fungsi Dua Variabel (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-033.png)

ANALISIS CONTOH ASAL \[A10\]: Fungsi radial teredam berosilasi; efek lingkaran konsentris berasal dari ketergantungan pada x^2+y^2.

```text
>plot3d("x^2+1",a=-1,b=1,rotate=true,grid=5):
```

![B.02. Fungsi Dua Variabel (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-034.png)

ANALISIS CONTOH ASAL \[A11\]: rotate=1 menghasilkan permukaan putar yang mengikuti kurva x^2+1.

```text
>plot3d("x^2+1",a=-1,b=1,rotate=2,grid=5):
```

![B.02. Fungsi Dua Variabel (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-035.png)

ANALISIS CONTOH ASAL \[A12\]: rotate=2 memutar kurva terhadap sumbu berbeda; bandingkan posisi lubang dan sumbu simetri.

```text
>plot3d("sqrt(25-x^2)",a=0,b=5,rotate=1):
```

![B.02. Fungsi Dua Variabel (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-036.png)

ANALISIS CONTOH ASAL \[A13\]: Rotasi y=sqrt(25-x^2) pada domain x=\[0,5\] menghasilkan bentuk permukaan melingkar.

```text
>plot3d("x*sin(x)",a=0,b=6pi,rotate=2):
```

![B.02. Fungsi Dua Variabel (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-037.png)

ANALISIS CONTOH ASAL \[A14\]: Rotasi x sin(x) menimbulkan jari-jari yang berubah tanda dan menghasilkan lipatan visual.

```text
>plot3d("x","x^2+y^2","y",r=2,zoom=3.5,frame=3):
```

![B.02. Fungsi Dua Variabel (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-038.png)

ANALISIS CONTOH ASAL \[A15\]: Tiga permukaan x, x^2+y^2, dan y digambar bersamaan untuk membandingkan titik potong.

## B.03. Kontur dan Peta Ketinggian (Pendalaman)

Garis kontur adalah irisan z=k. hue menambah pengarsiran, spectral menghubungkan tinggi dengan warna; cp memproyeksikan kontur ke bidang di bawah permukaan. Perbedaan garis dan pita level diatur parameter level.

```text
>plot3d("exp(-x^2-y^2)",r=2,n=100,level="thin", ...
> >contour,>spectral,fscale=1,scale=1.1,angle=45°,height=20°):
```

![B.03. Kontur dan Peta Ketinggian (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-039.png)

ANALISIS CONTOH ASAL \[A16\]: Kontur rapat di dekat puncak Gaussian; spectral menyandikan perbedaan tinggi.

```text
>plot3d("exp(x*y)",angle=100°,>contour,color=green):
```

![B.03. Kontur dan Peta Ketinggian (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-040.png)

ANALISIS CONTOH ASAL \[A17\]: Fungsi exp(xy) menanjak cepat saat xy positif dan menurun saat xy negatif.

```text
>plot3d("x^2+y^2",>spectral,>contour,n=100):
```

![B.03. Kontur dan Peta Ketinggian (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-041.png)

ANALISIS CONTOH ASAL \[A18\]: Perubahan spectral dan contour membantu mengenali permukaan mangkuk.

```text
>plot3d("x^2-y^2",0,5,0,5,level=-1:0.1:1,color=redgreen):
```

![B.03. Kontur dan Peta Ketinggian (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-042.png)

ANALISIS CONTOH ASAL \[A19\]: Level dipilih numerik; permukaan pelana x^2-y^2 mempunyai level hiperbolik.

```text
>plot3d("x^2+y^3",level=[-0.1,0.9;0,1], ...
>  >spectral,angle=30°,grid=10,contourcolor=gray):
```

![B.03. Kontur dan Peta Ketinggian (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-043.png)

ANALISIS CONTOH ASAL \[A20\]: Matriks batas level menentukan pita kontur; grid menambahkan jaring koordinat.

$$
f(x,y) = x^y-y^x = 0
$$

ANALISIS CONTOH ASAL \[A21\]: Formula menunjukkan himpunan f(x,y)=x^y-y^x=0; contoh grafiknya muncul sesudah ini.

```text
>plot3d("x^y-y^x",level=0,a=0,b=6,c=0,d=6,contourcolor=red,n=100):
```

![B.03. Kontur dan Peta Ketinggian (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-044.png)

ANALISIS CONTOH ASAL \[A22\]: Pada x\>0 dan y\>0, garis level nol memuat diagonal x=y; domain positif menghindari masalah pangkat real.

```text
>plot3d("x^2+y^4",>cp,cpcolor=green,cpdelta=0.2):
```

![B.03. Kontur dan Peta Ketinggian (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-045.png)

ANALISIS CONTOH ASAL \[A23\]: Bidang kontur bawah memperlihatkan pola tingkat x^2+y^4 secara planar.

```text
>figure(2,2); ...
>expr="y^3-x^2"; ...
>figure(1);  ...
>  plot3d(expr,<frame,>cp,cpcolor=spectral); ...
>figure(2);  ...
>  plot3d(expr,<frame,>spectral,grid=10,cp=2); ...
>figure(3);  ...
>  plot3d(expr,<frame,>contour,color=gray,nc=5,cp=3,cpcolor=greenred); ...
>figure(4);  ...
>  plot3d(expr,<frame,>hue,grid=10,>transparent,>cp,cpcolor=gray); ...
>figure(0):
```

![B.03. Kontur dan Peta Ketinggian (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-046.png)

ANALISIS CONTOH ASAL \[A24\]: Empat gaya grafis dari ekspresi y^3-x^2 memperlihatkan manfaat hue, cp, frame, dan transparansi.

```text
>figure(3,3); ...
>for i=1:9;  ...
>  figure(i); plot3d("x^2+y^2",spectral=i,>contour,>cp,<frame,zoom=4);  ...
>end; ...
>figure(0):
```

![B.03. Kontur dan Peta Ketinggian (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-047.png)

ANALISIS CONTOH ASAL \[A25\]: Sembilan skema spectral mengubah pemetaan warna; bentuk z=x^2+y^2 tetap sama.

```text
>plot3d("-x^2-y^2", ...
>  hue=true,light=[0,1,1],amb=0,user=true, ...
>  title="Tekan l dan tombol arah, ENTER untuk selesai"):
```

![Tekan l dan tombol arah, ENTER untuk selesai](../EMT/Images/TugasAplikom5Godalvo25030630094-048.png)

ANALISIS CONTOH ASAL \[A26\]: light mengubah arah cahaya, amb menentukan cahaya latar; interaksi dengan tombol l.

```text
>plot3d("-x^2-y^2",color=rgb(0.2,0.2,0),hue=true,frame=false, ...
>  zoom=3,contourcolor=red,level=-2:0.1:1,dl=0.01):
```

![B.03. Kontur dan Peta Ketinggian (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-049.png)

ANALISIS CONTOH ASAL \[A27\]: Kontur merah menonjol pada permukaan berwarna RGB; frame dimatikan agar objek menonjol.

```text
>plot3d("x^2/(x^2+y^2+1)",color=0,hue=true,grid=10):
```

![B.03. Kontur dan Peta Ketinggian (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-050.png)

ANALISIS CONTOH ASAL \[A28\]: color=0 mengaktifkan rentang warna pelangi untuk z=x^2/(x^2+y^2+1).

```text
>plot3d("x^2+y^2",>transparent,grid=10,wirecolor=red):
```

![B.03. Kontur dan Peta Ketinggian (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-051.png)

ANALISIS CONTOH ASAL \[A29\]: Mode transparent memperlihatkan kisi permukaan; warna wire ditetapkan merah.

## B.04. Permukaan Implisit (Pendalaman)

Permukaan implisit ditetapkan oleh F(x,y,z)=0. Nilai implicit=1,2,4 mengaktifkan irisan sejajar yz,xz,xy. Menggabungkan nilai dapat menghasilkan beberapa irisan sekaligus.

$$
f(x,y,z) = 0
$$

ANALISIS CONTOH ASAL \[A30\]: Formula definisi permukaan implisit F(x,y,z)=0, bukan gambar hasil plot.

$$
M = \{ (x,y,z) : x^2+y^3+zy=1 \}
$$

ANALISIS CONTOH ASAL \[A31\]: Persamaan x^2+y^3+zy=1 adalah himpunan ruang yang akan diiris.

```text
>plot3d("x^2+y^3+z*y-1",r=5,implicit=3):
```

![B.04. Permukaan Implisit (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-052.png)

ANALISIS CONTOH ASAL \[A32\]: implicit=3 menggabungkan irisan sejajar yz dan xz pada permukaan nonlinier.

```text
>c=1; d=1;
```

CATATAN: ekspresi implisit kompleks ini menimbulkan error ukuran matriks pada notebook asal; sebagai gantinya gunakan contoh irisan pada A.08.

```text
>plot3d("((x^2+y^2-c^2)^2+(z^2-1)^2)*((y^2+z^2-c^2)^2+(x^2-1)^2)*((z^2+x^2-c^2)^2+(y^2-1)^2)-d",r=2,<frame,>implicit,>user):
```

ANALISIS CONTOH ASAL \[A33\]: Produk tiga faktor implisit berpotensi menghasilkan bentuk rumit; periksa hasil di versi EMT terpasang.

```text
>plot3d("x^2+y^2+4*x*z+z^3",>implicit,r=2,zoom=2.5):
```

![B.04. Permukaan Implisit (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-053.png)

ANALISIS CONTOH ASAL \[A34\]: Polinomial x^2+y^2+4xz+z^3=0 digambarkan melalui irisan implisit.

## B.05. Data dan Parametrisasi 3D (Pendalaman)

Tiga matriks X,Y,Z membentuk permukaan parametrik dari kisi (u,v). Baris dan kolom dapat dikombinasikan menjadi matriks koordinat.

$$
\gamma(t,s) = (x(t,s),y(t,s),z(t,s))
$$

ANALISIS CONTOH ASAL \[A35\]: Definisi umum permukaan parametrik gamma(t,s) dengan tiga koordinat.

```text
>t=linspace(0,2pi,180); s=linspace(-pi/2,pi/2,90)'; ...
>x=cos(s)*cos(t); y=cos(s)*sin(t); z=sin(s); ...
>plot3d(x,y,z,>hue, ...
>color=blue,<frame,grid=[10,20], ...
>values=s,contourcolor=red,level=[90°-24°;90°-22°], ...
>scale=1.4,height=50°):
```

![B.05. Data dan Parametrisasi 3D (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-054.png)

ANALISIS CONTOH ASAL \[A36\]: Data x,y,z dari parameter bola membentuk kulit bola; lingkaran lintang disorot kontur merah.

```text
>t=-1:0.1:1; s=(-1:0.1:1)'; plot3d(t,s,t*s,grid=10):
```

![B.05. Data dan Parametrisasi 3D (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-055.png)

ANALISIS CONTOH ASAL \[A37\]: Data matriks untuk z=xy menghasilkan permukaan pelana.

$$
x = y \, z
$$

```text
>plot3d(t*s,t,s,angle=180°,grid=10):
```

![B.05. Data dan Parametrisasi 3D (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-056.png)

ANALISIS CONTOH ASAL \[A38\]: Parametrisasi x=yz menukar peran sumbu; bentuk pelana tampak dari arah berbeda.

$$
\gamma(t,s) = (\cos(t)\cos(s),\sin(t)\cos(s),\sin(s))
$$

ANALISIS CONTOH ASAL \[A39\]: Formula parametrisasi bola dari materi asal; persamaan koordinat diperjelas dalam praktik berikut.

$$
0 \le t \le 2\pi, \quad \frac{-\pi}{2} \le s \le \frac{\pi}{2}.
$$

ANALISIS CONTOH ASAL \[A40\]: Pembatasan t dan s menentukan seluruh lingkup permukaan bola.

$$
d(t,s) = 1+0.2\left(\cos(4t)+\cos(8s)\right).
$$

ANALISIS CONTOH ASAL \[A41\]: Formula faktor gangguan radial pada bola; implementasi pada kode memakai 1+0.2(...).

```text
>t=linspace(0,2pi,320); s=linspace(-pi/2,pi/2,160)'; ...
>d=1+0.2*(cos(4*t)+cos(8*s)); ...
>plot3d(cos(t)*cos(s)*d,sin(t)*cos(s)*d,sin(s)*d,hue=1, ...
>  light=[1,0,1],frame=0,zoom=5):
```

![B.05. Data dan Parametrisasi 3D (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-057.png)

ANALISIS CONTOH ASAL \[A42\]: Radius bola divariasikan periodik sehingga kulitnya bergelombang, bukan bola sempurna.

```text
>n=500;  ...
>  plot3d(normal(1,n),normal(1,n),normal(1,n),points=true,style="."):
```

![B.05. Data dan Parametrisasi 3D (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-058.png)

ANALISIS CONTOH ASAL \[A43\]: Awan 500 titik normal acak menunjukkan konsentrasi dekat pusat ruang.

```text
>t=linspace(0,8pi,500); ...
>plot3d(sin(t),cos(t),t/10,>wire,zoom=3):
```

![B.05. Data dan Parametrisasi 3D (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-059.png)

ANALISIS CONTOH ASAL \[A44\]: Kurva heliks naik sambil berputar pada sumbu vertikal.

```text
>t=linspace(0,4pi,1000); plot3d(cos(t),sin(t),t/2pi,>wire, ...
>linewidth=3,wirecolor=blue):
```

![B.05. Data dan Parametrisasi 3D (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-060.png)

ANALISIS CONTOH ASAL \[A45\]: Heliks dibuat dengan linewidth=3 dan warna biru untuk memperjelas jalur.

```text
>X=cumsum(normal(3,100)); ...
> plot3d(X[1],X[2],X[3],>anaglyph,>wire):
```

![B.05. Data dan Parametrisasi 3D (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-061.png)

ANALISIS CONTOH ASAL \[A46\]: Penjumlahan kumulatif bilangan acak menciptakan lintasan acak 3D dengan anaglyph.

```text
> plot3d("x^2+y^3",>anaglyph,>contour,angle=30°):
```

![B.05. Data dan Parametrisasi 3D (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-062.png)

ANALISIS CONTOH ASAL \[A47\]: Gabungan anaglyph dan kontur memberi kedalaman stereoskopis pada permukaan x^2+y^3.

```text
>plot3d("x^2*y^3-y",>spectral,>contour,zoom=3.2):
```

![B.05. Data dan Parametrisasi 3D (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-063.png)

ANALISIS CONTOH ASAL \[A48\]: Skema spectral mengkodekan tinggi fungsi x^2 y^3-y; kontur melacak perubahan nilai.

```text
>u=linspace(-1,1,10); v=linspace(0,2*pi,50)'; ...
>X=(3+u*cos(v/2))*cos(v); Y=(3+u*cos(v/2))*sin(v); Z=u*sin(v/2); ...
>plot3d(X,Y,Z,>anaglyph,<frame,>wire,scale=2.3):
```

![B.05. Data dan Parametrisasi 3D (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-064.png)

ANALISIS CONTOH ASAL \[A49\]: Parametrisasi pita yang dibelit membentuk permukaan seperti pita Mobius; wire memperlihatkan kisi.

```text
>u:=linspace(-pi,pi,160); v:=linspace(-pi,pi,400)';  ...
>x:=(4*(1+.25*sin(3*v))+cos(u))*cos(2*v); ...
>y:=(4*(1+.25*sin(3*v))+cos(u))*sin(2*v); ...
> z=sin(u)+2*cos(3*v); ...
>plot3d(x,y,z,frame=0,scale=1.5,hue=1,light=[1,0,-1],zoom=2.8,>anaglyph):
```

![B.05. Data dan Parametrisasi 3D (Pendalaman)](../EMT/Images/TugasAplikom5Godalvo25030630094-065.png)

ANALISIS CONTOH ASAL \[A50\]: Parametrisasi tertutup yang kompleks diperkaya pencahayaan dan anaglyph.

## B.06. Plot Statistik Tiga Dimensi

Plot statistik mencakup grafik batang, matriks bernilai tinggi, pemutusan jaring, dan frekuensi kategori. Plot 3D membantu pembacaan data spasial, tetapi dapat menimbulkan distorsi perspektif.

```text
>x=-1:0.1:1; y=x'; z=x^2+y^2; ...
>xa=(x|1.1)-0.05; ya=(y_1.1)-0.05; ...
>plot3d(xa,ya,z,bar=true):
```

![B.06. Plot Statistik Tiga Dimensi](../EMT/Images/TugasAplikom5Godalvo25030630094-066.png)

ANALISIS CONTOH ASAL \[A51\]: Diagram batang mengaproksimasi permukaan z=x^2+y^2 dengan batang pada sel kisi.

```text
>x=-1:0.1:1; y=x'; z=x+y; d=zeros(size(x)); ...
>plot3d(x,y,z,disconnect=2:2:20):
```

![B.06. Plot Statistik Tiga Dimensi](../EMT/Images/TugasAplikom5Godalvo25030630094-067.png)

ANALISIS CONTOH ASAL \[A52\]: disconnect memutus sebagian jaring permukaan sehingga dapat dianalisis segmennya.

```text
>i=1:20; j=i'; ...
>plot3d(i*j^2+100*normal(20,20),>zscale,scale=[1,1,1.5],angle=-40°,zoom=1.8):
```

![B.06. Plot Statistik Tiga Dimensi](../EMT/Images/TugasAplikom5Godalvo25030630094-068.png)

ANALISIS CONTOH ASAL \[A53\]: Matriks z tersampel beserta derau divisualisasikan dengan zscale.

```text
>Z=intrandom(5,100,6); v=zeros(5,6); ...
>loop 1 to 5; v[#]=getmultiplicities(1:6,Z[#]); end; ...
>columnsplot3d(v',scols=1:5,ccols=[1:5]):
```

![B.06. Plot Statistik Tiga Dimensi](../EMT/Images/TugasAplikom5Godalvo25030630094-069.png)

ANALISIS CONTOH ASAL \[A54\]: columnsplot3d menampilkan frekuensi kategori diskret sebagai kolom 3D.

## B.07. Permukaan Benda Putar

Benda putar terbentuk dengan merotasikan profil terhadap sumbu. Metode numerik bisect menemukan radius profil pada setiap sudut ketika persamaan tidak mudah diselesaikan eksplisit.

```text
>plot2d("(x^2+y^2-1)^3-x^2*y^3",r=1.3, ...
>style="#",color=red,<outline, ...
>level=[-2;0],n=100):
```

![B.07. Permukaan Benda Putar](../EMT/Images/TugasAplikom5Godalvo25030630094-070.png)

ANALISIS CONTOH ASAL \[A55\]: Persamaan kurva hati diperlihatkan sebagai plot implisit 2D sebelum dijadikan benda putar.

```text
>ekspresi &= (x^2+y^2-1)^3-x^2*y^3; $ekspresi
```

$$
\left(y^2+x^2-1\right)^3-x^2\,y^3
$$

ANALISIS CONTOH ASAL \[A56\]: Ekspresi simbolik kurva hati disimpan untuk substitusi berikutnya.

$$
f(x,y)=(x^2+y^2-1)^3-x^2.y^3.
$$

$$
x=r.cos(a),\quad y=r.sin(a).
$$

```text
>function fr(r,a) &= ekspresi with [x=r*cos(a),y=r*sin(a)] | trigreduce; $fr(r,a)
```

$$
\left(r^2-1\right)^3+\frac{\left(\sin \left(5\,a\right)-\sin \left(  3\,a\right)-2\,\sin a\right)\,r^5}{16}
$$

ANALISIS CONTOH ASAL \[A57\]: Substitusi x=r cos(a), y=r sin(a) mengubah kurva hati ke koordinat polar.

```text
>function map f(a) := bisect("fr",0,2;a); ...
>t=linspace(-pi/2,pi/2,100); r=f(t);  ...
>s=linspace(pi,2pi,100)'; ...
>plot3d(r*cos(t)*sin(s),r*cos(t)*cos(s),r*sin(t), ...
> >hue,<frame,color=red,zoom=4,amb=0,max=0.7,grid=12,height=50°):
```

![B.07. Permukaan Benda Putar](../EMT/Images/TugasAplikom5Godalvo25030630094-073.png)

ANALISIS CONTOH ASAL \[A58\]: Parameter r diperkirakan lewat biseksi; putaran profil membentuk benda mirip hati.

```text
>function f(x,y,z) ...
 r=x^2+y^2;
 return (r+z^2-1)^3-r*z^3;
  endfunction
>plot3d("f(x,y,z)", ...
>xmin=0,xmax=1.2,ymin=-1.2,ymax=1.2,zmin=-1.2,zmax=1.4, ...
>implicit=1,angle=-30°,zoom=2.5,n=[10,100,60],>anaglyph):
```

![B.07. Permukaan Benda Putar](../EMT/Images/TugasAplikom5Godalvo25030630094-074.png)

ANALISIS CONTOH ASAL \[A59\]: Persamaan implisit benda hati dianalisis memakai irisan, ditambah anaglyph.

## B.08. Komposisi Grafik 3D Khusus

Grafik khusus dapat disusun dari beberapa lapisan, bidang singgung, dan bidang kontur. framedplot mengatur bingkai dan arah pandang.

```text
>function myplot ...
   y=-1:0.01:1; x=(-1:0.01:1)';
   plot3d(x,y,0.1*x-0.005,<scale,<frame,>hue, ..
     hues=0.5,>contour,color=orange);
   h=holding(1);
   plot3d(x,y,(x^2+y^2)/2,<scale,<frame,>contour,>hue);
   holding(h);
 endfunction
>framedplot("myplot",[-1,1,-1,1,0,1],height=0,angle=-30°, ...
>  center=[0,0,-0.7],zoom=3):
```

![B.08. Komposisi Grafik 3D Khusus](../EMT/Images/TugasAplikom5Godalvo25030630094-075.png)

ANALISIS CONTOH ASAL \[A60\]: framedplot menggabungkan permukaan paraboloid dan bidang singgung dalam koordinat sama.

```text
>x=-1:0.02:1.1; y=x'; z=x^2-y^4;
>function myplot (x,y,z) ...
   zoom(2);
   wi=fullwindow();
   plotcontourplane(x,y,z,level="auto",<scale);
   plot3d(x,y,z,>hue,<scale,>add,color=white,level="thin");
   window(wi);
   reset();
 endfunction
>myplot(x,y,z):
```

![B.08. Komposisi Grafik 3D Khusus](../EMT/Images/TugasAplikom5Godalvo25030630094-076.png)

ANALISIS CONTOH ASAL \[A61\]: Bidang kontur dan permukaan ditumpangtindihkan secara manual.

## B.09. Animasi Grafik 3D

Animasi menyusun rangkaian frame dari sudut pandang berbeda. Fungsi rotate di EMT memproses tampilan berulang.

```text
>function testplot () := plot3d("x^2+y^3"); ...
>rotate("testplot"); testplot():
```

![B.09. Animasi Grafik 3D](../EMT/Images/TugasAplikom5Godalvo25030630094-077.png)

ANALISIS CONTOH ASAL \[A62\]: rotate menyusun frame untuk animasi sudut pandang grafik x^2+y^3.

## B.10. Menggambar Povray

Integrasi POV-Ray membutuhkan paket povray dalam EMT serta program ray tracer di sistem. Kode pada bagian POV-Ray bersifat eksperimen lanjutan dan tidak boleh dieksekusi tanpa memasang dependensi.

```text
>load povray;
>plot3d("x^2+y^2",zoom=2):
```

![B.10. Menggambar Povray](../EMT/Images/TugasAplikom5Godalvo25030630094-078.png)

ANALISIS CONTOH ASAL \[A63\]: Plot EMT standar dipakai sebagai pembanding render POV-Ray.

```text
>defaultpovray="C:\Program Files\POV-Ray\v3.7\bin\pvengine64.exe";
>pov3d("x^2+y^2",zoom=3)
```

![B.10. Menggambar Povray](../EMT/Images/TugasAplikom5Godalvo25030630094-079.png)

ANALISIS CONTOH ASAL \[A64\]: POV-Ray menggunakan ray tracing sehingga pencahayaan lebih realistis daripada plot bawaan.

```text
>pov3d("x^2+y^3",axiscolor=red,angle=-45°,>anaglyph, ...
>  look=povlook(cyan,0.2),level=-1:0.5:1,zoom=3.8);
```

![B.10. Menggambar Povray](../EMT/Images/TugasAplikom5Godalvo25030630094-080.png)

ANALISIS CONTOH ASAL \[A65\]: Pengaturan material sian transparan, tingkat kontur, dan anaglyph dalam ray tracing.

```text
>pov3d("((x-1)^2+y^2)*((x+1)^2+y^2)/40",r=2, ...
>  angle=-120°,level=1/40,dlevel=0.005,light=[-1,1,1],height=10°,n=50, ...
>  <fscale,zoom=3.8);
```

![B.10. Menggambar Povray](../EMT/Images/TugasAplikom5Godalvo25030630094-081.png)

ANALISIS CONTOH ASAL \[A66\]: Kurva hasil kali dua jarak di bidang xy divisualisasikan dengan level tertentu.

## B.11. Permukaan POV-Ray dengan Koordinat

Dengan koordinat parametrik, POV-Ray membangun permukaan dari X,Y,Z dan menambahkan normal untuk perhitungan shading yang halus.

```text
>function f(x) := x^3-x+1; ...
>x=-1:0.01:1; t=linspace(0,2pi,50)'; ...
>Z=x; X=cos(t)*f(x); Y=sin(t)*f(x); ...
>pov3d(X,Y,Z,angle=40°,look=povlook(red,0.1),height=50°,axis=0,zoom=4,light=[10,5,15]);
```

![B.11. Permukaan POV-Ray dengan Koordinat](../EMT/Images/TugasAplikom5Godalvo25030630094-082.png)

ANALISIS CONTOH ASAL \[A67\]: Kurva f(x)=x^3-x+1 diputar terhadap sumbu sehingga membentuk permukaan parametrik.

```text
>r=linspace(0,1,80); phi=linspace(0,2pi,80)'; ...
>x=r*cos(phi); y=r*sin(phi); z=exp(-5*r)*cos(8*pi*r)/3;  ...
>pov3d(x,y,z,zoom=6,axis=0,height=30°,add=povsphere([0.5,0,0.25],0.15,povlook(red)), ...
>  w=500,h=300);
```

![B.11. Permukaan POV-Ray dengan Koordinat](../EMT/Images/TugasAplikom5Godalvo25030630094-083.png)

ANALISIS CONTOH ASAL \[A68\]: Gelombang teredam dibuat dari matriks radial, ditambah objek bola merah di adegan.

```text
>Z &= x^2*y^3
```

```text
 2  3
x  y
```

```text
>dx &= diff([x,y,Z],x); dy &= diff([x,y,Z],y);
>N &= crossproduct(dx,dy); NX &= N[1]; NY &= N[2]; NZ &= N[3]; N,
```

```text
        3       2  2
[- 2 x y , - 3 x  y , 1]
```

```text
>x=-1:0.5:1; y=x';
>pov3d(x,y,Z(x,y),angle=10°, ...
>  xv=NX(x,y),yv=NY(x,y),zv=NZ(x,y),<shadow);
```

![B.11. Permukaan POV-Ray dengan Koordinat](../EMT/Images/TugasAplikom5Godalvo25030630094-084.png)

ANALISIS CONTOH ASAL \[A69\]: Turunan parsial dan cross product dipakai sebagai vektor normal untuk penghalusan cahaya.

```text
>X &= ((4+sin(3*y))+cos(x))*cos(2*y); ...
>Y &= ((4+sin(3*y))+cos(x))*sin(2*y); ...
>Z &= sin(x)+2*cos(3*y);
>dx &= diff([X,Y,Z],x); dy &= diff([X,Y,Z],y);
>dn &= crossproduct(dx,dy);
>x:=linspace(-%pi,%pi,40); y:=linspace(-%pi,%pi,100)';
>pov3d(X(x,y),Y(x,y),Z(x,y),>anaglyph,axis=0,zoom=5,w=450,h=350, ...
>  <shadow,look=povlook(blue), ...
>  xv=&"dn[1]"(x,y), yv=&"dn[2]"(x,y), zv=&"dn[3]"(x,y));
```

![B.11. Permukaan POV-Ray dengan Koordinat](../EMT/Images/TugasAplikom5Godalvo25030630094-085.png)

ANALISIS CONTOH ASAL \[A70\]: Normal simbolik dipakai dalam mesh permukaan rumit untuk hasil render lebih halus.

```text
>povstart(zoom=4); ...
>x=-1:0.5:1; r=1-(x+1)^2/6; ...
>t=(0°:30°:360°)'; y=r*cos(t); z=r*sin(t); ...
>writeln(povgrid(x,y,z,d=0.02,dballs=0.05)); ...
>povend();
```

![B.11. Permukaan POV-Ray dengan Koordinat](../EMT/Images/TugasAplikom5Godalvo25030630094-086.png)

ANALISIS CONTOH ASAL \[A71\]: povgrid membangun grid 3D dari titik dan tabung-tipis.

```text
>povstart(center=[0,0,1],zoom=3.6); ...
>t=linspace(0,2,1000); r=exp(-t); ...
>x=cos(2*pi*10*t)*r; y=sin(2*pi*10*t)*r; z=t; ...
>writeln(povgrid(x,y,z,povlook(red))); ...
>writeAxis(0,2,axis=3); ...
>povend();
```

![B.11. Permukaan POV-Ray dengan Koordinat](../EMT/Images/TugasAplikom5Godalvo25030630094-087.png)

ANALISIS CONTOH ASAL \[A72\]: povgrid membentuk spiral ruang teredam; garis sumbu memberi ukuran elevasi.

## B.12. Objek dan Operasi CSG POV-Ray

Adegan POV-Ray dapat dirakit dengan primitif silinder, bola, kotak, dan operasi CSG (union, intersection, difference).

```text
>povstart(zoom=4);
>c1=povcylinder(-povx,povx,1,povlook(red)); ...
>c2=povcylinder(-povy,povy,1,povlook(yellow)); ...
>c3=povcylinder(-povz,povz,1,povlook(blue)); ...
>c2
```

```text
cylinder { <0,0,-1>, <0,0,1>, 1
 texture { pigment { color rgb <0.941176,0.941176,0.392157> }  }
 finish { ambient 0.2 }
 }
```

```text
>povlook(rgb(0.1,0.2,0.3),0.1,0.5)
```

```text
texture { pigment { color rgbf <0.101961,0.2,0.301961,0.1> }  }
finish { ambient 0.5 }
```

```text
>writeln(povintersection([c1,c2,c3]));
>povend;
```

![B.12. Objek dan Operasi CSG POV-Ray](../EMT/Images/TugasAplikom5Godalvo25030630094-088.png)

ANALISIS CONTOH ASAL \[A73\]: Irisan tiga silinder menghasilkan objek yang sukar dibayangkan dari persamaan tunggal.

```text
>function onebox(x,y,z,d) := povbox([x,y,z],[x+d,y+d,z+d],povlook());
>function fractal (x,y,z,h,n) ...
  if n==1 then writeln(onebox(x,y,z,h));
  else
    h=h/3;
    fractal(x,y,z,h,n-1);
    fractal(x+2*h,y,z,h,n-1);
    fractal(x,y+2*h,z,h,n-1);
    fractal(x,y,z+2*h,h,n-1);
    fractal(x+2*h,y+2*h,z,h,n-1);
    fractal(x+2*h,y,z+2*h,h,n-1);
    fractal(x,y+2*h,z+2*h,h,n-1);
    fractal(x+2*h,y+2*h,z+2*h,h,n-1);
    fractal(x+h,y+h,z+h,h,n-1);
  endif;
 endfunction
>povstart(fade=10,<shadow);
>fractal(-1,-1,-1,2,4);
>povend();
```

![B.12. Objek dan Operasi CSG POV-Ray](../EMT/Images/TugasAplikom5Godalvo25030630094-089.png)

ANALISIS CONTOH ASAL \[A74\]: Fungsi rekursif menyusun objek fraktal dari kubus kecil.

```text
>povstart(light=[5,-5,5],fade=10);
>povdefine("mycube",povbox(-1,1));
>c1=povobject("mycube",povlook(red));
>c2=povobject("mycube",povlook(yellow),translate=[1,1,1], ...
>  rotate=xrotate(10°)+yrotate(10°), scale=1.2);
>writeln(povdifference(c1,c2));
>writeAxis(-1.2,1.2,axis=1); ...
>writeAxis(-1.2,1.2,axis=2); ...
>writeAxis(-1.2,1.2,axis=4); ...
>povend();
```

![B.12. Objek dan Operasi CSG POV-Ray](../EMT/Images/TugasAplikom5Godalvo25030630094-090.png)

ANALISIS CONTOH ASAL \[A75\]: Operasi selisih dua kubus membentuk objek CSG; sumbu ditambahkan sebagai pembanding.

## B.13. Permukaan Implisit pada POV-Ray

POV-Ray mengekspresikan permukaan implisit dengan sintaks internal, misalnya pow(x,2), bukan sintaks pangkat Euler. Jaga konsistensi fungsi dan batas objek.

$$
((x^2+y^2-c^2)^2+(z^2-1)^2)*((y^2+z^2-c^2)^2+(x^2-1)^2)*((z^2+x^2-c^2)^2+(y^2-1)^2)=d
$$

ANALISIS CONTOH ASAL \[A76\]: Formula implisit parametrik contoh POV-Ray; memerlukan sintaks pow(...) milik POV-Ray.

```text
>povstart(angle=25°,height=10°);
>writeln(povsurface("pow(x,2)+pow(y,2)*pow(z,2)-1",povlook(blue),povbox(-2,2,"")));
>povend();
```

![B.13. Permukaan Implisit pada POV-Ray](../EMT/Images/TugasAplikom5Godalvo25030630094-091.png)

ANALISIS CONTOH ASAL \[A77\]: Permukaan implisit alternatif diuji setelah contoh POV-Ray sebelumnya gagal pada dokumen asal.

```text
>povstart(angle=70°,height=50°,zoom=4);
>writeln(povsurface("pow(x,2)*y-pow(y,3)-pow(z,2)",povlook(green))); ...
>writeAxes(); ...
>povend();
```

![B.13. Permukaan Implisit pada POV-Ray](../EMT/Images/TugasAplikom5Godalvo25030630094-092.png)

ANALISIS CONTOH ASAL \[A78\]: Irisan F(x,y,z)=x^2 y-y^3-z^2=0 ditelusuri dengan povsurface.

## B.14. Objek Mesh dan Optimasi

Permukaan mesh dipakai memvisualisasikan optimasi terbatas; garis dan bidang singgung membantu menunjukkan titik optimum.

```text
>povstart(angle=-10°,center=[0.5,0.5,0.5],zoom=7);
>x=0:0.02:1; y=x'; z=x*y; vx=-y; vy=-x; vz=1;
>mesh=povtriangles(x,y,z,"",vx,vy,vz);
>cl=povdisc([0.5,0.5,0],[1,1,0],2); ...
>ll=povdisc([0,0,1/4],[0,0,1],2);
>writeln(povdifference(mesh,povunion([cl,ll]),povlook(green)));
>writeln(povintersection([mesh,cl],povlook(red))); ...
>writeln(povintersection([mesh,ll],povlook(gray)));
>writeln(povpoint([1/2,1/2,1/4],povlook(gray),size=2*defaultpointsize));
>writeAxes(0,1,0,1,0,1,d=0.015); ...
>povend();
```

![B.14. Objek Mesh dan Optimasi](../EMT/Images/TugasAplikom5Godalvo25030630094-093.png)

ANALISIS CONTOH ASAL \[A79\]: Objek mesh dan dua bidang berpotongan menjelaskan maksimum xy pada x+y=1 di (1/2,1/2).

## B.15. Anaglif dengan POV-Ray

Efek anaglyph membutuhkan dua posisi kamera dan menghasilkan dua gambar warna untuk stereoskopi.

```text
>pov3d("-exp(-x^2-y^2)/2",r=2,height=45°,>anaglyph, ...
>  center=[0,0,0.5],zoom=3.5);
```

![B.15. Anaglif dengan POV-Ray](../EMT/Images/TugasAplikom5Godalvo25030630094-094.png)

ANALISIS CONTOH ASAL \[A80\]: Anaglyph di POV-Ray dirender dari dua kamera berbeda untuk efek kedalaman.

```text
>function myscene ...
   s=povsphere(povc,1);
   cl=povcylinder(-povz,povz,0.5);
   clx=povobject(cl,rotate=xrotate(90°));
   cly=povobject(cl,rotate=yrotate(90°));
   c=povbox([-1,-1,0],1);
   un=povunion([cl,clx,cly,c]);
   obj=povdifference(s,un,povlook(red));
   writeln(obj);
   writeAxes();
 endfunction
>povanaglyph("myscene",zoom=4.5);
```

![B.15. Anaglif dengan POV-Ray](../EMT/Images/TugasAplikom5Godalvo25030630094-095.png)

ANALISIS CONTOH ASAL \[A81\]: Adegan gabungan bola, silinder, dan kotak dirender dua kali untuk anaglyph.

## B.16. Mendefinisikan Objek POV-Ray Sendiri

Objek pengguna sendiri dapat digabung, diputar, digeser, dan disisipkan ke adegan POV-Ray. Sebagian perintah membuat representasi string objek.

```text
>function povdonat (r1,r2,look="") ...
   return "torus {"+r1+","+r2+look+"}";
 endfunction
>t1=povdonat(0.8,0.2)
```

```text
torus {0.8,0.2}
```

```text
>t2=povobject(t1,rotate=xrotate(90°),translate=[0.8,0,0])
```

```text
object { torus {0.8,0.2}
 rotate 90 *x
 translate <0.8,0,0>
 }
```

```text
>povstart(center=[0.4,0,0],angle=0°,zoom=3.8,aspect=1.5); ...
>writeln(povobject(t1,povlook(green,phong=1))); ...
>writeln(povobject(t2,povlook(green,phong=1))); ...
>povend(h=320,w=480);
```

![B.16. Mendefinisikan Objek POV-Ray Sendiri](../EMT/Images/TugasAplikom5Godalvo25030630094-096.png)

$$
Ax \le b, \quad x \ge 0, \quad c.x \to \text{Max.}
$$

ANALISIS CONTOH ASAL \[A82\]: Sintaks objek donat/torus ditulis langsung dalam format POV-Ray.

```text
>A=[10,8,4;5,6,8;6,3,2;9,5,6];
>b=[10,10,10,10]';
>c=[1,1,1];
>x=simplex(A,b,c,>max,>check)'
```

```text
[0,  1,  0.5]
```

$$
a \cdot x \le b
$$

ANALISIS CONTOH ASAL \[A83\]: Vektor/objek torus diputar dan ditranslasikan sebelum penyusunan adegan.

```text
>function oneplane (a,b,look="") ...
   return povplane(a,b,look)
 endfunction
>function adm (A, b, r, look="") ...
   ol=[];
   loop 1 to rows(A); ol=ol|oneplane(A[#],b[#]); end;
   ol=ol|povbox([0,0,0],[r,r,r]);
   return povintersection(ol,look);
 endfunction
>povstart(angle=120°,center=[0.5,0.5,0.5],zoom=3.5); ...
>writeln(adm(A,b,2,povlook(green,0.4))); ...
>writeAxes(0,1.3,0,1.6,0,1.5); ...
>writeln(povintersection([povsphere(x,0.5),povplane(c,c.x')], ...
>  povlook(red,0.9)));
>writeln(povarrow(x,c*0.5,povlook(red)));
>writeln(povtext("Linear Problem",[0,0.2,1.3],size=0.05,rotate=5°)); ...
>povend();
```

![B.16. Mendefinisikan Objek POV-Ray Sendiri](../EMT/Images/TugasAplikom5Godalvo25030630094-097.png)

```text
> ...
```

ANALISIS CONTOH ASAL \[A84\]: Irisan setengah-ruang membentuk daerah layak program linear; titik optimum ditandai.

## B.17. Rujukan Contoh Tambahan

Materi asal menyebut beberapa contoh lain pada direktori Examples instalasi EMT; keberadaannya tergantung paket yang digunakan.

## Bagian c - rangkuman, evaluasi, dan sumber

KESIMPULAN:

- Permukaan eksplisit menyajikan z sebagai fungsi (x,y).

- Permukaan parametrik memetakan kisi parameter menjadi objek 3D.

- Permukaan implisit menggambarkan himpunan solusi F(x,y,z)=0.

- Awan titik dan diagram batang cocok bagi data yang bukan bidang halus.

- Kontur, spectral, dan sudut kamera meningkatkan keterbacaan bentuk.

- POV-Ray hanya diperlukan untuk render fotorealistis, bukan analisis dasar.

PERTANYAAN REFLEKSI:

1. Apakah setiap titik domain fungsi menghasilkan tinggi real?

2. Apakah warna spectral menunjukkan nilai z atau hanya dekorasi?

3. Adakah titik kritis? Bagaimana menentukan min/maks tanpa grafik?

4. Apakah kurva parametrik tertutup, atau justru memiliki titik ujung?

5. Apakah ketelitian visual berubah ketika n dinaikkan?

ACUAN:

- Materi utama: EMT4Plot3D.en dan EMT4Plot3D.pdf (lampiran tugas).

- Petunjuk tugas: Kegiatan Belajar Visualisasi 3D dengan EMT.

- Referensi teknis: Euler Math Toolbox, dokumentasi plot3d dan format notebook.

```text
https://euler-math-toolbox.de/reference/overview.html
https://eumat.sourceforge.net/documentation/formats.html
```

- Teori matematika: konsep umum dari Kalkulus Multivariabel, Aljabar dan

```text
Trigonometri. Contoh soal Bagian A disusun sebagai latihan mandiri,
bukan mengutip.
```

