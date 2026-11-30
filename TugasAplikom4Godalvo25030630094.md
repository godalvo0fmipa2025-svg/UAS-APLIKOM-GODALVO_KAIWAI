# Visualisasi grafik dua dimensi

**Tugas 4 · Aplikasi Komputer**  
Godalvo Hendrison Kaiwai · NIM 25030630094 · Matematika F, Universitas Negeri Yogyakarta

Menyusun grafik fungsi, kurva parametrik, dan kurva implisit. Contoh memperlihatkan bagaimana domain, skala sumbu, serta pemilihan titik sampel memengaruhi grafik yang dibaca.

[Buka PDF](../docs/TugasAplikom4Godalvo25030630094.pdf) · [Notebook EMT](../EMT/TugasAplikom4Godalvo25030630094.en) · [Sumber LaTeX](../LaTeX/TugasAplikom4Godalvo25030630094.tex)

Notebook tugas kegiatan belajar Visualisasi 2D dengan EMT.

Bahasa: Indonesia.

Basis: EMT4Plot2D.en dan EMT4Plot2D.pdf terlampir.

### Peta materi

01. Grafik fungsi satu variabel dari ekspresi langsung

02. Grafik dengan rumus dalam variabel ekspresi

03. Grafik dari fungsi numerik

04. Grafik dari fungsi simbolik

05. Beberapa kurva di jendela berbeda

06. Beberapa kurva dalam satu bidang koordinat

07. Label sumbu, label kurva, judul, dan legenda

08. Mengatur ukuran, gaya, dan warna kurva

09. Sekumpulan kurva dengan satu perintah plot2d

10. Grafik interaktif

11. Grafik fungsi parametrik

12. Grafik fungsi implisit

13. Grafik fungsi kompleks

14. Daerah yang dibatasi beberapa kurva

15. Menggambar segi banyak

### Landasan konsep dan notasi

Bidang koordinat memetakan absis x mendatar dan ordinat y tegak.

Satu kurva dapat didefinisikan dengan rumus eksplisit, parameter, persamaan implisit, maupun lintasan bilangan kompleks. Notasi dasar berikut digunakan dalam contoh soal:

$$
y=f(x),\qquad (x,y)\in\mathbb{R}^2
$$

$$
\gamma(t)=(x(t),y(t)),\qquad F(x,y)=c
$$

Perubahan rentang koordinat tidak mengubah objek matematis, tetapi dapat membatasi bagian grafik yang terlihat di layar.

\*BAGIAN A - MATERI, SOAL, PENYELESAIAN, DAN INTERPRETASI

Contoh pengayaan disusun berdasar konsep aljabar, kalkulus, dan trigonometri. Persamaan soal diberikan melalui baris LaTeX dan diselesaikan menggunakan EMT.

## 1. grafik fungsi satu variabel dari ekspresi langsung

### Dasar teori

Fungsi satu variabel mempunyai bentuk y=f(x).

Grafiknya adalah kumpulan titik (x,f(x)) pada domain yang dipilih. plot2d("rumus",a,b,c,d) memakai batas x dari a sampai b dan batas y dari c sampai d; batas y boleh tidak ditulis agar dihitung otomatis. Untuk fungsi polinom, akar ditentukan oleh f(x)=0, sedangkan puncak parabola dapat ditemukan dari bentuk kuadrat sempurna.

### Contoh 1.1 - Parabola dan akar persamaan

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
f(x)=(x-1)^2-4=x^2-2x-3,\quad -2\le x\le 4.
$$

Penyelesaian dengan EMT:

```text
>reset;
>plot2d("(x-1)^2-4",-2,4,-5,5,grid=2,xl="x",yl="y",title="Parabola dengan puncak (1,-4)"):
```

![Parabola dengan puncak (1,-4)](../EMT/Images/TugasAplikom4Godalvo25030630094-001.png)

Interpretasi hasil: Puncak parabola (1,-4), sumbu simetri x=1, dan titik potong sumbu x adalah (-1,0) serta (3,0).

### Contoh 1.2 - Trigonometri dan interval

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
g(x)=\sin(2x),\quad 0\le x\le 2\pi.
$$

Penyelesaian dengan EMT:

```text
>plot2d("sin(2*x)",0,2pi,-1.2,1.2,xl="x",yl="sin(2x)",color=blue):
```

![Contoh 1.2 - Trigonometri dan interval](../EMT/Images/TugasAplikom4Godalvo25030630094-002.png)

Interpretasi hasil: Amplitudo 1 dan periode pi; interval 0 sampai 2pi memuat tepat dua siklus.

Kesimpulan subbab: Perhatikan hubungan persamaan matematis, rentang data, dan bentuk kurva sebelum mengubah parameter tampilan.

## 2. grafik dengan rumus dalam variabel ekspresi

### Dasar teori

Rumus dapat disimpan dalam variabel string atau ekspresi simbolik, lalu digunakan kembali tanpa mengetik ulang. Bedakan := untuk penugasan nilai dengan &= yang menghubungkan perhitungan simbolik Maxima pada contoh sumber. Perubahan konstanta parameter dapat mengubah tinggi, lebar, atau posisi grafik.

### Contoh 2.1 - Rumus kuadrat tersimpan

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
p(x)=x^2-4x+3,\quad 0\le x\le 5.
$$

Penyelesaian dengan EMT:

```text
>rumus02 := "x^2-4*x+3";
>plot2d(rumus02,0,5,-2,8,color=red,title="Ekspresi disimpan dalam variabel"):
```

![Ekspresi disimpan dalam variabel](../EMT/Images/TugasAplikom4Godalvo25030630094-003.png)

Interpretasi hasil: Akar x=1 dan x=3, puncak (2,-1). Perintah plot2d menerima nama variabel rumus02.

### Contoh 2.2 - Kurva eksponensial tersimpan

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
g(x)=e^{-x^2},\quad -3\le x\le 3.
$$

Penyelesaian dengan EMT:

```text
>rumus02b := "exp(-x^2)";
>plot2d(rumus02b,-3,3,0,1.1,thickness=2,color=blue):
```

![Contoh 2.2 - Kurva eksponensial tersimpan](../EMT/Images/TugasAplikom4Godalvo25030630094-004.png)

Interpretasi hasil: Kurva simetris terhadap sumbu y, bernilai maksimum 1 di x=0 dan mendekati nol pada kedua ujung interval.

Kesimpulan subbab: Perhatikan hubungan persamaan matematis, rentang data, dan bentuk kurva sebelum mengubah parameter tampilan.

## 3. grafik dari fungsi numerik

### Dasar teori

Fungsi numerik didefinisikan dengan function f(x) := rumus, lalu dipanggil menurut namanya sebagai string. Fungsi dapat memuat parameter tambahan. EMT menerima nilainya pada bagian setelah tanda titik koma. Pada contoh fungsi parameter, semua nilai parameter yang dipakai harus positif jika menjadi penyebut.

### Contoh 3.1 - Fungsi numerik kuadrat

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
q(x)=x^2-2x-3.
$$

Penyelesaian dengan EMT:

```text
>function kuadrat03(x) := x^2-2*x-3;
>plot2d("kuadrat03",-2,4,title="Grafik fungsi numerik kuadrat"):
```

![Grafik fungsi numerik kuadrat](../EMT/Images/TugasAplikom4Godalvo25030630094-005.png)

Interpretasi hasil: Parabola membuka ke atas; akar -1 dan 3 dengan minimum (1,-4).

### Contoh 3.2 - Fungsi numerik dengan parameter

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
h(x;a)=e^{-x^2/a},\quad a=2>0.
$$

Penyelesaian dengan EMT:

```text
>function gauss03(x,a) := exp(-x^2/a);
>plot2d("gauss03",-4,4;2,grid=2,color=green):
```

![Contoh 3.2 - Fungsi numerik dengan parameter](../EMT/Images/TugasAplikom4Godalvo25030630094-006.png)

Interpretasi hasil: Kurva berbentuk lonceng dengan puncak di x=0. Semakin besar a, semakin lebar kurva.

Kesimpulan subbab: Perhatikan hubungan persamaan matematis, rentang data, dan bentuk kurva sebelum mengubah parameter tampilan.

## 4. grafik dari fungsi simbolik

### Dasar teori

Fungsi simbolik memungkinkan penggunaan operasi turunan, integral, dan deret Taylor melalui sistem aljabar Maxima. Dalam notebook sumber, function f(x) &= ekspresi membentuk fungsi simbolik, sedangkan &diff(...) menghasilkan turunannya. Titik stasioner muncul ketika turunan pertama sama dengan nol; perubahan tanda turunan menentukan ekstrem lokal.

### Contoh 4.1 - Fungsi kubik dan turunannya

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
f(x)=x^3-3x,\qquad f'(x)=3x^2-3.
$$

Penyelesaian dengan EMT:

```text
>function sim04(x) &= x^3-3*x;
>plot2d(sim04,-2,2,color=black);
>plot2d(&diff(sim04(x),x),>add,color=red,style="--"):
```

![Contoh 4.1 - Fungsi kubik dan turunannya](../EMT/Images/TugasAplikom4Godalvo25030630094-007.png)

Interpretasi hasil: Turunan nol pada x=-1 dan x=1. Kurva utama mempunyai maksimum lokal (-1,2) dan minimum lokal (1,-2).

### Contoh 4.2 - Fungsi eksponensial simbolik

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
f(x)=e^{-x^2},\qquad f'(x)=-2xe^{-x^2}.
$$

Penyelesaian dengan EMT:

```text
>function exp04(x) &= exp(-x^2);
>plot2d(exp04,-3,3,color=blue);
>plot2d(&diff(exp04(x),x),>add,color=red,style="-."):
```

![Contoh 4.2 - Fungsi eksponensial simbolik](../EMT/Images/TugasAplikom4Godalvo25030630094-008.png)

Interpretasi hasil: Grafik utama simetris, turunannya antisimetri dan bernilai nol pada x=0.

Kesimpulan subbab: Perhatikan hubungan persamaan matematis, rentang data, dan bentuk kurva sebelum mengubah parameter tampilan.

## 5. beberapa kurva di jendela berbeda

### Dasar teori

Untuk membandingkan grafik secara terpisah, gunakan figure(baris,kolom) dan figure(k) untuk memilih panel. Sesudah semua panel ditampilkan, panggil figure(0) agar jendela grafik kembali normal. Memisahkan panel bermanfaat ketika skala vertikal berbeda atau kurva saling menutupi.

### Contoh 5.1 - Empat fungsi pangkat

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
y=x,\quad y=x^2,\quad y=x^3,\quad y=x^4.
$$

Penyelesaian dengan EMT:

```text
>reset;
>figure(2,2); ...
>for j=1 to 4; figure(j); plot2d("x^"+j,-2,2); end; ...
>figure(0):
```

![Contoh 5.1 - Empat fungsi pangkat](../EMT/Images/TugasAplikom4Godalvo25030630094-009.png)

Interpretasi hasil: Fungsi berpangkat ganjil simetris terhadap titik asal dan berpangkat genap simetris terhadap sumbu y.

### Contoh 5.2 - Parabola dan trigonometri dalam dua panel

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
f(x)=x^2-1,\qquad g(x)=\cos(x).
$$

Penyelesaian dengan EMT:

```text
>figure(1,2); ...
>figure(1); plot2d("x^2-1",-2,2); ...
>figure(2); plot2d("cos(x)",-pi,pi); ...
>figure(0):
```

![Contoh 5.2 - Parabola dan trigonometri dalam dua panel](../EMT/Images/TugasAplikom4Godalvo25030630094-010.png)

Interpretasi hasil: Panel pertama memuat parabola dengan akar -1 dan 1; panel kedua menunjukkan gelombang kosinus dengan puncak pada x=0.

Kesimpulan subbab: Perhatikan hubungan persamaan matematis, rentang data, dan bentuk kurva sebelum mengubah parameter tampilan.

## 6. beberapa kurva dalam satu bidang koordinat

### Dasar teori

Ada dua teknik utama: menambahkan kurva berikutnya dengan \>add atau mengirim vektor rumus ke satu plot2d. Gunakan warna dan gaya garis yang berbeda agar tiap kurva dapat dibedakan dengan jelas. Perpotongan dua kurva merepresentasikan penyelesaian persamaan f(x)=g(x).

### Contoh 6.1 - Perbandingan sinus dan kosinus

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
f(x)=\sin(x),\quad g(x)=\cos(x),\quad 0\le x\le 2\pi.
$$

Penyelesaian dengan EMT:

```text
>plot2d("sin(x)",0,2pi,color=blue,thickness=2);
>plot2d("cos(x)",>add,color=red,style="--"):
```

![Contoh 6.1 - Perbandingan sinus dan kosinus](../EMT/Images/TugasAplikom4Godalvo25030630094-011.png)

Interpretasi hasil: Dua gelombang berbeda fase pi/2. Salah satu titik perpotongannya berada pada x=pi/4.

### Contoh 6.2 - Garis singgung parabola pada x=1

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
f(x)=x^2,\quad f'(1)=2,\quad y=2x-1.
$$

Penyelesaian dengan EMT:

```text
>plot2d("x^2",-1,3,color=blue,thickness=2);
>plot2d("2*x-1",>add,color=red,style="--");
>plot2d(1,1,>points,>add,style="o"):
```

![Contoh 6.2 - Garis singgung parabola pada x=1](../EMT/Images/TugasAplikom4Godalvo25030630094-012.png)

Interpretasi hasil: Garis merah menyinggung parabola di (1,1) dan mempunyai kemiringan 2.

Kesimpulan subbab: Perhatikan hubungan persamaan matematis, rentang data, dan bentuk kurva sebelum mengubah parameter tampilan.

## 7. label sumbu, label kurva, judul, dan legenda

### Dasar teori

Opsi xl, yl dan title menambahkan judul dan identitas sumbu pada grafik. Fungsi label(teks,x,y) meletakkan anotasi pada koordinat data; labelbox membuat legenda. Legenda harus memakai urutan warna yang sama dengan urutan kurva yang digambar.

### Contoh 7.1 - Label puncak parabola

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
f(x)=(x-2)^2+1.
$$

Penyelesaian dengan EMT:

```text
>plot2d("(x-2)^2+1",0,4,0,6,xl="x",yl="f(x)",title="Puncak parabola");
>label("Minimum (2,1)",2,1,pos="lc"):
```

![Puncak parabola](../EMT/Images/TugasAplikom4Godalvo25030630094-013.png)

Interpretasi hasil: Titik minimum (2,1) ditandai secara eksplisit; label sumbu memperjelas satuan variabel.

### Contoh 7.2 - Legenda dua fungsi

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
f(x)=e^{-x^2},\qquad g(x)=e^{-2x^2}.
$$

Penyelesaian dengan EMT:

```text
>plot2d("exp(-x^2)",-2,2,color=blue);
>plot2d("exp(-2*x^2)",>add,color=red,style="--");
>labelbox(["exp(-x^2)","exp(-2x^2)"],styles=["-","--"],colors=[blue,red]):
```

![Contoh 7.2 - Legenda dua fungsi](../EMT/Images/TugasAplikom4Godalvo25030630094-014.png)

Interpretasi hasil: Kedua kurva berpuncak 1 di x=0; kurva e^(-2x^2) turun lebih cepat.

Kesimpulan subbab: Perhatikan hubungan persamaan matematis, rentang data, dan bentuk kurva sebelum mengubah parameter tampilan.

## 8. mengatur ukuran, gaya, dan warna kurva

### Dasar teori

aspect(...) mengatur perbandingan lebar-tinggi, color memilih warna, thickness mengatur tebal garis, dan style mengubah pola garis. Pilihan warna tersedia dalam nama seperti red, blue, green dan fungsi rgb(r,g,b) dengan komponen di antara nol dan satu. Perintah reset mengembalikan preferensi tampilan ke nilai dasar, termasuk aspek.

### Contoh 8.1 - Grafik berwarna khusus

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
f(x)=e^{-x^2},\quad -3\le x\le 3.
$$

Penyelesaian dengan EMT:

```text
>aspect(1.5);
>plot2d("exp(-x^2)",-3,3,grid=2,color=rgb(0.1,0.4,0.8),thickness=3,style="--"):
```

![Contoh 8.1 - Grafik berwarna khusus](../EMT/Images/TugasAplikom4Godalvo25030630094-015.png)

```text
>aspect();
```

Interpretasi hasil: Kurva lebih lebar daripada tinggi; warna RGB biru dan garis putus-putus memudahkan pembacaan.

### Contoh 8.2 - Variasi tampilan kurva

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
g(x)=x^3-x.
$$

Penyelesaian dengan EMT:

```text
>plot2d("x^3-x",-2,2,grid=6,color=red,thickness=2,style="-."):
```

![Contoh 8.2 - Variasi tampilan kurva](../EMT/Images/TugasAplikom4Godalvo25030630094-016.png)

Interpretasi hasil: Grid=6, warna merah, garis titik-garis, dan ketebalan dua adalah pengaturan tampilan, bukan perubahan fungsi.

Kesimpulan subbab: Perhatikan hubungan persamaan matematis, rentang data, dan bentuk kurva sebelum mengubah parameter tampilan.

## 9. sekumpulan kurva dengan satu perintah plot2d

### Dasar teori

plot2d menerima vektor string ekspresi sehingga beberapa fungsi dibuat melalui satu panggilan. Matriks y yang baris-barisnya berisi nilai fungsi juga menghasilkan sekumpulan kurva pada grid x yang sama. Satu warna dapat dipasangkan ke setiap kurva melalui vektor warna yang jumlah elemennya sesuai banyak kurva.

### Contoh 9.1 - Tiga gelombang melalui vektor ekspresi

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
f_1(x)=\sin x,\quad f_2(x)=\cos x,\quad f_3(x)=\sin 2x.
$$

Penyelesaian dengan EMT:

```text
>plot2d(["sin(x)","cos(x)","sin(2*x)"],0,2pi, ...
>  color=[red,green,blue],style=["-","--","-."]):
```

![Contoh 9.1 - Tiga gelombang melalui vektor ekspresi](../EMT/Images/TugasAplikom4Godalvo25030630094-017.png)

Interpretasi hasil: Kurva ketiga mempunyai frekuensi dua kali fungsi sinus pertama.

### Contoh 9.2 - Lima fungsi pangkat dari matriks

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
f_k(x)=x^k,\quad k=1,2,3,4,5,\quad 0\le x\le 1.
$$

Penyelesaian dengan EMT:

```text
>xx09=linspace(0,1,200); yy09=xx09^(1:5)';
>plot2d(xx09,yy09,color=1:5):
```

![Contoh 9.2 - Lima fungsi pangkat dari matriks](../EMT/Images/TugasAplikom4Godalvo25030630094-018.png)

Interpretasi hasil: Untuk 0\<x\<1, x^k makin kecil ketika k meningkat; seluruh kurva melalui (0,0) dan (1,1).

Kesimpulan subbab: Perhatikan hubungan persamaan matematis, rentang data, dan bentuk kurva sebelum mengubah parameter tampilan.

## 10. grafik interaktif

### Dasar teori

Opsi \>user memungkinkan penggeseran dan pembesaran tampilan kurva memakai papan ketik atau tetikus. Tombol + dan - memperbesar atau memperkecil, tombol arah menggeser, spasi memulihkan tampilan, dan Enter mengakhiri. Contoh interaktif perlu dijalankan manual di desktop EMT karena prosesnya menunggu tindakan pengguna.

### Contoh 10.1 - Navigasi kurva kubik

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
f(x)=x^3-3x.
$$

Penyelesaian dengan EMT:

```text
>plot2d("x^3-3*x",-3,3,>user,title="Interaksi grafik; Enter untuk selesai"):
```

![Interaksi grafik; Enter untuk selesai](../EMT/Images/TugasAplikom4Godalvo25030630094-019.png)

Interpretasi hasil: Pengguna dapat memeriksa titik maksimum dan minimum dengan mengubah skala tanpa mengubah persamaan.

### Contoh 10.2 - Interaksi gelombang teredam

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
g(x)=e^{-x}\sin(2x),\quad 0\le x\le 8.
$$

Penyelesaian dengan EMT:

```text
>plot2d("exp(-x)*sin(2*x)",0,8,>user,title="Perbesar dan geser kurva"):
```

![Perbesar dan geser kurva](../EMT/Images/TugasAplikom4Godalvo25030630094-020.png)

Interpretasi hasil: Amplitudo semakin kecil ketika x bertambah; tampilan tetap dapat ditelusuri secara interaktif.

Kesimpulan subbab: Perhatikan hubungan persamaan matematis, rentang data, dan bentuk kurva sebelum mengubah parameter tampilan.

## 11. grafik fungsi parametrik

### Dasar teori

Kurva parametrik diberikan oleh x=x(t), y=y(t) untuk t pada suatu interval; parameter menentukan urutan penelusuran. plot2d menerima dua vektor nilai x(t), y(t) atau sepasang string fungsi beserta xmin dan xmax sebagai batas parameter. Lingkaran dan elips adalah contoh kurva tertutup yang lebih mudah diwakili dengan parametrisasi.

### Contoh 11.1 - Elips dengan semisumbu 3 dan 2

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
x(t)=3\cos t,\quad y(t)=2\sin t,\quad 0\le t\le 2\pi.
$$

Penyelesaian dengan EMT:

```text
>tt11=linspace(0,2pi,501);
>plot2d(3*cos(tt11),2*sin(tt11),a=-3.5,b=3.5,c=-2.5,d=2.5):
```

![Contoh 11.1 - Elips dengan semisumbu 3 dan 2](../EMT/Images/TugasAplikom4Godalvo25030630094-021.png)

Interpretasi hasil: Kurva memenuhi x^2/9+y^2/4=1; titik terluarnya adalah (plus/minus 3,0) dan (0,plus/minus 2).

### Contoh 11.2 - Spiral tumbuh keluar

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
x(t)=t\cos(2\pi t),\quad y(t)=t\sin(2\pi t),\quad 0\le t\le 1.
$$

Penyelesaian dengan EMT:

```text
>plot2d("x*cos(2*pi*x)","x*sin(2*pi*x)",xmin=0,xmax=1,r=1.1):
```

![Contoh 11.2 - Spiral tumbuh keluar](../EMT/Images/TugasAplikom4Godalvo25030630094-022.png)

Interpretasi hasil: Jari-jari bertambah linier dari nol ke satu sambil sudut berputar sebesar 2pi.

Kesimpulan subbab: Perhatikan hubungan persamaan matematis, rentang data, dan bentuk kurva sebelum mengubah parameter tampilan.

## 12. grafik fungsi implisit

### Dasar teori

Persamaan implisit F(x,y)=c menentukan himpunan titik, bukan harus fungsi y=f(x). Pada plot2d ekspresi dua variabel, level=c menggambar garis kontur dengan tinggi c; n memperhalus sampel grid. Pengaturan daerah gambar harus mencakup seluruh bagian kurva yang ingin diamati.

### Contoh 12.1 - Lingkaran radius dua

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
x^2+y^2=4.
$$

Penyelesaian dengan EMT:

```text
>plot2d("x^2+y^2",r=2.5,level=4,n=150,contourcolor=blue):
```

![Contoh 12.1 - Lingkaran radius dua](../EMT/Images/TugasAplikom4Godalvo25030630094-023.png)

Interpretasi hasil: Kontur level=4 adalah lingkaran berpusat di asal dengan jari-jari 2.

### Contoh 12.2 - Elips bentuk implisit

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
\frac{x^2}{9}+\frac{y^2}{4}=1.
$$

Penyelesaian dengan EMT:

```text
>plot2d("x^2/9+y^2/4",a=-3.5,b=3.5,c=-2.5,d=2.5, ...
>  level=1,n=150,contourcolor=red):
```

![Contoh 12.2 - Elips bentuk implisit](../EMT/Images/TugasAplikom4Godalvo25030630094-024.png)

Interpretasi hasil: Titik potong terhadap sumbu x adalah (plus/minus 3,0) dan terhadap sumbu y (0,plus/minus 2).

Kesimpulan subbab: Perhatikan hubungan persamaan matematis, rentang data, dan bentuk kurva sebelum mengubah parameter tampilan.

## 13. grafik fungsi kompleks

### Dasar teori

Bilangan kompleks z=a+bi digambarkan sebagai titik (a,b) pada bidang kompleks. Jika z(t) kompleks, plot2d(z(t)) menggambar lintasan bagian real sebagai x dan bagian imajiner sebagai y. Untuk transformasi kompleks, kisi awal z dapat ditransformasikan melalui w=f(z), lalu citranya diplot.

### Contoh 13.1 - Lingkaran satuan pada bidang kompleks

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
z(t)=e^{it}=\cos t+i\sin t.
$$

Penyelesaian dengan EMT:

```text
>tt13=linspace(0,2pi,501);
>plot2d(exp(I*tt13),r=1.2):
```

![Contoh 13.1 - Lingkaran satuan pada bidang kompleks](../EMT/Images/TugasAplikom4Godalvo25030630094-025.png)

Interpretasi hasil: Bagian real dan imajiner memenuhi a^2+b^2=1, sehingga lintasannya lingkaran satuan.

### Contoh 13.2 - Translasi lingkaran kompleks

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
w(t)=1+2i+e^{it}.
$$

Penyelesaian dengan EMT:

```text
>tt13b=linspace(0,2pi,501);
>plot2d(1+2*I+exp(I*tt13b),a=-0.5,b=2.5,c=0.5,d=3.5):
```

![Contoh 13.2 - Translasi lingkaran kompleks](../EMT/Images/TugasAplikom4Godalvo25030630094-026.png)

Interpretasi hasil: Lingkaran berjari-jari satu bergeser ke pusat (1,2) tanpa perubahan bentuk.

Kesimpulan subbab: Perhatikan hubungan persamaan matematis, rentang data, dan bentuk kurva sebelum mengubah parameter tampilan.

## 14. daerah yang dibatasi beberapa kurva

### Dasar teori

Jika y=f(x) berada di atas y=g(x) pada \[a,b\], daerah antara keduanya memiliki luas integral dari a ke b terhadap (f-g) dx. Untuk arsiran di EMT, bangun kurva tertutup dari batas atas yang ditelusuri maju dan batas bawah yang ditelusuri mundur. Opsi \>filled dan fillcolor mengarsir interior poligon. Urutan titik harus konsisten agar bidang tidak menyilang sendiri.

### Contoh 14.1 - Daerah antara garis dan parabola

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
R=\{(x,y):0\le x\le 1,\ x^2\le y\le x\},\quad L=\int_0^1(x-x^2)dx=\frac16.
$$

Penyelesaian dengan EMT:

```text
>tt14=linspace(0,1,301);
>xr14=tt14|(1-tt14); yr14=tt14|(1-tt14)^2;
>plot2d(xr14,yr14,>filled,fillcolor=lightblue,style="#", ...
>  a=-0.1,b=1.1,c=-0.1,d=1.1,title="Daerah di antara y=x dan y=x^2"):
```

![Daerah di antara y=x dan y=x^2](../EMT/Images/TugasAplikom4Godalvo25030630094-027.png)

Interpretasi hasil: Tepi atas y=x dan tepi bawah y=x^2 bertemu di (0,0) dan (1,1); luas daerah tepat 1/6 satuan luas.

### Contoh 14.2 - Daerah dalam lingkaran

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
R=\{(x,y):x^2+y^2\le 4\},\quad L=4\pi.
$$

Penyelesaian dengan EMT:

```text
>plot2d("x^2+y^2",r=2.5,level=[0;4],style="/",color=lightgreen,n=151):
```

![Contoh 14.2 - Daerah dalam lingkaran](../EMT/Images/TugasAplikom4Godalvo25030630094-028.png)

Interpretasi hasil: Daerah berwarna adalah cakram tertutup berpusat pada asal dan berjari-jari dua.

Kesimpulan subbab: Perhatikan hubungan persamaan matematis, rentang data, dan bentuk kurva sebelum mengubah parameter tampilan.

## 15. menggambar segi banyak

### Dasar teori

Segi banyak adalah daerah yang dibatasi ruas garis dari sejumlah titik sudut dalam urutan keliling. Sertakan kembali titik pertama di akhir daftar supaya poligon tertutup; \>filled dapat mewarnai interior. Luas segi banyak juga dapat dihitung dengan aturan determinan (shoelace) dari koordinat setiap titik.

### Contoh 15.1 - Segi empat tidak beraturan

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
P_1=(0,0),\ P_2=(2,0),\ P_3=(3,2),\ P_4=(1,3),\quad L=\frac{11}{2}.
$$

Penyelesaian dengan EMT:

```text
>vx15=[0,2,3,1,0]; vy15=[0,0,2,3,0];
>plot2d(vx15,vy15,>filled,fillcolor=lightgreen,style="#", ...
>  a=-1,b=4,c=-1,d=4,title="Segi empat tidak beraturan"):
```

![Segi empat tidak beraturan](../EMT/Images/TugasAplikom4Godalvo25030630094-029.png)

Interpretasi hasil: Titik awal diulangi pada akhir vektor. Luas berdasarkan aturan determinan adalah 5,5 satuan luas.

### Contoh 15.2 - Segi enam beraturan

Soal: Gambarkan dan analisis kurva/daerah yang dinyatakan oleh rumus berikut.

$$
P_k=(\cos(k\pi/3),\sin(k\pi/3)),\quad k=0,\ldots,5.
$$

Penyelesaian dengan EMT:

```text
>t15=linspace(0,2pi,7);
>plot2d(cos(t15),sin(t15),>filled,style="/",fillcolor=red,r=1.2):
```

![Contoh 15.2 - Segi enam beraturan](../EMT/Images/TugasAplikom4Godalvo25030630094-030.png)

Interpretasi hasil: Tujuh nilai parameter mencakup enam titik sudut berbeda dan satu titik penutup, sehingga terbentuk heksagon.

Kesimpulan subbab: Perhatikan hubungan persamaan matematis, rentang data, dan bentuk kurva sebelum mengubah parameter tampilan.

## Bagian b - eksplorasi semua contoh notebook sumber

Bagian ini mempertahankan 152 rangkaian percobaan dari notebook sumber.

Narasi bahasa Inggris diganti menjadi catatan Bahasa Indonesia.

Sebagian komentar kode dihapus agar tidak mencampur bahasa dan tidak mengubah sintaks perintah matematikanya. Titik dua akan memicu penyisipan grafik. Hasil visual bersifat keluaran EMT, bukan gambar diam yang dipasang sebelumnya. Beberapa perintah melibatkan acak sehingga hasil antarpercobaan dapat berbeda.

Koreksi sumber yang diterapkan:

- Sampel sudut segi 6 = 7 titik termasuk penutup; segi 7 = 8 titik.

- Persamaan x^3-xy+x^2y^2=6 harus memakai level=6, bukan level=1.

- Fungsi potongan x\>0 disesuaikan dengan anotasi x^3 (bukan x^4).

- Judul/keterangan berbahasa Inggris yang bersifat informatif diubsh menjadi indonesia.

### Perintah dasar dan jendela grafik

--- Percobaan S001: Garis acak dan sistem koordinat.

```text
>clg;
>window(0,0,1024,1024);
>setplot(0,1,0,1);
>hold on;
>n=100; X=random(n,2); Y=random(n,2);
>colors=rgb(random(n),random(n),random(n));
>loop 1 to n; color(colors[#]); plot(X[#],Y[#]); end;
>hold off;
>insimg;
```

![Perintah dasar dan jendela grafik](../EMT/Images/TugasAplikom4Godalvo25030630094-031.png)

Catatan hasil: window mengatur area layar 0–1024, setplot mengatur koordinat matematika 0–1, hold mempertahankan gambar saat 100 garis acak digambar.

--- Percobaan S002: Grafik sisipan.

```text
>reset;
>plot2d("x^3-x");
>xw=200; yw=100; ww=300; hw=300;
>ow=window();
>window(xw,yw,xw+ww,yw+hw);
>hold on;
>barclear(xw-50,yw-10,ww+60,ww+60);
>plot2d("x^4-x",grid=6):
```

![Perintah dasar dan jendela grafik](../EMT/Images/TugasAplikom4Godalvo25030630094-032.png)

Catatan hasil: Grafik x^4-x ditampilkan di dalam grafik x^3-x melalui jendela kecil; window(ow) perlu dikembalikan agar pengaturan selanjutnya tidak berubah.

--- Percobaan S003: Rasio aspek dua banding satu.

```text
>hold off;
>window(ow);
>aspect(2);
>plot2d(["sin(x)","cos(x)"],0,2pi):
```

![Perintah dasar dan jendela grafik](../EMT/Images/TugasAplikom4Godalvo25030630094-033.png)

Catatan hasil: aspect(2) memperlebar bidang gambar; sinus dan kosinus sama-sama beramplitudo satu.

### Plot ekspresi, domain, rentang, dan skala

--- Percobaan S004: Parabola dasar.

```text
>aspect();
>reset;
>plot2d("x^2"):
```

![Plot ekspresi, domain, rentang, dan skala](../EMT/Images/TugasAplikom4Godalvo25030630094-034.png)

Catatan hasil: Kurva y=x^2 simetris terhadap sumbu y dengan minimum di (0,0).

--- Percobaan S005: Fungsi kubik.

```text
>aspect(1.5); plot2d("x^3-x"):
```

![Plot ekspresi, domain, rentang, dan skala](../EMT/Images/TugasAplikom4Godalvo25030630094-035.png)

Catatan hasil: Kurva x^3-x memotong sumbu x pada -1, 0, dan 1 serta memiliki dua titik ekstrem lokal.

--- Percobaan S006: Eksponensial dengan parameter.

```text
>a:=5.6; plot2d("exp(-a*x^2)/a"); insimg(30);
```

![Plot ekspresi, domain, rentang, dan skala](../EMT/Images/TugasAplikom4Godalvo25030630094-036.png)

Catatan hasil: Fungsi exp(-a\*x^2)/a, a=5,6, memiliki maksimum 1/a saat x=0 dan mendekati nol saat |x| membesar.

--- Percobaan S007: Batas x tidak simetris.

```text
>plot2d("x^3-x",-1,2):
```

![Plot ekspresi, domain, rentang, dan skala](../EMT/Images/TugasAplikom4Godalvo25030630094-037.png)

Catatan hasil: Interval \[-1,2\] memperlihatkan bagian grafik x^3-x yang lebih panjang ke arah positif.

--- Percobaan S008: Sinus empat periode.

```text
>plot2d("sin(x)",-2*pi,2*pi):
```

![Plot ekspresi, domain, rentang, dan skala](../EMT/Images/TugasAplikom4Godalvo25030630094-038.png)

Catatan hasil: Interval \[-2pi,2pi\] mempunyai panjang 4pi sehingga memperlihatkan tepat dua periode fungsi sin(x).

--- Percobaan S009: Kurva parametrik trigonometri.

```text
>plot2d("cos(x)","sin(3*x)",xmin=0,xmax=2pi):
```

![Plot ekspresi, domain, rentang, dan skala](../EMT/Images/TugasAplikom4Godalvo25030630094-039.png)

Catatan hasil: Koordinat x=cos(t), y=sin(3t) membentuk lintasan tertutup karena kedua fungsi periodik dengan rasio frekuensi bulat.

--- Percobaan S010: Empat panel pangkat.

```text
>reset;
>figure(2,2); ...
>for n=1 to 4; figure(n); plot2d("x^"+n); end; ...
>figure(0):
```

![Plot ekspresi, domain, rentang, dan skala](../EMT/Images/TugasAplikom4Godalvo25030630094-040.png)

Catatan hasil: figure(2,2) memisahkan empat grafik pangkat x, x^2, x^3, x^4.

--- Percobaan S011: Sembilan gaya grid.

```text
>figure(3,3); ...
>for k=1:9; figure(k); plot2d("x^3-x",-2,1,grid=k); end; ...
>figure(0):
```

![Plot ekspresi, domain, rentang, dan skala](../EMT/Images/TugasAplikom4Godalvo25030630094-041.png)

Catatan hasil: Grid bernomor 1–9 mengubah tampilan sumbu, bingkai, garis bantu, dan tanda angka tanpa mengubah kurva.

--- Percobaan S012: Penetapan batas dan nama sumbu.

```text
>aspect(1.5); plot2d("sin(x)",0,2pi,-1.2,1.2,grid=3,xl="x",yl="sin(x)"):
```

![Plot ekspresi, domain, rentang, dan skala](../EMT/Images/TugasAplikom4Godalvo25030630094-042.png)

Catatan hasil: Rentang y \[-1,2;1,2\] memuat seluruh amplitudo fungsi sinus; grid=3 dan label memberi konteks.

--- Percobaan S013: Penjumlahan dua gelombang.

```text
>plot2d("sin(x)+cos(2*x)",0,4pi):
```

![Plot ekspresi, domain, rentang, dan skala](../EMT/Images/TugasAplikom4Godalvo25030630094-043.png)

Catatan hasil: Fungsi sin(x)+cos(2x) adalah hasil superposisi dua osilasi dengan periode berbeda.

--- Percobaan S014: Fungsi melompat.

```text
>plot2d("sign(x)*exp(-x^2)",-1,1,<adaptive,n=10000):
```

![Plot ekspresi, domain, rentang, dan skala](../EMT/Images/TugasAplikom4Godalvo25030630094-044.png)

Catatan hasil: sign(x)\*exp(-x^2) bernilai negatif untuk x\<0 dan positif untuk x\>0; dekat nol terdapat diskontinuitas.

--- Percobaan S015: Fungsi x pangkat x.

```text
>plot2d("x^x",r=1.2,cx=1,cy=1):
```

![Plot ekspresi, domain, rentang, dan skala](../EMT/Images/TugasAplikom4Godalvo25030630094-045.png)

Catatan hasil: Fungsi x^x untuk nilai real umum digambar hanya pada x positif; domain tidak boleh diabaikan.

--- Percobaan S016: Domain logaritma.

```text
>plot2d("log(x)",-0.1,2):
```

![Plot ekspresi, domain, rentang, dan skala](../EMT/Images/TugasAplikom4Godalvo25030630094-046.png)

Catatan hasil: log(x) hanya terdefinisi untuk x\>0 dan menuju minus tak hingga ketika x mendekati nol dari kanan.

--- Percobaan S017: Rentang persegi.

```text
>plot2d("x^3-x",>square):
```

![Plot ekspresi, domain, rentang, dan skala](../EMT/Images/TugasAplikom4Godalvo25030630094-047.png)

Catatan hasil: Opsi \>square berusaha menyamakan skala x dan y agar ukuran koordinat proporsional.

--- Percobaan S018: Integral sebagai fungsi.

```text
>plot2d(''integrate("sin(x)*exp(-x^2)",0,x)'',0,2):
```

![Plot ekspresi, domain, rentang, dan skala](../EMT/Images/TugasAplikom4Godalvo25030630094-048.png)

Catatan hasil: Integral sin(t)\*exp(-t^2) dari 0 sampai x menggambarkan fungsi akumulasi; nilai awalnya 0.

--- Percobaan S019: Fungsi gamma.

```text
>plot2d("gamma(x)",1,10,yl="nilai y",smaller=6,<vertical):
```

![Plot ekspresi, domain, rentang, dan skala](../EMT/Images/TugasAplikom4Godalvo25030630094-049.png)

Catatan hasil: Fungsi gamma untuk x positif meningkat sangat cepat pada x besar, sehingga ruang label vertikal perlu disesuaikan.

--- Percobaan S020: Data parametrik Lissajous.

```text
>x=linspace(0,2pi,1000); plot2d(sin(5x),cos(7x)):
```

![Plot ekspresi, domain, rentang, dan skala](../EMT/Images/TugasAplikom4Godalvo25030630094-050.png)

Catatan hasil: Vektor sin(5t) dan cos(7t) membentuk lintasan tertutup dengan pola silang.

### Variabel simbolik, turunan, dan model fungsi

--- Percobaan S021: Ekspresi simbolik tersimpan.

```text
>a:=5.6; expr &= exp(-a*x^2)/a;
>plot2d(expr,-2,2):
```

![Variabel simbolik, turunan, dan model fungsi](../EMT/Images/TugasAplikom4Godalvo25030630094-051.png)

Catatan hasil: expr berisi exp(-a\*x^2)/a sehingga rumus dapat dipakai ulang pada grafik berikutnya.

--- Percobaan S022: Pusat dan jari-jari bidang.

```text
>plot2d(expr,r=1,thickness=2):
```

![Variabel simbolik, turunan, dan model fungsi](../EMT/Images/TugasAplikom4Godalvo25030630094-052.png)

Catatan hasil: r=1 membatasi bidang tampilan di sekitar titik asal dan thickness=2 mempertebal kurva.

--- Percobaan S023: Kurva dan turunan pertama.

```text
>plot2d(&diff(expr,x),>add,style="--",color=red):
```

![Variabel simbolik, turunan, dan model fungsi](../EMT/Images/TugasAplikom4Godalvo25030630094-053.png)

Catatan hasil: Opsi \>add menampilkan turunan pertama sebagai garis merah putus-putus pada jendela grafik yang sama.

--- Percobaan S024: Turunan kedua.

```text
>plot2d(&diff(expr,x,2),a=-2,b=2,c=-2,d=1):
```

![Variabel simbolik, turunan, dan model fungsi](../EMT/Images/TugasAplikom4Godalvo25030630094-054.png)

Catatan hasil: Turunan kedua fungsi Gaussian dapat berubah tanda, yang berkaitan dengan titik belok kurva asal.

--- Percobaan S025: Skala persegi turunan.

```text
>plot2d(&diff(expr,x),a=-2,b=2,>square):
```

![Variabel simbolik, turunan, dan model fungsi](../EMT/Images/TugasAplikom4Godalvo25030630094-055.png)

Catatan hasil: Turunan pertama diplot dengan rentang persegi agar bentuknya tidak terdistorsi oleh proporsi sumbu.

--- Percobaan S026: Pendekatan tangga kiri.

```text
>plot2d("x^2",0,1,steps=1,color=red,n=10):
```

![Variabel simbolik, turunan, dan model fungsi](../EMT/Images/TugasAplikom4Godalvo25030630094-056.png)

Catatan hasil: steps=1 mengganti kurva mulus x^2 dengan langkah mendatar berdasarkan sampel.

--- Percobaan S027: Pendekatan tangga kanan.

```text
>plot2d("x^2",>add,steps=2,color=blue,n=10):
```

![Variabel simbolik, turunan, dan model fungsi](../EMT/Images/TugasAplikom4Godalvo25030630094-057.png)

Catatan hasil: steps=2 menggambar pendekatan tangga lain; tampilan merah dan biru dapat dibandingkan.

### Fungsi dengan parameter numerik

--- Percobaan S028: Parameter a sama dengan 0,3.

```text
>function f(x,a) := x^2/a+a*x^2-x;
>a=0.3; plot2d("f",0,1;a):
```

![Fungsi dengan parameter numerik](../EMT/Images/TugasAplikom4Godalvo25030630094-058.png)

Catatan hasil: Fungsi numerik f(x,a)=x^2/a+a\*x^2-x merupakan parabola yang koefisiennya tergantung a.

--- Percobaan S029: Parameter a sama dengan 0,4.

```text
>plot2d("f",0,1;0.4):
```

![Fungsi dengan parameter numerik](../EMT/Images/TugasAplikom4Godalvo25030630094-059.png)

Catatan hasil: Mengubah a menjadi 0,4 mengubah kelengkungan dan posisi titik minimumnya.

--- Percobaan S030: Parameter lewat koleksi fungsi.

```text
>plot2d({{"f",0.2}},0,1):
```

![Fungsi dengan parameter numerik](../EMT/Images/TugasAplikom4Godalvo25030630094-060.png)

Catatan hasil: Koleksi {{"f",0.2}} meneruskan parameter kedua ke fungsi tanpa mendefinisikan ulang f.

--- Percobaan S031: Parameter lokal bernama b.

```text
>plot2d({{"f(x,b)",b=0.1}},0,1):
```

![Fungsi dengan parameter numerik](../EMT/Images/TugasAplikom4Godalvo25030630094-061.png)

Catatan hasil: Koleksi fungsi mengizinkan parameter lokal b=0,1 yang berbeda dari variabel global.

--- Percobaan S032: Fungsi numerik tanpa parameter.

```text
>function f(x) := x^3-x; ...
>plot2d("f",r=1):
```

![Fungsi dengan parameter numerik](../EMT/Images/TugasAplikom4Godalvo25030630094-062.png)

Catatan hasil: function f(x) := x^3-x membuat rumus dapat dirujuk sebagai nama fungsi.

--- Percobaan S033: Turunan simbolik x pangkat x.

```text
>function f(x) &= diff(x^x,x)
```

```text
 x
x  (log(x) + 1)
```

```text
>plot2d(f,0,2):
```

![Fungsi dengan parameter numerik](../EMT/Images/TugasAplikom4Godalvo25030630094-063.png)

Catatan hasil: Turunan x^x adalah x^x(log(x)+1) untuk x positif; kurvanya berubah menurut fungsi logaritma.

--- Percobaan S034: Ekspresi sinus teredam.

```text
>expr &= sin(x)*exp(-x)
```

```text
 - x
E    sin(x)
```

```text
>plot2d(expr,0,3pi):
```

![Fungsi dengan parameter numerik](../EMT/Images/TugasAplikom4Godalvo25030630094-064.png)

Catatan hasil: sin(x)\*exp(-x) berosilasi dengan amplitudo mengecil menuju nol.

--- Percobaan S035: Simbolik bersama turunannya.

```text
>function f(x) &= x^x;
>plot2d(f,r=1,cx=1,cy=1,color=blue,thickness=2);
>plot2d(&diff(f(x),x),>add,color=red,style="-.-"):
```

![Fungsi dengan parameter numerik](../EMT/Images/TugasAplikom4Godalvo25030630094-065.png)

Catatan hasil: x^x dan turunannya diperlihatkan bersamaan; kurva turunan menandai laju perubahan fungsi asal.

### Warna, ketebalan, dan macam garis

--- Percobaan S036: Warna dan garis putus-putus.

```text
>plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):
```

![Warna, ketebalan, dan macam garis](../EMT/Images/TugasAplikom4Godalvo25030630094-066.png)

Catatan hasil: Fungsi Gaussian tetap sama, hanya warna merah, gaya putus-putus, dan ketebalannya yang berubah.

--- Percobaan S037: Palet warna baku.

```text
>aspect(2); columnsplot(ones(1,16),lab=0:15,grid=0,color=0:15):
```

![Warna, ketebalan, dan macam garis](../EMT/Images/TugasAplikom4Godalvo25030630094-067.png)

Catatan hasil: columnsplot menampilkan indeks warna dasar yang dapat digunakan sebagai nilai color.

--- Percobaan S038: Warna RGB bertingkat.

```text
>columnsplot(ones(1,16),grid=0,color=rgb(0,0,linspace(0,1,15))):
```

![Warna, ketebalan, dan macam garis](../EMT/Images/TugasAplikom4Godalvo25030630094-068.png)

Catatan hasil: Satu warna dibuat bervariasi dengan peningkatan komponen biru dalam rgb.

### Kurva gabungan dan keluarga fungsi

--- Percobaan S039: Kurva cosinus dan garis.

```text
>aspect(); plot2d("cos(x)",r=2,grid=6); plot2d("x",style=".",>add):
```

![Kurva gabungan dan keluarga fungsi](../EMT/Images/TugasAplikom4Godalvo25030630094-069.png)

Catatan hasil: Perbandingan cos(x) dengan y=x memperlihatkan titik potong dekat x=0,739.

--- Percobaan S040: Sinus dan kosinus bertumpuk.

```text
>aspect(1.5); plot2d("sin(x)",0,2pi); plot2d("cos(x)",color=blue,style="--",>add):
```

![Kurva gabungan dan keluarga fungsi](../EMT/Images/TugasAplikom4Godalvo25030630094-070.png)

Catatan hasil: Kedua fungsi diperlihatkan pada interval \[0,2pi\] dengan pola garis berbeda.

--- Percobaan S041: Titik di atas kurva.

```text
>plot2d("sin(x)",0,pi); plot2d(2,sin(2),>points,>add):
```

![Kurva gabungan dan keluarga fungsi](../EMT/Images/TugasAplikom4Godalvo25030630094-071.png)

Catatan hasil: Titik (2,sin(2)) ditambahkan melalui \>points; koordinatnya tepat memenuhi grafik sinus.

--- Percobaan S042: Titik temu cos(x)=x.

$$
\cos x=x
$$

```text
>plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5, ...
>  color=[black,blue],style=["-","."], ...
>  grid=1);
>x0=solve("cos(x)-x",1);  ...
>  plot2d(x0,x0,>points,>add,title="Titik potong dua kurva");  ...
>  label("cos(x) = x",x0,x0,pos="cl",offset=20):
```

![Titik potong dua kurva](../EMT/Images/TugasAplikom4Godalvo25030630094-072.png)

Catatan hasil: solve memperkirakan akar dan plot2d menandainya; karena cos(x)-x menurun pada \[0,1\], perpotongannya tunggal.

--- Percobaan S043: Ekspansi Taylor awal.

```text
>$taylor(sin(x)/x,x,0,4)
```

$$
\frac{x^4}{120}-\frac{x^2}{6}+1
$$

Catatan hasil: Deret Taylor hingga pangkat empat untuk sin(x)/x adalah 1-x^2/6+x^4/120.

--- Percobaan S044: Perbandingan fungsi sinc dan Taylor.

```text
>plot2d("sinc(x)",0,4pi,color=green,thickness=2); ...
>  plot2d(&taylor(sin(x)/x,x,0,8),>add,color=blue,style="--"); ...
>  plot2d(&taylor(sin(x)/x,x,0,16),>add,color=red,style="-.-"); ...
>  labelbox(["sinc","T8","T16"],styles=["-","--","-.-"], ...
>    colors=[black,blue,red]):
```

![Kurva gabungan dan keluarga fungsi](../EMT/Images/TugasAplikom4Godalvo25030630094-074.png)

Catatan hasil: Deret Taylor orde 8 dan 16 mendekati sinc dekat nol; kesalahan umumnya meningkat jauh dari pusat ekspansi.

--- Percobaan S045: Basis Bernstein dengan pengulangan.

$$
B_{i,n}(x)=\binom{n}{i}x^i(1-x)^{n-i}
$$

```text
>plot2d("(1-x)^10",0,1);
>for i=1 to 10; plot2d("bin(10,i)*x^i*(1-x)^(10-i)",>add); end;
>insimg;
```

![Kurva gabungan dan keluarga fungsi](../EMT/Images/TugasAplikom4Godalvo25030630094-075.png)

Catatan hasil: Sepuluh plus satu polinom Bernstein orde 10 bernilai tak negatif pada interval \[0,1\].

--- Percobaan S046: Basis Bernstein memakai matriks.

```text
>x=linspace(0,1,500);
>n=10; k=(0:n)';
>y=bin(n,k)*x^k*(1-x)^(n-k);
>plot2d(x,y):
```

![Kurva gabungan dan keluarga fungsi](../EMT/Images/TugasAplikom4Godalvo25030630094-076.png)

Catatan hasil: Setiap baris matriks y berisi satu fungsi Bernstein; satu panggilan plot2d menggambar semuanya.

--- Percobaan S047: Banyak pangkat sekaligus.

```text
>x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10):
```

![Kurva gabungan dan keluarga fungsi](../EMT/Images/TugasAplikom4Godalvo25030630094-077.png)

Catatan hasil: x^1 hingga x^10 ditampilkan pada interval \[0,1\], semuanya melewati (0,0) dan (1,1).

--- Percobaan S048: Dua fungsi dengan warna terpisah.

```text
>plot2d(["sin(x)","cos(x)"],0,2pi,color=4:5):
```

![Kurva gabungan dan keluarga fungsi](../EMT/Images/TugasAplikom4Godalvo25030630094-078.png)

Catatan hasil: Vektor ekspresi dan vektor warna memetakan sinus dan kosinus ke gaya tampilan berbeda.

--- Percobaan S049: Dua ekspresi pada satu pemanggilan.

```text
>plot2d(["sin(x)","cos(x)"],0,2pi):
```

![Kurva gabungan dan keluarga fungsi](../EMT/Images/TugasAplikom4Godalvo25030630094-079.png)

Catatan hasil: Satu perintah plot2d menerima dua string fungsi dan menggambarnya pada bidang sama.

--- Percobaan S050: Daftar polinom simbolik.

```text
>v &= makelist(binomial(10,i)*x^i*(1-x)^(10-i),i,0,10)
```

```text
               10            9              8  2             7  3
       [(1 - x)  , 10 (1 - x)  x, 45 (1 - x)  x , 120 (1 - x)  x ,
           6  4             5  5             4  6             3  7
210 (1 - x)  x , 252 (1 - x)  x , 210 (1 - x)  x , 120 (1 - x)  x ,
          2  8              9   10
45 (1 - x)  x , 10 (1 - x) x , x  ]
```

```text
>mxm2str(v)
```

```text
(1-x)^10
10*(1-x)^9*x
45*(1-x)^8*x^2
120*(1-x)^7*x^3
210*(1-x)^6*x^4
252*(1-x)^5*x^5
210*(1-x)^4*x^6
120*(1-x)^3*x^7
45*(1-x)^2*x^8
10*(1-x)*x^9
x^10
```

```text
>plot2d(mxm2str(v),0,1):
```

![Kurva gabungan dan keluarga fungsi](../EMT/Images/TugasAplikom4Godalvo25030630094-080.png)

Catatan hasil: Maxima membangkitkan sebelas polinom Bernstein yang diubah menjadi string agar dapat diplot.

--- Percobaan S051: Vektor parameter kolom.

```text
>n=(1:10)'; plot2d("x^n",0,1,color=1:10):
```

![Kurva gabungan dan keluarga fungsi](../EMT/Images/TugasAplikom4Godalvo25030630094-081.png)

Catatan hasil: Vektor n berbentuk kolom membangkitkan sepuluh fungsi x^n sekaligus.

--- Percobaan S052: Parameter fungsi via titik koma.

```text
>function f(x,a) := 1/a*exp(-x^2/a); ...
>plot2d("f",-10,10;5,thickness=2,title="Parameter a=5"):
```

![Parameter a=5](../EMT/Images/TugasAplikom4Godalvo25030630094-082.png)

Catatan hasil: Parameter a=5 diteruskan ke fungsi Gaussian lebar melalui pemanggilan plot2d.

--- Percobaan S053: Loop variasi parameter.

```text
>plot2d({{"f",1}},-10,10); ...
>for a=2:10; plot2d({{"f",a}},>add); end:
```

![Kurva gabungan dan keluarga fungsi](../EMT/Images/TugasAplikom4Godalvo25030630094-083.png)

Catatan hasil: Deretan a=1 sampai 10 memberikan satu keluarga kurva dengan skala dan lebar berbeda.

--- Percobaan S054: Matriks keluarga Gaussian.

```text
>x=-10:0.01:10; a=(1:10)'; plot2d(x,f(x,a),color=getspectral(a/10)):
```

![Kurva gabungan dan keluarga fungsi](../EMT/Images/TugasAplikom4Godalvo25030630094-084.png)

Catatan hasil: Warna spektral membedakan baris-baris matriks f(x,a) untuk berbagai nilai parameter.

### Label, judul, legenda, dan LaTeX

--- Percobaan S055: Judul dan sumbu parabola.

```text
>plot2d("x^3-x",-1,2,title="y=x^3-x",yl="y",xl="x"):
```

![y=x^3-x](../EMT/Images/TugasAplikom4Godalvo25030630094-085.png)

Catatan hasil: Grafik x^3-x diberi judul serta label sumbu x dan y.

--- Percobaan S056: Titik dan nilai maksimum log(x)/x.

$$
f(x)=\frac{\ln x}{x},\quad f(e)=\frac1e
$$

```text
>expr := "log(x)/x"; ...
>  plot2d(expr,0.5,5,title="y="+expr,xl="x",yl="y"); ...
>  label("(1,0)",1,0); label("Maksimum",E,expr(E),pos="lc"):
```

![y=](../EMT/Images/TugasAplikom4Godalvo25030630094-086.png)

Catatan hasil: Titik (1,0) adalah akar fungsi; maksimum terjadi saat x=e dengan nilai 1/e.

--- Percobaan S057: Legenda fungsi dan turunan.

```text
>function f(x) &= x^2*exp(-x^2);  ...
>plot2d(&f(x),a=-3,b=3,c=-1,d=1);  ...
>plot2d(&diff(f(x),x),>add,color=blue,style="--"); ...
>labelbox(["fungsi","turunan"],styles=["-","--"], ...
>   colors=[black,blue],w=0.4):
```

![Label, judul, legenda, dan LaTeX](../EMT/Images/TugasAplikom4Godalvo25030630094-087.png)

Catatan hasil: Legenda membedakan x^2 exp(-x^2) dari turunan simboliknya dengan warna serta gaya garis.

--- Percobaan S058: Grafik koefisien binomial.

```text
>n=10; plot2d(0:n,bin(n,0:n),>addpoints); ...
>labelbox("Koefisien binomial",styles="[]",>points,x=0.1,y=0.1, ...
>tcolor=black,>left):
```

![Label, judul, legenda, dan LaTeX](../EMT/Images/TugasAplikom4Godalvo25030630094-088.png)

Catatan hasil: Titik-titik dan garis menghubungkan nilai binomial C(10,k), dengan puncak k=5.

--- Percobaan S059: Grafik statistik multi-seri.

```text
>statplot(1:10,random(2,10),color=[red,blue]):
```

![Label, judul, legenda, dan LaTeX](../EMT/Images/TugasAplikom4Godalvo25030630094-089.png)

Catatan hasil: Dua deret data acak memperlihatkan cara mengatur warna per seri.

--- Percobaan S060: Kotak teks persamaan osilasi.

```text
>function f(x) &= exp(-x)*sin(2*pi*x); ...
>plot2d("f(x)",0,2pi); ...
>textbox(latex("\text{Contoh osilasi teredam}\ f(x)=e^{-x}sin(2\pi x)"),w=0.85):
```

![Label, judul, legenda, dan LaTeX](../EMT/Images/TugasAplikom4Godalvo25030630094-090.png)

Catatan hasil: Oscilasi exp(-x) sin(2pi x) disertai anotasi LaTeX; amplitudo redamannya mengecil.

--- Percobaan S061: Judul Unicode.

```text
>plot2d("x^3-x",title=u"x &rarr; x&sup3; - x"):
```

![Label, judul, legenda, dan LaTeX](../EMT/Images/TugasAplikom4Godalvo25030630094-091.png)

Catatan hasil: String Unicode dapat dipakai untuk menulis pangkat, panah, dan simbol di judul.

--- Percobaan S062: Label sumbu vertikal.

```text
>plot2d("sinc(x)",0,2pi,xl="x",yl=u"x &rarr; sinc(x)",>vertical):
```

![Label, judul, legenda, dan LaTeX](../EMT/Images/TugasAplikom4Godalvo25030630094-092.png)

Catatan hasil: Pengaturan \>vertical memutar label atau angka vertikal sesuai opsi yang digunakan.

--- Percobaan S063: Anotasi matematika dengan LaTeX.

```text
>plot2d("exp(-x)*sin(x)/x",a=0,b=2pi,c=0,d=1,grid=6,color=blue, ...
>  title=latex("\text{Fungsi $\Phi$}"), ...
>  xl=latex("\phi"),yl=latex("\Phi(\phi)")); ...
>textbox( ...
>  latex("\Phi(\phi) = e^{-\phi} \frac{\sin(\phi)}{\phi}"),x=0.8,y=0.5); ...
>label(latex("\Phi",color=blue),1,0.4):
```

![Label, judul, legenda, dan LaTeX](../EMT/Images/TugasAplikom4Godalvo25030630094-093.png)

Catatan hasil: Judul, label sumbu, persamaan, dan anotasi LaTeX ditaruh pada grafik fungsi.

--- Percobaan S064: Grid dan ticks khusus.

```text
>plot2d("sinc(x)",0,2pi,grid=4,<ticks); ...
>ygrid(-2:0.5:2,grid=6); ...
>xgrid([0:2]*pi,<ticks,grid=6);  ...
>xtick([0,pi,2pi],["0","\pi","2\pi"],>latex):
```

![Label, judul, legenda, dan LaTeX](../EMT/Images/TugasAplikom4Godalvo25030630094-094.png)

Catatan hasil: xgrid, ygrid, xtick memberi label koordinat berkelipatan pi.

--- Percobaan S065: Fungsi potongan.

$$
f(x)=\begin{cases}x^2,&x\leq0\\x^3,&x>0\end{cases}
$$

```text
>function map f(x) ...
 if x>0 then return x^3
 else return x^2
 endif
 endfunction
>plot2d("f",-1,1,xl="x",yl="f(x)",grid=6);  ...
>plot2d([-1,0,1],f([-1,0,1]),>points,>add); ...
>label(latex("x^3"),0.72,f(0.72)); ...
>label(latex("x^2"),-0.52,f(-0.52),pos="ll"); ...
>textbox( ...
>  latex("f(x)=\begin{cases} x^3 & x>0 \\ x^2 & x \le 0\end{cases}"), ...
>  x=0.7,y=0.2):
```

![Label, judul, legenda, dan LaTeX](../EMT/Images/TugasAplikom4Godalvo25030630094-095.png)

Catatan hasil: Kurva x^2 untuk x\<=0 dan x^3 untuk x\>0 disajikan dengan anotasi LaTeX; keduanya tersambung di titik asal.

### Grafik dengan interaksi pengguna

--- Percobaan S066: Zoom interaktif persamaan kubik.

```text
>plot2d({{"x^3-a*x",a=1}},>user,title="Tekan tombol untuk selesai!"):
```

![Tekan tombol untuk selesai!](../EMT/Images/TugasAplikom4Godalvo25030630094-096.png)

Catatan hasil: Opsi \>user mengaktifkan pembesaran, penggeseran, dan pemulihan tampilan secara langsung.

--- Percobaan S067: Interaksi osilasi berkembang.

```text
>plot2d("exp(x)*sin(x)",user=true, ...
>  title="+/- atau tombol arah (Enter untuk selesai)"):
```

![+/- atau tombol arah (Enter untuk selesai)](../EMT/Images/TugasAplikom4Godalvo25030630094-097.png)

Catatan hasil: Gambar exp(x) sin(x) bisa dieksplorasi lewat tombol arah atau zoom sampai menekan Enter.

--- Percobaan S068: Geser titik interpolasi.

```text
>function plotf(xp,yp,select) ...
   d=interp(xp,yp);
   plot2d("interpval(xp,d,x)";d,xp,r=2);
   plot2d(xp,yp,>points,>add);
   if select>0 then
     plot2d(xp[select],yp[select],color=red,>points,>add);
   endif;
   title("Seret satu titik; tekan spasi atau Enter untuk selesai!");
 endfunction
>t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):
```

![Grafik dengan interaksi pengguna](../EMT/Images/TugasAplikom4Godalvo25030630094-098.png)

Catatan hasil: dragpoints mengubah lima titik kendali dan memperbarui polinom interpolasinya secara langsung.

--- Percobaan S069: Penggeser nilai parameter.

```text
>function plotf([a,b]) := plot2d("exp(a*x)*cos(2pi*b*x)",0,2pi;a,b);
>dragvalues("plotf",["a","b"],[-1,2],[[-2,2];[1,10]], ...
>  heading="Geser nilai parameter:",hcolor=black):
```

![Grafik dengan interaksi pengguna](../EMT/Images/TugasAplikom4Godalvo25030630094-099.png)

Catatan hasil: dragvalues mengatur a dan b pada exp(a\*x)cos(2pi\*b\*x) dan memperbarui kurva.

--- Percobaan S070: Penggeser orde Taylor.

```text
>function plotf(n) ...
 plot2d("cos(x)",0,2pi,>square,grid=6);
 plot2d(&"taylor(cos(x),x,0,@n)",color=blue,>add);
 textbox( "Polinom Taylor derajat "+n,0.1,0.02,style="t",>left);
 endfunction
>nd=dragvalues("plotf","derajat",2,[0,20],20,y=0.8, ...
>   heading="Geser nilainya:"); ...
>plotf(nd):
```

![Grafik dengan interaksi pengguna](../EMT/Images/TugasAplikom4Godalvo25030630094-100.png)

Catatan hasil: Mengubah derajat n mengubah keakuratan polinom Taylor cosinus.

### Penataan sumbu, kisi dan bidang grafik

--- Percobaan S071: Gambar bebas dan perbandingan grid.

```text
>function dragtest ...
   plot2d(none,r=1,title="Seret dengan tetikus atau tekan tombol!");
   start=0;
   repeat
     {flag,m,time}=mousedrag();
     if flag==0 then return; endif;
     if flag==2 then
       hold on; mark(m[1],m[2]); hold off;
     endif;
   end
 endfunction
>dragtest
>aspect();
>figure(3,4); ...
> figure(1); plot2d("x^3-x",grid=0); ...
> figure(2); plot2d("x^3-x",grid=1); ...
> figure(3); plot2d("x^3-x",grid=2); ...
> figure(4); plot2d("x^3-x",grid=3); ...
> figure(5); plot2d("x^3-x",grid=4); ...
> figure(6); plot2d("x^3-x",grid=5); ...
> figure(7); plot2d("x^3-x",grid=6); ...
> figure(8); plot2d("x^3-x",grid=7); ...
> figure(9); plot2d("x^3-x",grid=8); ...
> figure(10); plot2d("x^3-x",grid=9); ...
> figure(11); plot2d("x^3-x",grid=10); ...
> figure(0):
```

![Seret dengan tetikus atau tekan tombol!](../EMT/Images/TugasAplikom4Godalvo25030630094-101.png)

Catatan hasil: dragtest merekam goresan tetikus; setelah diakhiri, sebelas variasi grid dibandingkan dalam panel.

--- Percobaan S072: Grid buatan.

```text
>aspect(1.5);
>plot2d("x^3-x",grid=0);
>frame; xgrid([-1,0,1]); ygrid(0):
```

![Penataan sumbu, kisi dan bidang grafik](../EMT/Images/TugasAplikom4Godalvo25030630094-102.png)

Catatan hasil: frame, xgrid dan ygrid membentuk garis bantu secara manual.

--- Percobaan S073: Judul dan label LaTeX.

```text
>plot2d("exp(x)",-1,1);
>textcolor(black);
>title(latex("y=e^x"));
>xlabel(latex("x"));
>ylabel(latex("y"),>vertical);
>label(latex("(0,1)"),0,1,color=blue):
```

![Penataan sumbu, kisi dan bidang grafik](../EMT/Images/TugasAplikom4Godalvo25030630094-103.png)

Catatan hasil: Ekspresi e^x dilabeli dengan grafik dan anotasi titik (0,1).

--- Percobaan S074: Sumbu koordinat manual.

```text
>plot2d("x^3-x",<grid,<frame);
>xaxis(0,xx=-2:1,style="->"); yaxis(0,yy=-5:5,style="->"):
```

![Penataan sumbu, kisi dan bidang grafik](../EMT/Images/TugasAplikom4Godalvo25030630094-104.png)

Catatan hasil: xaxis dan yaxis dapat mengganti grid otomatis, termasuk bentuk ujung panah.

--- Percobaan S075: Minimum lokal kubik.

```text
>function f(x) &= x^3-x
```

```text
 3
x  - x
```

```text
>plot2d(f,-1,1,>square);
>x0=fmin(f,0,1);
>label("Min. lokal",x0,f(x0),pos="lc"):
```

![Penataan sumbu, kisi dan bidang grafik](../EMT/Images/TugasAplikom4Godalvo25030630094-105.png)

Catatan hasil: fmin mencari titik minimum di interval (0,1); label ditambatkan ke titik hasil komputasi.

--- Percobaan S076: Legenda turunan.

```text
>plot2d(&f(x),-1,1,-2,2);
>plot2d(&diff(f(x),x),>add,style="--",color=red);
>labelbox(["f","f'"],["-","--"],[black,red]):
```

![Penataan sumbu, kisi dan bidang grafik](../EMT/Images/TugasAplikom4Godalvo25030630094-106.png)

Catatan hasil: Kurva f dan turunan f' digambar dalam satu koordinat dan diberi legenda.

--- Percobaan S077: Eksponensial dan garis pendekat.

```text
>plot2d(["exp(x)","1+x"],color=[black,blue],style=["-","-.-"]):
```

![Penataan sumbu, kisi dan bidang grafik](../EMT/Images/TugasAplikom4Godalvo25030630094-107.png)

Catatan hasil: Untuk x sekitar nol, e^x mendekati 1+x; perbedaannya membesar menjauhi nol.

--- Percobaan S078: Warna sumbu khusus.

```text
>gridstyle("->",color=gray,textcolor=gray,framecolor=gray);  ...
> plot2d("x^3-x",grid=1);   ...
> settitle("y=x^3-x",color=black); ...
> label("x",2,0,pos="bc",color=gray);  ...
> label("y",0,6,pos="cl",color=gray); ...
> reset():
```

![Penataan sumbu, kisi dan bidang grafik](../EMT/Images/TugasAplikom4Godalvo25030630094-108.png)

Catatan hasil: gridstyle mengubah tampilan sumbu, judul dan label secara serentak.

--- Percobaan S079: Kontrol penuh penempatan sumbu.

```text
>fullwindow; ...
> gridstyle(color=darkgray,textcolor=darkgray); ...
> plot2d(["2^x","1","2^(-x)"],a=-2,b=2,c=0,d=4,<grid,color=4:6,<frame); ...
> xaxis(0,-2:1,style="->"); xaxis(0,2,"x",<axis); ...
> yaxis(0,4,"y",style="->"); ...
> yaxis(-2,1:4,>left); ...
> yaxis(2,2^(-2:2),style=".",<left); ...
> labelbox(["2^x","1","2^-x"],colors=4:6,x=0.8,y=0.2); ...
> reset:
```

![Penataan sumbu, kisi dan bidang grafik](../EMT/Images/TugasAplikom4Godalvo25030630094-109.png)

Catatan hasil: fullwindow menyediakan bidang penuh untuk sumbu dan legenda yang diatur manual.

--- Percobaan S080: Tanda sumbu menggunakan simbol pi.

```text
>aspect(1.5);
>plot2d(["sin(x)","cos(x)"],0,2pi,color=[red,green],<grid,<frame); ...
> xaxis(-1.1,(0:2)*pi,xt=["0",u"&pi;",u"2&pi;"],style="-",>ticks,>zero);  ...
> xgrid((0:0.5:2)*pi,<ticks); ...
> yaxis(-0.1*pi,-1:0.2:1,style="-",>zero,>grid); ...
> labelbox(["sin","cos"],colors=[red,green],x=0.5,y=0.2,>left); ...
> xlabel(u"&phi;"); ylabel(u"f(&phi;)"):
```

![Penataan sumbu, kisi dan bidang grafik](../EMT/Images/TugasAplikom4Godalvo25030630094-110.png)

Catatan hasil: Sumbu-x ditandai 0, pi dan 2pi; legenda membedakan sin dan cos.

### Grafik pasangan data

--- Percobaan S081: Grafik dari pasangan data.

```text
>x=-10:0.1:10; y=exp(-x^2)*x; plot2d(x,y):
```

![Grafik pasangan data](../EMT/Images/TugasAplikom4Godalvo25030630094-111.png)

Catatan hasil: Dua vektor nilai x dan y dihitung lalu digambar sebagai satu lintasan kontinu.

--- Percobaan S082: Titik observasi.

```text
>xdata=[1,1.5,2.5,3,4]; ydata=[3,3.1,2.8,2.9,2.7];
>plot2d(xdata,ydata,a=0.5,b=4.5,c=2.5,d=3.5,style=".");
>plot2d(xdata,ydata,>points,>add,style="o"):
```

![Grafik pasangan data](../EMT/Images/TugasAplikom4Godalvo25030630094-112.png)

Catatan hasil: Data diskret dihubungkan garis, dan setiap pengamatan diberi penanda titik.

--- Percobaan S083: Garis regresi data.

```text
>p=polyfit(xdata,ydata,1);
>plot2d("polyval(p,x)",>add,color=red):
```

![Grafik pasangan data](../EMT/Images/TugasAplikom4Godalvo25030630094-113.png)

Catatan hasil: polyfit mencari garis regresi linier kuadrat terkecil dan menambahkannya ke sebaran data.

### Isian daerah, poligon dan pertidaksamaan

--- Percobaan S084: Kurva spiral dan bidang terarsir.

```text
>t=linspace(0,2pi,1000);
>x=sin(t)*exp(t/pi); y=cos(t)*exp(t/pi);
>figure(1,2); aspect(16/9)
>figure(1); plot2d(x,y,r=10);
>figure(2); plot2d(x,y,r=10,>filled,style="/",fillcolor=red);
>figure(0):
```

![Isian daerah, poligon dan pertidaksamaan](../EMT/Images/TugasAplikom4Godalvo25030630094-114.png)

Catatan hasil: Kurva parametrik spiral dibandingkan dengan hasil pengisian daerah interiornya.

--- Percobaan S085: Elips terarsir.

```text
>x=linspace(0,2pi,1000); plot2d(sin(x),cos(x)*0.5,r=1,>filled,style="/"):
```

![Isian daerah, poligon dan pertidaksamaan](../EMT/Images/TugasAplikom4Godalvo25030630094-115.png)

Catatan hasil: Parametrisasi sin(t), 0,5cos(t) menghasilkan elips bersumbu semi panjang 1 dan 0,5.

--- Percobaan S086: Poligon dari nilai sudut.

$$
P_k=(\cos(k\pi/3),\sin(k\pi/3)),\quad k=0,\ldots,5
$$

```text
>t=linspace(0,2pi,7); ...
>plot2d(cos(t),sin(t),>filled,style="/",fillcolor=red,r=1.2):
```

![Isian daerah, poligon dan pertidaksamaan](../EMT/Images/TugasAplikom4Godalvo25030630094-116.png)

Catatan hasil: Enam sampel termasuk titik penutup membentuk segi lima beraturan; contoh ini diperbaiki menjadi tujuh sampel untuk segi enam.

--- Percobaan S087: Tekstur arsiran poligon.

```text
>t=linspace(0,2pi,7); plot2d(cos(t),sin(t),>filled,style="#"):
```

![Isian daerah, poligon dan pertidaksamaan](../EMT/Images/TugasAplikom4Godalvo25030630094-117.png)

Catatan hasil: Pengaturan style="#" memberi pola isian berbeda untuk segi banyak tertutup.

--- Percobaan S088: Tujuh titik sudut poligon.

$$
P_k=(\cos(2k\pi/7),\sin(2k\pi/7)),\quad k=0,\ldots,6
$$

```text
>t=linspace(0,2pi,8);  ...
> plot2d(cos(t),sin(t),r=1,>filled,style="/",fillcolor=red):
```

![Isian daerah, poligon dan pertidaksamaan](../EMT/Images/TugasAplikom4Godalvo25030630094-118.png)

Catatan hasil: Delapan nilai t termasuk penutup menghasilkan segi tujuh, karena satu nilai mengulangi titik awal.

--- Percobaan S089: Daerah irisan pertidaksamaan.

```text
>A=[2,1;1,2;-1,0;0,-1];
>function f(x,y) := max([x,y].A');
>plot2d("f",r=4,level=[0;3],color=green,n=111):
```

![Isian daerah, poligon dan pertidaksamaan](../EMT/Images/TugasAplikom4Godalvo25030630094-119.png)

Catatan hasil: Syarat linear pada matriks A menghasilkan suatu himpunan cembung berupa poligon.

--- Percobaan S090: Kurva Lissajous terarsir.

```text
>t=linspace(0,2pi,1000); x=cos(3*t); y=sin(4*t);
>plot2d(x,y,<grid,<frame,>filled):
```

![Isian daerah, poligon dan pertidaksamaan](../EMT/Images/TugasAplikom4Godalvo25030630094-120.png)

Catatan hasil: Parametrisasi cos(3t),sin(4t) dapat mengisi kawasan kompleks yang saling bersilangan.

--- Percobaan S091: Selang ketidakpastian data.

```text
>t=0:0.1:1; ...
> plot2d(t,interval(t-random(size(t)),t+random(size(t))),style="|");  ...
> plot2d(t,t,add=true):
```

![Isian daerah, poligon dan pertidaksamaan](../EMT/Images/TugasAplikom4Godalvo25030630094-121.png)

Catatan hasil: interval(lower,upper) menghasilkan pita dari batas bawah dan atas pada sumbu y.

--- Percobaan S092: Interval nilai fungsi.

```text
>t=-1:0.01:1; x=~t-0.01,t+0.01~; y=x^3-x;
>plot2d(t,y):
```

![Isian daerah, poligon dan pertidaksamaan](../EMT/Images/TugasAplikom4Godalvo25030630094-122.png)

Catatan hasil: Batas kecil pada x menghasilkan interval nilai y=x^3-x, menunjukkan propagasi ketidakpastian.

--- Percobaan S093: Rentang tingkat implisit.

```text
>expr := "2*x^2+x*y+3*y^4+y";
>plot2d(expr,level=[0;1],style="-",color=blue):
```

![Isian daerah, poligon dan pertidaksamaan](../EMT/Images/TugasAplikom4Godalvo25030630094-123.png)

Catatan hasil: level=\[0;1\] memilih titik dengan 0\<=F(x,y)\<=1 untuk fungsi dua variabel.

--- Percobaan S094: Kawasan implisit berarsir.

```text
>plot2d("(x^2+y^2)^2-x^2+y^2",r=1.2,level=[-1;0],style="/"):
```

![Isian daerah, poligon dan pertidaksamaan](../EMT/Images/TugasAplikom4Godalvo25030630094-124.png)

Catatan hasil: Pita nilai tingkat F(x,y) antara -1 dan 0 diarsir untuk persamaan nonlinier.

--- Percobaan S095: Kurva parametrik tertutup terarsir.

```text
>plot2d("cos(x)","sin(x)^3",xmin=0,xmax=2pi,>filled,style="/"):
```

![Isian daerah, poligon dan pertidaksamaan](../EMT/Images/TugasAplikom4Godalvo25030630094-125.png)

Catatan hasil: Pasangan cos(t),sin(t)^3 menggambar lintasan tertutup yang memiliki sisi atas dan bawah pipih.

### Grafik parametrik

--- Percobaan S096: Spiral Archimedes parametrik.

$$
\gamma(t)=(t\cos(2\pi t),t\sin(2\pi t)),\quad t\in[0,1]
$$

```text
>t=linspace(0,1,1000); ...
>plot2d(t*cos(2*pi*t),t*sin(2*pi*t),r=1):
```

![Grafik parametrik](../EMT/Images/TugasAplikom4Godalvo25030630094-126.png)

Catatan hasil: Jari-jari t bertambah linier selama satu putaran penuh.

--- Percobaan S097: Spiral melalui rumus string.

```text
>plot2d("x*cos(2*pi*x)","x*sin(2*pi*x)",xmin=0,xmax=1,r=1):
```

![Grafik parametrik](../EMT/Images/TugasAplikom4Godalvo25030630094-127.png)

Catatan hasil: Dua ekspresi dalam satu plot2d menghasilkan gambar sama seperti vektor numerik.

--- Percobaan S098: Spiral masuk ke pusat.

```text
>t=linspace(0,1,1000); r=exp(-t); x=r*cos(2pi*t); y=r*sin(2pi*t);
>plot2d(x,y,r=1):
```

![Grafik parametrik](../EMT/Images/TugasAplikom4Godalvo25030630094-128.png)

Catatan hasil: Jari-jari exp(-t) mengecil secara eksponensial saat parameter meningkat.

--- Percobaan S099: Kurva polar berbentuk kelopak.

$$
r(t)=1+\frac12\sin(3t)
$$

```text
>t=linspace(0,2pi,1000); r=1+sin(3*t)/2; x=r*cos(t); y=r*sin(t); ...
>plot2d(x,y,>filled,fillcolor=red,style="/",r=1.5):
```

![Grafik parametrik](../EMT/Images/TugasAplikom4Godalvo25030630094-129.png)

Catatan hasil: r(t)=1+0,5sin(3t) memodulasi jari-jari sehingga batas wilayah bergelombang.

### Grafik bilangan kompleks

--- Percobaan S100: Grid kompleks pada cakram satuan.

```text
>aspect(); r=linspace(0,1,50); a=linspace(0,2pi,80)'; z=r*exp(I*a);...
>plot2d(z,a=-1.25,b=1.25,c=-1.25,d=1.25,cgrid=10):
```

![Grafik bilangan kompleks](../EMT/Images/TugasAplikom4Godalvo25030630094-130.png)

Catatan hasil: Nilai z=r exp(it) menghasilkan kisi lingkaran dan radial pada bidang kompleks.

--- Percobaan S101: Citra transformasi eksponensial.

```text
>aspect(1.25); r=linspace(0,1,50); a=linspace(0,2pi,200)'; z=r*exp(I*a);
>plot2d(exp(z),cgrid=[40,10]):
```

![Grafik bilangan kompleks](../EMT/Images/TugasAplikom4Godalvo25030630094-131.png)

Catatan hasil: Fungsi exp(z) memetakan kisi kompleks menjadi kurva-kurva melengkung.

--- Percobaan S102: Titik sampel citra kompleks.

```text
>r=linspace(0,1,10); a=linspace(0,2pi,40)'; z=r*exp(I*a);
>plot2d(exp(z),>points,>add):
```

![Grafik bilangan kompleks](../EMT/Images/TugasAplikom4Godalvo25030630094-132.png)

Catatan hasil: Mode \>points menunjukkan hasil transformasi pada sampel diskret.

--- Percobaan S103: Lintasan kompleks hasil penjumlahan.

$$
z(t)=e^{it}+e^{4it}
$$

```text
>t=linspace(0,2pi,1000); ...
>plot2d(exp(I*t)+exp(4*I*t),r=2):
```

![Grafik bilangan kompleks](../EMT/Images/TugasAplikom4Godalvo25030630094-133.png)

Catatan hasil: z(t)=exp(it)+exp(4it) membentuk lengkungan berulang sebagai jumlah dua gelombang kompleks.

### Tambahan: statistik dan histogram 2D

--- Percobaan S104: Gerak acak satu dimensi.

```text
>plot2d(cumsum(randnormal(1,1000))):
```

![Tambahan: statistik dan histogram 2D](../EMT/Images/TugasAplikom4Godalvo25030630094-134.png)

Catatan hasil: Jumlah kumulatif sampel acak normal menghasilkan lintasan naik-turun tak teratur.

--- Percobaan S105: Gerak acak dua dimensi.

```text
>X=cumsum(randnormal(2,1000)); plot2d(X[1],X[2]):
```

![Tambahan: statistik dan histogram 2D](../EMT/Images/TugasAplikom4Godalvo25030630094-135.png)

Catatan hasil: Dua vektor akumulasi menentukan jejak acak pada bidang koordinat.

--- Percobaan S106: Diagram kolom kumulatif.

```text
>columnsplot(cumsum(random(10)),style="/",color=blue):
```

![Tambahan: statistik dan histogram 2D](../EMT/Images/TugasAplikom4Godalvo25030630094-136.png)

Catatan hasil: Nilai acak positif dikumpulkan kumulatif untuk membentuk grafik batang.

--- Percobaan S107: Diagram kolom bulanan.

```text
>months=["Jan","Feb","Mar","Apr","May","Jun", ...
>  "Jul","Aug","Sep","Oct","Nov","Dec"];
>values=[10,12,12,18,22,28,30,26,22,18,12,8];
>columnsplot(values,lab=months,color=red,style="-");
>title("Temperatur"):
```

![Tambahan: statistik dan histogram 2D](../EMT/Images/TugasAplikom4Godalvo25030630094-137.png)

Catatan hasil: Vektor angka tiap bulan membentuk grafik kolom dengan label kategori.

--- Percobaan S108: Diagram batang binomial.

```text
>k=0:10;
>plot2d(k,bin(10,k),>bar):
```

![Tambahan: statistik dan histogram 2D](../EMT/Images/TugasAplikom4Godalvo25030630094-138.png)

Catatan hasil: Nilai kombinasi binomial C(10,k) diwakili sebagai tinggi batang.

--- Percobaan S109: Garis dan titik binomial.

```text
>plot2d(k,bin(10,k)); plot2d(k,bin(10,k),>points,>add):
```

![Tambahan: statistik dan histogram 2D](../EMT/Images/TugasAplikom4Godalvo25030630094-139.png)

Catatan hasil: Grafik garis memperlihatkan tren, sedangkan titik menunjukkan nilai diskret sebenarnya.

--- Percobaan S110: Sebaran titik normal 2D.

```text
>plot2d(normal(1000),normal(1000),>points,grid=6,style=".."):
```

![Tambahan: statistik dan histogram 2D](../EMT/Images/TugasAplikom4Godalvo25030630094-140.png)

Catatan hasil: Dua vektor acak normal membentuk kumpulan titik di sekitar asal.

--- Percobaan S111: Distribusi nilai normal.

```text
>plot2d(normal(1,1000),>distribution,style="O"):
```

![Tambahan: statistik dan histogram 2D](../EMT/Images/TugasAplikom4Godalvo25030630094-141.png)

Catatan hasil: Histogram perkiraan frekuensi memperlihatkan pola mendekati lonceng.

--- Percobaan S112: Kurva densitas normal.

```text
>plot2d("qnormal",0,5;2.5,0.5,>filled):
```

![Tambahan: statistik dan histogram 2D](../EMT/Images/TugasAplikom4Godalvo25030630094-142.png)

Catatan hasil: qnormal dengan rata-rata dan simpangan baku mengilustrasikan fungsi kepekatan probabilitas.

--- Percobaan S113: Distribusi eksponensial simulasi.

```text
>w=randexponential(1,1000);
>plot2d(w,>distribution):
```

![Tambahan: statistik dan histogram 2D](../EMT/Images/TugasAplikom4Godalvo25030630094-143.png)

Catatan hasil: Data acak eksponensial dipetakan ke kelas-kelas frekuensi.

--- Percobaan S114: Histogram dari data normal.

```text
>w=normal(1000);
>{x,y}=histo(w,10,v=[-6,-4,-2,-1,0,1,2,4,6]);
>plot2d(x,y,>bar):
```

![Tambahan: statistik dan histogram 2D](../EMT/Images/TugasAplikom4Godalvo25030630094-144.png)

Catatan hasil: histo menghitung kelas dan frekuensi yang kemudian diperlihatkan sebagai batang.

--- Percobaan S115: Grafik statistik jenis batang.

```text
>statplot(1:10,cumsum(random(10)),"b"):
```

![Tambahan: statistik dan histogram 2D](../EMT/Images/TugasAplikom4Godalvo25030630094-145.png)

Catatan hasil: statplot memberi pola penampilan batang dengan argumen gaya singkat.

--- Percobaan S116: Probabilitas binomial.

```text
>n=10; i=0:n; ...
>plot2d(i,bin(n,i)/2^n,a=0,b=10,c=0,d=0.3); ...
>plot2d(i,bin(n,i)/2^n,points=true,style="ow",add=true,color=blue):
```

![Tambahan: statistik dan histogram 2D](../EMT/Images/TugasAplikom4Godalvo25030630094-146.png)

Catatan hasil: C(10,i)/2^10 membentuk distribusi peluang diskret dengan puncak di tengah.

--- Percobaan S117: Pemisahan tepi kelas batang.

```text
>n=10; k=bin(n,0:n); ...
>plot2d(-0.5:n+0.5,k,bar=true,fillcolor=lightgray):
```

![Tambahan: statistik dan histogram 2D](../EMT/Images/TugasAplikom4Godalvo25030630094-147.png)

Catatan hasil: Batas x dimulai dari -0,5 agar batang berpusat pada bilangan bulat 0 sampai 10.

--- Percobaan S118: Histogram normal dengan 50 kelas.

```text
>plot2d(normal(10000),distribution=50):
```

![Tambahan: statistik dan histogram 2D](../EMT/Images/TugasAplikom4Godalvo25030630094-148.png)

Catatan hasil: Jumlah kelas besar memperlihatkan struktur sebaran lebih rinci tetapi dapat tampak bergerigi.

--- Percobaan S119: Batas kelas manual.

```text
>k=0:10; m=bin(10,k); x=(0:11)-0.5; plot2d(x,m,>bar):
```

![Tambahan: statistik dan histogram 2D](../EMT/Images/TugasAplikom4Godalvo25030630094-149.png)

Catatan hasil: Batang binomial dipetakan ke interval yang berpusat pada nilai i.

--- Percobaan S120: Diagram kolom kombinasi.

```text
>columnsplot(m,k):
```

![Tambahan: statistik dan histogram 2D](../EMT/Images/TugasAplikom4Godalvo25030630094-150.png)

Catatan hasil: columnsplot menampilkan kombinasi C(10,k) sebagai tinggi kolom untuk setiap k.

--- Percobaan S121: Histogram uniform acak.

```text
>plot2d(random(600)*6,histogram=6):
```

![Tambahan: statistik dan histogram 2D](../EMT/Images/TugasAplikom4Godalvo25030630094-151.png)

Catatan hasil: Sampel uniform dari 0 sampai 6 membentuk enam kelas yang idealnya relatif seimbang.

--- Percobaan S122: Gaya arsiran distribusi normal.

```text
>plot2d(normal(1,1000),distribution=10,style="\/"):
```

![Tambahan: statistik dan histogram 2D](../EMT/Images/TugasAplikom4Godalvo25030630094-152.png)

Catatan hasil: Opsi distribusi dan style menggambar histogram relatif dengan pola isian.

--- Percobaan S123: Distribusi bilangan bulat.

```text
>plot2d(intrandom(1,1000,10),distribution=10,even=true):
```

![Tambahan: statistik dan histogram 2D](../EMT/Images/TugasAplikom4Godalvo25030630094-153.png)

Catatan hasil: even=true membuat pembagian kelas mengikuti nilai bilangan bulat.

--- Percobaan S124: Frekuensi dadu.

```text
>columnsplot(getmultiplicities(1:6,intrandom(1,6000,6))):
```

![Tambahan: statistik dan histogram 2D](../EMT/Images/TugasAplikom4Godalvo25030630094-154.png)

Catatan hasil: getmultiplicities merangkum hasil 6000 simulasi pelemparan dadu berangka 1 hingga 6.

--- Percobaan S125: Histogram dan kurva normal.

```text
>plot2d(normal(1,1000),>distribution); ...
>  plot2d("qnormal(x)",color=red,thickness=2,>add):
```

![Tambahan: statistik dan histogram 2D](../EMT/Images/TugasAplikom4Godalvo25030630094-155.png)

Catatan hasil: Kepadatan empiris ditumpangkan dengan kurva densitas normal untuk perbandingan.

--- Percobaan S126: Diagram kotak.

```text
>M=normal(5,1000); boxplot(quartiles(M)):
```

![Tambahan: statistik dan histogram 2D](../EMT/Images/TugasAplikom4Godalvo25030630094-156.png)

Catatan hasil: boxplot memvisualkan kuartil, median, dan kemungkinan pencilan menurut aturan 1,5 kali IQR.

### Grafik implisit dan kontur tingkat

--- Percobaan S127: Kontur persamaan implisit.

$$
F(x,y)=x^2+y^2-xy-x=0
$$

```text
>aspect(1.5);
>plot2d("x^2+y^2-x*y-x",r=1.5,level=0,contourcolor=red):
```

![Grafik implisit dan kontur tingkat](../EMT/Images/TugasAplikom4Godalvo25030630094-157.png)

Catatan hasil: level=0 melukiskan himpunan solusi x^2+y^2-xy-x=0.

--- Percobaan S128: Kontur fungsi nonlinier.

```text
>expr := "2*x^2+x*y+3*y^4+y";
>plot2d(expr,level=0):
```

![Grafik implisit dan kontur tingkat](../EMT/Images/TugasAplikom4Godalvo25030630094-158.png)

Catatan hasil: Persamaan F(x,y)=0 memiliki lintasan yang tidak harus lolos uji garis vertikal.

--- Percobaan S129: Kontur bertingkat dengan warna.

```text
>plot2d(expr,level=0:0.5:20,>hue,contourcolor=white,n=200):
```

![Grafik implisit dan kontur tingkat](../EMT/Images/TugasAplikom4Godalvo25030630094-159.png)

Catatan hasil: Tingkat 0 sampai 20 disusun berjarak 0,5 dan ditambah gradasi warna.

--- Percobaan S130: Skema spektral kontur.

```text
>plot2d(expr,level=0:0.5:20,>hue,>spectral,n=200,grid=4):
```

![Grafik implisit dan kontur tingkat](../EMT/Images/TugasAplikom4Godalvo25030630094-160.png)

Catatan hasil: Warna spektral mempertegas variasi nilai fungsi di bidang.

--- Percobaan S131: Kontur matriks nilai.

```text
>x=-2:0.05:1; y=x'; z=expr(x,y);
>plot2d(z,level=0,a=-1,b=2,c=-2,d=1,>hue):
```

![Grafik implisit dan kontur tingkat](../EMT/Images/TugasAplikom4Godalvo25030630094-161.png)

Catatan hasil: Nilai F pada grid diskret dihitung lebih dahulu, kemudian garis level dicari secara numerik.

--- Percobaan S132: Kontur otomatis.

```text
>plot2d("x^3-y^2",>contour,>hue,>spectral):
```

![Grafik implisit dan kontur tingkat](../EMT/Images/TugasAplikom4Godalvo25030630094-162.png)

Catatan hasil: Opsi \>contour memilih beberapa garis level dan pewarnaan disesuaikan nilai fungsi.

--- Percobaan S133: Penegasan kontur nol.

```text
>plot2d("x^3-y^2",level=0,contourwidth=3,>add,contourcolor=red):
```

![Grafik implisit dan kontur tingkat](../EMT/Images/TugasAplikom4Godalvo25030630094-163.png)

Catatan hasil: Garis F=0 diberi warna merah tebal di atas tampilan kontur otomatis.

--- Percobaan S134: Kontur data bergangguan.

```text
>z=z+normal(size(z))*0.2;
>plot2d(z,level=0.5,a=-1,b=2,c=-2,d=1):
```

![Grafik implisit dan kontur tingkat](../EMT/Images/TugasAplikom4Godalvo25030630094-164.png)

Catatan hasil: Noise menambah ketakteraturan pada garis tingkat yang berasal dari data diskret.

--- Percobaan S135: Rentang kontur sempit.

```text
>plot2d(expr,level=[0:0.2:5;0.05:0.2:5.05],color=lightgray):
```

![Grafik implisit dan kontur tingkat](../EMT/Images/TugasAplikom4Godalvo25030630094-165.png)

Catatan hasil: Dua baris nilai batas menghasilkan pita-pita tingkat selebar 0,05.

--- Percobaan S136: Kontur F sama dengan satu.

```text
>plot2d("x^2+y^3+x*y",level=1,r=4,n=100):
```

![Grafik implisit dan kontur tingkat](../EMT/Images/TugasAplikom4Godalvo25030630094-166.png)

Catatan hasil: Garis level=1 dari x^2+y^3+xy menggambar himpunan solusi implisit.

--- Percobaan S137: Kontur bentuk kuadrat.

```text
>plot2d("x^2+2*y^2-x*y",level=0:0.1:10,n=100,contourcolor=white,>hue):
```

![Grafik implisit dan kontur tingkat](../EMT/Images/TugasAplikom4Godalvo25030630094-167.png)

Catatan hasil: Persamaan x^2+2y^2-xy bernilai konstan menghasilkan elips setelah perubahan koordinat.

--- Percobaan S138: Pita tingkat terpilih.

```text
>plot2d(expr,level=[0;1],style="-",color=blue):
```

![Grafik implisit dan kontur tingkat](../EMT/Images/TugasAplikom4Godalvo25030630094-168.png)

Catatan hasil: Fungsi implisit diarsir pada batas nilai nol sampai satu.

--- Percobaan S139: Daerah x^4+y^4 kurang sama dengan satu.

$$
x^4+y^4\leq1
$$

```text
>plot2d("x^4+y^4",r=1.5,level=[0;1],color=blue,style="/"):
```

![Grafik implisit dan kontur tingkat](../EMT/Images/TugasAplikom4Godalvo25030630094-169.png)

Catatan hasil: Kawasan dibatasi kurva superelips x^4+y^4=1.

--- Percobaan S140: Tiga rentang nilai F.

```text
>plot2d("x^2+y^3+x*y",level=[0,2,4;1,3,5],style="/",r=2,n=100):
```

![Grafik implisit dan kontur tingkat](../EMT/Images/TugasAplikom4Godalvo25030630094-170.png)

Catatan hasil: Baris pertama dan kedua mendefinisikan masing-masing batas bawah dan atas dari tiga pita.

--- Percobaan S141: Pita kontur dengan lebar dl.

```text
>plot2d("x^2+y^3+x*y",level=-10:20,r=2,style="-",dl=0.1,n=100):
```

![Grafik implisit dan kontur tingkat](../EMT/Images/TugasAplikom4Godalvo25030630094-171.png)

Catatan hasil: Parameter dl mengubah daftar tingkat menjadi selang-selang tipis.

--- Percobaan S142: Pewarnaan sinus kali kosinus.

```text
>plot2d("sin(x)*cos(y)",r=pi,>hue,>levels,n=100):
```

![Grafik implisit dan kontur tingkat](../EMT/Images/TugasAplikom4Godalvo25030630094-172.png)

Catatan hasil: Fungsi dua variabel menunjukkan variasi periodik pada arah x dan y.

--- Percobaan S143: Daerah hati implisit.

```text
>plot2d("(x^2+y^2-1)^3-x^2*y^3",r=1.3, ...
>  style="#",color=red,<outline, ...
>  level=[-2;0],n=100):
```

![Grafik implisit dan kontur tingkat](../EMT/Images/TugasAplikom4Godalvo25030630094-173.png)

Catatan hasil: Persamaan implisit nonlinear melukiskan bentuk hati berarsir pada bidang.

--- Percobaan S144: Kontur persamaan bernilai enam.

$$
x^3-xy+x^2y^2=6
$$

```text
>plot2d("x^3-x*y+x^2*y^2",r=6,level=6,n=100):
```

![Grafik implisit dan kontur tingkat](../EMT/Images/TugasAplikom4Godalvo25030630094-174.png)

Catatan hasil: Persamaan x^3-xy+x^2y^2=6 harus menggunakan level=6; nilai tingkat sumber 1 diperbaiki.

### Tambahan: fungsi grafik khusus

--- Percobaan S145: Grafik radar khusus.

```text
>function starplot1 (v, style="/", color=green, lab=none) ...
   if !holding() then clg; endif;
   w=window(); window(0,0,1024,1024);
   h=holding(1);
   r=max(abs(v))*1.2;
   setplot(-r,r,-r,r);
   n=cols(v); t=linspace(0,2pi,n);
   v=v|v[1]; c=v*cos(t); s=v*sin(t);
   cl=barcolor(color); st=barstyle(style);
   loop 1 to n
     polygon([0,c[#],c[#+1]],[0,s[#],s[#+1]],1);
     if lab!=none then
       rlab=v[#]+r*0.1;
       {col,row}=toscreen(cos(t[#])*rlab,sin(t[#])*rlab);
       ctext(""+lab[#],col,row-textheight()/2);
     endif;
   end;
   barcolor(cl); barstyle(st);
   holding(h);
   window(w);
 endfunction
>reset; starplot1(normal(1,10)+5,color=red,lab=1:10):
```

![Tambahan: fungsi grafik khusus](../EMT/Images/TugasAplikom4Godalvo25030630094-175.png)

Catatan hasil: Fungsi starplot1 menggambar segitiga radial yang berpusat pada asal berdasarkan nilai data.

--- Percobaan S146: Diagram impuls logaritmik buatan.

```text
>function logimpulseplot1 (x,y) ...
   {x0,y0}=makeimpulse(x,log(y)/log(10));
   plot2d(x0,y0,>bar,grid=0);
   h=holding(1);
   frame();
   xgrid(ticks(x));
   p=plot();
   for i=-10 to 10;
     if i<=p[4] and i>=p[3] then
        ygrid(i,yt="10^"+i);
     endif;
   end;
   holding(h);
 endfunction
>aspect(1.5); x=1:10; y=-log(random(size(x)))*200; ...
>logimpulseplot1(x,y):
```

![Tambahan: fungsi grafik khusus](../EMT/Images/TugasAplikom4Godalvo25030630094-176.png)

Catatan hasil: Fungsi logimpulseplot1 mengubah nilai y menjadi log10(y) lalu menggambar impuls vertikal.

### Tambahan: animasi dan grafik logaritmik

--- Percobaan S147: Animasi lintasan dan plot logaritma.

```text
>function animliss (n,m) ...
 t=linspace(0,2pi,500);
 f=0;
 c=framecolor(0);
 l=linewidth(2);
 setplot(-1,1,-1,1);
 repeat
   clg;
   plot(sin(n*t),cos(m*t+f));
   wait(0);
   if testkey() then break; endif;
   f=f+0.02;
 end;
 framecolor(c);
 linewidth(l);
 endfunction
>animliss(2,3);
>plot2d("exp(x^3-x)*x^2",1,5,logplot=1):
```

![Tambahan: animasi dan grafik logaritmik](../EMT/Images/TugasAplikom4Godalvo25030630094-177.png)

Catatan hasil: animliss memperbarui kurva Lissajous sampai tombol ditekan; contoh berikutnya memakai skala y log.

--- Percobaan S148: Sumbu y logaritmik fungsi eksponensial.

```text
>plot2d("exp(x+sin(x))",0,100,logplot=1):
```

![Tambahan: animasi dan grafik logaritmik](../EMT/Images/TugasAplikom4Godalvo25030630094-178.png)

Catatan hasil: Nilai exp(x+sin x) meningkat sangat cepat; skala log menampilkan variasi dengan lebih terbaca.

--- Percobaan S149: Sumbu x dan y logaritmik.

```text
>plot2d("exp(x+sin(x))",10,100,logplot=2):
```

![Tambahan: animasi dan grafik logaritmik](../EMT/Images/TugasAplikom4Godalvo25030630094-179.png)

Catatan hasil: logplot=2 mengubah kedua sumbu, dengan domain x harus positif.

--- Percobaan S150: Gamma pada skala logaritmik.

```text
>plot2d("gamma(x)",1,10,logplot=1):
```

![Tambahan: animasi dan grafik logaritmik](../EMT/Images/TugasAplikom4Godalvo25030630094-180.png)

Catatan hasil: Skala log y meringkas rentang nilai gamma yang sangat besar.

--- Percobaan S151: Skala logaritmik x.

```text
>plot2d("log(x*(2+sin(x/100)))",10,1000,logplot=3):
```

![Tambahan: animasi dan grafik logaritmik](../EMT/Images/TugasAplikom4Godalvo25030630094-181.png)

Catatan hasil: logplot=3 mengubah sumbu mendatar untuk menyajikan rentang dari 10 sampai 1000.

--- Percobaan S152: Data vektor pada skala log-log.

```text
>x=10^(1:20); y=x^2-x;
>plot2d(x,y,logplot=2):
```

![Tambahan: animasi dan grafik logaritmik](../EMT/Images/TugasAplikom4Godalvo25030630094-182.png)

Catatan hasil: Pasangan x dan y dari operasi pangkat dipetakan pada kedua sumbu log.

## Bagian c - latihan tambahan dari buku teks terbuka

Soal berikut diadaptasi dari sumber OpenStax yang dituliskan di bawah. Kode penyelesaian dan interpretasi disusun sendiri untuk Euler Math Toolbox.

### Latihan C.1 - Transformasi grafik kosinus

Sumber: OpenStax Precalculus 2e, Bab 6, Review Exercises, nomor 1.

Soal: Gambarkan fungsi dan tentukan amplitudo, periode, garis tengah, dan jangkauan.

$$
f(x)=-3\cos x+3.
$$

Penyelesaian EMT:

```text
>plot2d("-3*cos(x)+3",-2pi,2pi,-0.5,6.5, ...
>  title="Gelombang kosinus terbalik",xl="x",yl="f(x)",color=blue):
```

![Gelombang kosinus terbalik](../EMT/Images/TugasAplikom4Godalvo25030630094-183.png)

Interpretasi: amplitudo 3, periode 2pi, garis tengah y=3, dan jangkauan \[0,6\]. Di x=0 diperoleh minimum 0, sedangkan di x=pi diperoleh maksimum 6.

### Latihan C.2 - Persamaan parametrik elips

Sumber: OpenStax Precalculus 2e, Bab 8, subbab 8.7, Try It nomor 2.

Soal: Gambarkan lintasan parametrik di bawah ini.

$$
x(t)=5\cos t,\qquad y(t)=3\sin t,\qquad 0\leq t\leq 2\pi.
$$

Penyelesaian EMT:

```text
>tC2=linspace(0,2pi,600);
>plot2d(5*cos(tC2),3*sin(tC2),a=-6,b=6,c=-4,d=4, ...
>  title="Elips parametrik 5 dan 3"):
```

![Elips parametrik 5 dan 3](../EMT/Images/TugasAplikom4Godalvo25030630094-184.png)

Interpretasi: menghilangkan parameter memberi x^2/25+y^2/9=1; sumbu semipanjang 5, semipendek 3, dan luas elips 15pi.

### Latihan C.3 - Luas di antara dua kurva

Sumber: OpenStax Calculus Volume 1, subbab 6.1, Example 6.1.

Soal: Arsirlah daerah dan tentukan luas untuk 1\<=x\<=4 di antara fungsi atas f(x)=x+4 dan fungsi bawah g(x)=3-x/2.

$$
A=\int_1^4\left((x+4)-\left(3-\frac{x}{2}\right)\right)dx=\frac{57}{4}.
$$

Penyelesaian EMT dengan batas poligonal tertutup:

```text
>tC3=linspace(1,4,301); rC3=5-tC3;
>xC3=tC3|rC3; yC3=(tC3+4)|(3-rC3/2);
>plot2d(xC3,yC3,>filled,style="#",fillcolor=lightblue, ...
>  a=0.5,b=4.5,c=0,d=9,title="Luas daerah antara dua garis"):
```

![Luas daerah antara dua garis](../EMT/Images/TugasAplikom4Godalvo25030630094-185.png)

Interpretasi: batas atas selalu lebih besar daripada batas bawah. Luas analitis A=57/4=14,25 satuan luas, sesuai daerah yang diarsir.

## Bagian d - petunjuk plot2d dan parameter utama

Sintaks umum mengikuti fungsi plot2d yang dipakai dalam notebook sumber. Bentuk parameter dapat berupa rentang posisi, nama opsi, atau tanda \> untuk memberi nilai true dan \< untuk memberi nilai false, sesuai sintaks EMT.

xv, yv: Rumus, nama fungsi, atau vektor/matriks pasangan nilai x dan y. a, b, c, d: Batas kiri, kanan, bawah, atas bidang gambar. xmin, xmax: Rentang parameter kurva yang ditentukan oleh dua ekspresi. r, cx, cy: Jari-jari bidang sekitar pusat (cx,cy), bawaan pusat (0,0). square: Meminta rentang koordinat x dan y dibuat proporsional. n: Banyaknya interval sampling, khususnya jika sampling adaptif dibatasi. adaptive: Mengatur evaluasi adaptif agar detail kurva cukup terwakili. grid: Pilihan gaya sumbu, angka, bingkai dan garis pembantu. frame, framecolor: Menyalakan bingkai dan memilih warnanya. color, thickness, style: Warna, ketebalan, dan jenis garis/arsiran. points, addpoints, add: Titik terpisah, gabungan garis-titik, dan menambah ke gambar saat ini. fillcolor, filled, outline: Warna interior, pengisian daerah, serta pembatasnya. title, xl, yl: Judul, teks label sumbu x dan label sumbu y. vertical, smaller: Arah label vertikal dan tambahan ruang untuk label. level: Tinggi kontur tunggal/vektor atau selang tingkat 2 kali n. contour, nc: Kontur otomatis dan jumlah garis kontur otomatis. hue, spectral: Warna nilai fungsi dan palet spektral. contourcolor, contourwidth: Warna dan tebal garis kontur. dl: Lebar pita kontur ketika level diberi dalam vektor. user, delta: Interaksi grafik serta langkah perubahan saat pengguna berinteraksi. bar, histogram, distribution: Grafik batang dan distribusi statistika. even, steps: Kelas bilangan bulat dan penampilan grafik tangga. logplot: 1: y-log; 2: x-y-log; 3: x-log. cgrid: Banyak garis kisi transformasi kompleks. margin, ticks, clipping: Jarak tepi, penanda sumbu, dan pemotongan objek di luar area. maps: Evaluasi elemen per elemen; dapat dimatikan demi kecepatan jika memungkinkan. aspect(): Mengubah rasio bentuk grafik, bukan definisi fungsi. figure(): Mengatur susunan dan pilihan panel grafik. label(), labelbox(), textbox(): Mengatur anotasi, legenda, dan kotak keterangan. reset: Mengembalikan pengaturan grafik ke nilai bawaan EMT.

### Batasan, koreksi, dan pemeriksaan

- Fungsi log(x), x^x dan grafik logaritmik memiliki batas domain; pilih x\>0.

- Grafik interaktif menunggu input; jangan menganggap proses terhenti.

- Grafik statistik yang menggunakan random() tidak harus identik setiap kali.

- Penggunaan latex(...) pada gambar memerlukan sistem TeX yang terpasang.

- Pemanggilan &= dan &diff memerlukan sistem simbolik Maxima tersedia.

- Jika area/panel grafik berubah, gunakan figure(0), aspect() atau reset.

- Fungsi plot2d tidak selalu menampilkan diagram selain ketika dieksekusi di EMT.

### Daftar pustaka / sumber materi

1. Notebook dosen: EMT4Plot2D.en dan modul EMT4Plot2D.pdf (materi terlampir).

2. Dokumen tugas: Kegiatan Belajar Visualisasi 2D dengan EMT, Besmart.

3. OpenStax, Precalculus 2e, bab 6: Graphs of the Sine and Cosine Functions.

```text
https://openstax.org/books/precalculus-2e/pages/6-1-graphs-of-the-sine-and-cosine-functions
```

4. OpenStax, Precalculus 2e, subbab 8.7: Parametric Equations: Graphs.

```text
https://openstax.org/books/precalculus-2e/pages/8-7-parametric-equations-graphs
```

5. OpenStax, Calculus Volume 1, subbab 6.1: Areas between Curves.

```text
https://openstax.org/books/calculus-volume-1/pages/6-1-areas-between-curves
```

## Kesimpulan

EMT menyediakan grafik fungsi eksplisit, simbolik, numerik, parametrik, implisit, kompleks, data, dan bangun datar melalui perintah grafis 2D. Pemilihan domain, skala, sampling, anotasi, dan warna yang tepat meningkatkan ketepatan interpretasi matematis tanpa mengubah objek yang diteliti. Evaluasi akhir harus memeriksa kecocokan persamaan, bentuk kurva, titik khusus, dan batas domain, bukan sekadar berhasil memunculkan gambar.

