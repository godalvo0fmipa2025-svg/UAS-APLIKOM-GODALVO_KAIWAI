# Aljabar dengan Euler Math Toolbox

**Tugas 3 · Aplikasi Komputer**  
Godalvo Hendrison Kaiwai · NIM 25030630094 · Matematika F, Universitas Negeri Yogyakarta

Dari eksponen negatif hingga sistem persamaan linear, setiap latihan menghubungkan bentuk aljabar, perintah EMT, dan pemeriksaan hasil. Grafik memperlihatkan pengaruh akar dan asimtot terhadap bentuk kurva.

[Buka PDF](../docs/TugasAplikom3Godalvo25030630094.pdf) · [Notebook EMT](../EMT/TugasAplikom3Godalvo25030630094.en) · [Sumber LaTeX](../LaTeX/TugasAplikom3Godalvo25030630094.tex)

PENYELESAIAN SOAL-SOAL ALJABAR DENGAN EULER MATH TOOLBOX (EMT)

Mata kuliah: Aplikasi Komputer - Kegiatan belajar pekan 3-4.

Sumber utama: EMT4aljabar.en; EMT untuk Perhitungan Aljabar.pdf; AlgebraExcercises.pdf.

Notebook ini merupakan penyusunan ulang dan pengembangan materi contoh EMT berbahasa Indonesia. Urutannya: konsep, sintaks, contoh yang dapat dijalankan, latihan dari buku dengan nomor asli, interpretasi hasil, serta pemeriksaan. Latihan yang dibuat sendiri ditandai jelas sebagai tambahan.

## Daftar materi

A. Pendahuluan, aturan operasi dan antarmuka EMT.

B. Eksponen dan notasi ilmiah (Latihan R.2; 10 soal).

C. Operasi polinom dan faktorisasi (Latihan R.3, R.4; 10 soal).

D. Persamaan, pecahan aljabar, dan domain (Latihan R.5, R.6; 10 soal).

E. Fungsi, komposisi, fungsi buatan, serta kurva (Latihan 2.3; 5 soal).

F. Bilangan kompleks (Latihan 3.1; 5 soal).

G. Persamaan kuadrat dan pembacaan grafik (Latihan 3.2; 5 soal).

H. Persamaan dan pertidaksamaan nilai mutlak (Latihan 3.5; 5 soal).

I. Sistem persamaan, vektor, dan matriks (Latihan 9.2; 5 soal).

J. Aplikasi kehidupan sehari-hari dan matematika keuangan (Latihan R.2; 10 soal).

K. Grafik tambahan, bentuk akar, uji hasil, kesimpulan, dan referensi.

## A. konsep dasar dan pengoperasian EMT

Aljabar mempelajari bilangan, variabel, operasi dan hubungan yang dinyatakan melalui persamaan maupun pertidaksamaan. EMT menggabungkan perhitungan numerik, fungsi, matriks, grafik, dan Maxima untuk bentuk simbolik.

Perintah EMT memakai operator +, -, \*, /, ^, dan kurung. Operator . (titik) adalah perkalian matriks; \* mengalikan matriks elemen demi elemen. Simbol := digunakan untuk mengisi variabel; titik koma menyembunyikan output. Sinus/cosinus menggunakan radian kecuali sudut ditulis dengan simbol derajat. Catatan % merujuk pada hasil perintah terakhir dalam baris perhitungan.

$$
a^{m}a^{n}=a^{m+n},\quad (a^{m})^{n}=a^{mn},\quad a^{-n}=\frac1{a^n}\ (a\ne0)
$$

```text
>r:=2; h:=4; pi*r^2*h/3
```

```text
16.7551608191
```

Untuk r=2 dan h=4, nilai pi\*r^2\*h/3 adalah 16,7551608191.

```text
>1/3+1/7, fraction %
```

```text
0.47619047619
10/21
```

EMT menampilkan nilai desimal dan pecahan 10/21 jika fraction diterapkan.

```text
>sin(pi/6), cos(pi/3), sqrt(81), 5!
```

```text
0.5
0.5
9
120
```

Hasil berturut-turut adalah 1/2, 1/2, 9, dan 120.

```text
>&expand((x+3)^2)
```

```text
 2
x  + 6 x + 9
```

```text
>&factor(x^2-9)
```

```text
(x - 3) (x + 3)
```

expand menjabarkan, factor memfaktorkan, ratsimp menyederhanakan pecahan. Bilangan riil komputer mempunyai keterbatasan presisi. Perhitungan uang di akhir soal dibulatkan dua desimal. Jika variabel muncul pada penyebut, penyebut harus tidak sama dengan nol. Jika ada akar kuadrat riil, isi akar harus nonnegatif; domain logaritma adalah bilangan positif.

### Contoh lanjutan dari notebook asli

$$
6x^{-3}y^5\cdot (-7x^2y^{-9})=-\frac{42}{xy^4}
$$

```text
>&6*x^(-3)*y^5*(-7)*x^2*y^(-9)
```

```text
   42
- ----
     4
  x y
```

Syarat x tidak nol dan y tidak nol. Pangkat pada x menjadi -1 dan pada y menjadi -4.

```text
>&expand((6*x^(-3)+y^5)*(-7*x^2-y^(-9)))
```

```text
     2  5   1      6     42
- 7 x  y  - -- - ----- - --
             4    3  9   x
            y    x  y
```

Dua suku dalam setiap kurung dikalikan secara distributif.

## B. eksponen dan notasi ilmiah

Pangkat negatif dibalik menjadi pecahan berpangkat positif. Pada notasi ilmiah, bilangan taknol ditulis sebagai a kali 10 pangkat n dengan 1 \<= nilai mutlak a \< 10. Lima soal pertama berasal dari Exercise Set R.2 (halaman buku 14, PDF lampiran halaman 1); lima berikutnya dari kelompok konversi notasi ilmiah pada halaman yang sama.

### Soal 1 — R.2: eksponen negatif

Diketahui/ditanyakan:

$$
3^{-7}
$$

Perintah EMT :

```text
>&ratsimp(3^(-7))
```

```text
 1
----
2187
```

Hasil dan interpretasi: Bentuk berpangkat positif: $\frac{1}{2187}$.

Pangkat negatif mengharuskan pembalikan.

### Soal 3 — R.2: eksponen negatif

Diketahui/ditanyakan:

$$
\frac{x^{-5}}{y^{-4}}
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&ratsimp(x^(-5)/y^(-4))
```

```text
 4
y
--
 5
x
```

Hasil dan interpretasi:

Bentuk berpangkat positif:

$$
\frac{y^4}{x^5}.
$$

Syarat x dan y tidak nol.

### Soal 4 — R.2: eksponen negatif

Diketahui/ditanyakan:

$$
\frac{a^{-2}}{b^{-8}}
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&ratsimp(a^(-2)/b^(-8))
```

```text
 8
b
--
 2
a
```

Hasil dan interpretasi: Bentuk berpangkat positif: $\frac{b^8}{a^2}$. Syarat a dan b tidak nol.

### Soal 5 — R.2: eksponen negatif

Diketahui/ditanyakan:

$$
\frac{m^{-1}n^{-12}}{t^{-6}}
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&ratsimp(m^(-1)*n^(-12)/t^(-6))
```

```text
  6
 t
-----
   12
m n
```

Hasil dan interpretasi: Bentuk berpangkat positif: $\frac{t^6}{mn^{12}}$. Syarat m, n, dan t tidak nol.

### Soal 6 — R.2: eksponen negatif

Diketahui/ditanyakan:

$$
\frac{x^{-9}y^{-17}}{z^{-11}}
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&ratsimp(x^(-9)*y^(-17)/z^(-11))
```

```text
  11
 z
------
 9  17
x  y
```

Hasil dan interpretasi: Bentuk berpangkat positif: $\frac{z^{11}}{x^9y^{17}}$. Syarat x, y, dan z tidak nol.

### B.2 Konversi ke notasi ilmiah

### Soal 51 — R.2: notasi ilmiah

Diketahui/ditanyakan:

$$
16\,500\,000 = 1{,}65\times10^7
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>16500000/(10^7)
```

```text
1.65
```

Hasil dan interpretasi: Koefisien 1.65, eksponen 7. Perpindahan koma mengubah pangkat sepuluh, bukan nilainya.

### Soal 52 — R.2: notasi ilmiah

Diketahui/ditanyakan:

$$
359\,000 = 3{,}59\times10^5
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>359000/(10^5)
```

```text
3.59
```

Hasil dan interpretasi: Koefisien 3.59, eksponen 5. Perpindahan koma mengubah pangkat sepuluh, bukan nilainya.

### Soal 53 — R.2: notasi ilmiah

Diketahui/ditanyakan:

$$
0{,}000000437 = 4{,}37\times10^{-7}
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>4.37e-07/(10^-7)
```

```text
4.37
```

Hasil dan interpretasi: Koefisien 4.37, eksponen -7. Perpindahan koma mengubah pangkat sepuluh, bukan nilainya.

### Soal 54 — R.2: notasi ilmiah

Diketahui/ditanyakan:

$$
0{,}0056 = 5{,}6\times10^{-3}
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>0.0056/(10^-3)
```

```text
5.6
```

Hasil dan interpretasi: Koefisien 5.6, eksponen -3. Perpindahan koma mengubah pangkat sepuluh, bukan nilainya.

### Soal 55 — R.2: notasi ilmiah

Diketahui/ditanyakan:

$$
234\,600\,000\,000 = 2{,}346\times10^{11}
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>234600000000/(10^11)
```

```text
2.346
```

Hasil dan interpretasi: Koefisien 2.346, eksponen 11. Perpindahan koma mengubah pangkat sepuluh, bukan nilainya.

## C. operasi polinom dan faktorisasi

Untuk polinom P(x), penjumlahan/pengurangan menggabungkan suku sejenis, perkalian menerapkan hukum distributif. Faktorisasi merupakan proses kebalikan pengembangan. Identitas dasar:

$$
(a+b)^2=a^2+2ab+b^2,\qquad a^2-b^2=(a-b)(a+b)
$$

```text
>&expand((2*x+3)*(x-5))
```

```text
   2
2 x  - 7 x - 15
```

```text
>&factor(2*x^2-7*x-15)
```

```text
(x - 5) (2 x + 3)
```

Hasilnya saling berkebalikan: 2x^2-7x-15 dan (2x+3)(x-5).

### Soal 20 — R.3: perkalian polinom

Diketahui/ditanyakan:

$$
(z+4)(z-2)
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&expand((z+4)*(z-2))
```

```text
 2
z  + 2 z - 8
```

Hasil dan interpretasi: Hasil pengembangan: z^2+2z-8. Hukum distributif mengalikan seluruh pasangan suku.

### Soal 21 — R.3: perkalian polinom

Diketahui/ditanyakan:

$$
(x+6)(x+3)
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&expand((x+6)*(x+3))
```

```text
 2
x  + 9 x + 18
```

Hasil dan interpretasi: Hasil pengembangan: x^2+9x+18. Suku silang bernilai 6x+3x.

### Soal 22 — R.3: perkalian polinom

Diketahui/ditanyakan:

$$
(a-8)(a-1)
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&expand((a-8)*(a-1))
```

```text
 2
a  - 9 a + 8
```

Hasil dan interpretasi: Hasil pengembangan: a^2-9a+8. Dua hasil kali negatif menghasilkan konstanta positif.

### Soal 27 — R.3: perkalian polinom

Diketahui/ditanyakan:

$$
(x+3)^2
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&expand((x+3)^2)
```

```text
 2
x  + 6 x + 9
```

Hasil dan interpretasi: Hasil pengembangan: x^2+6x+9. Gunakan identitas kuadrat binomial.

### Soal 37 — R.3: perkalian polinom

Diketahui/ditanyakan:

$$
(n+6)(n-6)
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&expand((n+6)*(n-6))
```

```text
 2
n  - 36
```

Hasil dan interpretasi: Hasil pengembangan: n^2-36. Ini adalah selisih dua kuadrat.

### C.2 Pemfaktoran bentuk kuadrat

Lima soal berikut diambil dari Exercise Set R.4, PDF lampiran halaman 6-7.

### Soal 19 — R.4: faktorisasi

Diketahui/ditanyakan:

$$
w^2-7w+10
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&factor(w^2-7*w+10)
```

```text
(w - 5) (w - 2)
```

Hasil dan interpretasi: Faktor-faktornya: (w-5)(w-2). -5 dan -2 berjumlah -7 dan hasil kalinya 10.

### Soal 20 — R.4: faktorisasi

Diketahui/ditanyakan:

$$
p^2+6p+8
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&factor(p^2+6*p+8)
```

```text
(p + 2) (p + 4)
```

Hasil dan interpretasi: Faktor-faktornya: (p+2)(p+4). 2+4=6 dan 2 kali 4=8.

### Soal 21 — R.4: faktorisasi

Diketahui/ditanyakan:

$$
x^2+6x+5
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&factor(x^2+6*x+5)
```

```text
(x + 1) (x + 5)
```

Hasil dan interpretasi: Faktor-faktornya: (x+1)(x+5). 1+5=6 dan 1 kali 5=5.

### Soal 22 — R.4: faktorisasi

Diketahui/ditanyakan:

$$
x^2-8x+12
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&factor(x^2-8*x+12)
```

```text
(x - 6) (x - 2)
```

Hasil dan interpretasi: Faktor-faktornya: (x-2)(x-6). -2-6=-8 dan (-2)(-6)=12.

### Soal 23 — R.4: faktorisasi

Diketahui/ditanyakan:

$$
t^2+8t+15
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&factor(t^2+8*t+15)
```

```text
(t + 3) (t + 5)
```

Hasil dan interpretasi: Faktor-faktornya: (t+3)(t+5). 3+5=8 dan 3 kali 5=15.

## D. persamaan dan pecahan rasional

Persamaan menyatakan kesamaan dua ekspresi. Operasi penjumlahan, pengurangan, perkalian, dan pembagian yang sama pada kedua sisi mempertahankan kesetaraan selama pembagi tidak nol. EMT menyediakan penyelesai simbolik Maxima dan penyelesai numerik solve("fungsi", tebakan\_awal). Metode numerik memerlukan pemeriksaan terhadap nilai awal dan jumlah akar yang dicari.

```text
>&solve(x^2-2=0,x)
```

```text
[x = - sqrt(2), x = sqrt(2)]
```

```text
>solve("x^2-2",1)
```

```text
1.41421356237
```

Akar simbolik +/-sqrt(2); penyelesai numerik mulai dari tebakan 1.

### Soal 1 — R.5: penyelesaian persamaan

Diketahui/ditanyakan:

$$
x-5=7
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&solve(x-5=7,x)
```

```text
[x = 12]
```

Hasil dan interpretasi: Himpunan solusi: x=12. Substitusi 12-5 menghasilkan 7.

### Soal 3 — R.5: penyelesaian persamaan

Diketahui/ditanyakan:

$$
3x+4=-8
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&solve(3*x+4=-8,x)
```

```text
[x = - 4]
```

Hasil dan interpretasi: Himpunan solusi: x=-4. Substitusi 3(-4)+4=-8.

### Soal 5 — R.5: penyelesaian persamaan

Diketahui/ditanyakan:

$$
5y-12=3
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&solve(5*y-12=3,y)
```

```text
[y = 3]
```

Hasil dan interpretasi: Himpunan solusi: y=3. Substitusi 5(3)-12=3.

### Soal 13 — R.5: penyelesaian persamaan

Diketahui/ditanyakan:

$$
8x+48=3x-12
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&solve(8*x+48=3*x-12,x)
```

```text
[x = - 12]
```

Hasil dan interpretasi: Himpunan solusi: x=-12. Kedua ruas bernilai -48.

### Soal 35 — R.5: penyelesaian persamaan

Diketahui/ditanyakan:

$$
x^2+3x-28=0
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&solve(x^2+3*x-28=0,x)
```

```text
[x = 4, x = - 7]
```

Hasil dan interpretasi: Himpunan solusi: $x=4\;\text{atau}\;x=-7$. Faktornya (x+7)(x-4)=0.

### D.2 Penyederhanaan pecahan rasional

Pecahan P(x)/Q(x) didefinisikan hanya jika Q(x) tidak nol. Faktor yang dicoret dalam penyederhanaan tetap harus dikecualikan dari domain asal, walaupun tidak tampak pada bentuk akhir. Lima latihan berikut berasal dari Exercise Set R.6 nomor 9-13 (PDF lampiran halaman 11).

### Soal 9 — R.6: pecahan aljabar

Diketahui/ditanyakan:

$$
\frac{x^2-4}{x^2-4x+4}
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&ratsimp((x^2-4)/(x^2-4*x+4))
```

```text
x + 2
-----
x - 2
```

Hasil dan interpretasi: Bentuk sederhana: $\frac{x+2}{x-2}$. Domain mengikuti penyebut sebelum penyederhanaan, yaitu $x\ne2$.

### Soal 10 — R.6: pecahan aljabar

Diketahui/ditanyakan:

$$
\frac{x^2+2x-3}{x^2-9}
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&ratsimp((x^2+2*x-3)/(x^2-9))
```

```text
x - 1
-----
x - 3
```

Hasil dan interpretasi: Bentuk sederhana: $\frac{x-1}{x-3}$. Domain mengikuti penyebut sebelum penyederhanaan, yaitu $x\ne-3,\;x\ne3$.

### Soal 11 — R.6: pecahan aljabar

Diketahui/ditanyakan:

$$
\frac{x^3-6x^2+9x}{x^3-3x^2}
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&ratsimp((x^3-6*x^2+9*x)/(x^3-3*x^2))
```

```text
x - 3
-----
  x
```

Hasil dan interpretasi: Bentuk sederhana: $\frac{x-3}{x}$. Domain mengikuti penyebut sebelum penyederhanaan, yaitu $x\ne0,\;x\ne3$.

### Soal 12 — R.6: pecahan aljabar

Diketahui/ditanyakan:

$$
\frac{y^5-5y^4+4y^3}{y^3-6y^2+8y}
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&ratsimp((y^5-5*y^4+4*y^3)/(y^3-6*y^2+8*y))
```

```text
 3    2
y  - y
-------
 y - 2
```

Hasil dan interpretasi: Bentuk sederhana: $\frac{y^2(y-1)}{y-2}$. Domain mengikuti penyebut sebelum penyederhanaan, yaitu $y\ne0,\;y\ne2,\;y\ne4$.

### Soal 13 — R.6: pecahan aljabar

Diketahui/ditanyakan:

$$
\frac{6y^2+12y-48}{3y^2-9y+6}
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&ratsimp((6*y^2+12*y-48)/(3*y^2-9*y+6))
```

```text
2 y + 8
-------
 y - 1
```

Hasil dan interpretasi: Bentuk sederhana: $\frac{2(y+4)}{y-1}$. Domain mengikuti penyebut sebelum penyederhanaan, yaitu $y\ne1,\;y\ne2$.

## E. fungsi, komposisi, dan grafik

Fungsi adalah pemetaan yang menghasilkan tepat satu keluaran untuk setiap masukan pada domainnya. Komposisi (f o g)(x)=f(g(x)) secara umum tidak komutatif: urutan g lalu f harus dipertahankan.

Gunakan fungsi buatan sendiri dengan sintaks: function nama(x) := rumus Fungsi satu baris ini dapat dipakai kembali untuk perhitungan, pemecahan persamaan numerik dan grafik.

$$
(f\circ g)(x)=f(g(x)),\qquad (g\circ f)(x)=g(f(x))
$$

```text
>function ff23(x) := 3*x+1
>function gg23(x) := x^2-2*x-6
>function hh23(x) := x^3
```

Diberikan f(x)=3x+1, g(x)=x^2-2x-6, dan h(x)=x^3 sebagaimana petunjuk Exercise Set 2.3, buku halaman 185 (PDF halaman 20).

### Soal 1 — 2.3: komposisi fungsi

Diketahui/ditanyakan:

$$
(f\circ g)(-1)
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>ff23(gg23(-1))
```

```text
-8
```

Hasil dan interpretasi: Nilainya -8. g(-1)=-3, kemudian f(-3)=-8.

### Soal 2 — 2.3: komposisi fungsi

Diketahui/ditanyakan:

$$
(g\circ f)(-2)
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>gg23(ff23(-2))
```

```text
29
```

Hasil dan interpretasi: Nilainya 29. f(-2)=-5, kemudian g(-5)=29.

### Soal 3 — 2.3: komposisi fungsi

Diketahui/ditanyakan:

$$
(h\circ f)(1)
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>hh23(ff23(1))
```

```text
64
```

Hasil dan interpretasi: Nilainya 64. f(1)=4, kemudian h(4)=64.

### Soal 4 — 2.3: komposisi fungsi

Diketahui/ditanyakan:

$$
(g\circ h)\left(\frac12\right)
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>gg23(hh23(1/2))
```

```text
-6.234375
```

Hasil dan interpretasi: Nilainya -399/64. h(1/2)=1/8, lalu g(1/8)=-399/64.

### Soal 5 — 2.3: komposisi fungsi

Diketahui/ditanyakan:

$$
(g\circ f)(5)
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>gg23(ff23(5))
```

```text
218
```

Hasil dan interpretasi: Nilainya 218. f(5)=16, kemudian g(16)=218.

### E.2 Fungsi dengan parameter dan visualisasi

Garis y=2x-1 memiliki gradien 2 dan memotong sumbu-y di -1. Parabola y=x^2-4x+3 mempunyai puncak (2,-1), membuka ke atas, memotong sumbu-x di x=1 dan x=3, dan sumbu-y di (0,3). Plot dibatasi agar bentuk grafik dan titik potong mudah dibaca.

```text
>function garis(x) := 2*x-1
>plot2d("garis",-3,4,grid=6,title="Garis y=2x-1",xl="x",yl="y"):
```

![Garis y=2x-1](../EMT/Images/TugasAplikom3Godalvo25030630094-001.png)

```text
>plot2d("x^2-4*x+3",-1,5,c=-2,d=9,grid=6,title="Parabola x^2-4x+3"):
```

![Parabola x^2-4x+3](../EMT/Images/TugasAplikom3Godalvo25030630094-002.png)

```text
>&factor(x^2-4*x+3)
```

```text
(x - 3) (x - 1)
```

Tampak kedua akar 1 dan 3 konsisten dengan faktor (x-1)(x-3). Fungsi rasional y=(x+2)/(x-2) tak terdefinisi di x=2; terdapat asimtot tegak x=2 serta asimtot mendatar y=1. Grafik dibuat dalam dua interval terpisah, sehingga EMT tidak menggambar garis palsu yang menyeberangi asimtot.

```text
>plot2d("(x+2)/(x-2)",-5,1.9,c=-12,d=12,grid=6,title="Rasional - sisi kiri"):
```

![Rasional - sisi kiri](../EMT/Images/TugasAplikom3Godalvo25030630094-003.png)

```text
>plot2d("(x+2)/(x-2)",2.1,7,c=-12,d=12,grid=6,title="Rasional - sisi kanan"):
```

![Rasional - sisi kanan](../EMT/Images/TugasAplikom3Godalvo25030630094-004.png)

## F. bilangan kompleks

Bilangan kompleks ditulis z=a+bi, dengan i^2=-1. Penjumlahan dan pengurangan dilakukan pada bagian riil dan imajiner secara terpisah. Untuk perkalian, gunakan sifat i^2=-1. Konjugat z adalah a-bi, dan z kali konjugatnya adalah a^2+b^2.

Pada perintah Maxima melalui \$&, satuan imajiner ditulis I. Perintah rectform mengembalikan bentuk kartesius (bagian riil dan imajiner). Lima soal berikut berasal dari Exercise Set 3.1 nomor 11-15, buku halaman 239, PDF lampiran halaman 21.

$$
i^2=-1,\quad (a+bi)+(c+di)=(a+c)+(b+d)i
$$

### Soal 11 — 3.1: operasi kompleks

Diketahui/ditanyakan:

$$
(-5+3i)+(7+8i)
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&rectform((-5+3*I)+(7+8*I))
```

```text
11 I + 2
```

Hasil dan interpretasi: Bentuk a+bi: 2+11i. Bagian riil dijumlahkan terpisah dari koefisien i.

### Soal 12 — 3.1: operasi kompleks

Diketahui/ditanyakan:

$$
(-6-5i)+(9+2i)
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&rectform((-6-5*I)+(9+2*I))
```

```text
3 - 3 I
```

Hasil dan interpretasi: Bentuk a+bi: 3-3i. Bagian riil dijumlahkan terpisah dari koefisien i.

### Soal 13 — 3.1: operasi kompleks

Diketahui/ditanyakan:

$$
(4-9i)+(1-3i)
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&rectform((4-9*I)+(1-3*I))
```

```text
5 - 12 I
```

Hasil dan interpretasi: Bentuk a+bi: 5-12i. Bagian riil dijumlahkan terpisah dari koefisien i.

### Soal 14 — 3.1: operasi kompleks

Diketahui/ditanyakan:

$$
(7-2i)+(4-5i)
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&rectform((7-2*I)+(4-5*I))
```

```text
11 - 7 I
```

Hasil dan interpretasi: Bentuk a+bi: 11-7i. Bagian riil dijumlahkan terpisah dari koefisien i.

### Soal 15 — 3.1: operasi kompleks

Diketahui/ditanyakan:

$$
(12+3i)+(-8+5i)
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&rectform((12+3*I)+(-8+5*I))
```

```text
8 I + 4
```

Hasil dan interpretasi: Bentuk a+bi: 4+8i. Bagian riil dijumlahkan terpisah dari koefisien i.

### F.2 Contoh konjugat, perkalian, dan pembagian

$$
(3+4i)(3-4i)=25,\qquad\frac{2-5i}{1-6i}=\frac{32}{37}+\frac7{37}i
$$

```text
>&rectform((3+4*I)*(3-4*I))
```

```text
25
```

```text
>&rectform((2-5*I)/(1-6*I))
```

```text
7 I   32
--- + --
37    37
```

Pasangan (3+4i) dan (3-4i) saling konjugat. Perkalian keduanya menghasilkan 25, bilangan riil positif. Dalam pembagian, penyebut disekalikan dengan konjugat 1+6i sehingga penyebut menjadi 37.

## G. persamaan kuadrat dan grafik

Persamaan kuadrat ax^2+bx+c=0 dengan a tidak nol mempunyai diskriminan Delta=b^2-4ac. Jika Delta positif terdapat dua akar riil berlainan; jika nol terdapat satu akar ganda; jika negatif dua akar kompleks konjugat.

$$
x=\frac{-b\pm\sqrt{b^2-4ac}}{2a},\qquad \Delta=b^2-4ac
$$

Soal diambil dari Exercise Set 3.2 nomor 63-67, buku halaman 254 (PDF lampiran halaman 23). Disertakan nilai eksak dan, bila perlu, pendekatan desimal tiga angka di belakang koma.

### Soal 63 — 3.2: nol fungsi kuadrat

Diketahui/ditanyakan:

$$
f(x)=x^2+6x+5\quad (f(x)=0)
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&solve(x^2+6*x+5=0,x)
```

```text
[x = - 5, x = - 1]
```

Hasil dan interpretasi: Akar eksak: x=-5,-1. Substitusi kembali ke fungsi menghasilkan nol; akar riil adalah perpotongan grafik dengan sumbu-x.

### Soal 64 — 3.2: nol fungsi kuadrat

Diketahui/ditanyakan:

$$
f(x)=x^2-x-2\quad (f(x)=0)
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&solve(x^2-x-2=0,x)
```

```text
[x = 2, x = - 1]
```

Hasil dan interpretasi: Akar eksak: x=-1,2. Substitusi kembali ke fungsi menghasilkan nol; akar riil adalah perpotongan grafik dengan sumbu-x.

### Soal 65 — 3.2: nol fungsi kuadrat

Diketahui/ditanyakan:

$$
f(x)=x^2-3x-3\quad (f(x)=0)
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&solve(x^2-3*x-3=0,x)
```

```text
     3 - sqrt(21)      sqrt(21) + 3
[x = ------------, x = ------------]
          2                 2
```

Hasil dan interpretasi: Akar eksak: $x=\frac{3\pm\sqrt{21}}2$. Substitusi kembali ke fungsi menghasilkan nol; akar riil adalah perpotongan grafik dengan sumbu-x.

### Soal 66 — 3.2: nol fungsi kuadrat

Diketahui/ditanyakan:

$$
f(x)=3x^2+8x+2\quad (f(x)=0)
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&solve(3*x^2+8*x+2=0,x)
```

```text
     - sqrt(10) - 4      sqrt(10) - 4
[x = --------------, x = ------------]
           3                  3
```

Hasil dan interpretasi: Akar eksak: $x=\frac{-4\pm\sqrt{10}}3$. Substitusi kembali ke fungsi menghasilkan nol; akar riil adalah perpotongan grafik dengan sumbu-x.

### Soal 67 — 3.2: nol fungsi kuadrat

Diketahui/ditanyakan:

$$
f(x)=x^2-5x+1\quad (f(x)=0)
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&solve(x^2-5*x+1=0,x)
```

```text
     5 - sqrt(21)      sqrt(21) + 5
[x = ------------, x = ------------]
          2                 2
```

Hasil dan interpretasi: Akar eksak: $x=\frac{5\pm\sqrt{21}}2$. Substitusi kembali ke fungsi menghasilkan nol; akar riil adalah perpotongan grafik dengan sumbu-x.

### G.2 Perhitungan desimal dan pengamatan kurva

Perkiraan tiga desimal untuk nomor 65: x = -0.791 dan 3.791. Perkiraan tiga desimal untuk nomor 66: x = -2.387 dan -0.279. Perkiraan tiga desimal untuk nomor 67: x = 0.209 dan 4.791.

```text
>plot2d("x^2+6*x+5",-7,1,c=-5,d=10,grid=6,title="Rutin 3.2 nomor 63"):
```

![Rutin 3.2 nomor 63](../EMT/Images/TugasAplikom3Godalvo25030630094-005.png)

Parabola nomor 63 membuka ke atas dan memotong sumbu-x di -5 serta -1.

```text
>plot2d("x^2-3*x-3",-2,5,c=-6,d=12,grid=6,title="Rutin 3.2 nomor 65"):
```

![Rutin 3.2 nomor 65](../EMT/Images/TugasAplikom3Godalvo25030630094-006.png)

Grafik nomor 65 memotong sumbu-x sekitar -0,791 dan 3,791; sumbu simetrinya x=1,5.

```text
>plot2d("3*x^2+8*x+2",-5,2,c=-6,d=15,grid=6,title="Rutin 3.2 nomor 66"):
```

![Rutin 3.2 nomor 66](../EMT/Images/TugasAplikom3Godalvo25030630094-007.png)

Koefisien x^2 positif berarti kurva membuka ke atas. Puncak berada pada x=-4/3.

## H. pertidaksamaan dan nilai mutlak

Nilai mutlak |x| adalah jarak x terhadap nol. Untuk k\>0, |x|\<k setara dengan -k\<x\<k; |x|\<=k setara dengan -k\<=x\<=k. |x|\>=k berarti x\<=-k atau x\>=k. Solusi harus dinyatakan dalam notasi interval dan dijelaskan apakah titik batas termasuk.

Maxima menyediakan fourier\_elim untuk pertidaksamaan polinomial linear. Pemanggilan pustaka menggunakan load(fourier\_elim) sebagaimana contoh asli.

$$
|x|<k\iff -k<x<k,\qquad |x|\ge k\iff (x\le-k)\lor(x\ge k)
$$

```text
>&load(fourier_elim)
```

```text
        C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
ourier_elim/fourier_elim.lisp
```

### Soal 33 — 3.5: pertidaksamaan nilai mutlak

Diketahui/ditanyakan:

$$
|x|<7
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&fourier_elim([-7<x,x<7],[x])
```

```text
[- 7 < x, x < 7]
```

Hasil dan interpretasi: Himpunan solusi: (-7,7). Dua ujung interval tidak termasuk.

### Soal 34 — 3.5: pertidaksamaan nilai mutlak

Diketahui/ditanyakan:

$$
|x|\le\frac92
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&fourier_elim([-9/2<=x,x<=9/2],[x])
```

```text
     9            9        9          9
[x = -] or [x = - -] or [- - < x, x < -]
     2            2        2          2
```

Hasil dan interpretasi: Himpunan solusi: $[-\frac92,\frac92]$. Kedua ujung interval termasuk.

### Soal 35 — 3.5: pertidaksamaan nilai mutlak

Diketahui/ditanyakan:

$$
|x|\le2
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&fourier_elim([-2<=x,x<=2],[x])
```

```text
[x = 2] or [x = - 2] or [- 2 < x, x < 2]
```

Hasil dan interpretasi: Himpunan solusi: \[-2,2\]. Kedua ujung interval termasuk.

### Soal 36 — 3.5: pertidaksamaan nilai mutlak

Diketahui/ditanyakan:

$$
|x|<3
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&fourier_elim([-3<x,x<3],[x])
```

```text
[- 3 < x, x < 3]
```

Hasil dan interpretasi: Himpunan solusi: (-3,3). Kedua ujung interval tidak termasuk.

### Soal 37 — 3.5: pertidaksamaan nilai mutlak

Diketahui/ditanyakan:

$$
|x|\ge\frac92
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&fourier_elim([x<=-9/2],[x])
```

```text
       9            9
[x = - -] or [x < - -]
       2            2
```

Hasil dan interpretasi: Himpunan solusi: $(-\infty,-\frac92]\cup[\frac92,\infty)$. Ada dua daerah solusi; bagian x\>=9/2 dihitung berikutnya.

```text
>&fourier_elim([x>=9/2],[x])
```

```text
     9      9
[x = -] or [- < x]
     2      2
```

Perintah terakhir melengkapi daerah solusi sebelah kanan untuk soal nomor 37.

### H.2 Sistem pertidaksamaan dua variabel (contoh tambahan)

$$
x+y\le5,\quad x-y\ge1,\quad x\ge0,\quad y\ge0
$$

```text
>&fourier_elim([x+y<=5,x-y>=1,x>=0,y>=0],[x,y])
```

```text
       [x = 1, y = 0] or [x = 5, y = 0] or [y = 0, 1 < x, x < 5]
or [x = 3, y = 2] or [x = y + 1, 0 < y, y < 2]
or [x = 5 - y, 0 < y, y < 2] or [y + 1 < x, x < 5 - y, 0 < y, y < 2]
```

Daerah layak merupakan irisan setengah bidang. Titik-titik sudutnya adalah (1,0), (5,0), dan (3,2). Memeriksa titik (3,2): x+y=5, x-y=1, dan kedua koordinat nonnegatif. Gambar dua garis pembatas membantu memahami irisan daerah, bukan menggantikan pemeriksaan aljabar.

```text
>plot2d(["5-x","x-1"],0,5,c=-1,d=5,grid=6,title="Batas: x+y=5 dan x-y=1"):
```

![Batas: x+y=5 dan x-y=1](../EMT/Images/TugasAplikom3Godalvo25030630094-008.png)

### H.3 Grafik nilai mutlak

```text
>plot2d(["abs(x)","7"],-8,8,c=0,d=9,grid=6,title="Grafik |x| dan garis y=7"):
```

![Grafik |x| dan garis y=7](../EMT/Images/TugasAplikom3Godalvo25030630094-009.png)

Grafik |x| berbentuk V dengan puncak di (0,0). Di bawah garis y=7 terdapat -7\<x\<7, sesuai soal 33. Jika dipilih \<=, titik perpotongan di x=-7 dan x=7 turut menjadi solusi.

## I. sistem persamaan, vektor, dan matriks

Matriks adalah susunan bilangan dalam baris dan kolom. Vektor kolom dapat ditulis sebagai matriks n kali 1. Sistem linear AX=b diselesaikan dengan operasi matriks; jika A persegi dan invertibel, X=A^{-1}b. Dalam EMT, A\\b lebih disarankan untuk menyelesaikan sistem daripada menghitung invers A secara eksplisit. Titik A.b menyatakan perkalian matriks, sedangkan A\*B mengalikan elemen seletak.

$$
A\mathbf{x}=\mathbf{b},\qquad \det(A)\ne0\Rightarrow \mathbf{x}=A^{-1}\mathbf{b}
$$

```text
>M0:=[1,2;3,4]
```

```text
1             2
3             4
```

```text
>v0:=[5;6]
```

```text
5
6
```

```text
>M0.v0, M0\v0, det(M0), inv(M0)
```

```text
           17
           39
           -4
          4.5
-2
           -2             1
          1.5          -0.5
```

M0\*v0 adalah operasi elemen-per-elemen; hasil kali matriks ditulis M0.v0.

```text
>M0.M0, M0^2, power(M0,2)
```

```text
 7            10
15            22
 1             4
 9            16
 7            10
15            22
```

M0^2 mengkuadratkan elemen, sedangkan power(M0,2) atau M0.M0 mengkuadratkan matriks.

```text
>v1:=[1,2,3]; v2:=[4,5,6]; sum(v1*v2)
```

```text
32
```

Hasil 32 adalah hasil kali titik kedua vektor (1\*4+2\*5+3\*6).

### I.2 Lima soal sistem linear tiga variabel dari latihan 9.2

Diambil dari Exercise Set 9.2 nomor 1-5 (PDF lampiran halaman 102).

Soal 9.2 nomor 1: selesaikan sistem berikut.

$$
\begin{cases}x+y+z=2\\6x-4y+5z=31\\5x+2y+2z=13\end{cases}
$$

```text
>A92__1:=[1,1,1;6,-4,5;5,2,2]; b92__1:=[2;31;13]; A92__1\b92__1
```

```text
 3
-2
 1
```

```text
>&solve([x+y+z=2,6*x-4*y+5*z=31,5*x+2*y+2*z=13],[x,y,z])
```

```text
[[x = 3, y = - 2, z = 1]]
```

Hasil: x=3, y=-2, z=1. Karena det(A)=27, solusi tunggal dan dapat diverifikasi dengan substitusi.

Soal 9.2 nomor 2: selesaikan sistem berikut.

$$
\begin{cases}x+6y+3z=4\\2x+y+2z=3\\3x-2y+z=0\end{cases}
$$

```text
>A92__2:=[1,6,3;2,1,2;3,-2,1]; b92__2:=[4;3;0]; A92__2\b92__2
```

```text
-2
-1
 4
```

```text
>&solve([x+6*y+3*z=4,2*x+y+2*z=3,3*x-2*y+z=0],[x,y,z])
```

```text
[[x = - 2, y = - 1, z = 4]]
```

Hasil: x=-2, y=-1, z=4. Karena det(A)=8, solusi tunggal dan dapat diverifikasi dengan substitusi.

Soal 9.2 nomor 3: selesaikan sistem berikut.

$$
\begin{cases}x-y+2z=-3\\x+2y+3z=4\\2x+y+z=-3\end{cases}
$$

```text
>A92__3:=[1,-1,2;1,2,3;2,1,1]; b92__3:=[-3;4;-3]; A92__3\b92__3
```

```text
-3
 2
 1
```

```text
>&solve([x-y+2*z=-3,x+2*y+3*z=4,2*x+y+z=-3],[x,y,z])
```

```text
[[x = - 3, y = 2, z = 1]]
```

Hasil: x=-3, y=2, z=1. Karena det(A)=-12, solusi tunggal dan dapat diverifikasi dengan substitusi.

Soal 9.2 nomor 4: selesaikan sistem berikut.

$$
\begin{cases}x+y+z=6\\2x-y-z=-3\\x-2y+3z=6\end{cases}
$$

```text
>A92__4:=[1,1,1;2,-1,-1;1,-2,3]; b92__4:=[6;-3;6]; A92__4\b92__4
```

```text
1
2
3
```

```text
>&solve([x+y+z=6,2*x-y-z=-3,x-2*y+3*z=6],[x,y,z])
```

```text
[[x = 1, y = 2, z = 3]]
```

Hasil: x=1, y=2, z=3. Karena det(A)=-15, solusi tunggal dan dapat diverifikasi dengan substitusi.

Soal 9.2 nomor 5: selesaikan sistem berikut.

$$
\begin{cases}x+2y-z=5\\2x-4y+z=0\\3x+2y+2z=3\end{cases}
$$

```text
>A92__5:=[1,2,-1;2,-4,1;3,2,2]; b92__5:=[5;0;3]; A92__5\b92__5
```

```text
  2
0.5
 -2
```

```text
>&solve([x+2*y-z=5,2*x-4*y+z=0,3*x+2*y+2*z=3],[x,y,z])
```

```text
             1
[[x = 2, y = -, z = - 2]]
             2
```

Hasil: x=2, y=1/2, z=-2. Karena det(A)=-28, solusi tunggal dan dapat diverifikasi dengan substitusi.

### I.3 Lima soal determinan dari latihan 9.6

Untuk matriks orde dua, det\[\[a,b\],\[c,d\]\]=ad-bc. Nilai nol menandakan matriks singular atau tidak mempunyai invers dua sisi. Kelima soal berikut adalah Exercise Set 9.6 nomor 1-5 (PDF lampiran halaman 116).

Soal 9.6 nomor 1: hitung determinan matriks.

$$
\det\begin{pmatrix}5&3\\-2&-4\end{pmatrix}
$$

```text
>D96__1:=[5,3;-2,-4]; det(D96__1)
```

```text
-14
```

Hasil determinan = -14. Karena tidak nol, matriks mempunyai invers.

Soal 9.6 nomor 2: hitung determinan matriks.

$$
\det\begin{pmatrix}-8&6\\-1&2\end{pmatrix}
$$

```text
>D96__2:=[-8,6;-1,2]; det(D96__2)
```

```text
-10
```

Hasil determinan = -10. Karena tidak nol, matriks mempunyai invers.

Soal 9.6 nomor 3: hitung determinan matriks.

$$
\det\begin{pmatrix}4&-7\\-2&3\end{pmatrix}
$$

```text
>D96__3:=[4,-7;-2,3]; det(D96__3)
```

```text
-2
```

Hasil determinan = -2. Karena tidak nol, matriks mempunyai invers.

Soal 9.6 nomor 4: hitung determinan matriks.

$$
\det\begin{pmatrix}-9&-6\\5&4\end{pmatrix}
$$

```text
>D96__4:=[-9,-6;5,4]; det(D96__4)
```

```text
-6
```

Hasil determinan = -6. Karena tidak nol, matriks mempunyai invers.

Soal 9.6 nomor 5: hitung determinan matriks.

$$
\det\begin{pmatrix}-2&-25\\-25&3\end{pmatrix}
$$

```text
>D96__5:=[-2,-25;-25,3]; det(D96__5)
```

```text
-631
```

Hasil determinan = -631. Karena tidak nol, matriks mempunyai invers.

### I.4 Matriks simbolik, transpose, dan sifat dasar

```text
>S:=[2,1;1,2]; S', det(S), inv(S), S.inv(S)
```

```text
            2             1
            1             2
3
     0.666667     -0.333333
    -0.333333      0.666667
            1             0
            0             1
```

S simetris (S'=S), determinan 3 dan hasil S.inv(S) merupakan matriks identitas.

```text
>Ssym &= [a,1;1,a]; &det(Ssym), &factor(det(Ssym))
```

```text
      2
     a  - 1


(a - 1) (a + 1)
```

Secara simbolik, det(Ssym)=a^2-1, sehingga singular jika a=1 atau a=-1.

## J. aplikasi aljabar dalam kehidupan

Eksponen, pembagian, dan persamaan berguna untuk menghitung kepadatan, biaya per satuan, panjang, pertumbuhan modal, dan rencana tabungan. Keterangan pada buku mencerminkan waktu publikasi sumber dan digunakan sebagai data latihan historis, bukan statistik terkini.

### J.1 Lima soal aplikasi satuan/notasi ilmiah dari R.2

### Soal 79 — R.2: soal cerita

Diketahui/ditanyakan:

$$
\frac{51{,}2\times10^9\ \mathrm{sampah}}{76\times10^6\ \mathrm{mil}}
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>51.2*10^9/(76*10^6)
```

```text
673.684210526
```

Hasil dan interpretasi: Nilai sekitar 673.6842105 potong sampah per mil jalan. Data latihan: 51,2 miliar potong sampah sepanjang 76 juta mil jalan. Perhatikan ketelitian data awal.

### Soal 80 — R.2: soal cerita

Diketahui/ditanyakan:

$$
360\ \mathrm{nm}\times10^{-9}\ \frac{\mathrm m}{\mathrm{nm}}
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>360*10^(-9)
```

```text
3.6e-07
```

Hasil dan interpretasi: Nilai sekitar 3.6\*10^(-7) meter. Karena 1 nanometer sama dengan 10^-9 meter. Perhatikan ketelitian data awal.

### Soal 81 — R.2: soal cerita

Diketahui/ditanyakan:

$$
\frac{38\,000\ \mathrm{orang}}{0{,}75\ \mathrm{mil}^2}
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>38000/0.75
```

```text
50666.6666667
```

Hasil dan interpretasi: Nilai sekitar 50666.6666667 orang per mil persegi. Ini adalah estimasi kepadatan untuk data latihan Monaco tahun 2050. Perhatikan ketelitian data awal.

### Soal 82 — R.2: soal cerita

Diketahui/ditanyakan:

$$
\frac{210\,000\,000\ \mathrm{dolar}}{17{,}6\ \mathrm{mil}}
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>210*10^6/17.6
```

```text
11931818.1818
```

Hasil dan interpretasi: Nilai sekitar 11931818.1818 dolar per mil. Perkiraan biaya rata-rata konstruksi jembatan-terowongan. Perhatikan ketelitian data awal.

### Soal 83 — R.2: soal cerita

Diketahui/ditanyakan:

$$
4{,}22\ \mathrm{tahun\ cahaya}\times5{,}88\times10^{12}\ \mathrm{mil/tahun\ cahaya}
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>4.22*5.88*10^12
```

```text
2.48136e+13
```

Hasil dan interpretasi: Nilai sekitar 2.48136\*10^13 mil. Perkiraan jarak bintang yang diberikan dalam konteks buku. Perhatikan ketelitian data awal.

### J.2 Bunga majemuk dan program menabung

Bunga majemuk menghitung bunga atas saldo pokok dan bunga yang sudah terakumulasi. Untuk pokok P, suku bunga tahunan r, penggandaan n kali per tahun selama t tahun, jumlah akhir A mengikuti rumus berikut.

$$
A=P\left(1+\frac rn\right)^{nt}
$$

Latihan R.2 nomor 93-96 memakai bunga majemuk; nomor 97 memakai setoran rutin.

Soal R.2 nomor 93: modal awal \$3225, bunga 3.1% per tahun yang digandakan 2 kali setahun selama 4 tahun. Tentukan saldo akhirnya.

$$
A=3225\left(1+\frac{0.031}{2}\right)^{2\cdot 4}
$$

```text
>3225*(1+0.031/2)^(2*4)
```

```text
3647.28029996
```

Hasil: \$3,647.28 (dibulatkan ke sen terdekat). Nilai akhir lebih besar daripada modal awal karena bunga majemuk.

Soal R.2 nomor 94: modal awal \$7550, bunga 2.8% per tahun yang digandakan 2 kali setahun selama 5 tahun. Tentukan saldo akhirnya.

$$
A=7550\left(1+\frac{0.028}{2}\right)^{2\cdot 5}
$$

```text
>7550*(1+0.028/2)^(2*5)
```

```text
8676.13900787
```

Hasil: \$8,676.14 (dibulatkan ke sen terdekat). Nilai akhir lebih besar daripada modal awal karena bunga majemuk.

Soal R.2 nomor 95: modal awal \$4100, bunga 2.3% per tahun yang digandakan 4 kali setahun selama 6 tahun. Tentukan saldo akhirnya.

$$
A=4100\left(1+\frac{0.023}{4}\right)^{4\cdot 6}
$$

```text
>4100*(1+0.023/4)^(4*6)
```

```text
4704.83986814
```

Hasil: \$4,704.84 (dibulatkan ke sen terdekat). Nilai akhir lebih besar daripada modal awal karena bunga majemuk.

Soal R.2 nomor 96: modal awal \$4875, bunga 1.8% per tahun yang digandakan 4 kali setahun selama 9 tahun. Tentukan saldo akhirnya.

$$
A=4875\left(1+\frac{0.018}{4}\right)^{4\cdot 9}
$$

```text
>4875*(1+0.018/4)^(4*9)
```

```text
5730.23587197
```

Hasil: \$5,730.24 (dibulatkan ke sen terdekat). Nilai akhir lebih besar daripada modal awal karena bunga majemuk.

### J.3 Soal rencana tabungan bulanan R.2 nomor 97

James menabung \$250 setiap akhir bulan selama 27 tahun. Bunga tahunan nominal 5% digandakan bulanan. Tentukan nilai akhir rencana tabungan tersebut. Asumsi pembayaran pada AKHIR tiap periode.

$$
S=250\frac{\left(1+\frac{0.05}{12}\right)^{12\cdot27}-1}{0.05/12}
$$

```text
>250*((1+0.05/12)^(12*27)-1)/(0.05/12)
```

```text
170797.303292
```

Jumlah akhir sekitar \$170,797.30. Total setoran tanpa bunga = \$250 x 12 x 27 = \$81,000; selisih sekitar \$89,797.30 merupakan bunga dan efek kapitalisasi dalam model latihan. Nilai ini adalah model matematika, bukan jaminan hasil investasi di dunia nyata.

### J.4 Grafik pertumbuhan saldo

```text
>plot2d("3225*(1+0.031/2)^(2*x)",0,4,c=3200,d=3700,grid=6,title="Saldo bunga majemuk R.2 nomor 93"):
```

![Saldo bunga majemuk R.2 nomor 93](../EMT/Images/TugasAplikom3Godalvo25030630094-010.png)

Kurva naik dan cembung ke atas karena tingkat pertumbuhan positif. Nilai saat t=0 sama dengan modal \$3,225; pada t=4 mendekati \$3,647.28 sebagaimana hasil numerik soal nomor 93.

## K. teknik tambahan EMT dan pengecekan hasil

Bagian ini mempertahankan gagasan utama contoh notebook EMT4aljabar.en: ekspresi simbolik, fungsi buatan, vektorisasi, format keluaran, string, Boolean, indeks matriks, pengurutan, kalkulus aljabar, serta pemodelan. Semua keterangan telah ditulis dalam bahasa Indonesia.

### K.1 Ekspresi simbolik vs. numerik

Bentuk eksak menyimpan pecahan dan akar; bentuk numerik mengubahnya menjadi angka pendekatan. Jangan menyamakan nilai pecahan dengan pembulatan sebelum langkah terakhir.

```text
>&sqrt(2), &float(sqrt(2))
```

```text
     sqrt(2)


1.414213562373095
```

```text
>&binomial(10,3), 10!/(3!*7!)
```

```text
                                 120

120
```

```text
>&diff(x^3-3*x+1,x)
```

```text
   2
3 x  - 3
```

```text
>&integrate(2*x+1,x)
```

```text
 2
x  + x
```

```text
>&ratsimp((x^2-1)/(x-1))
```

```text
x + 1
```

Hasil contoh penyederhanaan terakhir x+1 hanya berlaku pada domain asal x tidak sama dengan 1.

### K.2 Fungsi buatan dan parameter baku

```text
>function luas__lingkaran(r) := pi*r^2
>luas__lingkaran(3)
```

```text
28.2743338823
```

```text
>function fungsi__kuadrat(x,a=1,b=0,c=0) := a*x^2+b*x+c
>fungsi__kuadrat(4), fungsi__kuadrat(4,2,-3,1)
```

```text
16
21
```

Parameter baku a=1, b=0, c=0 menghasilkan x^2. Jika parameter diberi nilai baru, fungsi yang sama menghasilkan model berbeda tanpa pengetikan ulang rumus. Nilai luas lingkaran berjari-jari 3 adalah 9pi.

### K.3 Operasi fungsi matematika

```text
>exp(log(2.5)), log10(1000), sqrt(144)
```

```text
2.5
3
12
```

```text
>sin(pi/6), cos(pi/3), tan(pi/4)
```

```text
0.5
0.5
1
```

```text
>round(123.4567,2), floor(2.8), ceil(2.2), abs(-12)
```

```text
123.46
2
3
12
```

Keluaran berturut-turut: exp(log(2.5))=2.5, log10(1000)=3, sqrt(144)=12; nilai sudut utama 0.5, 0.5, 1; pembulatan 123.46, floor 2, ceil 3, nilai mutlak 12.

```text
>plot2d(["sin(x)","cos(x)"],-2*pi,2*pi,c=-1.2,d=1.2,grid=6,title="Sinus dan cosinus"):
```

![Sinus dan cosinus](../EMT/Images/TugasAplikom3Godalvo25030630094-011.png)

Grafik sinus dan cosinus bersifat periodik dengan periode 2pi dan rentang nilai \[-1,1\]. Nilai pada grafik konsisten dengan evaluasi fungsi trigonometri dalam radian.

```text
>plot2d(["exp(x)","log(x)"],0.1,3,c=-3,d=20,grid=6,title="Eksponensial dan logaritma"):
```

![Eksponensial dan logaritma](../EMT/Images/TugasAplikom3Godalvo25030630094-012.png)

Untuk x\>0, log(x) meningkat lebih lambat daripada exp(x). Fungsi log hanya ditampilkan pada x positif karena domain riilnya (0, tak hingga); nilai logaritma di x=1 adalah 0.

### K.4 Vektorisasi dan pemilihan elemen

```text
>tvec:=-2:0.5:2; nilai:=tvec^2-1; tvec, nilai
```

```text
[-2,  -1.5,  -1,  -0.5,  0,  0.5,  1,  1.5,  2]
[3,  1.25,  0,  -0.75,  -1,  -0.75,  0,  1.25,  3]
```

```text
>Aind:=[1,2,3;4,5,6;7,8,9]; Aind[2,2], Aind[2], Aind'
```

```text
5
[4,  5,  6]
            1             4             7
            2             5             8
            3             6             9
```

```text
>sort([5,1,9,2,8])
```

```text
[1,  2,  5,  8,  9]
```

Perhitungan tvec^2-1 dilakukan pada setiap elemen tvec. Indeks EMT dimulai dari 1; Aind\[2,2\] bernilai 5. Pengurutan vector menghasilkan \[1,2,5,8,9\].

### K.5 Logika Boolean dan hasil penyaringan

```text
>2<1, 2<3
```

```text
0
1
```

```text
>(1:10)>5, nonzeros((1:10)>5)
```

```text
[0,  0,  0,  0,  0,  1,  1,  1,  1,  1]
[6,  7,  8,  9,  10]
```

Pernyataan salah menghasilkan 0 dan benar menghasilkan 1. nonzeros mengembalikan posisi elemen vektor yang bernilai benar; untuk 1 sampai 10 yang lebih besar dari 5 posisi tersebut 6-10.

### K.6 Pemodelan bunga dengan fungsi umum

$$
A(P,r,n,t)=P\left(1+\frac rn\right)^{nt}
$$

```text
>function saldo__majemuk(P,r,n,t) := P*(1+r/n)^(n*t)
>saldo__majemuk(3225,0.031,2,4)
```

```text
3647.28029996
```

Perintah ini mereproduksi jawaban soal R.2 nomor 93, yakni sekitar \$3647.28.

```text
>plot2d("saldo__majemuk(1000,x,12,5)",0,0.15,c=900,d=2400,grid=6,title="Saldo terhadap suku bunga tahunan"):
```

![Saldo terhadap suku bunga tahunan](../EMT/Images/TugasAplikom3Godalvo25030630094-013.png)

Pada modal \$1,000, horizon 5 tahun dan penggandaan bulanan, saldo akhir bertambah ketika suku bunga tahunan meningkat. Ini adalah analisis sensitivitas model, bukan perkiraan bunga pasar.

### K.7 Verifikasi aritmetika dan domain

Uji substitusi, faktorisasi balik dan sisa persamaan meminimalkan kesalahan. Hasil nol atau sangat mendekati nol menjadi tanda bahwa jawaban memenuhi persamaan, tetapi domain tetap harus diperiksa.

```text
>&expand((x+3)*(x-2))
```

```text
 2
x  + x - 6
```

```text
>&factor(x^2+x-6)
```

```text
(x - 2) (x + 3)
```

```text
>(-5)^2+6*(-5)+5, (-1)^2+6*(-1)+5
```

```text
0
0
```

Kedua penggantian pada fungsi f(x)=x^2+6x+5 menghasilkan nol, sesuai akar-akar latihan 3.2 nomor 63. Karena penyederhanaan pecahan dapat menghapus faktor yang awalnya menyebabkan penyebut nol.

### K.8 Eksponen rasional dan penyederhanaan bentuk akar

Untuk a\>=0, akar pangkat dua merepresentasikan nilai nonnegatif. Pangkat rasional a^(m/n) berarti akar pangkat n dari a^m pada domain yang sesuai. Lima soal berikut berasal dari Exercise Set R.7 nomor 13-17 (PDF lampiran halaman 14).

$$
\sqrt{a^2}=|a|\quad(a\in\mathbb R),\qquad a^{1/n}=\sqrt[n]{a}
$$

### Soal 13 — R.7: bentuk akar

Diketahui/ditanyakan:

$$
\sqrt{180}
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&radcan(sqrt(180))
```

```text
6 sqrt(5)
```

Hasil dan interpretasi: Bentuk sederhana: $6\sqrt5$. 180=36 kali 5, sehingga faktor kuadrat sempurna keluar dari akar.

### Soal 14 — R.7: bentuk akar

Diketahui/ditanyakan:

$$
\sqrt{48}
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&radcan(sqrt(48))
```

```text
4 sqrt(3)
```

Hasil dan interpretasi: Bentuk sederhana: $4\sqrt3$. 48=16 kali 3; akar 16 adalah 4.

### Soal 15 — R.7: bentuk akar

Diketahui/ditanyakan:

$$
\sqrt{72}
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&radcan(sqrt(72))
```

```text
   3/2
3 2
```

Hasil dan interpretasi: Bentuk sederhana: $6\sqrt2$. 72=36 kali 2; akar 36 adalah 6.

### Soal 16 — R.7: bentuk akar

Diketahui/ditanyakan:

$$
\sqrt{250}
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&radcan(sqrt(250))
```

```text
         3/2
sqrt(2) 5
```

Hasil dan interpretasi: Bentuk sederhana: $5\sqrt{10}$. 250=25 kali 10; akar 25 adalah 5.

### Soal 17 — R.7: bentuk akar

Diketahui/ditanyakan:

$$
\sqrt[3]{54}
$$

Perintah EMT (hasil simbolik ditampilkan dengan LaTeX):

```text
>&radcan(54^(1/3))
```

```text
   1/3
3 2
```

Hasil dan interpretasi: Bentuk sederhana: $3\sqrt[3]2$. 54=27 kali 2; akar pangkat tiga 27 adalah 3.

## L. rangkuman dan referensi

Kesimpulan:

1. EMT dan Maxima mempermudah pengembangan, faktorisasi, penyederhanaan, serta penyelesaian persamaan secara numerik dan simbolik.

2. Operasi bilangan kompleks dipisahkan antara bagian riil dan imajiner; bentuk a+bi tetap dapat diperoleh dengan rectform.

3. Penyelesaian pertidaksamaan adalah himpunan atau interval, dan garis/bentuk grafik mendukung interpretasi solusi.

4. Matriks menyajikan sistem linear secara ringkas; perintah A\\b menghasilkan solusi saat syarat sistem terpenuhi.

5. Dalam soal terapan, satuan, kondisi domain, dan pembulatan harus dijelaskan bersama dengan hasil hitungan.

Daftar rujukan:

\[1\] EMT4aljabar.en, contoh notebook mata kuliah dari lampiran tugas.

\[2\] EMT untuk Perhitungan Aljabar.pdf, bahan praktik aljabar EMT.

\[3\] AlgebraExcercises.pdf, kumpulan Exercise Set R.2, R.3, R.4, R.5, R.6, R.7, 2.3, 3.1, 3.2, 3.5, 9.2, dan 9.6; nomor serta halaman dicantumkan.

\[4\] petunjuk Kegiatan Belajar Aplikasi Komputer pekan 3-4.

\[5\] Referensi fungsi dan grafis Euler Math Toolbox yang tersedia pada menu Help (F1) dalam aplikasi.

