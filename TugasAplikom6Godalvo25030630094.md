# Kalkulus dengan Euler Math Toolbox

**Tugas 6 · Aplikasi Komputer**  
Godalvo Hendrison Kaiwai · NIM 25030630094 · Matematika F, Universitas Negeri Yogyakarta

Membandingkan perhitungan numerik dan simbolik pada fungsi, limit, turunan, integral, dan deret. Grafik membantu menafsirkan hasil dan memeriksa batas domain.

[Buka PDF](../docs/TugasAplikom6Godalvo25030630094.pdf) · [Notebook EMT](../EMT/TugasAplikom6Godalvo25030630094.en) · [Sumber LaTeX](../LaTeX/TugasAplikom6Godalvo25030630094.tex)

Notebook latihan lengkap - revisi dan pengembangan dari EMT4Kalkulus.en

Rujukan utama: EMT4Kalkulus.pdf (bahan perkuliahan) dan petunjuk Tugas.

### Peta materi

A. Fungsi satu variabel dan komposisi

B. Limit fungsi, limit sepihak, dan limit tak hingga

C. Turunan, definisi, grafik, aturan, dan aplikasi

D. Integral tak tentu dan verifikasi antiturunan

E. Integral tentu, jumlah Riemann, dan aplikasi

F. Barisan, deret berhingga/tak hingga, kekonvergenan, deret Taylor

G. Fungsi multivariabel, grafik 3D, turunan parsial, integral lipat

H. Pengayaan kalkulus: panjang busur, sikloid, dan kurvatur

### Konvensi penulisan dan ketelitian

Fungsi-fungsi diberi nama khusus per contoh untuk mencegah penimpaan. Jika suatu titik tidak berada dalam domain, titik tersebut tidak boleh dievaluasi langsung meskipun limitnya ada. Hasil pembulatan dapat berbeda sedikit akibat metode numerik dan konfigurasi komputer.

## A. fungsi satu variabel, grafik, dan komposisi

### A.1 Definisi dan sifat umum

Fungsi f:D -\> R memasangkan setiap x anggota domain D dengan tepat satu nilai f(x). Range adalah kumpulan nilai yang benar-benar dicapai f. Jenis penting: polinom, rasional, akar, trigonometri, eksponensial, logaritma, serta komposisi dua fungsi.

### Contoh A1 - fungsi polinom (aljabar)

Soal: definisikan f(x)=x^3-3x, hitung f(-2), f(0), f(2), dan nilai f(x) pada x=-3,-2,...,3. Tentukan titik potong sumbu x.

$$
f_1(x)=x^3-3x=x(x-\sqrt{3})(x+\sqrt{3}).
$$

```text
>function fpol(x) := x^3-3*x
>fpol(-2), fpol(0), fpol(2)
```

```text
-2
0
2
```

```text
>fpol(-3:3)
```

```text
[-18,  -2,  2,  0,  -2,  2,  18]
```

```text
>plot2d("fpol(x)",-3,3):
```

![Contoh A1 - fungsi polinom (aljabar)](../EMT/Images/TugasAplikom6Godalvo25030630094-001.png)

Pembahasan: f(-2)=-2, f(0)=0, f(2)=2. Akar di 0 dan +/-sqrt(3). Fungsi ganjil karena f(-x)=-f(x); grafik simetris terhadap titik asal.

### Contoh A2 - fungsi rasional dan domain

Soal: f(x)=(x+1)/(x-2). Hitung beberapa nilai dan identifikasi asimtot.

$$
f_2(x)=\frac{x+1}{x-2}=1+\frac{3}{x-2},\quad x\ne 2.
$$

```text
>function frat(x) := (x+1)/(x-2)
>frat(-2), frat(0), frat(1), frat(3)
```

```text
0.25
-0.5
-2
4
```

```text
>frat(-3:1)
```

```text
[0.4,  0.25,  0,  -0.5,  -2]
```

```text
>plot2d(none,-4,6,-8,8); plot2d("(x+1)/(x-2)",-4,1.8,>add); ...
>  plot2d("(x+1)/(x-2)",2.2,6,>add):
```

![Contoh A2 - fungsi rasional dan domain](../EMT/Images/TugasAplikom6Godalvo25030630094-002.png)

Pembahasan: domain R kecuali 2; asimtot tegak x=2 dan datar y=1. Tidak menghitung f(2) sebab membagi dengan nol.

### Contoh A3 - fungsi trigonometri

Soal: evaluasi f(x)=2sin(x) dan gambarkan dua periode.

$$
f_3(x)=2\sin x,\quad -2\leq f_3(x)\leq 2.
$$

```text
>function ftri(x) := 2*sin(x)
>ftri(0), ftri(pi/2), ftri(pi)
```

```text
0
2
0
```

```text
>ftri((0:4)*pi/2)
```

```text
[0,  2,  0,  -2,  0]
```

```text
>plot2d("ftri(x)",-2*pi,2*pi):
```

![Contoh A3 - fungsi trigonometri](../EMT/Images/TugasAplikom6Godalvo25030630094-003.png)

Pembahasan: amplitudo 2, periode 2pi; f(0)=0 dan f(pi/2)=2.

### Contoh A4 - fungsi eksponensial

Soal: kaji fungsi pertumbuhan f(x)=3exp(x/2).

$$
f_4(x)=3e^{x/2},\quad f'_4(x)=\frac{3}{2}e^{x/2}>0.
$$

```text
>function feks(x) := 3*exp(x/2)
>feks(0), feks(2), feks(4)
```

```text
3
8.15484548538
22.1671682968
```

```text
>feks(-2:2:4)
```

```text
[1.10364,  3,  8.15485,  22.1672]
```

```text
>plot2d("feks(x)",-3,4):
```

![Contoh A4 - fungsi eksponensial](../EMT/Images/TugasAplikom6Godalvo25030630094-004.png)

Pembahasan: domain R, range (0,inf), naik ketat dan memotong sumbu y di 3.

### Contoh A5 - fungsi logaritma

Soal: evaluasi f(x)=ln(x) untuk x positif dan tampilkan kurvanya.

$$
f_5(x)=\ln x,\quad x>0,\qquad f_5(1)=0.
$$

```text
>function flog(x) := log(x)
>flog(1), flog(exp(1)), flog(10)
```

```text
0
1
2.30258509299
```

```text
>flog([0.25,0.5,1,2,4])
```

```text
[-1.38629,  -0.693147,  0,  0.693147,  1.38629]
```

```text
>plot2d("log(x)",0.1,5):
```

![Contoh A5 - fungsi logaritma](../EMT/Images/TugasAplikom6Godalvo25030630094-005.png)

Pembahasan: domain (0,inf), range R, naik; asimtot tegak x=0. log(0) tidak terdefinisi sebagai bilangan real berhingga.

### Contoh A6 - fungsi akar

Soal: tentukan domain dan grafik f(x)=sqrt(9-x^2).

$$
f_6(x)=\sqrt{9-x^2},\quad -3\le x\le3.
$$

```text
>function fakar(x) := sqrt(9-x^2)
>fakar(-3), fakar(0), fakar(3)
```

```text
0
3
0
```

```text
>fakar(-3:3)
```

```text
[0,  2.23607,  2.82843,  3,  2.82843,  2.23607,  0]
```

```text
>plot2d("sqrt(9-x^2)",-3,3):
```

![Contoh A6 - fungsi akar](../EMT/Images/TugasAplikom6Godalvo25030630094-006.png)

Pembahasan: kurva setengah lingkaran atas dengan jari-jari 3; domain \[-3,3\] dan range \[0,3\].

### A.2 Komposisi fungsi dan perubahan urutan

Soal: ambil p(x)=x^2+1 dan q(x)=ln(x). Bandingkan p(q(x)) dan q(p(x)) serta domainnya.

$$
(p\circ q)(x)=(\ln x)^2+1,\quad x>0.
$$

$$
(q\circ p)(x)=\ln(x^2+1),\quad x\in\mathbb R.
$$

```text
>function pkom(x) := x^2+1
>function qkom(x) := log(x)
>function pqkom(x) := pkom(qkom(x))
>function qpkom(x) := qkom(pkom(x))
>pqkom(1), pqkom(exp(1)), qpkom(1), qpkom(-1)
```

```text
1
2
0.69314718056
0.69314718056
```

```text
>pqkom([0.5,1,2]), qpkom(-2:2)
```

```text
[1.48045,  1,  1.48045]
[1.60944,  0.693147,  0,  0.693147,  1.60944]
```

```text
>plot2d(["pqkom(x)","qpkom(x)"],0.2,3,color=[blue,red]):
```

![A.2 Komposisi fungsi dan perubahan urutan](../EMT/Images/TugasAplikom6Godalvo25030630094-007.png)

Pembahasan: pada x=1 didapat p(q(1))=1, q(p(1))=ln(2). Karena tidak sama, komposisi fungsi secara umum tidak komutatif.

### A.3 Fungsi potongan

Soal: f(x)=x^2 jika x\<=0; f(x)=x^3 jika x\>0.

$$
f(x)=\begin{cases}x^2,&x\le 0,\\x^3,&x>0.\end{cases}
$$

```text
>function map fpot(x) ...
   if x>0 then return x^3
   else return x^2
   endif;
 endfunction
>fpot(-2), fpot(0), fpot(2)
```

```text
4
0
8
```

```text
>fpot(-3:3)
```

```text
[9,  4,  1,  0,  1,  8,  27]
```

```text
>plot2d("fpot(x)",-3,3):
```

![A.3 Fungsi potongan](../EMT/Images/TugasAplikom6Godalvo25030630094-008.png)

Pembahasan: f kontinu di x=0, tetapi untuk menguji turunan di x=0 perlu membandingkan dua limit hasil bagi selisih dari kiri dan kanan.

### A.4 Rangkuman fungsi satu variabel

Kelima jenis fungsi utama telah dievaluasi secara skalar, vektor, dan divisualisasikan. Batas domain selalu diperiksa sebelum operasi.

## B. limit fungsi

### B.1 Pengertian limit

$$
\lim_{x\to a}f(x)=L
$$

berarti f(x) mendekati L jika x mendekati a dari domain f, tanpa mensyaratkan nilai f(a) harus ada. Limit dua sisi ada tepat ketika limit kiri dan limit kanan sama serta berhingga. Di Maxima: limit(expr,x,a), limit(expr,x,a,minus), limit(expr,x,a,plus), limit(expr,x,inf) atau limit(expr,x,minf).

### Contoh B1 - limit polinom melalui substitusi langsung

Soal: hitung lim(x-\>2)(x^2+3x-1).

$$
\lim_{x\to2}(x^2+3x-1)=4+6-1=9.
$$

```text
>$showev('limit(x^2+3*x-1,x,2))
```

$$
\lim_{x\rightarrow 2}{x^2+3\,x-1}=9
$$

```text
>plot2d("x^2+3*x-1",0,4); plot2d(2,9,>points,>add,color=red):
```

![Contoh B1 - limit polinom melalui substitusi langsung](../EMT/Images/TugasAplikom6Godalvo25030630094-010.png)

Pembahasan: polinom kontinu di semua x real, jadi limit = f(2).

### Contoh B2 - limit rasional bentuk 0/0 (lubang)

Soal: hitung lim(x-\>2)((x^2-4)/(x-2)).

$$
\frac{x^2-4}{x-2}=x+2,\quad x\ne2.
$$

```text
>$showev('limit((x^2-4)/(x-2),x,2))
```

$$
\lim_{x\rightarrow 2}{\frac{x^2-4}{x-2}}=4
$$

```text
>plot2d("x+2",0,4); plot2d(2,4,>points,style="ow",>add):
```

![Contoh B2 - limit rasional bentuk 0/0 (lubang)](../EMT/Images/TugasAplikom6Godalvo25030630094-012.png)

Pembahasan: limit 4; titik (2,4) dilubangi karena ekspresi asli tidak terdefinisi ketika x=2.

### Contoh B3 - limit kiri, kanan dan limit tidak ada

Soal: teliti limit abs(x)/x ketika x mendekati nol.

$$
\frac{|x|}{x}=\begin{cases}-1,&x<0,\\1,&x>0.\end{cases}
$$

```text
>$showev('limit(abs(x)/x,x,0,minus))
```

$$
\lim_{x\uparrow 0}{\frac{\left| x\right| }{x}}=-1
$$

```text
>$showev('limit(abs(x)/x,x,0,plus))
```

$$
\lim_{x\downarrow 0}{\frac{\left| x\right| }{x}}=1
$$

```text
>plot2d(none,-3,3,-1.5,1.5); plot2d("-1",-3,-0.05,>add); ...
>  plot2d("1",0.05,3,>add):
```

![Contoh B3 - limit kiri, kanan dan limit tidak ada](../EMT/Images/TugasAplikom6Godalvo25030630094-015.png)

Pembahasan: limit kiri -1 dan limit kanan +1. Karena berbeda, limit dua sisi tidak ada (jangan menyamakan dengan nilai 0).

### Contoh B4 - limit trigonometri

Soal: hitung lim(x-\>0) sin(x)/x dan tampilkan kurvanya.

$$
\lim_{x\to0}\frac{\sin x}{x}=1.
$$

```text
>$showev('limit(sin(x)/x,x,0))
```

$$
\lim_{x\rightarrow 0}{\frac{\sin x}{x}}=1
$$

```text
>plot2d(none,-3,3,-0.3,1.2); plot2d("sin(x)/x",0.05,3,>add); ...
>  plot2d("sin(x)/x",-3,-0.05,>add); ...
>  plot2d(0,1,>points,style="ow",>add):
```

![Contoh B4 - limit trigonometri](../EMT/Images/TugasAplikom6Godalvo25030630094-017.png)

Pembahasan: limit 1, meskipun sin(x)/x tidak didefinisikan di nol. Identitas sin(x)/x-\>1 berlaku bila sudut diukur dalam radian.

### Contoh B5 - limit eksponensial dan logaritma

Soal: nilai limit (exp(x)-1)/x dan log(1+x)/x ketika x-\>0.

$$
\lim_{x\to0}\frac{e^x-1}{x}=1,\qquad \lim_{x\to0}\frac{\ln(1+x)}{x}=1.
$$

```text
>$showev('limit((exp(x)-1)/x,x,0))
```

$$
\lim_{x\rightarrow 0}{\frac{e^{x}-1}{x}}=1
$$

```text
>$showev('limit(log(1+x)/x,x,0))
```

$$
\lim_{x\rightarrow 0}{\frac{\log \left(x+1\right)}{x}}=1
$$

```text
>plot2d(none,-1,1,0.4,2.2); plot2d("(exp(x)-1)/x",0.05,1,>add); ...
>  plot2d("(exp(x)-1)/x",-1,-0.05,>add):
```

![Contoh B5 - limit eksponensial dan logaritma](../EMT/Images/TugasAplikom6Godalvo25030630094-020.png)

```text
>plot2d(none,-1,1,0.4,2.2); plot2d("log(1+x)/x",0.05,1,>add); ...
>  plot2d("log(1+x)/x",-0.8,-0.05,>add):
```

![Contoh B5 - limit eksponensial dan logaritma](../EMT/Images/TugasAplikom6Godalvo25030630094-021.png)

Pembahasan: masing-masing limit 1, diturunkan pula dari definisi turunan fungsi exp dan log di titik nol atau satu.

### Contoh B6 - limit aljabar bentuk akar

Soal: hitung lim(x-\>8)((cuberoot(x)-2)/(x-8)). Pada EMT/Maxima akar pangkat tiga positif dapat ditulis x^(1/3).

$$
\lim_{x\to8}\frac{x^{1/3}-2}{x-8}=\frac1{12}.
$$

```text
>$showev('limit((x^(1/3)-2)/(x-8),x,8))
```

$$
\lim_{x\rightarrow 8}{\frac{x^{\frac{1}{3}}-2}{x-8}}=\frac{1}{12}
$$

```text
>plot2d(none,4,12,0.07,0.105); ...
>  plot2d("(x^(1/3)-2)/(x-8)",4,7.9,>add); ...
>  plot2d("(x^(1/3)-2)/(x-8)",8.1,12,>add); ...
>  plot2d(8,1/12,>points,style="ow",>add):
```

![Contoh B6 - limit aljabar bentuk akar](../EMT/Images/TugasAplikom6Godalvo25030630094-023.png)

Selisih dua kubus dapat difaktorkan. Setelah faktor yang sama disederhanakan, limitnya menjadi satu per dua belas.

$$
a^3-b^3=(a-b)(a^2+ab+b^2),\qquad \frac{1}{4+4+4}=\frac{1}{12}.
$$

### Contoh B7 - limit di tak hingga

Soal: hitung limit rasional dan bentuk eksponensial.

$$
\lim_{x\to\infty}\frac{3x^2+1}{x^2+2}=3.
$$

$$
\lim_{x\to\infty}(1+1/x)^x=e.
$$

```text
>$showev('limit((3*x^2+1)/(x^2+2),x,inf))
```

$$
\lim_{x\rightarrow \infty }{\frac{3\,x^2+1}{x^2+2}}=3
$$

```text
>$showev('limit((1+1/x)^x,x,inf))
```

$$
\lim_{x\rightarrow \infty }{\left(\frac{1}{x}+1\right)^{x}}=e
$$

```text
>plot2d("(3*x^2+1)/(x^2+2)",0,15):
```

![Contoh B7 - limit di tak hingga](../EMT/Images/TugasAplikom6Godalvo25030630094-026.png)

```text
>plot2d("(1+1/x)^x",1,100):
```

![Contoh B7 - limit di tak hingga](../EMT/Images/TugasAplikom6Godalvo25030630094-027.png)

Pembahasan: suku pangkat tertinggi menentukan limit rasional; bentuk (1+1/x)^x menuju konstanta Euler, e=2.71828...

### Contoh B8 - limit di tak hingga fungsi akar

Soal: hitung lim(x-\>inf)(sqrt(x^2+x)-x).

$$
\sqrt{x^2+x}-x=\frac{x}{\sqrt{x^2+x}+x}.
$$

```text
>$showev('limit(sqrt(x^2+x)-x,x,inf))
```

$$
\lim_{x\rightarrow \infty }{\sqrt{x^2+x}-x}=\frac{1}{2}
$$

```text
>plot2d("x/(sqrt(x^2+x)+x)",1,80):
```

![Contoh B8 - limit di tak hingga fungsi akar](../EMT/Images/TugasAplikom6Godalvo25030630094-029.png)

Pembahasan: sesudah merasionalkan, limitnya 1/2. Grafik memakai rumus yang lebih stabil secara numerik.

### Contoh B9 - osilasi: limit tidak ada

Soal: amati sin(1/x) saat x-\>0 dan x-\>inf.

$$
\lim_{x\to\infty}\sin(1/x)=0.
$$

```text
>$showev('limit(sin(1/x),x,inf))
```

$$
\lim_{x\rightarrow \infty }{\sin \left(\frac{1}{x}\right)}=0
$$

```text
>plot2d("sin(1/x)",0.001,0.25,n=1200):
```

![Contoh B9 - osilasi: limit tidak ada](../EMT/Images/TugasAplikom6Godalvo25030630094-031.png)

Pembahasan: ketika x mendekati nol, nilai sin(1/x) berosilasi antara -1 dan 1 tanpa mencapai limit tunggal. Hindari meminta hasil limit x-\>0 sebagai bilangan karena limit tersebut tidak ada.

### B.2 Kekontinuan dan limit Suatu fungsi kontinu di a apabila f(a)

terdefinisi, limitnya ada, dan nilainya sama dengan f(a). Contoh fungsi pada B2 gagal syarat pertama, sedangkan B3 gagal syarat kedua.

Catatan: 'und' dan 'ind' dari Maxima bukan bilangan limit real.

## C. turunan fungsi

### C.1 Definisi turunan

$$
f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}{h}.
$$

Turunan menyatakan kemiringan garis singgung/kecepatan sesaat. Perintah simbolik menggunakan diff(ekspresi,x) melalui Maxima. Definisi melalui limit harus diuji pada titik yang berada di domain.

### Contoh C1 - polinom menggunakan definisi

Soal: turunkan f(x)=x^3-3x secara definisi dan aturan pangkat.

$$
f'(x)=\lim_{h\to0}\frac{(x+h)^3-3(x+h)-(x^3-3x)}{h}=3x^2-3.
$$

```text
>$showev('limit(((x+h)^3-3*(x+h)-(x^3-3*x))/h,h,0))
```

$$
\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^3-x^3-3\,\left(x+h  \right)+3\,x}{h}}=3\,x^2-3
$$

```text
>$diff(x^3-3*x,x)
```

$$
3\,x^2-3
$$

```text
>plot2d(["x^3-3*x","3*x^2-3"],-2,2,color=[blue,red]):
```

![Contoh C1 - polinom menggunakan definisi](../EMT/Images/TugasAplikom6Godalvo25030630094-034.png)

Pembahasan: teorema binomial menghasilkan pembilang (3x^2-3)h+3xh^2+h^3. Bagi h lalu ambil h-\>0.

### Contoh C2 - trigonometri menggunakan definisi

Soal: tentukan d/dx sin(x) dengan rumus jumlah dua sudut.

$$
\sin(x+h)=\sin x\cos h+\cos x\sin h.
$$

$$
\lim_{h\to0}\frac{\sin(x+h)-\sin x}{h}=\cos x.
$$

```text
>$showev('limit((sin(x+h)-sin(x))/h,h,0))
```

$$
\lim_{h\rightarrow 0}{\frac{\sin \left(x+h\right)-\sin x}{h}}=\cos   x
$$

```text
>$diff(sin(x),x)
```

$$
\cos x
$$

```text
>plot2d(["sin(x)","cos(x)"],-2*pi,2*pi,color=[blue,red]):
```

![Contoh C2 - trigonometri menggunakan definisi](../EMT/Images/TugasAplikom6Godalvo25030630094-037.png)

Pembahasan: gunakan lim(sin h/h)=1 dan lim((cos h-1)/h)=0.

### Contoh C3 - eksponensial menggunakan definisi

Soal: buktikan turunan exp(x) sama dengan exp(x).

$$
\frac{e^{x+h}-e^x}{h}=e^x\frac{e^h-1}{h}.
$$

```text
>$showev('limit((exp(h)-1)/h,h,0))
```

$$
\lim_{h\rightarrow 0}{\frac{e^{h}-1}{h}}=1
$$

```text
>$showev('limit(exp(x)*(exp(h)-1)/h,h,0))
```

$$
\left(\lim_{h\rightarrow 0}{\frac{e^{h}-1}{h}}\right)\,e^{x}=e^{x}
$$

```text
>$diff(exp(x),x)
```

$$
e^{x}
$$

```text
>plot2d(["exp(x)","exp(x)"],-2,2,color=[blue,red]):
```

![Contoh C3 - eksponensial menggunakan definisi](../EMT/Images/TugasAplikom6Godalvo25030630094-041.png)

Pembahasan: limit faktor kedua =1, sehingga f'(x)=exp(x). Grafik fungsi dan turunannya berimpit.

### Contoh C4 - logaritma melalui definisi pada x=1

Soal: hitung f'(1) untuk f(x)=ln x dan f'(x) secara simbolik.

$$
f'(1)=\lim_{h\to0}\frac{\ln(1+h)-\ln1}{h}=1.
$$

```text
>$showev('limit((log(1+h)-log(1))/h,h,0))
```

$$
\lim_{h\rightarrow 0}{\frac{\log \left(h+1\right)}{h}}=1
$$

```text
>$diff(log(x),x)
```

$$
\frac{1}{x}
$$

```text
>plot2d(["log(x)","1/x"],0.2,4,color=[blue,red]):
```

![Contoh C4 - logaritma melalui definisi pada x=1](../EMT/Images/TugasAplikom6Godalvo25030630094-044.png)

Pembahasan: d(ln x)/dx=1/x untuk x\>0; kemiringan di x=1 adalah 1. Domain logaritma diperhatikan selama proses limit.

### Contoh C5 - fungsi rasional

Soal: gunakan definisi pada f(x)=1/x, kemudian aturan pangkat.

$$
\frac{\frac1{x+h}-\frac1x}{h}=-\frac1{x(x+h)}.
$$

$$
f'(x)=-\frac1{x^2},\quad x\ne0.
$$

```text
>$showev('limit((1/(x+h)-1/x)/h,h,0))
```

$$
\lim_{h\rightarrow 0}{\frac{\frac{1}{x+h}-\frac{1}{x}}{h}}=-\frac{1  }{x^2}
$$

```text
>$diff(1/x,x)
```

$$
-\frac{1}{x^2}
$$

```text
>plot2d(["1/x","-1/x^2"],0.4,4,color=[blue,red]):
```

![Contoh C5 - fungsi rasional](../EMT/Images/TugasAplikom6Godalvo25030630094-047.png)

Pembahasan: f turun pada masing-masing interval domain karena turunannya negatif pada x!=0.

### Contoh C6 - fungsi komposit dan aturan rantai

Soal: turunkan f(x)=sin(3x^2+1)^2.

$$
f'(x)=12x\sin(3x^2+1)\cos(3x^2+1).
$$

```text
>$showev('diff(sin(3*x^2+1)^2,x))
```

$$
\frac{d}{d\,x}\,\sin ^2\left(3\,x^2+1\right)=12\,x\,\cos \left(3\,x  ^2+1\right)\,\sin \left(3\,x^2+1\right)
$$

```text
>function rantai(x) := sin(3*x^2+1)^2
>function drantai(x) := 12*x*sin(3*x^2+1)*cos(3*x^2+1)
>rantai(0), drantai(0), drantai(1)
```

```text
0.708073418274
0
5.93614947974
```

```text
>plot2d(["rantai(x)","drantai(x)"],-1.5,1.5,color=[blue,red]):
```

![Contoh C6 - fungsi komposit dan aturan rantai](../EMT/Images/TugasAplikom6Godalvo25030630094-049.png)

Pembahasan: turunkan pangkat luar, sinus, lalu 3x^2+1.

### C.2 Garis singgung

Soal: cari garis singgung y=x^2 pada x=1.

$$
y-f(1)=f'(1)(x-1)\Longrightarrow y=2x-1.
$$

```text
>$diff(x^2,x)
```

$$
2\,x
$$

```text
>plot2d(["x^2","2*x-1"],-1,3,color=[blue,red]); ...
>  plot2d(1,1,>points,>add):
```

![C.2 Garis singgung](../EMT/Images/TugasAplikom6Godalvo25030630094-051.png)

Pembahasan: titik singgung (1,1), gradien 2. Garis menyentuh parabola dengan kemiringan sama pada titik tersebut.

### C.3 Titik ekstrem dan turunan kedua

Soal: tentukan maksimum/minimum lokal f(x)=x^3-3x.

$$
f'(x)=3x^2-3=0\iff x=-1\ \text{atau}\ x=1.
$$

$$
f''(x)=6x.
$$

```text
>$diff(x^3-3*x,x)
```

$$
3\,x^2-3
$$

```text
>$diff(x^3-3*x,x,2)
```

$$
6\,x
$$

```text
>fpol(-1), fpol(1)
```

```text
2
-2
```

```text
>plot2d("fpol(x)",-2.4,2.4); ...
>  plot2d([-1,1],[2,-2],>points,>add,color=red):
```

![C.3 Titik ekstrem dan turunan kedua](../EMT/Images/TugasAplikom6Godalvo25030630094-054.png)

Pembahasan: f''(-1)=-6\<0 -\> maksimum lokal (-1,2). f''(1)=6\>0 -\> minimum lokal (1,-2).

### C.4 Aplikasi optimasi

Soal: persegi panjang berkeliling 20 memiliki panjang x dan lebar 10-x. Tentukan luas maksimum.

$$
A(x)=x(10-x),\quad A'(x)=10-2x.
$$

```text
>$diff(x*(10-x),x)
```

$$
10-2\,x
$$

```text
>$diff(x*(10-x),x,2)
```

$$
-2
$$

```text
>plot2d("x*(10-x)",0,10); plot2d(5,25,>points,>add,color=red):
```

![C.4 Aplikasi optimasi](../EMT/Images/TugasAplikom6Godalvo25030630094-057.png)

Pembahasan: A'(x)=0 di x=5, A''(x)=-2\<0. Luas maksimum 25 satuan persegi, dicapai ketika bangun berbentuk persegi 5x5.

### C.5 Pemeriksaan numerik

Definisi turunan dapat dihampiri dengan beda pusat:

$$
f'(x)\approx\frac{f(x+h)-f(x-h)}{2h}.
$$

```text
>hnum=0.0001; (sin(1+hnum)-sin(1-hnum))/(2*hnum), cos(1)
```

```text
0.540302304968
0.540302305868
```

Pembahasan: kedua nilai mendekati sama; galat bergantung pada h.

## D. integral tak tentu

### D.1 Konsep antiturunan

Integral tak tentu adalah keluarga fungsi F(x)+C dengan F'(x)=f(x).

$$
\int f(x)\,dx=F(x)+C.
$$

Maxima menampilkan salah satu antiturunan F, tanpa +C; konstanta integrasi harus dicantumkan dalam interpretasi matematis.

### Contoh D1 - polinom

Soal: cari integral tak tentu (3x^2-4x+5) dx.

$$
\int(3x^2-4x+5)\,dx=x^3-2x^2+5x+C.
$$

```text
>$showev('integrate(3*x^2-4*x+5,x))
```

$$
\int {3\,x^2-4\,x+5}{\;dx}=x^3-2\,x^2+5\,x
$$

```text
>$ratsimp(diff(integrate(3*x^2-4*x+5,x),x)-(3*x^2-4*x+5))
```

$$
0
$$

```text
>plot2d(["x^3-2*x^2+5*x","x^3-2*x^2+5*x+4"],-1,2,color=[blue,red]):
```

![Contoh D1 - polinom](../EMT/Images/TugasAplikom6Godalvo25030630094-060.png)

Pembahasan: hasil verifikasi =0; dua antiturunan berbeda +4 memiliki turunan sama.

### Contoh D2 - trigonometri

Soal: cari integral sin x dan cos(2x).

$$
\int\sin x\,dx=-\cos x+C.
$$

$$
\int\cos(2x)\,dx=\frac12\sin(2x)+C.
$$

```text
>$showev('integrate(sin(x),x))
```

$$
\int {\sin x}{\;dx}=-\cos x
$$

```text
>$showev('integrate(cos(2*x),x))
```

$$
\int {\cos \left(2\,x\right)}{\;dx}=\frac{\sin \left(2\,x\right)}{2  }
$$

```text
>$ratsimp(diff(-cos(x),x)-sin(x))
```

$$
0
$$

Pembahasan: aturan substitusi implisit memberi faktor 1/2 untuk cos(2x). Hasil differensiasi cocok dengan integran.

### Contoh D3 - eksponensial

Soal: integralkan e^(3x) dan x e^x.

$$
\int e^{3x}\,dx=\frac13e^{3x}+C.
$$

$$
\int xe^x\,dx=(x-1)e^x+C.
$$

```text
>$showev('integrate(exp(3*x),x))
```

$$
\int {e^{3\,x}}{\;dx}=\frac{e^{3\,x}}{3}
$$

```text
>$showev('integrate(x*exp(x),x))
```

$$
\int {x\,e^{x}}{\;dx}=\left(x-1\right)\,e^{x}
$$

```text
>$ratsimp(diff((x-1)*exp(x),x)-x*exp(x))
```

$$
0
$$

Pembahasan: yang kedua memakai integral parsial, u=x, dv=e^x dx; sisa verifikasi menjadi nol.

### Contoh D4 - logaritma dan domain

Soal: integralkan 1/x, x\>0.

$$
\int\frac1x\,dx=\ln|x|+C,\quad x\ne0.
$$

```text
>$showev('integrate(1/x,x))
```

$$
\int {\frac{1}{x}}{\;dx}=\log x
$$

```text
>plot2d("log(x)",0.1,5); plot2d("log(x)+2",>add):
```

![Contoh D4 - logaritma dan domain](../EMT/Images/TugasAplikom6Godalvo25030630094-068.png)

Pembahasan: integral 1/x secara umum ln|x|+C pada interval yang tidak melewati x=0. Kurva di atas hanya untuk x\>0.

### Contoh D5 - rasional dengan antiturunan invers trigonometri

Soal: integralkan 1/(1+x^2).

$$
\int\frac{1}{1+x^2}\,dx=\arctan x+C.
$$

```text
>$showev('integrate(1/(1+x^2),x))
```

$$
\int {\frac{1}{x^2+1}}{\;dx}=\arctan x
$$

```text
>$ratsimp(diff(atan(x),x)-1/(1+x^2))
```

$$
0
$$

```text
>plot2d(["atan(x)","1/(1+x^2)"],-4,4,color=[blue,red]):
```

![Contoh D5 - rasional dengan antiturunan invers trigonometri](../EMT/Images/TugasAplikom6Godalvo25030630094-071.png)

Pembahasan: arctan(x) meningkat dengan turunan positif.

### Contoh D6 - substitusi

Soal: hitung integral 2x cos(x^2) dx.

$$
u=x^2,\quad du=2x\,dx,\qquad \int2x\cos(x^2)\,dx=\sin(x^2)+C.
$$

```text
>$showev('integrate(2*x*cos(x^2),x))
```

$$
2\,\int {x\,\cos x^2}{\;dx}=\sin x^2
$$

```text
>$trigsimp(diff(sin(x^2),x)-2*x*cos(x^2))
```

$$
0
$$

Pembahasan: u=x^2 mengubah integran menjadi cos(u) du.

### Contoh D7 - akar aljabar

Soal: hitung integral x/sqrt(1+x^2) dx.

$$
\int\frac{x}{\sqrt{1+x^2}}\,dx=\sqrt{1+x^2}+C.
$$

```text
>$showev('integrate(x/sqrt(1+x^2),x))
```

$$
\int {\frac{x}{\sqrt{x^2+1}}}{\;dx}=\sqrt{x^2+1}
$$

```text
>$ratsimp(diff(sqrt(1+x^2),x)-x/sqrt(1+x^2))
```

$$
0
$$

Pembahasan: substitusi u=1+x^2 dan du=2x dx.

### D.2 Mengapa integral tak tentu mengandung konstanta? Karena turunan

sembarang bilangan konstan sama dengan nol. Untuk integran yang sama, semua antiturunan pada interval yang sama berbeda hanya sebesar konstanta aditif.

## E. integral tentu dan aplikasi

### E.1 Definisi, jumlah Riemann, Teorema Dasar Kalkulus

$$
\int_a^b f(x)\,dx=\lim_{n\to\infty}\sum_{i=1}^{n}f(x_i^*)\,\Delta x,\quad \Delta x=\frac{b-a}{n}.
$$

Jika F'(x)=f(x) dan f kontinu di \[a,b\], maka:

$$
\int_a^b f(x)\,dx=F(b)-F(a).
$$

Integral tentu adalah LUAS BERTANDA. Untuk luas geometris, gunakan nilai mutlak integran atau selisih kurva atas dikurangi bawah.

### Contoh E1 - integral sin dan luas kurva

Soal: tentukan luas di bawah y=sin(x), 0\<=x\<=pi.

$$
\int_0^\pi\sin x\,dx=[-\cos x]_0^\pi=2.
$$

```text
>$showev('integrate(sin(x),x,0,%pi))
```

$$
\int_{0}^{\pi}{\sin x\;dx}=2
$$

```text
>integrate("sin(x)",0,pi)
```

```text
2
```

```text
>xplot=linspace(0,pi,200); yplot=sin(xplot);
>plot2d(xplot,yplot,>filled,fillcolor=lightgray); plot2d("sin(x)",0,pi,>add):
```

![Contoh E1 - integral sin dan luas kurva](../EMT/Images/TugasAplikom6Godalvo25030630094-077.png)

Pembahasan: integral eksak dan numerik seharusnya 2; karena sin(x)\>=0 pada \[0,pi\], luas geometris juga 2.

### Contoh E2 - integral fungsi ganjil

Soal: hitung integral x^3 dari -1 sampai 1.

$$
\int_{-1}^{1}x^3\,dx=0.
$$

```text
>$showev('integrate(x^3,x,-1,1))
```

$$
\int_{-1}^{1}{x^3\;dx}=0
$$

```text
>plot2d("x^3",-1.2,1.2):
```

![Contoh E2 - integral fungsi ganjil](../EMT/Images/TugasAplikom6Godalvo25030630094-079.png)

Pembahasan: bagian di bawah sumbu-x dan di atas sumbu-x mempunyai luas sama tetapi tanda berlawanan; hasil bersih nol.

### Contoh E3 - integral eksponensial

Soal: hitung integral exp(x) pada \[0,1\].

$$
\int_0^1 e^x\,dx=e-1.
$$

```text
>$showev('integrate(exp(x),x,0,1))
```

$$
\int_{0}^{1}{e^{x}\;dx}=e-1
$$

```text
>integrate("exp(x)",0,1)
```

```text
1.71828182846
```

```text
>plot2d("exp(x)",0,1):
```

![Contoh E3 - integral eksponensial](../EMT/Images/TugasAplikom6Godalvo25030630094-081.png)

Pembahasan: exp(x) positif; nilai kira-kira 1.718281828.

### Contoh E4 - integral rasional

Soal: tentukan integral 1/(1+x^2) pada \[0,1\].

$$
\int_0^1\frac{dx}{1+x^2}=\frac{\pi}{4}.
$$

```text
>$showev('integrate(1/(1+x^2),x,0,1))
```

$$
\int_{0}^{1}{\frac{1}{x^2+1}\;dx}=\frac{\pi}{4}
$$

```text
>romberg("1/(1+x^2)",0,1)
```

```text
0.785398163397
```

```text
>plot2d("1/(1+x^2)",0,1):
```

![Contoh E4 - integral rasional](../EMT/Images/TugasAplikom6Godalvo25030630094-083.png)

Pembahasan: karena antiturunannya atan(x), hasilnya pi/4.

### E.2 Jumlah Riemann kanan dan ketelitian numerik

Soal: hampiri integral x^2 dari 0 sampai 1 dengan n=10,100,1000.

$$
R_n=\frac1n\sum_{i=1}^{n}\left(\frac in\right)^2.
$$

$$
\int_0^1x^2\,dx=\frac13.
$$

```text
>nri=10; iri=1:nri; s10=sum((iri/nri)^2)/nri
```

```text
0.385
```

```text
>nri=100; iri=1:nri; s100=sum((iri/nri)^2)/nri
```

```text
0.33835
```

```text
>nri=1000; iri=1:nri; s1000=sum((iri/nri)^2)/nri
```

```text
0.3338335
```

```text
>s10, s100, s1000, 1/3
```

```text
0.385
0.33835
0.3338335
0.333333333333
```

```text
>plot2d("x^2",0,1):
```

![E.2 Jumlah Riemann kanan dan ketelitian numerik](../EMT/Images/TugasAplikom6Godalvo25030630094-084.png)

Pembahasan: jumlah persegi panjang kanan lebih besar dari 1/3 karena x^2 naik. Galat mengecil saat n meningkat.

### E.3 Luas daerah antara dua kurva

Soal: hitung luas daerah di antara y=2x (atas) dan y=x^2 (bawah) dari x=0 sampai x=2; kedua kurva berpotongan di 0 dan 2.

$$
L=\int_0^2(2x-x^2)\,dx=\frac43.
$$

```text
>$solve(2*x-x^2,x)
```

$$
\left[ x=0 , x=2 \right]
$$

```text
>$showev('integrate(2*x-x^2,x,0,2))
```

$$
\int_{0}^{2}{2\,x-x^2\;dx}=\frac{4}{3}
$$

```text
>plot2d(["2*x","x^2"],0,2,color=[blue,red]):
```

![E.3 Luas daerah antara dua kurva](../EMT/Images/TugasAplikom6Godalvo25030630094-087.png)

```text
>plot2d("2*x-x^2",0,2):
```

![E.3 Luas daerah antara dua kurva](../EMT/Images/TugasAplikom6Godalvo25030630094-088.png)

Pembahasan: gunakan atas-bawah, karena 2x\>=x^2 pada \[0,2\]. Hasil luas 4/3 satuan persegi.

### E.4 Volume benda putar (metode cakram)

Soal: putar daerah di bawah y=x pada 0\<=x\<=1 mengelilingi sumbu x. Tentukan volumenya.

$$
V=\pi\int_0^1 (x)^2\,dx=\frac{\pi}{3}.
$$

```text
>$showev('integrate(%pi*x^2,x,0,1))
```

$$
\pi\,\int_{0}^{1}{x^2\;dx}=\frac{\pi}{3}
$$

```text
>plot2d("x",0,1):
```

![E.4 Volume benda putar (metode cakram)](../EMT/Images/TugasAplikom6Godalvo25030630094-090.png)

Pembahasan: luas penampang tegak lurus sumbu putar A(x)=pi\*x^2.

### E.5 Nilai rata-rata fungsi

Soal: cari nilai rata-rata f(x)=x^2 pada \[0,2\].

$$
f_{\rm rata}=\frac{1}{2-0}\int_0^2x^2\,dx=\frac43.
$$

```text
>$showev('integrate(x^2,x,0,2)/2)
```

$$
\frac{\int_{0}^{2}{x^2\;dx}}{2}=\frac{4}{3}
$$

```text
>plot2d("x^2",0,2); plot2d("4/3",>add,color=red):
```

![E.5 Nilai rata-rata fungsi](../EMT/Images/TugasAplikom6Godalvo25030630094-092.png)

Pembahasan: garis horizontal 4/3 menandai tinggi rata-rata yang menghasilkan luas persegi panjang sama dengan luas kurva.

### E.6 Integral yang memerlukan pendekatan numerik

Soal: evaluasi I=integral exp(-x^2) dari 0 sampai 1.

$$
I=\int_0^1e^{-x^2}\,dx\approx 0.7468241328.
$$

```text
>$showev('integrate(exp(-x^2),x))
```

$$
\int {e^ {- x^2 }}{\;dx}=\frac{\sqrt{\pi}\,\mathrm{erf}\left(x  \right)}{2}
$$

```text
>romberg("exp(-x^2)",0,1)
```

```text
0.746824132814
```

```text
>integrate("exp(-x^2)",0,1)
```

```text
0.746824132812
```

```text
>plot2d("exp(-x^2)",0,1):
```

![E.6 Integral yang memerlukan pendekatan numerik](../EMT/Images/TugasAplikom6Godalvo25030630094-094.png)

Pembahasan: antiturunan bukan fungsi elementer, tetapi dapat dinyatakan melalui fungsi khusus erf. Romberg memberi hampiran.

### E.7 Panjang busur sebagai aplikasi integral tentu

Soal: cari panjang parabola y=x^2 dari x=-1 sampai 1.

$$
L=\int_{-1}^{1}\sqrt{1+4x^2}\,dx=\sqrt5+\frac12\operatorname{arsinh}(2).
$$

```text
>$showev('integrate(sqrt(1+4*x^2),x,-1,1))
```

$$
\int_{-1}^{1}{\sqrt{4\,x^2+1}\;dx}=\frac{{\rm asinh}\; 2+2\,\sqrt{5  }}{2}
$$

```text
>romberg("sqrt(1+4*x^2)",-1,1)
```

```text
2.95788571509
```

```text
>plot2d("x^2",-1,1):
```

![E.7 Panjang busur sebagai aplikasi integral tentu](../EMT/Images/TugasAplikom6Godalvo25030630094-096.png)

Pembahasan: panjang sekitar 2.957885715, lebih panjang dari jarak lurus dua ujung kurva yang bernilai 2.

### E.8 Sifat integral tentu

Linearitas. Untuk konstanta k, m dan fungsi yang terintegralkan di \[a,b\], berlaku

$$
\int_a^b(kf+mg)\,dx=k\int_a^b f\,dx+m\int_a^b g\,dx.
$$

Aditivitas terhadap interval dan perubahan urutan batas memberikan

$$
\int_a^c f\,dx=\int_a^b f\,dx+\int_b^c f\,dx,\qquad \int_b^a f\,dx=-\int_a^b f\,dx.
$$

```text
>$showev('integrate(x,x,0,1)+integrate(x,x,1,2))
```

$$
\int_{0}^{1}{x\;dx}+\frac{3}{2}=2
$$

```text
>$showev('integrate(x,x,0,2))
```

$$
\int_{0}^{2}{x\;dx}=2
$$

```text
>$showev('integrate(x,x,2,0))
```

$$
-\int_{0}^{2}{x\;dx}=-2
$$

Pembahasan: kedua perintah pertama bernilai 2, ketiga bernilai -2.

## F. barisan, deret, kekonvergenan, dan Taylor

### F.1 Pengertian barisan dan limit

Barisan adalah fungsi dengan domain bilangan asli. Suku ke-n ditulis a\_n. Barisan konvergen ke L jika untuk setiap epsilon\>0, semua suku dengan n cukup besar berjarak kurang dari epsilon dari L.

$$
\lim_{n\to\infty}a_n=L.
$$

### Contoh F1 - barisan harmonik a\_n=1/n

Soal: tampilkan 15 suku pertama dan limitnya.

$$
a_n=\frac1n,\qquad \lim_{n\to\infty}a_n=0.
$$

```text
>nb=1:15; ab=1/nb; ab
```

```text
[1,  0.5,  0.333333,  0.25,  0.2,  0.166667,  0.142857,  0.125,
0.111111,  0.1,  0.0909091,  0.0833333,  0.0769231,  0.0714286,
0.0666667]
```

```text
>$showev('limit(1/n,n,inf))
```

$$
\lim_{n\rightarrow \infty }{\frac{1}{n}}=0
$$

```text
>plot2d(nb,ab,>points):
```

![Contoh F1 - barisan harmonik a_n=1/n](../EMT/Images/TugasAplikom6Godalvo25030630094-101.png)

Pembahasan: semua a\_n positif, menurun, dan mendekati nol. Konvergensi BARISAN 1/n tidak berarti DERET jumlah(1/n) juga konvergen (deret harmonik justru divergen).

### Contoh F2 - barisan aritmetika dan jumlah berhingga

Soal: suku pertama 3, beda 2, n=10; hitung suku ke-10 dan S\_10.

$$
a_n=3+2(n-1),\qquad S_n=\frac n2(2a_1+(n-1)d).
$$

```text
>na=1:10; aa=3+2*(na-1); aa
```

```text
[3,  5,  7,  9,  11,  13,  15,  17,  19,  21]
```

```text
>aa[10], sum(aa)
```

```text
21
120
```

```text
>$factor(sum(3+2*(k-1),k,1,n))
```

$$
\sum_{k=1}^{n}{\left(2\,k+1\right)}
$$

```text
>plot2d(na,aa,>points):
```

![Contoh F2 - barisan aritmetika dan jumlah berhingga](../EMT/Images/TugasAplikom6Godalvo25030630094-103.png)

Pembahasan: a\_10=21, jumlah S\_10=120. Barisan aritmetika dengan d\>0 tidak mempunyai limit berhingga saat n-\>inf.

### Contoh F3 - barisan geometri dan jumlah parsial

Soal: a\_k=(1/2)^k, k=0,...,9. Hitung S\_10.

$$
S_n=\sum_{k=0}^{n-1}r^k=\frac{1-r^n}{1-r},\quad r\ne1.
$$

```text
>kg=0:9; ag=(1/2)^kg; ag
```

```text
[1,  0.5,  0.25,  0.125,  0.0625,  0.03125,  0.015625,  0.0078125,
0.00390625,  0.00195313]
```

```text
>sum(ag), (1-(1/2)^10)/(1-1/2)
```

```text
1.998046875
1.998046875
```

```text
>$factor(sum((1/2)^k,k,0,n-1))
```

$$
\sum_{k=0}^{n-1}{\frac{1}{2^{k}}}
$$

```text
>plot2d(kg,ag,>points):
```

![Contoh F3 - barisan geometri dan jumlah parsial](../EMT/Images/TugasAplikom6Godalvo25030630094-105.png)

Pembahasan: S\_10=1023/512, mendekati limit 2.

### F.2 Deret berhingga dan deret tak hingga

Deret sum(a\_k) konvergen jika barisan jumlah parsial S\_n=sum(k=1..n)a\_k mempunyai limit berhingga. Syarat perlu: jika sum(a\_k) konvergen maka a\_k-\>0; syarat ini tidak cukup untuk menjamin konvergensi.

### Contoh F4 - deret geometri tak hingga

Soal: hitung 1+1/2+1/4+... secara eksak.

$$
\sum_{k=0}^\infty\left(\frac12\right)^k=2.
$$

```text
>$limit((1-(1/2)^n)/(1-1/2),n,inf)
```

$$
2
$$

```text
>npar=1:20; spar=2*(1-(1/2)^npar);
>plot2d(npar,spar,>points); plot2d("2",>add,color=red):
```

![Contoh F4 - deret geometri tak hingga](../EMT/Images/TugasAplikom6Godalvo25030630094-107.png)

Pembahasan: deret geometri konvergen bila |r|\<1. Untuk |r|\>=1, deret geometri biasa tidak konvergen.

### Contoh F5 - uji deret p

Soal: bandingkan deret sum(1/k^2) dengan sum(1/k).

$$
\sum_{k=1}^{\infty}\frac1{k^p}\text{ konvergen jika }p>1\text{ dan divergen jika }p\le1.
$$

```text
>kh=1:500; sH=cumsum(1/kh); sP=cumsum(1/kh^2);
>sH[500], sP[500]
```

```text
6.79282342999
1.64293606551
```

```text
>plot2d(kh,sH); plot2d(kh,sP,>add,color=red):
```

![Contoh F5 - uji deret p](../EMT/Images/TugasAplikom6Godalvo25030630094-108.png)

Pembahasan: sum(1/k) meningkat tanpa batas (walaupun lambat). sum(1/k^2) mendekati pi^2/6, sekitar 1.644934.

### Contoh F6 - deret berselang-seling

Soal: jumlah parsial deret 1-1/2+1/3-1/4+...

$$
\sum_{k=1}^{\infty}\frac{(-1)^{k-1}}{k}=\ln2.
$$

```text
>ka=1:200; sa=cumsum((-1)^(ka-1)/ka);
>sa[20], sa[200], log(2)
```

```text
0.668771403175
0.690653430482
0.69314718056
```

```text
>plot2d(ka,sa,>points); plot2d("log(2)",>add,color=red):
```

![Contoh F6 - deret berselang-seling](../EMT/Images/TugasAplikom6Godalvo25030630094-109.png)

Pembahasan: jumlah parsial ganjil dan genap mengapit ln(2). Barisan nilai mutlak suku mengecil dan menuju nol (uji Leibniz).

### F.3 Barisan rekursif Fibonacci

Soal: hitung 12 suku pertama F\_1=F\_2=1 dan F\_n=F\_(n-1)+F\_(n-2).

$$
F_1=F_2=1,\quad F_n=F_{n-1}+F_{n-2}.
$$

```text
>fib=sequence("x[n-1]+x[n-2]",[1,1],12); fib
```

```text
[1,  1,  2,  3,  5,  8,  13,  21,  34,  55,  89,  144]
```

```text
>plot2d(1:12,fib,>points):
```

![F.3 Barisan rekursif Fibonacci](../EMT/Images/TugasAplikom6Godalvo25030630094-110.png)

Pembahasan: diperoleh 1,1,2,3,5,8,13,21,34,55,89,144. Rasio F\_(n+1)/F\_n mendekati (1+sqrt(5))/2.

```text
>$float((1+sqrt(5))/2)
```

$$
1.618033988749895
$$

```text
>fib[12]/fib[11]
```

```text
1.61797752809
```

### F.4 Iterasi numerik sebagai barisan

Soal: x\_(n+1)=cos(x\_n) dengan x\_0=1. Amati limitnya.

$$
x_{n+1}=\cos(x_n),\quad x_0=1.
$$

```text
>itercos=iterate("cos(x)",1,n=25); itercos
```

```text
[1,  0.540302,  0.857553,  0.65429,  0.79348,  0.701369,  0.76396,
0.722102,  0.750418,  0.731404,  0.744237,  0.735605,  0.741425,
0.737507,  0.740147,  0.738369,  0.739567,  0.73876,  0.739304,
0.738938,  0.739184,  0.739018,  0.73913,  0.739055,  0.739106,
0.739071]
```

```text
>plot2d(itercos,>points):
```

![F.4 Iterasi numerik sebagai barisan](../EMT/Images/TugasAplikom6Godalvo25030630094-112.png)

Pembahasan: iterasi menuju akar cos(x)=x, sekitar 0.739085. Nilai tersebut merupakan titik tetap yang stabil pada interval ini.

### F.5 Deret Taylor dan hampiran fungsi

Untuk fungsi yang cukup terdiferensialkan di sekitar x=a:

$$
f(x)=\sum_{k=0}^\infty\frac{f^{(k)}(a)}{k!}(x-a)^k
$$

jika sisa Taylor menuju nol. Polinom Taylor berorde m merupakan jumlah hingga sampai pangkat m.

### Contoh F7 - deret Taylor eksponensial di sekitar nol

Soal: bandingkan e^x dengan polinom Maclaurin orde 4.

$$
e^x\approx 1+x+\frac{x^2}{2}+\frac{x^3}{6}+\frac{x^4}{24}.
$$

```text
>$taylor(exp(x),x,0,4)
```

$$
\frac{x^4}{24}+\frac{x^3}{6}+\frac{x^2}{2}+x+1
$$

```text
>function Texp(x) := 1+x+x^2/2+x^3/6+x^4/24
>exp(1), Texp(1), abs(exp(1)-Texp(1))
```

```text
2.71828182846
2.70833333333
0.00994849512571
```

```text
>plot2d(["exp(x)","Texp(x)"],-1.5,1.5,color=[blue,red]):
```

![Contoh F7 - deret Taylor eksponensial di sekitar nol](../EMT/Images/TugasAplikom6Godalvo25030630094-114.png)

Pembahasan: di dekat 0 kurva bertumpuk; galat membesar ketika menjauh dari pusat pengembangan untuk orde tetap.

### Contoh F8 - deret Taylor sinus

Soal: hampiri sin(x) dengan polinom orde 5 di sekitar nol.

$$
\sin x\approx x-\frac{x^3}{3!}+\frac{x^5}{5!}.
$$

```text
>$taylor(sin(x),x,0,5)
```

$$
\frac{x^5}{120}-\frac{x^3}{6}+x
$$

```text
>function Tsin(x) := x-x^3/6+x^5/120
>sin(0.5), Tsin(0.5), abs(sin(0.5)-Tsin(0.5))
```

```text
0.479425538604
0.479427083333
1.54472913033e-06
```

```text
>plot2d(["sin(x)","Tsin(x)"],-2,2,color=[blue,red]):
```

![Contoh F8 - deret Taylor sinus](../EMT/Images/TugasAplikom6Godalvo25030630094-116.png)

Pembahasan: suku-suku ganjil mendominasi ekspansi sin(x); galat pada x=0.5 kecil karena x dekat pusat 0.

### F.6 Rangkuman tes konvergensi

Uji suku ke-n: bila lim(a\_n) != 0 maka deret pasti divergen. Uji p: sum(1/n^p) konvergen persis saat p\>1. Uji geometri: sum(r^n) konvergen persis saat |r|\<1. Uji Leibniz berlaku untuk besar suku yang monoton turun ke nol. Jangan menyimpulkan deret konvergen hanya dari a\_n-\>0.

## G. fungsi multivariabel

### G.1 Pengertian dan domain fungsi dua variabel

Fungsi f:D subset R^2 -\> R memetakan setiap titik (x,y) ke f(x,y). Grafiknya biasanya berupa permukaan z=f(x,y), sedangkan kurva level f(x,y)=c dapat digunakan untuk melihat kontur.

### Contoh G1 - paraboloid eliptik

Soal: definisikan f(x,y)=x^2+2y^2, evaluasi beberapa titik, tentukan nilai minimum global dan visualisasikan permukaannya.

$$
f(x,y)=x^2+2y^2\ge0.
$$

```text
>function fm1(x,y) := x^2+2*y^2
>fm1(0,0), fm1(1,2), fm1(-1,2)
```

```text
0
9
9
```

```text
>fm1(-2:2,1)
```

```text
[6,  3,  2,  3,  6]
```

```text
>plot3d("x^2+2*y^2",r=2,>hue,>contour):
```

![Contoh G1 - paraboloid eliptik](../EMT/Images/TugasAplikom6Godalvo25030630094-117.png)

Pembahasan: f(0,0)=0 minimum global; f(1,2)=f(-1,2)=9. Kurva level x^2+2y^2=c adalah elips untuk c\>0.

### Contoh G2 - permukaan pelana

Soal: visualisasikan g(x,y)=x^2-y^2.

$$
g(x,y)=x^2-y^2.
$$

```text
>function fm2(x,y) := x^2-y^2
>fm2(1,0), fm2(0,1), fm2(0,0)
```

```text
1
-1
0
```

```text
>fm2(-2:2,1)
```

```text
[3,  0,  -1,  0,  3]
```

```text
>plot3d("x^2-y^2",r=2,>hue,>contour):
```

![Contoh G2 - permukaan pelana](../EMT/Images/TugasAplikom6Godalvo25030630094-118.png)

Pembahasan: titik (0,0) adalah titik pelana (bukan ekstrem), karena g(x,0)\>=0 namun g(0,y)\<=0.

### Contoh G3 - fungsi eksponensial dua variabel

Soal: evaluasi dan plot h(x,y)=exp(-x^2-y^2).

$$
h(x,y)=e^{-(x^2+y^2)},\qquad 0<h(x,y)\le1.
$$

```text
>function fm3(x,y) := exp(-x^2-y^2)
>fm3(0,0), fm3(1,0), fm3(1,1)
```

```text
1
0.367879441171
0.135335283237
```

```text
>fm3(0:3,0)
```

```text
[1,  0.367879,  0.0183156,  0.00012341]
```

```text
>plot3d("exp(-x^2-y^2)",r=2,>hue,>contour):
```

![Contoh G3 - fungsi eksponensial dua variabel](../EMT/Images/TugasAplikom6Godalvo25030630094-119.png)

Pembahasan: maksimum global h(0,0)=1. Semakin jauh dari asal, nilai h mendekati nol dari atas.

### Contoh G4 - logaritma radial

Soal: kaji k(x,y)=log(1+x^2+y^2).

$$
k(x,y)=\ln(1+x^2+y^2).
$$

```text
>function fm4(x,y) := log(1+x^2+y^2)
>fm4(0,0), fm4(1,0), fm4(1,1)
```

```text
0
0.69314718056
1.09861228867
```

```text
>fm4(0:4,1)
```

```text
[0.693147,  1.09861,  1.79176,  2.3979,  2.89037]
```

```text
>plot3d("log(1+x^2+y^2)",r=2,>hue,>contour):
```

![Contoh G4 - logaritma radial](../EMT/Images/TugasAplikom6Godalvo25030630094-120.png)

Pembahasan: domain semua R^2, nilai minimum 0 di asal, kurva-kurva level positif berupa lingkaran.

### Contoh G5 - fungsi aljabar campuran

Soal: evaluasi f(x,y)=x^2y+sin(xy) dan plot grafik.

$$
m(x,y)=x^2y+\sin(xy).
$$

```text
>function fm5(x,y) := x^2*y+sin(x*y)
>fm5(1,0), fm5(1,1), fm5(2,1)
```

```text
0
1.84147098481
4.90929742683
```

```text
>fm5(0:3,1)
```

```text
[0,  1.84147,  4.9093,  9.14112]
```

```text
>plot3d("x^2*y+sin(x*y)",r=1.5,>hue,>contour):
```

![Contoh G5 - fungsi aljabar campuran](../EMT/Images/TugasAplikom6Godalvo25030630094-121.png)

Pembahasan: pengaruh x dan y saling terkait melalui hasil kali xy, sehingga perubahan terhadap salah satu variabel dipengaruhi nilai variabel lain.

### G.2 Limit fungsi dua variabel

Limit dua variabel harus sama untuk SEMUA lintasan menuju titik.

Soal: teliti (x^2-y^2)/(x^2+y^2) di (0,0). Sepanjang y=0 nilainya 1; sepanjang x=0 nilainya -1. Karena dua lintasan berbeda hasil, limit bersama tidak ada.

$$
\lim_{(x,y)\to(0,0)}\frac{x^2-y^2}{x^2+y^2}\text{ tidak ada.}
$$

```text
>function flintas1(t) := (t^2-0)/(t^2+0)
>function flintas2(t) := (0-t^2)/(0+t^2)
>flintas1(0.5), flintas2(0.5)
```

```text
1
-1
```

```text
>plot2d(none,-2,2,-1.5,1.5); plot2d("1",-2,2,>add); plot2d("-1",-2,2,>add,color=red):
```

![G.2 Limit fungsi dua variabel](../EMT/Images/TugasAplikom6Godalvo25030630094-122.png)

Pembahasan: titik (0,0) dikeluarkan dari domain fungsi. Grafik membandingkan nilai fungsi di lintasan y=0 dan x=0.

### G.3 Turunan parsial dan gradien

Untuk f(x,y), turunan parsial terhadap x memperlakukan y sebagai konstanta, begitu juga sebaliknya.

$$
f_x=\frac{\partial f}{\partial x},\quad f_y=\frac{\partial f}{\partial y},\quad \nabla f=(f_x,f_y).
$$

### Contoh G6 - turunan parsial simbolik

Soal: turunkan m(x,y)=x^2y+sin(xy), hitung gradien di (1,1).

$$
m_x=2xy+y\cos(xy),\quad m_y=x^2+x\cos(xy).
$$

```text
>$diff(x^2*y+sin(x*y),x)
```

$$
y\,\cos \left(x\,y\right)+2\,x\,y
$$

```text
>$diff(x^2*y+sin(x*y),y)
```

$$
x\,\cos \left(x\,y\right)+x^2
$$

```text
>$diff(diff(x^2*y+sin(x*y),x),y)
```

$$
-x\,y\,\sin \left(x\,y\right)+\cos \left(x\,y\right)+2\,x
$$

```text
>$diff(diff(x^2*y+sin(x*y),y),x)
```

$$
-x\,y\,\sin \left(x\,y\right)+\cos \left(x\,y\right)+2\,x
$$

```text
>2+cos(1), 1+cos(1)
```

```text
2.54030230587
1.54030230587
```

Pembahasan: gradien di (1,1)=(2+cos 1,1+cos 1). Kedua turunan campuran sama karena fungsi mulus.

### G.4 Bidang singgung permukaan

Soal: bidang singgung z=x^2+2y^2 di (x0,y0)=(1,1).

$$
z=f(1,1)+f_x(1,1)(x-1)+f_y(1,1)(y-1).
$$

$$
z=3+2(x-1)+4(y-1)=2x+4y-3.
$$

```text
>$diff(x^2+2*y^2,x)
```

$$
2\,x
$$

```text
>$diff(x^2+2*y^2,y)
```

$$
4\,y
$$

```text
>plot3d("x^2+2*y^2",a=0,b=2,c=0,d=2,>hue):
```

![G.4 Bidang singgung permukaan](../EMT/Images/TugasAplikom6Godalvo25030630094-129.png)

```text
>plot3d("2*x+4*y-3",a=0,b=2,c=0,d=2,>hue):
```

![G.4 Bidang singgung permukaan](../EMT/Images/TugasAplikom6Godalvo25030630094-130.png)

Pembahasan: gradien parsial di (1,1)=(2,4), nilai z=3. Bidang singgung memberikan hampiran linear di sekitar titik.

### G.5 Titik kritis dan Hessian sederhana

Soal: klasifikasikan f(x,y)=x^2+2y^2 dan g(x,y)=x^2-y^2.

$$
D=f_{xx}f_{yy}-(f_{xy})^2.
$$

```text
>$diff(x^2+2*y^2,x,2)
```

$$
2
$$

```text
>$diff(x^2+2*y^2,y,2)
```

$$
4
$$

```text
>$diff(x^2-y^2,x,2)
```

$$
2
$$

```text
>$diff(x^2-y^2,y,2)
```

$$
-2
$$

Pembahasan: untuk f, D=2\*4=8\>0 dan fxx=2\>0 =\> minimum. Untuk g, D=2\*(-2)=-4\<0 =\> titik pelana. Kedua titik di asal.

### G.6 Integral lipat dua di daerah persegi panjang

Soal: integral lipat dua (x+y) pada 0\<=x\<=2, 0\<=y\<=1.

$$
\int_0^2\int_0^1(x+y)\,dy\,dx=3.
$$

```text
>$showev('integrate(integrate(x+y,y,0,1),x,0,2))
```

$$
\frac{\int_{0}^{2}{2\,x+1\;dx}}{2}=3
$$

```text
>plot3d("x+y",a=0,b=2,c=0,d=1,>hue):
```

![G.6 Integral lipat dua di daerah persegi panjang](../EMT/Images/TugasAplikom6Godalvo25030630094-136.png)

Pembahasan: integral dalam menghasilkan x+1/2; integral luar menghasilkan 3. Ini volume bertanda di bawah z=x+y.

### G.7 Integral ganda dalam koordinat polar

Soal: hitung integral (x^2+y^2) di cakram satuan D. Substitusi x=r cos(t), y=r sin(t), Jacobian = r.

$$
\iint_D(x^2+y^2)\,dA=\int_0^{2\pi}\int_0^1r^3\,dr\,dt=\frac\pi2.
$$

```text
>$showev('integrate(integrate(r^3,r,0,1),t,0,2*%pi))
```

$$
\frac{\pi}{2}=\frac{\pi}{2}
$$

Pembahasan: batas cakram adalah 0\<=r\<=1, 0\<=t\<=2pi. Faktor Jacobian r wajib disertakan agar hasil benar.

### G.8 Aplikasi model volume dan optimasi dua variabel

Soal: volume di bawah permukaan z=4-x-y di atas bujur sangkar 0\<=x\<=1, 0\<=y\<=1.

$$
V=\int_0^1\int_0^1(4-x-y)\,dy\,dx=3.
$$

```text
>$showev('integrate(integrate(4-x-y,y,0,1),x,0,1))
```

$$
-\frac{\int_{0}^{1}{2\,x-7\;dx}}{2}=3
$$

```text
>plot3d("4-x-y",a=0,b=1,c=0,d=1,>hue):
```

![G.8 Aplikasi model volume dan optimasi dua variabel](../EMT/Images/TugasAplikom6Godalvo25030630094-139.png)

Pembahasan: tinggi z\>=2 di seluruh daerah, maka volume geometris sama dengan nilai integral 3. Untuk fungsi yang berubah tanda, perlu memisahkan daerah sebelum menafsirkan volume geometris.

## H. pengayaan: kurva parametrik, sikloid, dan kurvatur

Bagian ini mengembangkan contoh aplikasi integral dan turunan pada EMT4Kalkulus.pdf, termasuk panjang busur dan kelengkungan.

### H.1 Panjang kurva parametrik

Untuk x=x(t), y=y(t), a\<=t\<=b:

$$
L=\int_a^b\sqrt{\bigl(x'(t)\bigr)^2+\bigl(y'(t)\bigr)^2}\,dt.
$$

### Contoh H1 - lingkaran

Soal: cari panjang kurva x=2cos t, y=2sin t untuk 0\<=t\<=2pi.

$$
L=\int_0^{2\pi}\sqrt{(-2\sin t)^2+(2\cos t)^2}\,dt=4\pi.
$$

```text
>$trigsimp(diff(2*cos(t),t)^2+diff(2*sin(t),t)^2)
```

$$
4
$$

```text
>$showev('integrate(2,t,0,2*%pi))
```

$$
4\,\pi=4\,\pi
$$

```text
>tc=linspace(0,2*pi,300); plot2d(2*cos(tc),2*sin(tc),square=1):
```

![Contoh H1 - lingkaran](../EMT/Images/TugasAplikom6Godalvo25030630094-142.png)

Pembahasan: elemen panjang busur =2 dt; keliling lingkaran berjari-jari 2 adalah 2pi\*2=4pi.

### H.2 Sikloid

Sikloid adalah lintasan titik pada tepi roda berjari-jari r yang menggelinding tanpa slip.

$$
x(t)=r(t-\sin t),\quad y(t)=r(1-\cos t).
$$

Soal: cari panjang satu lengkungan ketika r=1, 0\<=t\<=2pi.

$$
L=\int_0^{2\pi}2\sin(t/2)\,dt=8.
$$

```text
>function sikx(t) := t-sin(t)
>function siky(t) := 1-cos(t)
>ts=linspace(0,2*pi,350)
```

```text
[0,  0.017952,  0.0359039,  0.0538559,  0.0718078,  0.0897598,
0.107712,  0.125664,  0.143616,  0.161568,  0.17952,  0.197472,
0.215423,  0.233375,  0.251327,  0.269279,  0.287231,  0.305183,
0.323135,  0.341087,  0.359039,  0.376991,  0.394943,  0.412895,
0.430847,  0.448799,  0.466751,  0.484703,  0.502655,  0.520607,
0.538559,  0.556511,  0.574463,  0.592415,  0.610367,  0.628319,
0.64627,  0.664222,  0.682174,  0.700126,  0.718078,  0.73603,
0.753982,  0.771934,  0.789886,  0.807838,  0.82579,  0.843742,
0.861694,  0.879646,  0.897598,  0.91555,  0.933502,  0.951454,
0.969406,  0.987358,  1.00531,  1.02326,  1.04121,  1.05917,  1.07712,
1.09507,  1.11302,  1.13097,  1.14893,  1.16688,  1.18483,  1.20278,
1.22073,  1.23869,  1.25664,  1.27459,  1.29254,  1.31049,  1.32844,
1.3464,  1.36435,  1.3823,  1.40025,  1.4182,  1.43616,  1.45411,
1.47206,  1.49001,  1.50796,  1.52592,  1.54387,  1.56182,  1.57977,
1.59772,  1.61568,  1.63363,  1.65158,  1.66953,  1.68748,  1.70544,
1.72339,  1.74134,  1.75929,  1.77724,  1.7952,  1.81315,  1.8311,
1.84905,  1.867,  1.88496,  1.90291,  1.92086,  1.93881,  1.95676,
1.97472,  1.99267,  2.01062,  2.02857,  2.04652,  2.06448,  2.08243,
2.10038,  2.11833,  2.13628,  2.15423,  2.17219,  2.19014,  2.20809,
2.22604,  2.24399,  2.26195,  2.2799,  2.29785,  2.3158,  2.33375,
 ... ]
```

```text
>plot2d(sikx(ts),siky(ts),square=1):
```

![H.2 Sikloid](../EMT/Images/TugasAplikom6Godalvo25030630094-143.png)

```text
>$showev('integrate(2*sin(t/2),t,0,2*%pi))
```

$$
2\,\int_{0}^{2\,\pi}{\sin \left(\frac{t}{2}\right)\;dt}=8
$$

```text
>romberg("2*sin(x/2)",0,2*pi)
```

```text
8
```

Pembahasan: pada 0\<=t\<=2pi, sin(t/2)\>=0; panjang satu lengkungan sikloid untuk jari-jari r adalah 8r.

### H.3 Kelengkungan grafik y=f(x)

$$
\kappa(x)=\frac{|f''(x)|}{(1+[f'(x)]^2)^{3/2}}.
$$

Jari-jari lingkaran oskulasi: R=1/kappa bila kappa!=0.

Soal: temukan kurvatur parabola y=x^2 pada x=0 dan x=1.

$$
\kappa(x)=\frac{2}{(1+4x^2)^{3/2}}.
$$

```text
>$diff(x^2,x)
```

$$
2\,x
$$

```text
>$diff(x^2,x,2)
```

$$
2
$$

```text
>function kpar(x) := 2/(1+4*x^2)^(3/2)
>kpar(0), kpar(1), 1/kpar(0)
```

```text
2
0.1788854382
0.5
```

```text
>plot2d(["x^2","kpar(x)"],-2,2,color=[blue,red]):
```

![H.3 Kelengkungan grafik y=f(x)](../EMT/Images/TugasAplikom6Godalvo25030630094-147.png)

Pembahasan: kappa(0)=2 (radius oskulasi 1/2); kappa(1)=2/(5sqrt5), lebih kecil karena parabola lebih landai.

### H.4 Panjang busur hampiran dari ruas garis

Panjang kurva dapat dihampiri dengan garis poligonal dari titik-titik berurutan pada y=x^2 di \[-1,1\].

$$
L_n=\sum_{i=1}^n\sqrt{(\Delta x_i)^2+(\Delta y_i)^2}.
$$

```text
>xp=linspace(-1,1,101); yp=xp^2;
>deltaX=xp[2:cols(xp)]-xp[1:cols(xp)-1];
>deltaY=yp[2:cols(yp)]-yp[1:cols(yp)-1];
>sum(sqrt(deltaX^2+deltaY^2))
```

```text
2.95782726121
```

```text
>romberg("sqrt(1+4*x^2)",-1,1)
```

```text
2.95788571509
```

```text
>plot2d(xp,yp):
```

![H.4 Panjang busur hampiran dari ruas garis](../EMT/Images/TugasAplikom6Godalvo25030630094-148.png)

Pembahasan: panjang poligonal tidak melebihi panjang kurva halus, dan membaik ketika banyak partisi bertambah.

## I. rangkuman hasil, validasi, dan referensi

### I.1 Hasil acuan untuk memeriksa keluaran EMT

(A) Fungsi f(x)=x^3-3x memiliki akar 0,+/-sqrt(3). (B) Limit (x^2-4)/(x-2) di 2 adalah 4. (C) Turunan x^3-3x ialah 3x^2-3. (D) Integral (3x^2-4x+5) dx = x^3-2x^2+5x+C. (E) Integral 0..pi dari sin x adalah 2. (F) Jumlah 10 suku aritmetika (3,5,...,21) = 120. (G) Integral lipat (x+y) di \[0,2\]x\[0,1\] = 3. (H) Keliling lingkaran radius 2 = 4pi.

### I.2 Pemeriksaan silang dengan perintah EMT

```text
>$limit((x^2-4)/(x-2),x,2)
```

$$
4
$$

```text
>$diff(x^3-3*x,x)
```

$$
3\,x^2-3
$$

```text
>$integrate(3*x^2-4*x+5,x)
```

$$
x^3-2\,x^2+5\,x
$$

```text
>$integrate(sin(x),x,0,%pi)
```

$$
2
$$

```text
>$integrate(integrate(x+y,y,0,1),x,0,2)
```

$$
3
$$

Pembahasan: kelima perintah mengulang jawaban analitik pada bagian terdahulu. Beri perhatian pada konstanta integrasi.

### I.3 Sumber pembelajaran

1. EMT4Kalkulus.en, notebook contoh yang dilampirkan pada tugas.

2. EMT4Kalkulus.pdf, bahan kuliah Kalkulus dengan EMT (62 halaman).

3. ketentuan kegiatan belajar menggunakan EMT.

4. Dokumentasi resmi Euler Math Toolbox: euler-math-toolbox.de. Seluruh soal pengayaan disajikan sebagai contoh latihan kalkulus standar; tidak diklaim sebagai kutipan soal dari buku tertentu.

