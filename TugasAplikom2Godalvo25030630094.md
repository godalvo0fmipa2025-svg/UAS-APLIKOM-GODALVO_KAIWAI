# Pengenalan Euler Math Toolbox

**Tugas 2 · Aplikasi Komputer**  
Godalvo Hendrison Kaiwai · NIM 25030630094 · Matematika F, Universitas Negeri Yogyakarta

Menggunakan EMT sebagai kalkulator, mengatur satuan, mengolah matriks dan bilangan kompleks, lalu membandingkan hasil numerik dengan jawaban simbolik dari Maxima.

[Buka PDF](../docs/TugasAplikom2Godalvo25030630094.pdf) · [Notebook EMT](../EMT/TugasAplikom2Godalvo25030630094.en) · [Sumber LaTeX](../LaTeX/TugasAplikom2Godalvo25030630094.tex)

## Pendahuluan dan Pengenalan Cara Kerja EMT

Selamat datang! Ini adalah pengantar pertama ke Euler Math Toolbox (disingkat EMT atau Euler). EMT adalah sistem terintegrasi yang merupakan perpaduan kernel numerik Euler dan program komputer aljabar Maxima.

- Bagian numerik, GUI, dan komunikasi dengan Maxima telah dikembangkan oleh R. Grothmann, seorang profesor matematika di Universitas Eichstätt, Jerman. Banyak algoritma numerik dan pustaka software open source yang digunakan di dalamnya.

- Maxima adalah program open source yang matang dan sangat kaya untuk perhitungan simbolik dan aritmatika tak terbatas. Software ini dikelola oleh sekelompok pengembang di internet.

- Beberapa program lain (LaTeX, Povray, Tiny C Compiler, Python) dapat digunakan di Euler untuk memungkinkan perhitungan yang lebih cepat maupun tampilan atau grafik yang lebih baik.

Yang sedang Anda baca (jika dibaca di EMT) ini adalah berkas notebook di EMT. Notebook aslinya bawaan EMT (dalam bahasa Inggris) dapat dibuka melalui menu File, kemudian pilih "Open Tutorials and Examples", lalu pilih file "00 First Steps.en". Perhatikan, file notebook EMT memiliki ekstensi ".en". Melalui notebook ini Anda akan belajar menggunakan software Euler untuk menyelesaikan berbagai masalah matematika.

```text
>//
```

Panduan ini ditulis dengan Euler dalam bentuk notebook Euler, yang berisi teks (deskriptif), baris-baris perintah, tampilan hasil perintah (numerik, ekspresi matematika, atau gambar/plot), dan gambar yang disisipkan dari file gambar.

Untuk menambah jendela EMT, Anda dapat menekan \[F11\]. EMT akan menampilkan jendela grafik di layar desktop Anda. Tekan \[F11\] lagi untuk kembali ke tata letak favorit Anda. Tata letak disimpan untuk sesi berikutnya.

Anda juga dapat menggunakan \[Ctrl\]+\[G\] untuk menyembunyikan jendela grafik. Selanjutnya Anda dapat beralih antara grafik dan teks dengan tombol \[TAB\].

Seperti yang Anda baca, notebook ini berisi tulisan (teks) berwarna hijau, yang dapat Anda edit dengan mengklik kanan teks atau tekan menu Edit -\> Edit Comment atau tekan \[F5\], dan juga baris perintah EMT yang ditandai dengan "\>" dan berwarna merah. Anda dapat menyisipkan baris perintah baru dengan cara menekan tiga tombol bersamaan: \[Shift\]+\[Ctrl\]+\[Enter\].

### Komentar (Teks Uraian)

Komentar atau teks penjelasan dapat berisi beberapa "markup" dengan sintaks sebagai berikut.

```text
- * Judul
```

```text
- ** Sub-Judul
```

```text
- latex: F (x) = \int_a^x f (t) \, dt
```

```text
- mathjax: \frac{x^2-1}{x-1} = x + 1
```

```text
- maxima: 'integrate(x^3,x) = integrate(x^3,x) + C
```

```text
- http://www.euler-math-toolbox.de
```

```text
- See: http://www.google.de | Google
```

```text
- image: hati.png
```

```text
- ---
```

Hasil sintaks-sintaks di atas (tanpa diawali tanda strip) adalah sebagai berikut.

## Judul

### Sub-Judul

$$
F(x) = \int_a^x f(t) \, dt
$$

$$
\frac{x^2-1}{x-1} = x + 1
$$

maxima: 'integrate(x^3,x) = integrate(x^3,x) + C

<http://www.euler-math-toolbox.de>

Google (<http://www.google.de>)

// image: hati.png (contoh memerlukan file gambar pendamping)

Gambar diambil dari folder images di tempat file notebook berada dan tidak dapat dibaca dari Web. Untuk "See:", tautan (URL)web lokal dapat digunakan.

Paragraf terdiri atas satu baris panjang di editor. Pergantian baris akan memulai baris baru. Paragraf harus dipisahkan dengan baris kosong.

```text
>// baris perintah diawali dengan >, komentar (keterangan) diawali dengan //
```

## Baris Perintah

Mari kita tunjukkan cara menggunakan EMT sebagai kalkulator yang sangat canggih.

EMT berorientasi pada baris perintah. Anda dapat menuliskan satu atau lebih perintah dalam satu baris perintah. Setiap perintah harus diakhiri dengan koma atau titik koma.

- Titik koma menyembunyikan output (hasil) dari perintah.

- Sebuah koma mencetak hasilnya.

- Setelah perintah terakhir, koma diasumsikan secara otomatis (boleh tidak ditulis).

Dalam contoh berikut, kita mendefinisikan variabel r yang diberi nilai 1,25. Output dari definisi ini adalah nilai variabel. Tetapi karena tanda titik koma, nilai ini tidak ditampilkan. Pada kedua perintah di belakangnya, hasil kedua perhitungan tersebut ditampilkan.

```text
>r=1.25; pi*r^2, 2*pi*r
```

```text
4.90873852123
7.85398163397
```

### Latihan untuk Anda

- Sisipkan beberapa baris perintah baru

- Tulis perintah-perintah baru untuk melakukan suatu perhitungan yang Anda inginkan, boleh menggunakan variabel, boleh tanpa variabel.

### Jawaban Latihan 1 - Perhitungan Dasar dan Variabel

A. Tanpa variabel: lakukan operasi hitung dan perpangkatan.

Hasil acuan: 775; 1024; 141.

```text
>(125+75)*4-50/2 // Penjumlahan, perkalian, pengurangan dan pembagian
```

```text
775
```

```text
>2^10, 5^3+4^2 // Pangkat: 1024 dan 141
```

```text
1024
141
```

B. Dengan variabel: tabung berjari-jari 7 cm dan tinggi 10 cm. Ditanya: luas alas dan volume tabung. Luas alas = pi\*r^2; volume = luas alas\*t.

Hasil acuan: luas alas = 49\*pi ~ 153.938 cm^2; volume = 490\*pi ~ 1539.380 cm^3.

```text
>jari=7; tinggi=10; // Menyimpan nilai ke variabel
>Lalas=pi*jari^2 // Luas alas tabung
```

```text
153.938040026
```

```text
>Volume=Lalas*tinggi // Volume tabung
```

```text
1539.38040026
```

C. Segitiga siku-siku memiliki sisi tegak 6 dan sisi alas 8. Hitung sisi miring dengan Teorema Pythagoras; hasilnya 10.

```text
>alas=6; tegak=8; miring=sqrt(alas^2+tegak^2)
```

```text
10
```

Beberapa catatan yang harus Anda perhatikan tentang penulisan sintaks perintah EMT.

- Pastikan untuk menggunakan titik desimal, bukan koma desimal untuk bilangan!

- Gunakan \* untuk perkalian dan ^ untuk eksponen (pangkat).

- Seperti biasa, \* dan / bersifat lebih kuat daripada + atau -.

- ^ mengikat lebih kuat dari \*, sehingga pi \* r ^ 2 merupakan rumus luas lingkaran.

- Jika perlu, Anda harus menambahkan tanda kurung, seperti pada 2 ^ (2 ^ 3).

Perintah r = 1.25 adalah menyimpan nilai ke variabel di EMT. Anda juga dapat menulis r: = 1.25 jika mau. Anda dapat menggunakan spasi sesuka Anda.

Anda juga dapat mengakhiri baris perintah dengan komentar yang diawali dengan dua garis miring (//).

```text
>r := 1.25 // Komentar: Menggunakan  := sebagai ganti =
```

```text
1.25
```

Argumen atau input untuk fungsi ditulis di dalam tanda kurung.

```text
>sin(45°), cos(pi), log(sqrt(E))
```

```text
0.707106781187
-1
0.5
```

Seperti yang Anda lihat, fungsi trigonometri bekerja dengan radian, dan derajat dapat diubah dengan °. Jika keyboard Anda tidak memiliki karakter derajat tekan \[F7\], atau gunakan fungsi deg() untuk mengonversi.

EMT menyediakan banyak sekali fungsi dan operator matematika.Hampir semua fungsi matematika sudah tersedia di EMT. Anda dapat melihat daftar lengkap fungsi-fungsi matematika di EMT pada berkas Referensi (klik menu Help -\> Reference)

Untuk membuat rangkaian komputasi lebih mudah, Anda dapat merujuk ke hasil sebelumnya dengan "%". Cara ini sebaiknya hanya digunakan untuk merujuk hasil perhitungan dalam baris perintah yang sama.

```text
>(sqrt(5)+1)/2, %^2-%-1 // Uji akar positif x^2-x-1=0
```

```text
1.61803398875
0
```

Nilai pertama sekitar 1.618; nilai kedua sangat dekat dengan nol. Rumus x^2-x+1=0 pada panduan awal tidak sesuai contoh rasio emas.

### Latihan untuk Anda

- Buka berkas Reference dan baca fungsi-fungsi matematika yang tersedia di EMT.

- Sisipkan beberapa baris perintah baru.

- Lakukan contoh-contoh perhitungan menggunakan fungsi-fungsi matematika di EMT.

### Jawaban Latihan 2 - Fungsi Matematika dalam EMT

A. Trigonometri: derajat (dengan tanda derajat) dan radian.

Hasil acuan untuk tiap baris: 0.5, 0.5, 1.

```text
>sin(30°), cos(60°), tan(45°)
```

```text
0.5
0.5
1
```

```text
>sin(pi/6), cos(pi/3), tan(pi/4)
```

```text
0.5
0.5
1
```

B. Logaritma. log adalah ln; log10 berbasis 10. Untuk log basis 2, gunakan log(64)/log(2), agar kompatibel.

Hasil acuan: log(E^3)=3; log10(1000)=3; log(64)/log(2)=6.

```text
>log(E^3), log10(1000), log(64)/log(2)
```

```text
3
3
6
```

C. Eksponensial, akar, nilai mutlak, dan pembulatan.

Hasil acuan: exp(2) sekitar 7.389; sqrt(144)=12; abs(-25.5)=25.5.

```text
>exp(2), sqrt(144), abs(-25.5)
```

```text
7.38905609893
12
25.5
```

Hasil acuan: 4, 3, 4.

```text
>round(3.756), floor(3.756), ceil(3.12)
```

```text
4
3
4
```

D. Gunakan % untuk merujuk hasil sebelumnya di baris yang sama.

Hasil acuan: 2, kemudian 14.

```text
>(sqrt(16)+2)/3, %^2+5*%
```

```text
2
14
```

## Satuan

EMT dapat mengubah unit satuan menjadi sistem standar internasional (SI). Tambahkan satuan di belakang angka untuk konversi sederhana.

```text
>1miles  // 1 mil = 1609,344 m
```

```text
1609.344
```

Beberapa satuan yang sudah dikenal di dalam EMT adalah sebagai berikut. Semua unit diakhiri dengan tanda dolar (\$), namun boleh tidak perlu ditulis dengan mengaktifkan easyunits.

kilometer\$:=1000;

km\$:=kilometer\$;

cm\$:=0.01;

mm\$:=0.001;

minute\$:=60;

min\$:=minute\$;

minutes\$:=minute\$;

hour\$:=60\*minute\$;

h\$:=hour\$;

hours\$:=hour\$;

day\$:=24\*hour\$;

days\$:=day\$;

d\$:=day\$;

year\$:=365.2425\*day\$;

years\$:=year\$;

y\$:=year\$;

inch\$:=0.0254;

in\$:=inch\$;

feet\$:=12\*inch\$;

foot\$:=feet\$;

ft\$:=feet\$;

yard\$:=3\*feet\$;

yards\$:=yard\$;

yd\$:=yard\$;

mile\$:=1760\*yard\$;

miles\$:=mile\$;

kg\$:=1;

sec\$:=1;

ha\$:=10000;

Ar\$:=100;

Tagwerk\$:=3408;

Acre\$:=4046.8564224;

pt\$:=0.376mm;

Untuk konversi ke dan antar unit, EMT menggunakan operator khusus, yakni -\>.

```text
>4km -> miles, 4inch -> " mm"
```

```text
2.48548476895
101.6 mm
```

## Format Tampilan Nilai

Akurasi internal untuk nilai bilangan di EMT adalah standar IEEE, sekitar 16 digit desimal. Aslinya, EMT tidak mencetak semua digit suatu bilangan. Ini untuk menghemat tempat dan agar terlihat lebih baik. Untuk mengatur tampilan satu bilangan, operator berikut dapat digunakan.

```text
>pi
```

```text
3.14159265359
```

```text
>longest pi
```

```text
3.141592653589793
```

```text
>long pi
```

```text
3.14159265359
```

```text
>short pi
```

```text
3.1416
```

```text
>shortest pi
```

```text
3.1
```

```text
>fraction pi
```

```text
312689/99532
```

```text
>short 1200*1.03^10, long E, longest pi
```

```text
1612.7
2.71828182846
      3.141592653589793
```

Format aslinya untuk menampilkan nilai menggunakan sekitar 10 digit. Format tampilan nilai dapat diatur secara global atau hanya untuk satu nilai.

Anda dapat mengganti format tampilan bilangan untuk semua perintah selanjutnya. Untuk mengembalikan ke format aslinya dapat digunakan perintah "defformat" atau "reset".

```text
>longestformat; pi, defformat; pi
```

```text
3.141592653589793
3.14159265359
```

Kernel numerik EMT bekerja dengan bilangan titik mengambang (floating point) dalam presisi ganda IEEE (berbeda dengan bagian simbolik EMT). Hasil numerik dapat ditampilkan dalam bentuk pecahan.

```text
>1/7+1/4, fraction %
```

```text
0.392857142857
11/28
```

## Perintah Multibaris

Perintah multi-baris membentang di beberapa baris yang terhubung dengan "..." di setiap akhir baris, kecuali baris terakhir. Untuk menghasilkan tanda pindah baris tersebut, gunakan tombol \[Ctrl\]+\[Enter\]. Ini akan menyambung perintah ke baris berikutnya dan menambahkan "..." di akhir baris sebelumnya. Untuk menggabungkan suatu baris ke baris sebelumnya, gunakan \[Ctrl\]+\[Backspace\].

Contoh perintah multi-baris berikut dapat dijalankan setiap kali kursor berada di salah satu barisnya. Ini juga menunjukkan bahwa ... harus berada di akhir suatu baris meskipun baris tersebut memuat komentar.

```text
>a=4; b=15; c=2; // menyelesaikan a*x^2+b*x+c=0 secara manual ...
>D=sqrt(b^2/(a^2*4)-c/a); ...
>-b/(2*a) + D, ...
>-b/(2*a) - D
```

```text
-0.138444501319
-3.61155549868
```

## Menampilkan Daftar Variabel

Untuk menampilkan semua variabel yang sudah pernah Anda definisikan sebelumnya (dan dapat dilihat kembali nilainya), gunakan perintah "listvar".

```text
>listvar
```

```text
tinggi              10
r                   1.25
jari                7
c                   2
Lalas               153.9380400259
Volume              1539.380400259
alas                6
D                   1.73655549868123
tegak               8
miring              10
a                   4
b                   15
```

Perintah listvar hanya menampilkan variabel buatan pengguna. Dimungkinkan untuk menampilkan variabel lain, dengan menambahkan string termuat di dalam nama variabel yang diinginkan.

Perlu Anda perhatikan, bahwa EMT membedakan huruf besar dan huruf kecil. Jadi variabel "d" berbeda dengan variabel "D".

Contoh berikut ini menampilkan semua unit yang diakhiri dengan "m" dengan mencari semua variabel yang berisi "m\$".

```text
>listvar m$
```

```text
km$                 1000
cm$                 0.01
mm$                 0.001
nm$                 1853.24496
gram$               0.001
m$                  1
hquantum$           6.62606957e-34
atm$                101325
```

Untuk menghapus variabel tanpa harus memulai ulang EMT gunakan perintah "remvalue". Contoh penghapusan variabel; jangan menjalankan D setelah remvalue.

```text
>remvalue a,b,c,D
```

Jika \>D dijalankan setelah ini, EMT akan memberi pesan bahwa D tidak ditemukan.

## Menampilkan Panduan

Untuk mendapatkan panduan tentang penggunaan perintah atau fungsi di EMT, buka jendela panduan dengan menekan \[F1\] dan cari fungsinya. Anda juga dapat mengklik dua kali pada fungsi yang tertulis di baris perintah atau di teks untuk membuka jendela panduan.

Coba klik dua kali pada perintah "intrandom" berikut ini!

```text
>intrandom(10,6)
```

```text
[4,  2,  6,  2,  4,  2,  3,  2,  2,  6]
```

Di jendela panduan, Anda dapat mengklik kata apa saja untuk menemukan referensi atau fungsi.

Misalnya, coba klik kata "random" di jendela panduan. Kata tersebut boleh ada dalam teks atau di bagian "See:" pada panduan. Anda akan menemukan penjelasan fungsi "random", untuk menghasilkan bilangan acak berdistribusi uniform antara 0,0 dan 1,0. Dari panduan untuk "random" Anda dapat menampilkan panduan untuk fungsi "normal", dll.

```text
>random(10)
```

```text
[0.270906,  0.704419,  0.217693,  0.445363,  0.308411,  0.914541,
0.193585,  0.463387,  0.095153,  0.595017]
```

```text
>normal(10)
```

```text
[-0.495418,  1.6463,  -0.390056,  -1.98151,  3.44132,  0.308178,
-0.733427,  -0.526167,  1.10018,  0.108453]
```

## Matriks dan Vektor

EMT merupakan suatu aplikasi matematika yang mengerti "bahasa matriks". Artinya, EMT menggunakan vektor dan matriks untuk perhitungan-perhitungan tingkat lanjut. Suatu vektor atau matriks dapat didefinisikan dengan tanda kurung siku. Elemen-elemennya dituliskan di dalam tanda kurung siku, antar elemen dalam satu baris dipisahkan oleh koma(,), antar baris dipisahkan oleh titik koma (;).

Vektor dan matriks dapat diberi nama seperti variabel biasa.

```text
>v=[4,5,6,3,2,1]
```

```text
[4,  5,  6,  3,  2,  1]
```

```text
>A=[1,2,3;4,5,6;7,8,9]
```

```text
1             2             3
4             5             6
7             8             9
```

Karena EMT mengerti bahasa matriks, EMT memiliki kemampuan yang sangat canggih untuk melakukan perhitungan matematis untuk masalah-masalah aljabar linier, statistika, dan optimisasi.

Vektor juga dapat didefinisikan dengan menggunakan rentang nilai dengan interval tertentu menggunakan tanda titik dua (:),seperti contoh berikut ini.

```text
>c=1:5
```

```text
[1,  2,  3,  4,  5]
```

```text
>w=0:0.1:1
```

```text
[0,  0.1,  0.2,  0.3,  0.4,  0.5,  0.6,  0.7,  0.8,  0.9,  1]
```

```text
>mean(w^2)
```

```text
0.35
```

## Bilangan Kompleks

EMT juga dapat menggunakan bilangan kompleks. Tersedia banyak fungsi untuk bilangan kompleks di EMT. Bilangan imaginer

$$
i = \sqrt{-1}
$$

dituliskan dengan huruf I (huruf besar I), namun akan ditampilkan dengan huruf i (i kecil).

```text
re(x) : bagian riil pada bilangan kompleks x.
```

```text
im(x) : bagian imaginer pada bilangan kompleks x.
```

```text
complex(x) : mengubah bilangan riil x menjadi bilangan kompleks.
```

```text
conj(x) : Konjugat dari bilangan kompleks x.
```

```text
arg(x) : argumen (sudut dalam radian) bilangan kompleks x.
```

```text
real(x) : mengubah x menjadi bilangan riil.
```

Apabila bagian imaginer x terlalu besar, hasilnya akan menampilkan pesan kesalahan.

```text
>sqrt(-1) // Error!
```

```text
>sqrt(complex(-1))
```

```text
>z=2+3*I, re(z), im(z), conj(z), arg(z), deg(arg(z)), deg(arctan(3/2))
```

```text
2+3i
2
3
2-3i
0.982793723247
56.309932474
56.309932474
```

```text
>deg(arg(I)) // 90°
```

```text
90
```

Perintah sqrt(-1) pada modus bilangan riil menyebabkan error. Karena itu, contoh error sengaja disimpan sebagai teks, bukan perintah aktif.

```text
>sqrt(complex(-1))
```

```text
0+1i
```

EMT selalu menganggap semua hasil perhitungan berupa bilangan riil dan tidak akan secara otomatis mengubah ke bilangan kompleks.

Jadi akar kuadrat -1 akan menghasilkan kesalahan, tetapi akar kuadrat kompleks didefinisikan untuk bidang koordinat dengan cara seperti biasa. Untuk mengubah bilangan riil menjadi kompleks, Anda dapat menambahkan 0i atau menggunakan fungsi "complex".

```text
>complex(-1), sqrt(%)
```

```text
-1+0i
0+1i
```

## Matematika Simbolik

EMT dapat melakukan perhitungan matematika simbolis (eksak) dengan bantuan software Maxima. Software Maxima otomatis sudah terpasang di komputer Anda ketika Anda memasang EMT. Meskipun demikian, Anda dapat juga memasang software Maxima tersendiri (yang terpisah dengan instalasi Maxima di EMT).

Pengguna Maxima yang sudah mahir harus memperhatikan bahwa terdapat sedikit perbedaan dalam sintaks antara sintaks asli Maxima dan sintaks ekspresi simbolik di EMT.

Untuk melakukan perhitungan matematika simbolis di EMT, awali perintah Maxima dengan tanda "&". Setiap ekspresi yang dimulai dengan "&" adalah ekspresi simbolis dan dikerjakan oleh Maxima.

```text
>&(a+b)^2
```

```text
       2
(b + a)
```

```text
>&expand((a+b)^2), &factor(x^2+5*x+6)
```

```text
 2            2
b  + 2 a b + a


(x + 2) (x + 3)
```

```text
>&solve(a*x^2+b*x+c,x) // rumus abc
```

```text
             2                         2
     - sqrt(b  - 4 a c) - b      sqrt(b  - 4 a c) - b
[x = ----------------------, x = --------------------]
              2 a                        2 a
```

```text
>&(a^2-b^2)/(a+b), &ratsimp(%) // ratsimp menyederhanakan bentuk pecahan
```

```text
 2    2
a  - b
-------
 b + a


 a - b
```

```text
>10! // nilai faktorial (modus EMT)
```

```text
3628800
```

```text
>&10! //nilai faktorial (simbolik dengan Maxima)
```

```text
3628800
```

Untuk menggunakan perintah Maxima secara langsung (seperti perintah pada layar Maxima) awali perintahnya dengan tanda "::" pada baris perintah EMT. Sintaks Maxima disesuaikan dengan sintaks EMT (disebut "modus kompatibilitas").

```text
>factor(1000) // mencari semua faktor 1000 (EMT)
```

```text
[2,  2,  2,  5,  5,  5]
```

```text
>:: factor(1000) // faktorisasi prima 1000 (dengan Maxima) 
```

```text
 3  3
2  5
```

```text
>:: factor(20!)
```

```text
 18  8  4  2
2   3  5  7  11 13 17 19
```

Jika Anda sudah mahir menggunakan Maxima, Anda dapat menggunakan sintaks asli perintah Maxima dengan menggunakan tanda ":::" untuk mengawali setiap perintah Maxima di EMT. Perhatikan, harus ada spasi antara ":::" dan perintahnya.

```text
>::: binomial(5,2); // nilai C(5,2)
```

```text
10
```

```text
>::: binomial(m,4); // C(m,4)=m!/(4!(m-4)!)
```

```text
(m - 3) (m - 2) (m - 1) m
-------------------------
           24
```

```text
>::: trigexpand(cos(x+y)); // rumus cos(x+y)=cos(x) cos(y)-sin(x)sin(y) 
```

```text
cos(x) cos(y) - sin(x) sin(y)
```

```text
>::: trigexpand(sin(x+y));
```

```text
cos(x) sin(y) + sin(x) cos(y)
```

```text
>::: trigsimp(((1-sin(x)^2)*cos(x))/cos(x)^2+tan(x)*sec(x)^2) //menyederhanakan fungsi trigonometri
```

```text
            4
sin(x) + cos (x)
----------------
       3
    cos (x)
```

Untuk menyimpan ekspresi simbolik ke dalam suatu variabel digunakan tanda "&=".

```text
>p1 &= (x^3+1)/(x+1)
```

```text
 3
x  + 1
------
x + 1
```

```text
>&ratsimp(p1)
```

```text
 2
x  - x + 1
```

Untuk mensubstitusikan suatu nilai ke dalam variabel dapat digunakan perintah "with".

```text
>&p1 with x=3 // (3^3+1)/(3+1)
```

```text
7
```

```text
>&p1 with x=a+b, &ratsimp(%) //substitusi dengan variabel baru
```

```text
                3
         (b + a)  + 1
         ------------
          b + a + 1


 2                  2
b  + (2 a - 1) b + a  - a + 1
```

```text
>&diff(p1,x) //turunan p1 terhadap x
```

```text
   2      3
3 x      x  + 1
----- - --------
x + 1          2
        (x + 1)
```

```text
>&integrate(p1,x) // integral p1 terhadap x
```

```text
   3      2
2 x  - 3 x  + 6 x
-----------------
        6
```

## Tampilan Matematika Simbolik dengan LaTeX

Anda dapat menampilkan hasil perhitungan simbolik secara lebih bagus menggunakan LaTeX. Untuk melakukan hal ini, tambahkan tanda dolar (\$) di depan tanda & pada setiap perintah Maxima.

Perhatikan, hal ini hanya dapat menghasilkan tampilan yang diinginkan apabila komputer Anda sudah terpasang software LaTeX.

```text
>&(a+b)^2
```

```text
       2
(b + a)
```

```text
>&expand((a+b)^2), $&factor(x^2+5*x+6)
```

```text
 2            2
b  + 2 a b + a
```

```text
>&solve(a*x^2+b*x+c,x) // rumus abc
```

```text
             2                         2
     - sqrt(b  - 4 a c) - b      sqrt(b  - 4 a c) - b
[x = ----------------------, x = --------------------]
              2 a                        2 a
```

```text
>&(a^2-b^2)/(a+b), $&ratsimp(%)
```

```text
 2    2
a  - b
-------
 b + a
```

## Selamat Belajar dan Berlatih!

Baik, itulah sekilas pengantar penggunaan software EMT. Masih banyak kemampuan EMT yang akan Anda pelajari dan praktikkan.

Sebagai latihan untuk memperlancar penggunaan perintah-perintah EMT yang sudah dijelaskan di atas, silakan Anda lakukan hal-hal sebagai berikut.

- Carilah soal-soal matematika dari buku-buku Matematika.

- Tambahkan beberapa baris perintah EMT pada notebook ini.

- Selesaikan soal-soal matematika tersebut dengan menggunakan EMT.

Pilih soal-soal yang sesuai dengan perintah-perintah yang sudah dijelaskan dan dicontohkan di atas.

## Penyelesaian latihan akhir dan eksplorasi

Bagian ini memuat latihan mandiri yang telah disiapkan, berikut pemeriksaan hasil serta soal tambahan dari buku terbuka OpenStax agar sesuai petunjuk mencari dan menyelesaikan soal matematika dari buku.

### Soal 1 - Konversi Satuan

Tentukan: (a) 15 km dalam mil; (b) 2.5 jam dalam menit; (c) 500 inci dalam sentimeter.

Hasil acuan: 9.32056788356 mil; 150 menit; 1270 cm.

```text
>15km -> miles, 2.5hours -> minutes, 500inch -> " cm"
```

```text
9.32056788356
150
1270 cm
```

### Soal 2 - Operasi Matriks

Diketahui M1=\[2,3;1,4\] dan M2=\[5,1;2,6\]. Hitung M1+M2, M1.M2, determinan M1, dan invers M1. Penting: dalam EMT "." adalah perkalian matriks, "\*" elemen-per-elemen.

```text
>M1=[2,3;1,4]; M2=[5,1;2,6];
>M1+M2 // Hasil: [7,4;3,10]
```

```text
7             4
3            10
```

```text
>M1.M2 // Hasil: [16,20;13,25]
```

```text
16            20
13            25
```

```text
>det(M1) // Hasil: 5
```

```text
5
```

```text
>inv(M1) // Hasil: [0.8,-0.6;-0.2,0.4]
```

```text
 0.8          -0.6
-0.2           0.4
```

Verifikasi: hasil kali M1 dengan inversnya adalah matriks identitas.

```text
>M1.inv(M1)
```

```text
1             0
0             1
```

### Soal 3 - Bilangan Kompleks

Diketahui z1=3+4i dan z2=1-2i. Hitung penjumlahan, perkalian, bagian real, bagian imajiner, konjugat dan sudut z1.

Hasil acuan: z1+z2=4+2i; z1\*z2=11-2i; re=3; im=4; conj(z1)=3-4i; arg(z1) sekitar 53.1301 derajat.

```text
>z1=3+4*I; z2=1-2*I;
>z1+z2, z1*z2
```

```text
4+2i
11-2i
```

```text
>re(z1), im(z1), conj(z1), deg(arg(z1))
```

```text
3
4
3-4i
53.1301023542
```

### Soal 4 - Operasi Aljabar Simbolik dengan Maxima

(a) Jabarkan (2\*x-3)^3. (b) Faktorkan x^3-6\*x^2+11\*x-6. (c) Cari akar x^2-7\*x+12=0.

Hasil acuan: 8\*x^3-36\*x^2+54\*x-27; (x-1)\*(x-2)\*(x-3); akar-akar x=3 dan x=4.

```text
>&expand((2*x-3)^3)
```

```text
   3       2
8 x  - 36 x  + 54 x - 27
```

```text
>&factor(x^3-6*x^2+11*x-6)
```

```text
(x - 3) (x - 2) (x - 1)
```

```text
>&solve(x^2-7*x+12=0,x)
```

```text
[x = 3, x = 4]
```

### Soal 5 - Kalkulus Simbolik

Diketahui f(x)=3\*x^4-2\*x^3+5\*x-8. Tentukan f(2), turunan pertama, integral tak tentu dan integral tentu dari 0 hingga 2.

Hasil acuan: f(2)=34; f'(x)=12\*x^3-6\*x^2+5; integral tak tentu = 3\*x^5/5-x^4/2+5\*x^2/2-8\*x+C; integral tentu \[0,2\] = 26/5 = 5.2.

```text
>f3 &= 3*x^4-2*x^3+5*x-8
```

```text
   4      3
3 x  - 2 x  + 5 x - 8
```

```text
>&f3 with x=2
```

```text
34
```

```text
>&diff(f3,x)
```

```text
    3      2
12 x  - 6 x  + 5
```

```text
>&integrate(f3,x)
```

```text
   5    4      2
3 x    x    5 x
---- - -- + ---- - 8 x
 5     2     2
```

```text
>&integrate(f3,x,0,2)
```

```text
26
--
5
```

### Soal 6 - Dari Buku OpenStax College Algebra 2e, Bab 7.5 Nomor 6

Sumber: <https://openstax.org/books/college-algebra-2e/pages/7-5-matrices-and-matrix-operations> Diberikan P=\[1,3;0,7\] dan Q=\[2,14;22,6\]. Tentukan P+Q.

Hasil acuan: \[3,17;22,13\].

```text
>P=[1,3;0,7]; Q=[2,14;22,6];
>P+Q
```

```text
 3            17
22            13
```

### Soal 7 - Dari Buku OpenStax Calculus Volume 1, Bab 3.3 Nomor 107

Sumber: <https://openstax.org/books/calculus-volume-1/pages/3-3-differentiation-rules> Tentukan turunan pertama f(x)=5\*x^3-x+1.

Hasil acuan: 15\*x^2-1.

```text
>&diff(5*x^3-x+1,x)
```

```text
    2
15 x  - 1
```

### Soal 8 - Dari Buku OpenStax Calculus Volume 1, Bab 3.3 Nomor 118

Sumber sama dengan soal 7 (bab 3.3). Carilah persamaan garis singgung untuk y=3\*x^2+4\*x+1 di titik (0,1). Turunan = 6\*x+4, kemiringan di x=0 adalah 4, sehingga persamaan garis singgungnya y=4\*x+1.

```text
>&diff(3*x^2+4*x+1,x)
```

```text
6 x + 4
```

```text
>&diff(3*x^2+4*x+1,x) with x=0
```

```text
4
```

Pemeriksaan titik singgung: kedua fungsi menghasilkan y=1 saat x=0.

```text
>3*0^2+4*0+1, 4*0+1
```

```text
1
1
```

## Eksplorasi menu help, referensi, dan grafik

Fungsi yang ditelusuri: plot2d, plot3d, inv, det, diff, integrate. Di EMT: Help -\> Reference untuk fungsi; File -\> Open Tutorials and Examples untuk mengeksplorasi notebook contoh. Grafik muncul setelah dijalankan. "insimg" menyisipkan grafik ke notebook; saat notebook disimpan, EMT dapat membuat PNG pendamping. 2D: y=x^2-4\*x+3, akar-akar x=1 dan x=3, titik puncak (2,-1).

```text
>plot2d("x^2-4*x+3",-1,5); insimg;
```

![Eksplorasi menu help, referensi, dan grafik](../EMT/Images/TugasAplikom2Godalvo25030630094-003.png)

3D: z=sin(x)\*cos(y) untuk x dan y dari -pi sampai pi. Rentang 3D dinyatakan sebagai parameter a,b,c,d.

```text
>plot3d("sin(x)*cos(y)",a=-pi,b=pi,c=-pi,d=pi); insimg;
```

![Eksplorasi menu help, referensi, dan grafik](../EMT/Images/TugasAplikom2Godalvo25030630094-004.png)

Memvisualisasikan soal buku OpenStax nomor 118 beserta garis singgung.

```text
>plot2d(["3*x^2+4*x+1","4*x+1"],-2,2); insimg;
```

![Eksplorasi menu help, referensi, dan grafik](../EMT/Images/TugasAplikom2Godalvo25030630094-005.png)

### Kesimpulan

Perhitungan dasar, satuan, matriks, bilangan kompleks dan Maxima telah dipraktikkan dalam notebook yang sama.

