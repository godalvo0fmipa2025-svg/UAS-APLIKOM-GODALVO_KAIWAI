# Geometri dengan Euler Math Toolbox

**Tugas 7 · Aplikasi Komputer**  
Godalvo Hendrison Kaiwai · NIM 25030630094 · Matematika F, Universitas Negeri Yogyakarta

Menghubungkan konstruksi gambar dengan perhitungan koordinat. Pembahasan mencakup segitiga, lingkaran, irisan kerucut, dan jarak pada permukaan bumi.

[Buka PDF](../docs/TugasAplikom7Godalvo25030630094.pdf) · [Notebook EMT](../EMT/TugasAplikom7Godalvo25030630094.en) · [Sumber LaTeX](../LaTeX/TugasAplikom7Godalvo25030630094.tex)

## Visualisasi dan Perhitungan Geometri dengan EMT

Euler menyediakan beberapa fungsi untuk melakukan visualisasi dan perhitungan geometri, baik secara numerik maupun analitik (seperti biasanya tentunya, menggunakan Maxima). Fungsi-fungsi untuk visualisasi dan perhitungan geometri tersebut disimpan di dalam file program "geometry.e", sehingga file tersebut harus dipanggil sebelum menggunakan fungsi-fungsi atau perintah-perintah untuk geometri.

```text
>load geometry
```

```text
Numerical and symbolic geometry.
```

Keluaran berikut dihasilkan EMT saat perintah pustaka dijalankan.

### Tujuan pembelajaran

Notebook ini merupakan pengembangan EMT4Geometry.en berdasarkan Panduan Tugas, modul EMT4Geometri, serta fungsi pada pustaka geometry.e. Materi mencakup geometri numerik, komputasi simbolik dengan Maxima, pembuktian rumus, visualisasi 2D/3D, dan penyelesaian latihan.

### Ringkasan teori dasar

1. Jarak A(x1,y1) dan B(x2,y2):

$$
AB=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2}.
$$

2. Titik tengah ruas AB:

$$
M=\left(\frac{x_1+x_2}{2},\frac{y_1+y_2}{2}\right).
$$

3. Garis ax+by=c mempunyai vektor normal (a,b) dan vektor arah (b,-a). Dua garis saling tegak lurus jika hasil kali titik vektor arah nol. Garis sumbu AB melalui titik tengah AB dan tegak lurus AB.

4. Luas segitiga ABC:

$$
L=\frac12\left|(x_B-x_A)(y_C-y_A)-(y_B-y_A)(x_C-x_A)\right|.
$$

5. Rumus Heron untuk sisi a,b,c dan semikeliling s:

$$
L=\sqrt{s(s-a)(s-b)(s-c)},\quad s=(a+b+c)/2.
$$

6. Lingkaran pusat (h,k) jari-jari r:

$$
(x-h)^2+(y-k)^2=r^2.
$$

Luas = pi\*r^2 dan keliling = 2\*pi\*r.

7. Pusat lingkaran luar adalah perpotongan garis-garis sumbu sisi. Pusat lingkaran dalam adalah perpotongan garis-garis bagi sudut. Jari-jari lingkaran dalam memenuhi r=L/s.

8. Parabola: tempat kedudukan titik yang berjarak sama ke fokus dan garis arah (direktriks). Untuk fokus (0,p), direktriks y=-p:

$$
y=\frac{x^2}{4p}.
$$

9. Elips: jumlah jarak titik ke dua fokus = 2a, dengan c^2=a^2-b^2. Hiperbola: nilai mutlak selisih jarak ke dua fokus = 2a, dengan c^2=a^2+b^2. Keduanya memiliki dua fokus dan sumbu simetri.

10. Untuk segitiga bukan sama sisi, ortosenter H, titik berat G, dan pusat lingkaran luar O terletak pada garis Euler, dengan GH=2\*GO.

### Keterangan notasi dan hasil

Perintah \>... menghitung secara numerik di EMT; simbol &=, \$..., dan perintah awalan & memanfaatkan Maxima untuk hasil eksak. Perintah plotPoint, plotLine, plotSegment, plotCircle menambahkan gambar. Hasil desimal dapat memiliki galat pembulatan; nilai eksak dan verifikasi rumus disertakan pada bagian penyelesaian latihan.

### Fungsi-fungsi Geometri

Fungsi-fungsi untuk Menggambar Objek Geometri:

```text
defaultd:=textheight()*1.5: nilai asli untuk parameter d
```

```text
setPlotrange(x1,x2,y1,y2): menentukan rentang x dan y pada bidang
```

koordinat

```text
setPlotRange(r): pusat bidang koordinat (0,0) dan batas-batas
```

sumbu-x dan y adalah -r sd r

```text
plotPoint (P, "P"): menggambar titik P dan diberi label "P"
```

```text
plotSegment (A,B, "AB", d): menggambar ruas garis AB, diberi label
```

"AB" sejauh d

```text
plotLine (g, "g", d): menggambar garis g diberi label "g" sejauh d
```

```text
plotCircle (c,"c",v,d): Menggambar lingkaran c dan diberi label "c"
```

```text
plotLabel (label, P, V, d): menuliskan label pada posisi P
```

Fungsi-fungsi Geometri Analitik (numerik maupun simbolik):

```text
turn(v, phi): memutar vektor v sejauh phi
```

```text
turnLeft(v):   memutar vektor v ke kiri
```

```text
turnRight(v):  memutar vektor v ke kanan
```

```text
normalize(v): normal vektor v
```

```text
crossProduct(v, w): hasil kali silang vektorv dan w.
```

```text
lineThrough(A, B): garis melalui A dan B, hasilnya [a,b,c] sdh.
```

ax+by=c.

```text
lineWithDirection(A,v): garis melalui A searah vektor v
```

```text
getLineDirection(g): vektor arah (gradien) garis g
```

```text
getNormal(g): vektor normal (tegak lurus) garis g
```

```text
getPointOnLine(g):  titik pada garis g
```

```text
perpendicular(A, g):  garis melalui A tegak lurus garis g
```

```text
parallel (A, g):  garis melalui A sejajar garis g
```

```text
lineIntersection(g, h):  titik potong garis g dan h
```

```text
projectToLine(A, g):   proyeksi titik A pada garis g
```

```text
distance(A, B):  jarak titik A dan B
```

```text
distanceSquared(A, B):  kuadrat jarak A dan B
```

```text
quadrance(A, B): kuadrat jarak A dan B
```

```text
areaTriangle(A, B, C):  luas segitiga ABC
```

```text
computeAngle(A, B, C):   besar sudut <ABC
```

```text
angleBisector(A, B, C): garis bagi sudut <ABC
```

```text
circleWithCenter (A, r): lingkaran dengan pusat A dan jari-jari r
```

```text
getCircleCenter(c):  pusat lingkaran c
```

```text
getCircleRadius(c):  jari-jari lingkaran c
```

```text
circleThrough(A,B,C):  lingkaran melalui A, B, C
```

```text
middlePerpendicular(A, B): garis sumbu ruas AB
```

```text
lineCircleIntersections(g, c): titik potong garis g dan lingkran c
```

```text
circleCircleIntersections (c1, c2):  titik potong lingkaran c1 dan
```

c2

```text
planeThrough(A, B, C):  bidang melalui titik A, B, C
```

Fungsi-fungsi Khusus Untuk Geometri Simbolik:

```text
getLineEquation (g,x,y): persamaan garis g dinyatakan dalam x dan y
```

```text
getHesseForm (g,x,y,A): bentuk Hesse garis g dinyatakan dalam x dan
```

y dengan titik A pada

```text
sisi positif (kanan/atas) garis
```

```text
quad(A,B): kuadrat jarak AB
```

```text
spread(a,b,c): Spread segitiga dengan panjang sisi-sisi a,b,c, yakni
```

sin(alpha)^2 dengan

```text
alpha sudut yang menghadap sisi a.
```

```text
crosslaw(a,b,c,sa): persamaan 3 quads dan 1 spread pada segitiga
```

dengan panjang sisi a, b, c.

```text
triplespread(sa,sb,sc): persamaan 3 spread sa,sb,sc yang memebntuk
```

suatu segitiga

```text
doublespread(sa): Spread sudut rangkap Spread 2*phi, dengan
```

sa=sin(phi)^2 spread a.

### Contoh 1: Luas, Lingkaran Luar, Lingkaran Dalam Segitiga

Untuk menggambar objek-objek geometri, langkah pertama adalah menentukan rentang sumbu-sumbu koordinat. Semua objek geometri akan digambar pada satu bidang koordinat, sampai didefinisikan bidang koordinat yang baru.

```text
>setPlotRange(-0.5,2.5,-0.5,2.5); // mendefinisikan bidang koordinat baru 
```

Sekarang tentukan tiga titik sudut segitiga dan gambarkan.

```text
>A=[1,0]; plotPoint(A,"A"); // definisi dan gambar tiga titik
>B=[0,1]; plotPoint(B,"B");
>C=[2,2]; plotPoint(C,"C");
```

Selanjutnya gambarkan ketiga ruas garis yang menjadi sisi segitiga.

```text
>plotSegment(A,B,"c"); // c=AB
>plotSegment(B,C,"a"); // a=BC
>plotSegment(A,C,"b"); // b=AC
```

Pustaka geometri menyediakan fungsi untuk membentuk garis dan lingkaran. Garis direpresentasikan sebagai \[a,b,c\], yaitu persamaan ax+by=c.

```text
>lineThrough(B,C) // garis yang melalui B dan C
```

```text
[-1,  2,  2]
```

Tentukan garis melalui A yang tegak lurus BC.

```text
>h=perpendicular(A,lineThrough(B,C)); // garis h tegak lurus BC melalui A
```

Cari titik perpotongan garis tersebut dengan BC.

```text
>D=lineIntersection(h,lineThrough(B,C)); // D adalah titik potong h dan BC
```

Gambarkan hasil konstruksi.

```text
>plotPoint(D,value=1); // koordinat D ditampilkan
>aspect(1); plotSegment(A,D): // tampilkan semua gambar hasil plot...()
```

![Contoh 1: Luas, Lingkaran Luar, Lingkaran Dalam Segitiga](../EMT/Images/TugasAplikom7Godalvo25030630094-001.png)

Hitung luas ABC:

$$
L_{\triangle ABC}= \frac{1}{2}AD.BC.
$$

```text
>norm(A-D)*norm(B-C)/2 // AD=norm(A-D), BC=norm(B-C)
```

```text
1.5
```

Bandingkan hasilnya dengan rumus luas berdasarkan determinan.

```text
>areaTriangle(A,B,C) // hitung luas segitiga langusng dengan fungsi
```

```text
1.5
```

Cara lain menghitung luas segitigas ABC:

```text
>distance(A,D)*distance(B,C)/2
```

```text
1.5
```

Hitung besar sudut di titik C.

```text
>degprint(computeAngle(B,C,A))
```

```text
36°52'11.63''
```

Selanjutnya konstruksikan lingkaran luar segitiga.

```text
>c=circleThrough(A,B,C); // lingkaran luar segitiga ABC
>R=getCircleRadius(c); // jari2 lingkaran luar 
>O=getCircleCenter(c); // titik pusat lingkaran c 
>plotPoint(O,"O"); // gambar titik "O"
>plotCircle(c,"Lingkaran luar segitiga ABC"):
```

![Contoh 1: Luas, Lingkaran Luar, Lingkaran Dalam Segitiga](../EMT/Images/TugasAplikom7Godalvo25030630094-002.png)

Tampilkan koordinat titik pusat dan jari-jari lingkaran luar.

```text
>O, R
```

```text
[1.16667,  1.16667]
1.17851130198
```

Sekarang akan digambar lingkaran dalam segitiga ABC. Titik pusat lingkaran dalam adalah titik potong garis-garis bagi sudut.

```text
>l=angleBisector(A,C,B); // garis bagi <ACB
>g=angleBisector(C,A,B); // garis bagi <CAB
>P=lineIntersection(l,g) // titik potong kedua garis bagi sudut
```

```text
[0.86038,  0.86038]
```

Tambahkan semua objek tersebut pada bidang gambar.

```text
>color(5); plotLine(l); plotLine(g); color(1); // gambar kedua garis bagi sudut
>plotPoint(P,"P"); // gambar titik potongnya
>r=norm(P-projectToLine(P,lineThrough(A,B))) // jari-jari lingkaran dalam
```

```text
0.509653732104
```

```text
>plotCircle(circleWithCenter(P,r),"Lingkaran dalam segitiga ABC"): // gambar lingkaran dalam
```

![Contoh 1: Luas, Lingkaran Luar, Lingkaran Dalam Segitiga](../EMT/Images/TugasAplikom7Godalvo25030630094-003.png)

### Latihan

1. Tentukan ketiga titik singgung lingkaran dalam dengan sisi-sisi segitiga ABC.

2. Gambar segitiga dengan titik-titik sudut ketiga titik singgung tersebut. Merupakan segitiga apakah itu?

3. Hitung luas segitiga tersebut.

4. Tunjukkan bahwa garis bagi sudut yang ke tiga juga melalui titik pusat lingkaran dalam.

5. Gambar jari-jari lingkaran dalam.

6. Hitung luas lingkaran luar dan luas lingkaran dalam segitiga ABC. Adakah hubungan antara luas kedua lingkaran tersebut dengan luas segitiga ABC?

### Penyelesaian lengkap Latihan 1

Data: A=(1,0), B=(0,1), C=(2,2). Dari contoh sebelumnya diperoleh pusat lingkaran dalam P=((2+sqrt(10))/6,(2+sqrt(10))/6). Ketiga titik singgung merupakan proyeksi tegak lurus P ke sisi.

```text
>TS__AB=projectToLine(P,lineThrough(A,B));
>TS__BC=projectToLine(P,lineThrough(B,C));
>TS__CA=projectToLine(P,lineThrough(C,A));
>TS__AB, TS__BC, TS__CA
```

```text
[0.5,  0.5]
[0.632456,  1.31623]
[1.31623,  0.632456]
```

Koordinat eksak ketiga titik singgung diperoleh dari proyeksi.

$$
T_{AB}=\left(\tfrac12,\tfrac12\right),\qquad T_{BC}=\left(\tfrac{\sqrt{10}}5,1+\tfrac{\sqrt{10}}{10}\right).
$$

$$
T_{CA}=\left(1+\tfrac{\sqrt{10}}{10},\tfrac{\sqrt{10}}5\right).
$$

Setiap titik dapat diperiksa dengan substitusi ke persamaan garis sisinya.

Gambar 1:

segitiga ABC, lingkaran dalam, dan segitiga yang titik-titik sudutnya adalah ketiga titik singgung.

```text
>setPlotRange(-0.6,2.6,-0.6,2.6);
>plotSegment(A,B,"AB"); plotSegment(B,C,"BC"); plotSegment(C,A,"CA");
>plotCircle(circleWithCenter(P,r),"Lingkaran dalam");
>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); plotPoint(P,"P");
>plotPoint(TS__AB,"T1"); plotPoint(TS__BC,"T2"); plotPoint(TS__CA,"T3");
>plotSegment(TS__AB,TS__BC); plotSegment(TS__BC,TS__CA); plotSegment(TS__CA,TS__AB):
```

![Penyelesaian lengkap Latihan 1](../EMT/Images/TugasAplikom7Godalvo25030630094-004.png)

Segitiga T1T2T3 merupakan segitiga sama kaki, bukan segitiga sama sisi: T1T2=T1T3 karena konstruksi simetri terhadap y=x.

```text
>distance(TS__AB,TS__BC), distance(TS__AB,TS__CA), distance(TS__BC,TS__CA)
```

```text
0.826905214631
0.826905214631
0.966999966873
```

Pemeriksaan luas segitiga singgung.

```text
>L__singgung=areaTriangle(TS__AB,TS__BC,TS__CA); L__singgung
```

```text
0.324341649025
```

Hasil eksak = 3\*(sqrt(10)-1)/20, sekitar 0.3243416490 satuan luas.

Soal 4: garis bagi sudut B pun melalui pusat P.

```text
>gb__B=angleBisector(A,B,C);
>lineIntersection(gb__B,angleBisector(A,C,B)), P
```

```text
[0.86038,  0.86038]
[0.86038,  0.86038]
```

```text
>plotLine(gb__B,"Garis bagi B"): 
```

![Penyelesaian lengkap Latihan 1](../EMT/Images/TugasAplikom7Godalvo25030630094-005.png)

Koordinat hasil perpotongan sama dengan P hingga galat pembulatan.

Soal 5:

gambar jari-jari ke ketiga titik singgung; jari-jari harus tegak lurus sisi-sisi segitiga di titik singgung.

```text
>plotSegment(P,TS__AB,"r1"); plotSegment(P,TS__BC,"r2"); plotSegment(P,TS__CA,"r3"):
```

![Penyelesaian lengkap Latihan 1](../EMT/Images/TugasAplikom7Godalvo25030630094-006.png)

```text
>distance(P,TS__AB), distance(P,TS__BC), distance(P,TS__CA)
```

```text
0.509653732104
0.509653732104
0.509653732104
```

Ketiganya sama, yakni r=(sqrt(10)-1)\*sqrt(2)/6 = 0.5096537321.

Soal 6: luas lingkaran luar, luas lingkaran dalam, dan perbandingan.

```text
>L__luar=pi*R^2; L__dalam=pi*r^2;
>L__luar, L__dalam, L__luar/L__dalam, areaTriangle(A,B,C)
```

```text
4.36332312999
0.81601903655
5.34708497541
1.5
```

L\_\_luar=25\*pi/18, sekitar 4.3633231300. L\_\_dalam=pi\*(sqrt(10)-1)^2/18, sekitar 0.8160190365. L\_\_luar/L\_\_dalam=25/(sqrt(10)-1)^2, sekitar 5.3470849754. Luas segitiga ABC=1.5, sehingga L\_\_dalam \< L\_\_ABC \< L\_luar pada konfigurasi ini. Hubungan umum: L\_ABC=r\*s=abc/(4R), dengan s semikeliling dan a,b,c panjang ketiga sisi.

```text
>ss=(distance(A,B)+distance(B,C)+distance(C,A))/2;
>r*ss, areaTriangle(A,B,C)
```

```text
1.5
1.5
```

Nilai keduanya harus sama, yaitu 1.5.

## Contoh 2: Geometri Simbolik

Geometri eksak dan simbolik dapat dihitung dengan sistem aljabar komputer Maxima.

Pustaka geometry.e menyediakan fungsi-fungsi serupa pada Maxima. Dengan demikian, perhitungan dapat dilakukan secara simbolik.

```text
>A &= [1,0]; B &= [0,1]; C &= [2,2]; // menentukan tiga titik A, B, C
```

Fungsi garis dan lingkaran pada Maxima menyerupai fungsi Euler, tetapi hasilnya dapat berupa bentuk eksak.

```text
>c &= lineThrough(B,C) // c=BC
```

```text
[- 1, 2, 2]
```

Persamaan garis dapat diperoleh secara langsung.

```text
>$getLineEquation(c,x,y), $solve(%,y) | expand // persamaan garis c
```

$$
2\,y-x=2
$$

$$
\left[ y=\frac{x}{2}+1 \right]
$$

```text
>$getLineEquation(lineThrough([x1,y1],[x2,y2]),x,y), $solve(%,y) // persamaan garis melalui(x1, y1) dan (x2, y2)
```

$$
x\,\left({\it y_1}-{\it y_2}\right)+\left({\it x_2}-{\it x_1}  \right)\,y={\it x_1}\,\left({\it y_1}-{\it y_2}\right)+\left(  {\it x_2}-{\it x_1}\right)\,{\it y_1}
$$

$$
\left[ y=\frac{-\left({\it x_1}-x\right)\,{\it y_2}-\left(x-  {\it x_2}\right)\,{\it y_1}}{{\it x_2}-{\it x_1}} \right]
$$

```text
>$getLineEquation(lineThrough(A,[x1,y1]),x,y) // persamaan garis melalui A dan (x1, y1)
```

$$
\left({\it x_1}-1\right)\,y-x\,{\it y_1}=-{\it y_1}
$$

```text
>h &= perpendicular(A,lineThrough(B,C)) // h melalui A tegak lurus BC
```

```text
[2, 1, 2]
```

```text
>Q &= lineIntersection(c,h) // Q titik potong garis c=BC dan h
```

```text
 2  6
[-, -]
 5  5
```

```text
>$projectToLine(A,lineThrough(B,C)) // proyeksi A pada BC
```

$$
\left[ \frac{2}{5} , \frac{6}{5} \right]
$$

```text
>$distance(A,Q) // jarak AQ
```

$$
\frac{3}{\sqrt{5}}
$$

```text
>cc &= circleThrough(A,B,C); $cc // (titik pusat dan jari-jari) lingkaran melalui A, B, C
```

$$
\left[ \frac{7}{6} , \frac{7}{6} , \frac{5}{3\,\sqrt{2}} \right]
$$

```text
>r&=getCircleRadius(cc); $r , $float(r) // tampilkan nilai jari-jari
```

$$
\frac{5}{3\,\sqrt{2}}
$$

$$
1.178511301977579
$$

```text
>$computeAngle(A,C,B) // nilai <ACB
```

$$
\arccos \left(\frac{4}{5}\right)
$$

```text
>$solve(getLineEquation(angleBisector(A,C,B),x,y),y)[1] // persamaan garis bagi <ACB
```

$$
y=x
$$

```text
>P &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A)); $P // titik potong 2 garis bagi sudut
```

$$
\left[ \frac{\sqrt{2}\,\sqrt{5}+2}{6} , \frac{\sqrt{2}\,\sqrt{5}+2  }{6} \right]
$$

```text
>P() // hasilnya sama dengan perhitungan sebelumnya
```

```text
[0.86038,  0.86038]
```

### Perpotongan Garis dan Lingkaran

Selain perpotongan dua garis, kita dapat menentukan perpotongan garis dengan lingkaran serta dua lingkaran.

```text
>A &:= [1,0]; c=circleWithCenter(A,4);
>B &:= [1,2]; C &:= [2,1]; l=lineThrough(B,C);
>setPlotRange(5); plotCircle(c); plotLine(l);
```

Perintah titik potong garis dan lingkaran mengembalikan dua calon titik potong dan banyaknya titik potong yang valid.

```text
>{P1,P2,f}=lineCircleIntersections(l,c);
>P1, P2, f
```

```text
[4.64575,  -1.64575]
[-0.645751,  3.64575]
2
```

```text
>plotPoint(P1); plotPoint(P2):
```

![Perpotongan Garis dan Lingkaran](../EMT/Images/TugasAplikom7Godalvo25030630094-020.png)

Perhitungan yang sama dapat dilakukan secara eksak menggunakan Maxima.

```text
>c &= circleWithCenter(A,4) // lingkaran dengan pusat A jari-jari 4
```

```text
[1, 0, 4]
```

```text
>l &= lineThrough(B,C) // garis l melalui B dan C
```

```text
[1, 1, 3]
```

```text
>$lineCircleIntersections(l,c) | radcan, // titik potong lingkaran c dan garis l
```

$$
\left[ \left[ \sqrt{7}+2 , 1-\sqrt{7} \right]  , \left[ 2-\sqrt{7}   , \sqrt{7}+1 \right]  \right]
$$

Akan ditunjukkan bahwa sudut-sudut yang menghadap bsuusr yang sama adalah sama besar.

```text
>C=A+normalize([-2,-3])*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);
>degprint(computeAngle(P1,C,P2))
```

```text
69°17'42.68''
```

```text
>C=A+normalize([-4,-3])*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);
>degprint(computeAngle(P1,C,P2))
```

```text
69°17'42.68''
```

```text
>insimg;
```

![Perpotongan Garis dan Lingkaran](../EMT/Images/TugasAplikom7Godalvo25030630094-022.png)

### Garis Sumbu

Berikut adalah langkah-langkah menggambar garis sumbu ruas garis AB:

1. Gambar lingkaran dengan pusat A melalui B.

2. Gambar lingkaran dengan pusat B melalui A.

3. Tarik garis melallui kedua titik potong kedua lingkaran tersebut. Garis ini merupakan garis sumbu (melalui titik tengah dan tegak lurus) AB.

```text
>A=[2,2]; B=[-1,-2];
>c1=circleWithCenter(A,distance(A,B));
>c2=circleWithCenter(B,distance(A,B));
>{P1,P2,f}=circleCircleIntersections(c1,c2);
>l=lineThrough(P1,P2);
>setPlotRange(5); plotCircle(c1); plotCircle(c2);
>plotPoint(A); plotPoint(B); plotSegment(A,B); plotLine(l):
```

![Garis Sumbu](../EMT/Images/TugasAplikom7Godalvo25030630094-023.png)

Selanjutnya lakukan konstruksi yang sama dengan Maxima untuk koordinat titik umum.

```text
>A &= [a1,a2]; B &= [b1,b2];
>c1 &= circleWithCenter(A,distance(A,B));
>c2 &= circleWithCenter(B,distance(A,B));
>P &= circleCircleIntersections(c1,c2); P1 &= P[1]; P2 &= P[2];
```

Persamaan titik potongnya cukup rumit. Bentuknya lebih mudah dibaca setelah diselesaikan terhadap y.

```text
>g &= getLineEquation(lineThrough(P1,P2),x,y);
>$solve(g,y)
```

$$
\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}  ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}   \right]
$$

Persamaan tersebut sama dengan persamaan garis sumbu yang diperoleh dengan metode langsung.

```text
>$solve(getLineEquation(middlePerpendicular(A,B),x,y),y)
```

$$
\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}  ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}   \right]
$$

```text
>h &=getLineEquation(lineThrough(A,B),x,y);
>$solve(h,y)
```

$$
\left[ y=\frac{\left({\it b_2}-{\it a_2}\right)\,x-{\it a_1}\,  {\it b_2}+{\it a_2}\,{\it b_1}}{{\it b_1}-{\it a_1}} \right]
$$

Perhatikan hasil kali gradien garis g dan h adalah:

$$
\frac{-(b_1-a_1)}{(b_2-a_2)}\times \frac{(b_2-a_2)}{(b_1-a_1)} = -1.
$$

Artinya kedua garis tegak lurus.

## Contoh 3: Rumus Heron

Rumus Heron menyatakan bahwa luas segitiga dengan panjang sisi-sisi a, b dan c adalah:

$$
L = \sqrt{s(s-a)(s-b)(s-c)}\quad \text{ dengan } s=(a+b+c)/2,
$$

atau bisa ditulis dalam bentuk lain:

$$
L = \frac{1}{4}\sqrt{(a+b+c)(b+c-a)(a+c-b)(a+b-c)}
$$

Untuk membuktikan hal ini kita misalkan C(0,0), B(a,0) dan A(x,y), b=AC, c=AB. Luas segitiga ABC adalah

$$
L_{\triangle ABC}=\frac{1}{2}a\times y.
$$

Nilai y didapat dengan menyelesaikan sistem persamaan:

$$
x^2+y^2=b^2, \quad (x-a)^2+y^2=c^2.
$$

```text
>setPlotRange(-1,10,-1,8); plotPoint([0,0], "C(0,0)"); plotPoint([5.5,0], "B(a,0)");  ...
> plotPoint([7.5,6], "A(x,y)");
>plotSegment([0,0],[5.5,0], "a",25); plotSegment([5.5,0],[7.5,6],"c",15);  ...
>plotSegment([0,0],[7.5,6],"b",25); 
>plotSegment([7.5,6],[7.5,0],"t=y",25):
```

![Contoh 3: Rumus Heron](../EMT/Images/TugasAplikom7Godalvo25030630094-027.png)

```text
>&kill(a,b,c,x,y,sol); &assume(a>0); sol &= solve([x^2+y^2=b^2,(x-a)^2+y^2=c^2],[x,y])
```

```text
               2    2    2
            - c  + b  + a
      [[x = --------------, y =
                 2 a
          4      2  2      2  2    4      2  2    4
  sqrt(- c  + 2 b  c  + 2 a  c  - b  + 2 a  b  - a )
- --------------------------------------------------],
                         2 a
        2    2    2
     - c  + b  + a
[x = --------------, y =
          2 a
        4      2  2      2  2    4      2  2    4
sqrt(- c  + 2 b  c  + 2 a  c  - b  + 2 a  b  - a )
--------------------------------------------------]]
                       2 a
```

Ambil komponen y dari penyelesaian sistem persamaan.

```text
>ysol &= subst(sol[2][2], y); $ysol
```

$$
\frac{\sqrt{-c^4+2\,b^2\,c^2+2\,a^2\,c^2-b^4+2\,a^2\,b^2-a^4}}{2\,a  }
$$

```text
>$'y=sqrt(factor(ysol^2))
```

$$
y=\frac{\sqrt{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a  \right)\,\left(c+b+a\right)}}{2\,a}
$$

Dengan substitusi diperoleh rumus Heron.

```text
>function H(a,b,c) &= sqrt(factor((ysol*a/2)^2)); $'H(a,b,c)=H(a,b,c)
```

$$
H\left(a , b , c\right)=\frac{\sqrt{\left(-c+b+a\right)\,\left(c-b+  a\right)\,\left(c+b-a\right)\,\left(c+b+a\right)}}{4}
$$

```text
>$'Luas=H(2,5,6) // luas segitiga dengan panjang sisi-sisi 2, 5, 6
```

$$
{\it Luas}=\frac{3\,\sqrt{39}}{4}
$$

Segitiga siku-siku merupakan kasus khusus yang sederhana.

```text
>&H(3,4,5);
>//luas segitiga siku-siku dengan panjang sisi 3, 4, 5
```

Dengan dua sisi tetap 3 dan 4, luas segitiga paling besar saat kedua sisi saling tegak lurus.

```text
>aspect (1.5);
>plot2d(&H(3,4, x), 1,7): // Kurva luas segitiga sengan panjang sisi 3, 4, x (1<= x <=7)
```

![Contoh 3: Rumus Heron](../EMT/Images/TugasAplikom7Godalvo25030630094-032.png)

Hasil tersebut juga berlaku untuk panjang sisi umum.

```text
>$solve(diff(H(a,b,c)^2,c)=0,c)
```

$$
\left[ c=-\sqrt{b^2+a^2} , c=\sqrt{b^2+a^2} , c=0 \right]
$$

Tinjau himpunan titik dengan jumlah jarak ke dua titik tetap b+c=d. Tempat kedudukannya adalah elips.

```text
>s1 &= subst(d-c,b,sol[2]); $s1
```

$$
\left[ x=\frac{\left(d-c\right)^2-c^2+a^2}{2\,a} , y=\frac{\sqrt{-  \left(d-c\right)^4+2\,c^2\,\left(d-c\right)^2+2\,a^2\,\left(d-c  \right)^2-c^4+2\,a^2\,c^2-a^4}}{2\,a} \right]
$$

And make functions of this.

```text
>function fx(a,c,d) &= rhs(s1[1]); $fx(a,c,d), function fy(a,c,d) &= rhs(s1[2]); $fy(a,c,d)
```

$$
\frac{\left(d-c\right)^2-c^2+a^2}{2\,a}
$$

$$
\frac{\sqrt{-\left(d-c\right)^4+2\,c^2\,\left(d-c\right)^2+2\,a^2\,  \left(d-c\right)^2-c^4+2\,a^2\,c^2-a^4}}{2\,a}
$$

Gambarkan tempat kedudukan tersebut ketika panjang b berubah dari 1 sampai 4. Kurva yang terbentuk adalah bagian atas elips.

```text
>aspect(1); plot2d(&fx(3,x,5),&fy(3,x,5),xmin=1,xmax=4,square=1):
```

![Contoh 3: Rumus Heron](../EMT/Images/TugasAplikom7Godalvo25030630094-037.png)

Persamaan umum elips dapat diperiksa dalam bentuk berikut.

$$
\frac{(x-x_m)^2}{u^2}+\frac{(y-y_m)}{v^2}=1,
$$

Di sini (xm,ym) adalah pusat elips, sedangkan u dan v panjang semisumbu-sumbunya.

```text
>$ratsimp((fx(a,c,d)-a/2)^2/u^2+fy(a,c,d)^2/v^2 with [u=d/2,v=sqrt(d^2-a^2)/2])
```

$$
{\it with}\left(\frac{\left(d^4-4\,c\,d^3+4\,c^2\,d^2\right)\,v^2+  \left(-d^4+4\,c\,d^3+\left(2\,a^2-4\,c^2\right)\,d^2-4\,a^2\,c\,d+4  \,a^2\,c^2-a^4\right)\,u^2}{4\,a^2\,u^2\,v^2} , \left[ u=\frac{d}{2}   , v=\frac{\sqrt{d^2-a^2}}{2} \right] \right)
$$

Untuk keliling segitiga tetap d, luas maksimum tercapai ketika ketiga sisinya sama panjang. Kita akan memverifikasinya secara analitik.

```text
>eqns &= [diff(H(a,b,d-(a+b))^2,a)=0,diff(H(a,b,d-(a+b))^2,b)=0]; $eqns
```

$$
\left[ \frac{d\,\left(d-2\,a\right)\,\left(d-2\,b\right)}{8}-\frac{  \left(-d+2\,b+2\,a\right)\,d\,\left(d-2\,b\right)}{8}=0 , \frac{d\,  \left(d-2\,a\right)\,\left(d-2\,b\right)}{8}-\frac{\left(-d+2\,b+2\,  a\right)\,d\,\left(d-2\,a\right)}{8}=0 \right]
$$

Selain titik maksimum a=b=c=d/3, sistem memberi solusi batas yang bersesuaian dengan segitiga degenerat (salah satu sisi nol).

```text
>$solve(eqns,[a,b])
```

$$
\left[ \left[ a=\frac{d}{3} , b=\frac{d}{3} \right]  , \left[ a=0   , b=\frac{d}{2} \right]  , \left[ a=\frac{d}{2} , b=0 \right]  ,   \left[ a=\frac{d}{2} , b=\frac{d}{2} \right]  \right]
$$

Metode pengali Lagrange juga dapat dipakai untuk memaksimumkan kuadrat luas dengan kendala a+b+c=d.

```text
>&solve([diff(H(a,b,c)^2,a)=la,diff(H(a,b,c)^2,b)=la, ...
>   diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la])
```

```text
             d      d                d             d
[[a = 0, b = -, c = -, la = 0], [a = -, b = 0, c = -, la = 0],
             2      2                2             2
                                                           3
     d      d                       d      d      d       d
[a = -, b = -, c = 0, la = 0], [a = -, b = -, c = -, la = ---]]
     2      2                       3      3      3       108
```

Situasi geometrinya dapat divisualisasikan.

Mula-mula definisikan titik-titik dalam Maxima.

```text
>A &= at([x,y],sol[2]); $A
```

$$
\left[ \frac{-c^2+b^2+a^2}{2\,a} , \frac{\sqrt{-c^4+2\,b^2\,c^2+2\,  a^2\,c^2-b^4+2\,a^2\,b^2-a^4}}{2\,a} \right]
$$

```text
>B &= [0,0]; $B, C &= [a,0]; $C
```

$$
\left[ 0 , 0 \right]
$$

$$
\left[ a , 0 \right]
$$

Kemudian atur rentang gambar dan tampilkan titik-titiknya.

```text
>setPlotRange(0,5,-2,3); ...
>a=4; b=3; c=2; ...
>plotPoint(mxmeval("B"),"B"); plotPoint(mxmeval("C"),"C"); ...
>plotPoint(mxmeval("A"),"A"):
```

![Contoh 3: Rumus Heron](../EMT/Images/TugasAplikom7Godalvo25030630094-044.png)

Gambarkan ketiga sisi segitiga.

```text
>plotSegment(mxmeval("A"),mxmeval("C")); ...
>plotSegment(mxmeval("B"),mxmeval("C")); ...
>plotSegment(mxmeval("B"),mxmeval("A")):
```

![Contoh 3: Rumus Heron](../EMT/Images/TugasAplikom7Godalvo25030630094-045.png)

Tentukan garis-garis sumbu pada Maxima.

```text
>h &= middlePerpendicular(A,B); g &= middlePerpendicular(B,C);
```

Perpotongannya adalah pusat lingkaran luar segitiga.

```text
>U &= lineIntersection(h,g);
```

Dari titik pusat itu kita mendapatkan rumus jari-jari lingkaran luar.

```text
>&assume(a>0,b>0,c>0); $distance(U,B) | radcan
```

Pembanding aljabar

$$
R=\frac{abc}{4L},\qquad L=\sqrt{s(s-a)(s-b)(s-c)}.
$$

Tambahkan lingkaran luar tersebut ke gambar.

```text
>plotPoint(U()); ...
>plotCircle(circleWithCenter(mxmeval("U"),mxmeval("distance(U,C)"))):
```

![Contoh 3: Rumus Heron](../EMT/Images/TugasAplikom7Godalvo25030630094-047.png)

Berdasarkan aturan sinus, dapat diturunkan hubungan berikut.

$$
\frac{a}{\sin(\alpha)}=2r
$$

Hubungan tersebut dapat diperiksa dengan Maxima. Penyederhanaan simbolik menjadi lebih mudah setelah kedua ruas dikuadratkan.

```text
>$c^2/sin(computeAngle(A,B,C))^2  | factor
```

Pembanding aljabar

$$
\frac{c^2}{\sin^2(\angle ABC)}=4R^2.
$$

## Contoh 4: Garis Euler dan Parabola

Garis Euler adalah garis istimewa pada segitiga yang tidak sama sisi. Garis ini melalui antara lain titik tinggi (ortosenter), pusat lingkaran luar, titik berat, dan pusat lingkaran sembilan titik.

Kita akan menghitung dan menggambar garis Euler suatu segitiga.

Pertama-tama tentukan ketiga titik sudut segitiga pada Euler dengan definisi yang juga dikenali dalam perhitungan simbolik.

```text
>A::=[-1,-1]; B::=[2,0]; C::=[1,2];
```

Untuk menggambar objek geometri, atur bidang gambar lalu tambahkan titik-titik. Objek baru digambar pada bidang aktif.

```text
>setPlotRange(3); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");
```

Sisi-sisi segitiga juga dapat ditambahkan.

```text
>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""):
```

![Contoh 4: Garis Euler dan Parabola](../EMT/Images/TugasAplikom7Godalvo25030630094-049.png)

Luas segitiga dihitung melalui determinan; gunakan nilai mutlak agar luas tidak bernilai negatif.

```text
>$abs(areaTriangle(A,B,C))
```

Pembanding aljabar

$$
L=\frac{7}{2}.
$$

Hitung koefisien persamaan salah satu sisi segitiga, yaitu sisi c.

```text
>c &= lineThrough(A,B)
```

**Pembanding.** koefisien garis adalah \[-1, 3, -2\] untuk persamaan -x+3y=-2.

Persamaan garis untuk sisi tersebut juga dapat ditentukan.

```text
>$getLineEquation(c,x,y)
```

Pembanding aljabar

$$
3y-x=-2.
$$

Pada bentuk normal Hesse, kita perlu memilih titik yang berada pada sisi positif garis. Dengan demikian jarak bertanda terhadap garis menjadi positif.

```text
>$getHesseForm(c,x,y,C), $at(%,[x=C[1],y=C[2]])
```

Pembanding aljabar

$$
h(x,y)=\frac{3y-x+2}{\sqrt{10}}.
$$

Pembanding aljabar

$$
h(1,2)=\frac{7}{\sqrt{10}}.
$$

Hitung lingkaran luar segitiga ABC.

```text
>LL &= circleThrough(A,B,C); $getCircleEquation(LL,x,y)
```

Pembanding aljabar

$$
(14x-3)^2+(14y-5)^2=650.
$$

```text
>O &= getCircleCenter(LL); $O
```

Pembanding aljabar

$$
O=\left(\frac{3}{14},\frac{5}{14}\right).
$$

Gambarkan lingkaran luar dan pusatnya. Ekspresi simbolik Cu dan U terlebih dahulu dievaluasi menjadi nilai numerik.

```text
>plotCircle(LL()); plotPoint(O(),"O"):
```

![Contoh 4: Garis Euler dan Parabola](../EMT/Images/TugasAplikom7Godalvo25030630094-056.png)

Titik potong garis-garis tinggi segitiga (ortosenter) dapat dihitung secara numerik.

```text
>H &= lineIntersection(perpendicular(A,lineThrough(C,B)),...
>  perpendicular(B,lineThrough(A,C))); $H
```

Pembanding aljabar

$$
H=\left(\frac{11}{7},\frac{2}{7}\right).
$$

Selanjutnya bentuk garis Euler segitiga.

```text
>el &= lineThrough(H,O); $getLineEquation(el,x,y)
```

Pembanding aljabar

$$
x+19y=7.
$$

Tambahkan garis Euler pada gambar.

```text
>plotPoint(H(),"H"); plotLine(el(),"Garis Euler"):
```

![Contoh 4: Garis Euler dan Parabola](../EMT/Images/TugasAplikom7Godalvo25030630094-059.png)

Titik berat harus berada pada garis Euler tersebut.

```text
>M &= (A+B+C)/3; $getLineEquation(el,x,y) with [x=M[1],y=M[2]]
```

Pembanding aljabar

$$
G=\left(\frac{2}{3},\frac{1}{3}\right),\qquad \frac{2}{3}+19\cdot\frac{1}{3}=7.
$$

```text
>plotPoint(M(),"M"): // titik berat
```

![Contoh 4: Garis Euler dan Parabola](../EMT/Images/TugasAplikom7Godalvo25030630094-061.png)

Secara teori berlaku GH=2GO (G titik berat, H ortosenter, O pusat lingkaran luar). Identitas simboliknya diperiksa dengan penyederhanaan.

```text
>$distance(M,H)/distance(M,O)|radcan
```

Pembanding aljabar

$$
\frac{GH}{GO}=2.
$$

Pustaka geometri juga memiliki fungsi untuk menghitung sudut.

```text
>$computeAngle(A,C,B), degprint(%())
```

Pembanding aljabar

$$
\angle ACB=\arccos\left(\frac{4}{\sqrt{65}}\right).
$$

```text
60°15'18.43''
```

Ekspresi eksak pusat lingkaran dalam umumnya cukup panjang.

```text
>Q &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A))|radcan; $Q
```

Pembanding aljabar

$$
Q=\frac{\sqrt{5}\,A+\sqrt{13}\,B+\sqrt{10}\,C}{\sqrt{5}+\sqrt{13}+\sqrt{10}}.
$$

Hitung pula ekspresi jari-jari lingkaran dalam.

```text
>r &= distance(Q,projectToLine(Q,lineThrough(A,B)))|ratsimp; $r
```

Pembanding aljabar

$$
r=\frac{7}{\sqrt{5}+\sqrt{13}+\sqrt{10}}.
$$

```text
>LD &=  circleWithCenter(Q,r); // Lingkaran dalam
```

Tambahkan lingkaran dalam ke gambar.

```text
>color(5); plotCircle(LD()):
```

![Contoh 4: Garis Euler dan Parabola](../EMT/Images/TugasAplikom7Godalvo25030630094-066.png)

### Parabola dengan Fokus dan Garis Arah

Garis AB melalui A=(-1,-1) dan B=(2,0), sehingga persamaannya x-3y-2=0. Fokusnya C=(1,2). Setiap titik pada parabola mempunyai jarak yang sama ke fokus dan direktriks.

$$
\sqrt{(x-1)^2+(y-2)^2}=\frac{|x-3y-2|}{\sqrt{10}}.
$$

Karena kedua ruas tidak negatif, kedua ruas dapat dikuadratkan untuk menggambar kurva implisit.

```text
>pp &= 10*((x-1)^2+(y-2)^2)-(x-3*y-2)^2;
>plot2d(pp,a=-6,b=6,c=-4.5,d=6.5,level=0,>square);
>plotLine(lineThrough(A,B),"Direktriks AB"); plotPoint(C,"C"):
```

Gambar pembanding dibuat dari persamaan implisit di atas.

![Parabola berfokus C(1, 2) dengan direktriks melalui A(−1, −1) dan B(2, 0).](../EMT/Images/Tugas7-parabola-fokus-direktriks.png)

*Parabola berfokus C(1, 2) dengan direktriks melalui A(−1, −1) dan B(2, 0).*

Kedua cabang jika y dinyatakan sebagai fungsi x memenuhi:

$$
y=26-3x\pm\sqrt{630-140x},\qquad x\leq 4.5.
$$

```text
>akar &= solve(pp=0,y);
```

Pada cabang bawah, ambil x=-1, sehingga y=29-akar(770). Hitung titik proyeksi U pada AB, lalu bandingkan jarak ke C dan U.

```text
>Tp7=[-1,29-sqrt(770)]; Up7=projectToLine(Tp7,lineThrough(A,B));
>[distance(Tp7,C),distance(Tp7,Up7)]
```

**Pembanding.** kedua jarak bernilai sekitar 2,135606 satuan.

## Contoh 5: Trigonometri Rasional

Bagian ini mengikuti gagasan N.J. Wildberger dalam buku Divine Proportions: jarak dan sudut dapat diganti dengan kuadransi dan spread sehingga banyak perhitungan geometri tetap rasional.

Berikut diperkenalkan kedua konsep beserta beberapa masalah. Walaupun Maxima dipakai untuk komputasi simbolik, rumus trigonometri rasional sering dapat dihitung tanpa komputer.

Operasi rasional simbolik kerap menghasilkan pecahan sederhana, sedangkan pendekatan trigonometri biasa dapat melibatkan fungsi transenden dan hampiran numerik.

```text
>load geometry;
```

Sebagai pengantar digunakan segitiga siku-siku klasik dengan panjang sisi 3, 4, dan

5. Perintah-perintah berikut menggambar segitiga tersebut.

```text
>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...
>setPlotRange(-1,5,-1,5); ...
>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...
>plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...
>insimg(30);
```

![Contoh 5: Trigonometri Rasional](../EMT/Images/TugasAplikom7Godalvo25030630094-074.png)

Dalam segitiga siku-siku itu berlaku hubungan sinus berikut.

$$
\sin(w_a)=\frac{a}{c},
$$

w\_a adalah sudut di A. Pendekatan biasa menggunakan invers sinus untuk menentukan sudut; hasilnya sering berupa hampiran desimal.

```text
>wa := arcsin(3/5); degprint(wa)
```

```text
36°52'11.63''
```

Rational trigonometry tries to avoid this.

Konsep pertama adalah kuadransi, yakni kuadrat jarak dua titik. Dalam pembahasan ini a,b,c menyatakan kuadransi ketiga sisi.

Dengan kuadransi, teorema Pythagoras dinyatakan sebagai a+b=c.

```text
>a &= 3^2; b &= 4^2; c &= 5^2; &a+b=c
```

```text
25 = 25
```

Konsep kedua adalah spread, yakni kuadrat sinus sudut antara dua garis. Nilainya 0 pada garis sejajar dan 1 pada garis tegak lurus.

Spread yang dibentuk garis AB dan AC didefinisikan oleh hubungan berikut.

$$
s_a = \sin(\alpha)^2 = \frac{a}{c},
$$

a dan c adalah kuadransi sisi-sisi segitiga siku-siku yang bersesuaian dengan sudut tersebut.

```text
>sa &= a/c; $sa
```

$$
\frac{9}{25}
$$

Spread lebih mudah dihitung secara aljabar daripada sudut, tetapi tidak memiliki aturan penjumlahan sesederhana sudut biasa.

Nilai spread dari sudut w\_a dapat ditentukan dan dinyatakan sebagai pecahan.

```text
>fracprint(sin(wa)^2)
```

```text
9/25
```

Aturan kosinus dalam trigonometri klasik dapat ditulis ulang sebagai hukum silang (cross law).

$$
(c+b-a)^2 = 4 b c \, (1-s_a)
$$

Dalam rumus tersebut a,b,c adalah kuadransi sisi-sisi segitiga, sedangkan sa adalah spread sudut A. Sisi a berhadapan dengan A.

Hukum ini sudah tersedia sebagai fungsi dalam geometry.e.

```text
>$crosslaw(aa,bb,cc,saa)
```

$$
\left({\it cc}+{\it bb}-{\it aa}\right)^2=4\,{\it bb}\,{\it cc}\,  \left(1-{\it saa}\right)
$$

In our case we get

```text
>$crosslaw(a,b,c,sa)
```

$$
1024=1024
$$

Gunakan crosslaw untuk mencari spread pada A: susun persamaan dari a,b,c lalu selesaikan terhadap sa.

Perhitungan tangan maupun Maxima menghasilkan nilai yang sama dengan hasil sebelumnya.

```text
>$crosslaw(a,b,c,x), $solve(%,x)
```

$$
1024=1600\,\left(1-x\right)
$$

$$
\left[ x=\frac{9}{25} \right]
$$

Definisi spread dapat dipandang sebagai kasus khusus crosslaw.

Secara umum, crosslaw dapat diselesaikan untuk memperoleh rumus spread dari tiga kuadransi.

```text
>$solve(crosslaw(aa,bb,cc,x),x)
```

$$
\left[ x=\frac{-{\it cc}^2-\left(-2\,{\it bb}-2\,{\it aa}\right)\,  {\it cc}-{\it bb}^2+2\,{\it aa}\,{\it bb}-{\it aa}^2}{4\,{\it bb}\,  {\it cc}} \right]
$$

Rumus tersebut juga sudah diimplementasikan oleh fungsi spread pada geometry.e.

```text
>$spread(a,b,c)
```

$$
\frac{9}{25}
$$

Sebagai contoh, gunakan rumus untuk menentukan sudut suatu segitiga dengan sisi-sisi berikut.

$$
a, \quad a, \quad \frac{4a}{7}
$$

Hasil spread berupa bilangan rasional, yang tidak selalu mudah diperoleh lewat trigonometri klasik.

```text
>$spread(a,a,4*a/7)
```

$$
\frac{6}{7}
$$

Berikut nilai sudutnya dalam satuan derajat.

```text
>degprint(arcsin(sqrt(6/7)))
```

```text
67°47'32.44''
```

### Contoh Lanjutan Trigonometri Rasional

Sekarang kerjakan contoh yang sedikit lebih lanjut.

Tentukan titik-titik sudut segitiga sebagai berikut.

```text
>A&:=[1,2]; B&:=[4,3]; C&:=[0,4]; ...
>setPlotRange(-1,5,1,7); ...
>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...
>plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...
>insimg;
```

![Contoh Lanjutan Trigonometri Rasional](../EMT/Images/TugasAplikom7Godalvo25030630094-083.png)

Jarak dua titik dapat dihitung dengan teorema Pythagoras menggunakan fungsi distance pada geometry.e.

```text
>$distance(A,B)
```

$$
\sqrt{10}
$$

Euler juga menyediakan perhitungan kuadransi dua titik.

Karena kuadransi tidak memenuhi hubungan Pythagoras, segitiga ini bukan siku-siku.

```text
>c &= quad(A,B); $c, b &= quad(A,C); $b, a &= quad(B,C); $a,
```

$$
10
$$

$$
5
$$

$$
17
$$

Hitung sudut dengan pendekatan klasik: computeAngle menggunakan hasil kali titik dua vektor dan memberikan nilai hampiran.

$$
A=<1,2>\quad B=<4,3>,\quad C=<0,4>
$$

$$
\mathbf{a}=C-B=<-4,1>,\quad \mathbf{c}=A-B=<-3,-1>,\quad \beta=\angle ABC
$$

$$
\mathbf{a}.\mathbf{c}=|\mathbf{a}|.|\mathbf{c}|\cos \beta
$$

$$
\cos \angle ABC =\cos\beta=\frac{\mathbf{a}.\mathbf{c}}{|\mathbf{a}|.|\mathbf{c}|}=\frac{12-1}{\sqrt{17}\sqrt{10}}=\frac{11}{\sqrt{17}\sqrt{10}}
$$

```text
>wb &= computeAngle(A,B,C); $wb, $(wb/pi*180)()
```

$$
\arccos \left(\frac{11}{\sqrt{10}\,\sqrt{17}}\right)
$$

```text
32.4711922908
```

Dengan hukum silang, nilai spread dapat dihitung dari tiga kuadransi sisi dan persamaan terhadap variabel yang dicari.

```text
>$crosslaw(a,b,c,x), $solve(%,x), //(b+c-a)^=4b.c(1-x)
```

$$
4=200\,\left(1-x\right)
$$

$$
\left[ x=\frac{49}{50} \right]
$$

Perhitungan itu setara dengan pemanggilan fungsi spread pada geometry.e.

```text
>sb &= spread(b,a,c); $sb
```

$$
\frac{49}{170}
$$

Maxima juga dapat memberi hasil pecahan yang sama dari trigonometri klasik dengan penyederhanaan simbolik.

```text
>$sin(computeAngle(A,B,C))^2
```

$$
\frac{49}{170}
$$

Dari spread sudut B, kita dapat menentukan kuadransi tinggi segitiga terhadap sisi a.

$$
s_b=\frac{h_a}{c}
$$

by definition.

```text
>ha &= c*sb; $ha
```

$$
\frac{49}{17}
$$

Ilustrasi berikut diambil dari aplikasi geometri yang dapat memperlihatkan kuadransi dan spread.

image: (20) Rational\_Geometry\_CaR.png

Panjang tinggi merupakan akar kuadrat dari kuadransi tingginya.

```text
>$sqrt(ha)
```

$$
\frac{7}{\sqrt{17}}
$$

Sekarang hitung luas segitiga; ingat bahwa a,b,c menyatakan kuadransi, bukan panjang sisi.

```text
>$sqrt(ha)*sqrt(a)/2
```

$$
\frac{7}{2}
$$

Hasilnya sama dengan rumus luas berdasarkan determinan.

```text
>$areaTriangle(B,A,C)
```

$$
\frac{7}{2}
$$

### Rumus Heron dengan Kuadransi

Sekarang kita turunkan bentuk umum rumus Heron.

```text
>&remvalue(a,b,c,sb,ha);
```

Tentukan spread sudut B dari kuadransi a,b,c, lalu hitung kuadrat luas dan faktorkan dengan Maxima untuk memperoleh bentuk Heron.

Perhitungan simbolik ini relatif panjang bila dikerjakan manual.

```text
>$spread(b^2,c^2,a^2), $factor(%*c^2*a^2/4)
```

$$
\frac{-c^4-\left(-2\,b^2-2\,a^2\right)\,c^2-b^4+2\,a^2\,b^2-a^4}{4  \,a^2\,c^2}
$$

$$
\frac{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a\right)\,  \left(c+b+a\right)}{16}
$$

### Aturan Tiga Spread

Spread tidak dapat dijumlahkan dengan cara yang sama seperti sudut.

Namun spread ketiga sudut segitiga memenuhi identitas yang disebut aturan tiga spread.

```text
>&remvalue(sa,sb,sc); $triplespread(sa,sb,sc)
```

$$
\left({\it sc}+{\it sb}+{\it sa}\right)^2=2\,\left({\it sc}^2+  {\it sb}^2+{\it sa}^2\right)+4\,{\it sa}\,{\it sb}\,{\it sc}
$$

Aturan berlaku bagi tiga sudut yang jumlahnya 180 derajat.

$$
\alpha+\beta+\gamma=\pi
$$

Karena spread sudut-sudut berikut bernilai sama,

$$
\alpha, \pi-\alpha
$$

aturan tiga spread juga berlaku jika hubungan sudutnya berubah seperti berikut.

$$
\alpha+\beta=\gamma
$$

Karena spread sudut negatif sama dengan spread sudut positif, identitas juga berlaku untuk tiga sudut berjumlah nol.

$$
\alpha+\beta+\gamma=0
$$

Contohnya spread sudut 60 derajat adalah 3/4. Persamaan simbolik dapat memiliki solusi lain yang degenerat.

```text
>$solve(triplespread(x,x,x),x)
```

$$
\left[ x=\frac{3}{4} , x=0 \right]
$$

Spread 90 derajat adalah 1. Jika dua sudut berjumlah 90 derajat, aturan tiga spread menghasilkan jumlah spread keduanya sama dengan 1.

```text
>$triplespread(x,y,1), $solve(%,x)
```

$$
\left(y+x+1\right)^2=2\,\left(y^2+x^2+1\right)+4\,x\,y
$$

$$
\left[ x=1-y \right]
$$

Spread untuk sudut t sama dengan spread 180-t, sehingga aturan tiga spread tetap relevan untuk penjumlahan dan pengurangan sudut.

Aturan itu dapat digunakan untuk mencari spread sudut rangkap; pilih cabang solusi yang sesuai.

```text
>$solve(triplespread(a,a,x),x), function doublespread(a) &= factor(rhs(%[1]))
```

$$
\left[ x=4\,a-4\,a^2 , x=0 \right]
$$

```text
- 4 (a - 1) a
```

### Garis Bagi Sudut

Kita gunakan kembali konfigurasi segitiga sebelumnya.

```text
>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...
>setPlotRange(-1,5,-1,5); ...
>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...
>plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...
>insimg;
```

![Garis Bagi Sudut](../EMT/Images/TugasAplikom7Godalvo25030630094-104.png)

Tentukan panjang garis bagi di A, mula-mula sebagai fungsi panjang sisi-sisi umum.

```text
>&remvalue(a,b,c);
```

Cari spread setengah sudut A melalui aturan tiga spread.

Persamaan tersebut mempunyai dua solusi. Pilih solusi yang sesuai dengan setengah sudut A; solusi lainnya berkaitan dengan sudut suplementernya.

```text
>$triplespread(x,x,a/(a+b)), $solve(%,x), sa2 &= rhs(%[1]); $sa2
```

$$
\left(2\,x+\frac{a}{b+a}\right)^2=2\,\left(2\,x^2+\frac{a^2}{\left(  b+a\right)^2}\right)+\frac{4\,a\,x^2}{b+a}
$$

$$
\left[ x=\frac{-\sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a} , x=\frac{  \sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a} \right]
$$

$$
\frac{-\sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a}
$$

Periksa hasilnya pada segitiga siku-siku 3-4-5.

```text
>$sa2 with [a=3^2,b=4^2]
```

$$
{\it with}\left(\frac{-\sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a} ,   \left[ a=9 , b=16 \right] \right)
$$

Nilai sudut dapat ditampilkan dalam Euler setelah mengonversi spread ke radian.

```text
>wa2 := arcsin(sqrt(1/10)); degprint(wa2)
```

```text
18°26'5.82''
```

Titik P adalah perpotongan garis bagi sudut dengan sumbu-y.

```text
>P := [0,tan(wa2)*4]
```

```text
[0,  1.33333]
```

```text
>plotPoint(P,"P"); plotSegment(A,P):
```

![Garis Bagi Sudut](../EMT/Images/TugasAplikom7Godalvo25030630094-109.png)

Periksa besar sudut pada contoh numerik.

```text
>computeAngle(C,A,P), computeAngle(P,A,B)
```

```text
0.321750554397
0.321750554397
```

Sekarang hitung panjang ruas garis bagi AP.

Gunakan teorema sinus pada segitiga APC yang menyatakan hubungan berikut.

$$
\frac{BC}{\sin(w_a)} = \frac{AC}{\sin(w_b)} = \frac{AB}{\sin(w_c)}
$$

Setelah dikuadratkan, teorema sinus berubah menjadi hukum spread berikut.

$$
\frac{a}{s_a} = \frac{b}{s_b} = \frac{c}{s_c}
$$

where a,b,c denote qudrances.

Dari spread pada sudut CPA sebesar 1-sa2, diperoleh hubungan kuadransi yang dapat dipakai untuk menghitung kuadransi garis bagi.

```text
>&factor(ratsimp(b/(1-sa2))); bisa &= %; $bisa
```

$$
\frac{2\,b\,\left(b+a\right)}{\sqrt{b}\,\sqrt{b+a}+b+a}
$$

Uji rumus pada segitiga 3-4-5.

```text
>sqrt(mxmeval("at(bisa,[a=3^2,b=4^2])")), distance(A,P)
```

```text
4.21637021356
4.21637021356
```

Koordinat titik P juga dapat dihitung dengan rumus spread.

```text
>py&=factor(ratsimp(sa2*bisa)); $py
```

$$
-\frac{b\,\left(\sqrt{b}\,\sqrt{b+a}-b-a\right)}{\sqrt{b}\,\sqrt{b+  a}+b+a}
$$

Nilainya sama dengan hasil perhitungan trigonometri biasa.

```text
>sqrt(mxmeval("at(py,[a=3^2,b=4^2])"))
```

```text
1.33333333333
```

### Teorema Sudut Keliling

Perhatikan konstruksi berikut.

```text
>setPlotRange(1.2); ...
>color(1); plotCircle(circleWithCenter([0,0],1)); ...
>A:=[cos(1),sin(1)]; B:=[cos(2),sin(2)]; C:=[cos(6),sin(6)]; ...
>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...
>color(3); plotSegment(A,B,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...
>color(1); O:=[0,0];  plotPoint(O,"0"); ...
>plotSegment(A,O); plotSegment(B,O); plotSegment(C,O,"r"); ...
>insimg;
```

![Teorema Sudut Keliling](../EMT/Images/TugasAplikom7Godalvo25030630094-112.png)

Dengan Maxima, aturan tiga spread dapat diselesaikan terhadap kuadrat jari-jari lingkaran luar berdasarkan kuadransi ketiga sisi.

Sebagian solusi bersifat kompleks sehingga tidak digunakan untuk kasus geometri real.

```text
>&remvalue(a,b,c,r); // hapus nilai-nilai sebelumnya untuk perhitungan baru
>rabc &= rhs(solve(triplespread(spread(b,r,r),spread(a,r,r),spread(c,r,r)),r)[4]); $rabc
```

$$
-\frac{a\,b\,c}{c^2-2\,b\,c+a\,\left(-2\,c-2\,b\right)+b^2+a^2}
$$

Rumus tersebut dapat dijadikan fungsi Euler.

```text
>function periradius(a,b,c) &= rabc;
```

Periksa pada titik-titik A, B, dan C.

```text
>a:=quadrance(B,C); b:=quadrance(A,C); c:=quadrance(A,B);
```

Jari-jari yang diperoleh adalah 1.

```text
>periradius(a,b,c)
```

```text
1
```

Spread sudut keliling yang menghadap tali busur tertentu hanya bergantung pada tali busur dan jari-jari lingkaran; ini sesuai teorema sudut keliling.

```text
>$spread(b,a,c)*rabc | ratsimp
```

$$
\frac{b}{4}
$$

Jika kuadransi tali busur b dan kuadransi jari-jari r digunakan, spread sudut keliling sama dengan b/(4r). Sudut keliling besarnya setengah sudut pusat pada busur yang sama.

```text
>$doublespread(b/(4*r))-spread(b,r,r) | ratsimp
```

$$
0
$$

## Contoh 6: Jarak Minimal pada Bidang

### Pengantar Masalah Optimasi Jarak

Untuk titik tetap A dan titik berubah M=(x,y), fungsi jarak AM mempunyai kurva ketinggian berupa lingkaran-lingkaran berpusat A.

```text
>&remvalue();
>A=[-1,-1];
>function d1(x,y):=sqrt((x-A[1])^2+(y-A[2])^2)
>fcontour("d1",xmin=-2,xmax=0,ymin=-2,ymax=0,hue=1, ...
>title="If you see ellipses, please set your window square"):
```

![If you see ellipses, please set your window square](../EMT/Images/TugasAplikom7Godalvo25030630094-116.png)

Grafik tiga dimensinya berbentuk kerucut bagian atas.

```text
>plot3d("d1",xmin=-2,xmax=0,ymin=-2,ymax=0):
```

![Pengantar Masalah Optimasi Jarak](../EMT/Images/TugasAplikom7Godalvo25030630094-117.png)

Nilai minimum nol dicapai pada titik A.

### Dua Titik Tetap

Untuk dua titik tetap A dan B, kurva dengan MA+MB konstan merupakan elips berfokus A dan B. Nilai minimum MA+MB=AB tercapai di seluruh ruas AB.

```text
>B=[1,-1];
>function d2(x,y):=d1(x,y)+sqrt((x-B[1])^2+(y-B[2])^2)
>fcontour("d2",xmin=-2,xmax=2,ymin=-3,ymax=1,hue=1):
```

![Dua Titik Tetap](../EMT/Images/TugasAplikom7Godalvo25030630094-118.png)

Grafik tiga dimensinya lebih kompleks.

```text
>plot3d("d2",xmin=-2,xmax=2,ymin=-3,ymax=1):
```

![Dua Titik Tetap](../EMT/Images/TugasAplikom7Godalvo25030630094-119.png)

Pembatasan fungsi pada garis AB memperlihatkan nilai minimum yang konstan di sepanjang ruas AB.

```text
>plot2d("abs(x+1)+abs(x-1)",xmin=-3,xmax=3):
```

![Dua Titik Tetap](../EMT/Images/TugasAplikom7Godalvo25030630094-120.png)

### Tiga Titik Tetap

Untuk tiga titik tetap A,B,C, nilai minimum MA+MB+MC terjadi pada satu titik, tetapi penentuan lokasinya memerlukan analisis lebih lanjut.

Jika salah satu sudut segitiga ABC setidaknya 120 derajat (misalnya sudut A), jumlah jarak minimum dicapai pada A, bernilai AB+AC.

Contoh kasus pertama.

```text
>C=[-4,1];
>function d3(x,y):=d2(x,y)+sqrt((x-C[1])^2+(y-C[2])^2)
>plot3d("d3",xmin=-5,xmax=3,ymin=-4,ymax=4);
>insimg;
```

![Tiga Titik Tetap](../EMT/Images/TugasAplikom7Godalvo25030630094-121.png)

```text
>fcontour("d3",xmin=-4,xmax=1,ymin=-2,ymax=2,hue=1,title="The minimum is on A");
>P=(A_B_C_A)'; plot2d(P[1],P[2],add=1,color=12);
>insimg;
```

![The minimum is on A](../EMT/Images/TugasAplikom7Godalvo25030630094-122.png)

Jika semua sudut segitiga ABC kurang dari 120 derajat, nilai minimum terjadi di titik Fermat F di bagian dalam segitiga. Ketiga sudut AFB, BFC, dan CFA semuanya 120 derajat.

```text
>C=[-0.5,1];
>plot3d("d3",xmin=-2,xmax=2,ymin=-2,ymax=2):
```

![Tiga Titik Tetap](../EMT/Images/TugasAplikom7Godalvo25030630094-123.png)

```text
>fcontour("d3",xmin=-2,xmax=2,ymin=-2,ymax=2,hue=1,title="The Fermat point");
>P=(A_B_C_A)'; plot2d(P[1],P[2],add=1,color=12);
>insimg;
```

![The Fermat point](../EMT/Images/TugasAplikom7Godalvo25030630094-124.png)

Kontur fungsi jumlah jarak dapat digambar dengan perangkat lunak geometri atau fitur fcontour di EMT.

Masalah jumlah tiga jarak ini berkaitan dengan Pierre de Fermat dan sebelumnya juga diteliti Torricelli. Titik minimumnya lazim disebut titik Fermat atau titik Fermat-Torricelli.

### Empat Titik Tetap

Untuk empat lokasi A,B,C,D, cari titik pemasangan fasilitas yang meminimumkan jumlah jarak MA+MB+MC+MD, misalnya untuk menghemat panjang kabel penghubung.

```text
>D=[1,1];
>function d4(x,y):=d3(x,y)+sqrt((x-D[1])^2+(y-D[2])^2)
>plot3d("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5):
```

![Empat Titik Tetap](../EMT/Images/TugasAplikom7Godalvo25030630094-125.png)

```text
>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);
>P=(A_B_C_D)'; plot2d(P[1],P[2],points=1,add=1,color=12);
>insimg;
```

![Empat Titik Tetap](../EMT/Images/TugasAplikom7Godalvo25030630094-126.png)

Pada contoh ini tetap terdapat nilai minimum, tetapi bukan di salah satu titik sudut A,B,C,D.

```text
>function f(x):=d4(x[1],x[2])
>neldermin("f",[0.2,0.2])
```

```text
[0.142858,  0.142857]
```

Hasil numerik menunjukkan bahwa koordinat optimum mendekati pecahan sederhana.

Jika ABCD menjadi bujur sangkar, titik optimalnya berada pada pusat bujur sangkar.

```text
>C=[-1,1];
>plot3d("d4",xmin=-1,xmax=1,ymin=-1,ymax=1):
```

![Empat Titik Tetap](../EMT/Images/TugasAplikom7Godalvo25030630094-127.png)

```text
>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);
>P=(A_B_C_D)'; plot2d(P[1],P[2],add=1,color=12,points=1);
>insimg;
```

![Empat Titik Tetap](../EMT/Images/TugasAplikom7Godalvo25030630094-128.png)

## Contoh 7: Bola Dandelin dengan Povray

Bagian ini memerlukan POV-Ray terpasang dan program pvengine.exe tersedia pada lokasi yang sesuai. Jika tidak tersedia, jalankan hanya perhitungan 2D sebelum subbagian POV-Ray.

Pertama tentukan jari-jari dua bola Dandelin.

Pada penampang kerucut tampak dua lingkaran singgung terhadap dua garis pembangkit kerucut dan garis yang menjadi irisan bidang.

Perhitungan dilakukan dengan pustaka geometry.e pada Euler.

```text
>load geometry;
```

Bentuk dua garis pembangkit kerucut.

```text
>g1 &= lineThrough([0,0],[1,a])
```

```text
[- a, 1, 0]
```

```text
>g2 &= lineThrough([0,0],[-1,a])
```

```text
[- a, - 1, 0]
```

Kemudian buat garis ketiga sebagai representasi bidang pemotong pada penampang.

```text
>g &= lineThrough([-1,0],[1,1])
```

```text
[- 1, 2, 1]
```

Gambarkan ketiga garis.

```text
>setPlotRange(-1,1,0,2);
>color(black); plotLine(g(),"")
>a:=2; color(blue); plotLine(g1(),""), plotLine(g2(),""):
```

![Contoh 7: Bola Dandelin dengan Povray](../EMT/Images/TugasAplikom7Godalvo25030630094-129.png)

Pilih titik umum pada sumbu-y sebagai calon pusat.

```text
>P &= [0,u]
```

```text
[0, u]
```

Hitung jaraknya ke garis g1.

```text
>d1 &= distance(P,projectToLine(P,g1)); $d1
```

$$
\sqrt{\left(\frac{a^2\,u}{a^2+1}-u\right)^2+\frac{a^2\,u^2}{\left(a  ^2+1\right)^2}}
$$

Hitung jaraknya ke garis g.

```text
>d &= distance(P,projectToLine(P,g)); $d
```

$$
\sqrt{\left(\frac{u+2}{5}-u\right)^2+\frac{\left(2\,u-1\right)^2}{  25}}
$$

Cari koordinat pusat dua lingkaran dengan menyamakan kuadrat kedua jarak tersebut.

```text
>sol &= solve(d1^2=d^2,u); $sol
```

$$
\left[ u=\frac{-\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} , u=  \frac{\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} \right]
$$

Persamaan menghasilkan dua solusi.

Evaluasi kedua solusi simbolik untuk mendapatkan pusat dan jari-jari numerik.

```text
>u := sol()
```

```text
[0.333333,  1]
```

```text
>dd := d()
```

```text
[0.149071,  0.447214]
```

Gambarkan kedua lingkaran pada penampang.

```text
>color(red);
>plotCircle(circleWithCenter([0,u[1]],dd[1]),"");
>plotCircle(circleWithCenter([0,u[2]],dd[2]),"");
>insimg;
```

![Contoh 7: Bola Dandelin dengan Povray](../EMT/Images/TugasAplikom7Godalvo25030630094-133.png)

### Visualisasi Opsional dengan POV-Ray

Rangkaian ini membuat visualisasi 3D memakai POV-Ray. Jalankan hanya setelah perangkat lunak tersedia, lokasi executable diperbarui, dan jalankan urutan perintah secara lengkap.

Panggil pustaka POV-Ray terlebih dahulu.

```text
>load povray;
>defaultpovray="C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe"
```

```text
C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe
```

Atur kamera dan sudut pandang adegan.

```text
>povstart(zoom=11,center=[0,0,0.5],height=10°,angle=140°);
```

Tuliskan objek kedua bola ke berkas POV-Ray.

```text
>writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));
>writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));
```

Tambahkan kerucut transparan.

```text
>writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));
```

Buat bidang yang dibatasi permukaan kerucut.

```text
>gp=g();
>pc=povcone([0,0,0],0,[0,0,a],1,"");
>vp=[gp[1],0,gp[2]]; dp=gp[3];
>writeln(povplane(vp,dp,povlook(blue,0.5),pc));
```

Tentukan kedua titik singgung bola dengan kerucut.

```text
>function turnz(v) := return [-v[2],v[1],v[3]]
>P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);
>writeln(povpoint(P1,povlook(yellow)));
>P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);
>writeln(povpoint(P2,povlook(yellow)));
```

Tentukan kedua titik singgung bola dengan bidang pemotong. Dua titik ini menjadi fokus elips.

```text
>P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];
>writeln(povpoint(P3,povlook(yellow)));
>P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];
>writeln(povpoint(P4,povlook(yellow)));
```

Cari perpotongan garis penghubung dua titik dengan bidang pemotong.

```text
>t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)*(P2-P1);
>writeln(povpoint(P5,povlook(yellow)));
```

Hubungkan titik-titik yang diperlukan menggunakan ruas garis.

```text
>writeln(povsegment(P1,P2,povlook(yellow)));
>writeln(povsegment(P5,P3,povlook(yellow)));
>writeln(povsegment(P5,P4,povlook(yellow)));
```

Buat pita abu-abu pada garis singgung bola dengan kerucut.

```text
>pcw=povcone([0,0,0],0,[0,0,a],1.01);
>pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);
>writeln(povintersection([pcw,pc1],povlook(gray)));
>pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);
>writeln(povintersection([pcw,pc2],povlook(gray)));
```

Jalankan program POV-Ray untuk merender adegan.

```text
>povend();
```

![Visualisasi Opsional dengan POV-Ray](../EMT/Images/TugasAplikom7Godalvo25030630094-134.png)

Untuk membuat gambar anaglif, kumpulkan seluruh perintah pembuatan adegan di dalam satu fungsi scene.

```text
>function scene () ...
 global a,u,dd,g,g1,defaultpointsize;
 writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));
 writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));
 writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));
 gp=g();
 pc=povcone([0,0,0],0,[0,0,a],1,"");
 vp=[gp[1],0,gp[2]]; dp=gp[3];
 writeln(povplane(vp,dp,povlook(blue,0.5),pc));
 P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);
 writeln(povpoint(P1,povlook(yellow)));
 P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);
 writeln(povpoint(P2,povlook(yellow)));
 P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];
 writeln(povpoint(P3,povlook(yellow)));
 P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];
 writeln(povpoint(P4,povlook(yellow)));
 t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)*(P2-P1);
 writeln(povpoint(P5,povlook(yellow)));
 writeln(povsegment(P1,P2,povlook(yellow)));
 writeln(povsegment(P5,P3,povlook(yellow)));
 writeln(povsegment(P5,P4,povlook(yellow)));
 pcw=povcone([0,0,0],0,[0,0,a],1.01);
 pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);
 writeln(povintersection([pcw,pc1],povlook(gray)));
 pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);
 writeln(povintersection([pcw,pc2],povlook(gray)));
 endfunction
```

Efek ruang pada gambar anaglif dapat dilihat menggunakan kacamata merah-sian.

```text
>povanaglyph("scene",zoom=11,center=[0,0,0.5],height=10°,angle=140°);
```

![Visualisasi Opsional dengan POV-Ray](../EMT/Images/TugasAplikom7Godalvo25030630094-135.png)

## Contoh 8: Geometri Bumi

Pada bagian ini dilakukan perhitungan geometri bola. Pustaka spherical.e perlu dipanggil sebelum menggunakan fungsi-fungsinya.

```text
>load "spherical.e";
```

Posisi geografis ditulis sebagai vektor dua koordinat dalam radian: lintang utara dan bujur timur bernilai positif, sedangkan lintang selatan dan bujur barat negatif. Contoh awal menggunakan Kampus FMIPA UNY.

```text
>FMIPA=[rad(-7,-46.467),rad(110,23.05)]
```

```text
[-0.13569,  1.92657]
```

Posisi dapat ditampilkan dengan fungsi sposprint.

```text
>sposprint(FMIPA) // posisi garis lintang dan garis bujur FMIPA UNY
```

```text
S 7°46.467' E 110°23.050'
```

Tambahkan dua lokasi lain: Solo dan Semarang.

```text
>Solo=[rad(-7,-34.333),rad(110,49.683)]; Semarang=[rad(-6,-59.05),rad(110,24.533)];
>sposprint(Solo), sposprint(Semarang),
```

```text
S 7°34.333' E 110°49.683'
S 6°59.050' E 110°24.533'
```

Pada model bumi bola, vektor antara dua lokasi berisi arah awal (heading) dan jarak sudut dalam radian. Jarak kilometer dihitung dengan mengalikan jarak sudut dengan jari-jari bumi yang dipakai.

```text
>br=svector(FMIPA,Solo); degprint(br[1]), br[2]*rearth(7°)->km // perkiraan jarak FMIPA-Solo
```

```text
65°20'26.60''
53.8945384608
```

Perhitungan ini sudah merupakan pendekatan baik. Fungsi geodesi berikut menggunakan pendekatan bentuk bumi yang lebih teliti.

```text
>skmprint(esdist(FMIPA,Semarang))
```

**Pembanding.** pada bola berjari-jari 6.371 km, jaraknya sekitar 87,9 km.

Sudut arah juga dapat dihitung dengan koreksi bentuk bumi elipsoid dan ditampilkan dengan format derajat yang mudah dibaca.

```text
>sdegprint(esdir(FMIPA,Solo))
```

```text
65.34°
```

Jumlah tiga sudut segitiga di permukaan bola melebihi 180 derajat.

```text
>asum=sangle(Solo,FMIPA,Semarang)+sangle(FMIPA,Solo,Semarang)+sangle(FMIPA,Semarang,Solo); degprint(asum)
```

```text
180°0'10.77''
```

Kelebihan sudut (spherical excess) dapat dipakai untuk menghitung luas segitiga bola, tetapi untuk segitiga kecil pengurangan sudut dapat memperbesar galat pembulatan.

```text
>lintangRata=(FMIPA[1]+Solo[1]+Semarang[1])/3;
>(asum-pi)*(rearth(lintangRata)/km$)^2
```

**Pembanding.** dengan jari-jari tetap 6.371 km, luas segitiga sekitar 2119,1 km².

Tersedia fungsi lain yang menggunakan jari-jari bumi pada lintang rata-rata serta memperhatikan kestabilan numerik untuk segitiga kecil.

```text
>esarea(Solo,FMIPA,Semarang)->" km^2", //perkiraan yang sama dengan fungsi esarea()
```

```text
2123.64310526 km^2
```

Vektor arah-jauh dapat dijumlahkan ke posisi geografis menggunakan svector dan saddvector. Arah dan jarak sudut sama-sama memakai radian.

```text
>v=svector(FMIPA,Solo); sposprint(saddvector(FMIPA,v)), sposprint(Solo),
```

```text
S 7°34.333' E 110°49.683'
S 7°34.333' E 110°49.683'
```

Fungsi sebelumnya memakai model bola ideal. Berikut perbandingan dengan perhitungan pada model bumi.

```text
>sposprint(esadd(FMIPA,esdir(FMIPA,Solo),esdist(FMIPA,Solo))), sposprint(Solo),
```

```text
S 7°34.333' E 110°49.683'
S 7°34.333' E 110°49.683'
```

Pertimbangkan perjalanan lebih jauh antara Tugu Yogyakarta dan Monas Jakarta menggunakan koordinat contoh.

```text
>Tugu=[-7.7833°,110.3661°]; Monas=[-6.175°,106.811944°];
>sposprint(Tugu), sposprint(Monas)
```

```text
S 7°46.998' E 110°21.966'
S 6°10.500' E 106°48.717'
```

Contoh pembanding di dokumen sumber mencantumkan jarak Google Earth 429,66 km; angka referensi tersebut bersifat historis dan perlu diverifikasi ulang untuk data koordinat saat ini.

```text
>skmprint(esdist(Tugu,Monas))
```

**Pembanding.** pada bola berjari-jari 6.371 km, jaraknya sekitar 431,1 km.

Arah awal mendekati nilai yang dihitung pada contoh referensi.

```text
>degprint(esdir(Tugu,Monas))
```

```text
294°17'2.85''
```

Ketika arah dan jarak ditambahkan kembali ke posisi awal melalui pendekatan numerik, posisi akhir tidak harus tepat sama dengan target karena cara perhitungan dan jari-jari efektif digunakan secara hampiran.

```text
>sposprint(esadd(Tugu,esdir(Tugu,Monas),esdist(Tugu,Monas)))
```

```text
S 6°10.500' E 106°48.717'
```

Galatnya relatif kecil pada contoh tersebut.

```text
>sposprint(Monas),
```

```text
S 6°10.500' E 106°48.717'
```

Rute terpendek pada permukaan bola mengikuti busur lingkaran besar, sehingga arah kompas umumnya berubah sepanjang perjalanan. Menjaga heading tetap dapat membawa lintasan melengkung mendekati kutub.

Contoh berikut menunjukkan bahwa mempertahankan heading awal sepanjang perjalanan tidak menghasilkan tujuan yang tepat.

```text
>dist=esdist(Tugu,Monas); hd=esdir(Tugu,Monas);
```

Lakukan sepuluh perpindahan bertahap, setiap tahap sepersepuluh dari jarak total, dengan arah awal.

```text
>p=Tugu; loop 1 to 10; p=esadd(p,hd,dist/10); end;
```

Perhatikan selisih lokasi akhirnya terhadap target.

```text
>sposprint(p), skmprint(esdist(p,Monas))
```

```text
S 6°11.250' E 106°48.372'
     1.529km
```

Sebagai contoh lain, ambil dua titik pada garis lintang yang sama.

```text
>P1=[30°,10°]; P2=[30°,50°];
```

Rute terpendek bukan selalu busur garis lintang tersebut, melainkan lengkungan lingkaran besar yang dapat bergerak ke arah lintang lebih tinggi.

```text
>sdegprint(esdir(P1,P2))
```

```text
79.69°
```

Jika heading tidak diperbarui, lintasan akan berbeda dengan rute lingkaran besar. Koreksi kasar dapat dilakukan dengan pembaruan arah pada setiap sepersepuluh jarak.

```text
>p=P1;  dist=esdist(P1,P2); ...
>  loop 1 to 10; dir=esdir(p,P2); sdegprint(dir), p=esadd(p,dir,dist/10); end;
```

```text
79.69°
81.67°
83.71°
85.78°
87.89°
90.00°
92.12°
94.22°
96.29°
98.33°
```

Hasil bertahap masih menyimpan galat karena setiap langkah mempertahankan arah selama jarak tertentu.

```text
>skmprint(esdist(p,P2))
```

```text
0.203km
```

Untuk meningkatkan ketelitian, lakukan pembaruan heading setiap seperseratus jarak total.

```text
>p=Tugu; dist=esdist(Tugu,Monas); ...
>  loop 1 to 100; p=esadd(p,esdir(p,Monas),dist/100); end;
>skmprint(esdist(p,Monas))
```

```text
0.000km
```

Untuk kebutuhan navigasi, fungsi navigate dapat menghasilkan deretan posisi antara lokasi awal dan akhir di sepanjang rute terpendek.

```text
>load spherical; v=navigate(Tugu,Monas,10); ...
>  loop 1 to rows(v); sposprint(v[#]), end;
```

```text
S 7°46.998' E 110°21.966'
S 7°37.422' E 110°0.573'
S 7°27.829' E 109°39.196'
S 7°18.219' E 109°17.834'
S 7°8.592' E 108°56.488'
S 6°58.948' E 108°35.157'
S 6°49.289' E 108°13.841'
S 6°39.614' E 107°52.539'
S 6°29.924' E 107°31.251'
S 6°20.219' E 107°9.977'
S 6°10.500' E 106°48.717'
```

Buat fungsi untuk menggambar bumi, dua lokasi, dan titik-titik antara.

```text
>function testplot ...
 useglobal;
 plotearth;
 plotpos(Tugu,"Tugu Jogja"); plotpos(Monas,"Tugu Monas");
 plotposline(v);
 endfunction
```

Gambarkan seluruh objek yang telah dibuat.

```text
>plot3d("testplot",angle=25, height=6,>own,>user,zoom=4):
```

![Contoh 8: Geometri Bumi](../EMT/Images/TugasAplikom7Godalvo25030630094-136.png)

Grafik plot3d juga mendukung tampilan anaglif menggunakan kacamata merah-sian.

```text
>plot3d("testplot",angle=25,height=6,distance=5,own=1,anaglyph=1,zoom=4):
```

![Contoh 8: Geometri Bumi](../EMT/Images/TugasAplikom7Godalvo25030630094-137.png)

## Latihan

1. Gambarlah segi-n beraturan jika diketahui titik pusat O, n, dan jarak titik pusat ke titik-titik sudut segi-n tersebut (jari-jari lingkaran luar segi-n), r.

Petunjuk:

- Besar sudut pusat yang menghadap masing-masing sisi segi-n adalah (360/n).

- Titik-titik sudut segi-n merupakan perpotongan lingkaran luar segi-n dan garis-garis yang melalui pusat dan saling membentuk sudut sebesar kelipatan (360/n).

- Untuk n ganjil, pilih salah satu titik sudut adalah di atas.

- Untuk n genap, pilih 2 titik di kanan dan kiri lurus dengan titik pusat.

- Anda dapat menggambar segi-3, 4, 5, 6, 7, dst beraturan.

2. Gambarlah suatu parabola yang melalui 3 titik yang diketahui.

Petunjuk:

- Misalkan persamaan parabolanya y= ax^2+bx+c.

- Substitusikan koordinat titik-titik yang diketahui ke persamaan tersebut.

- Selesaikan SPL yang terbentuk untuk mendapatkan nilai-nilai a, b, c.

3. Gambarlah suatu segi-4 yang diketahui keempat titik sudutnya, misalnya A, B, C, D.

```text
- Tentukan apakah segi-4 tersebut merupakan segi-4 garis singgung (sisinya-sisintya
```

merupakan garis singgung lingkaran yang sama yakni lingkaran dalam segi-4 tersebut).

```text
- Suatu segi-4 merupakan segi-4 garis singgung apabila keempat garis bagi sudutnya
```

bertemu di satu titik.

```text
- Jika segi-4 tersebut merupakan segi-4 garis singgung, gambar lingkaran dalamnya.
```

```text
- Teorema Pitot (syarat perlu): pada segiempat singgung berlaku
AB+CD=BC+DA, yaitu JUMLAH sisi-sisi berhadapan sama (bukan hasil kali).
```

4. Gambarlah suatu ellips jika diketahui kedua titik fokusnya, misalnya P dan Q. Ingat ellips dengan fokus P dan Q adalah tempat kedudukan titik-titik yang jumlah jarak ke P dan ke Q selalu sama (konstan).

5. Gambarlah suatu hiperbola jika diketahui kedua titik fokusnya, misalnya P dan Q. Ingat hiperbola dengan fokus P dan Q adalah tempat kedudukan titik-titik yang nilai mutlak selisih jarak ke P dan ke Q selalu sama (konstan).

## Penyelesaian Soal Latihan Akhir (5 Soal)

Bagian ini memuat teori, komputasi, visualisasi, dan penjelasan jawaban masing-masing soal. Setiap soal menggunakan nama variabel baru sejauh mungkin agar bisa dijalankan secara berurutan dengan ENTER.

### Latihan Akhir 1: Segi-n Beraturan dengan Pusat dan Jari-jari Diketahui

Diketahui titik pusat O=(h,k), bilangan bulat n\>=3, dan jari-jari lingkaran luar rho\>0. Sudut pusat antartitik sudut yang berurutan adalah 2\*pi/n. Semua titik sudut dapat ditulis V\_j=(h+rho\*cos(t0+2\*pi\*j/n),k+rho\*sin(t0+2\*pi\*j/n)). Mengambil j=0,...,n menghasilkan titik terakhir sama dengan pertama, sehingga sisi terakhir otomatis menutup poligon pada plot2d.

Contoh 1a: segi tujuh beraturan (n ganjil, satu titik tepat di atas).

```text
>n7=7; O7=[0,0]; rho7=3; t07=pi/2;
>tt7=t07+2*pi*(0:n7)/n7;
>vx7=O7[1]+rho7*cos(tt7); vy7=O7[2]+rho7*sin(tt7);
>plot2d(vx7,vy7,r=4,>square,title="Segi tujuh beraturan"):
```

![Segi tujuh beraturan](../EMT/Images/TugasAplikom7Godalvo25030630094-138.png)

Panjang setiap sisi, keliling, luas, dan besar sudut dalam adalah: s\_n=2\*rho\*sin(pi/n), K=n\*s\_n, L=(n/2)\*rho^2\*sin(2\*pi/n), dan sudut dalam=(n-2)\*180/n derajat.

```text
>s7=2*rho7*sin(pi/n7); K7=n7*s7; L7=(n7/2)*rho7^2*sin(2*pi/n7);
>s7, K7, L7, 180*(n7-2)/n7
```

```text
2.60330243471
18.2231170429
24.6276916977
128.571428571
```

Semua titik memenuhi (x-h)^2+(y-k)^2=rho^2. Periksa titik pertama:

```text
>(vx7[1]-O7[1])^2+(vy7[1]-O7[2])^2, rho7^2
```

```text
9
9
```

Contoh 1b: segi enam beraturan (n genap). Dengan fase pi/2+pi/n, ada dua titik paling atas yang sejajar pada ketinggian yang sama.

```text
>n6=6; O6=[0,0]; rho6=3; t06=pi/2+pi/n6;
>tt6=t06+2*pi*(0:n6)/n6;
>vx6=O6[1]+rho6*cos(tt6); vy6=O6[2]+rho6*sin(tt6);
>plot2d(vx6,vy6,r=4,>square,title="Segi enam beraturan"):
```

![Segi enam beraturan](../EMT/Images/TugasAplikom7Godalvo25030630094-139.png)

```text
>s6=2*rho6*sin(pi/n6); K6=n6*s6; L6=n6*rho6^2*sin(2*pi/n6)/2;
>s6, K6, L6
```

```text
3
18
23.3826859022
```

Untuk n=6 dan rho=3, panjang sisi 3, keliling 18, luas 27\*sqrt(3)/2 = 23.38268590. Untuk membuat segi-n lain, ubah n, rho, dan fase pada kedua contoh.

### Latihan Akhir 2: Parabola Melalui Tiga Titik

Misalkan parabola berpersamaan y=a\*x^2+b\*x+c, dengan tiga titik berbeda absis: A=(-2,6), B=(0,2), dan C=(2,6). Substitusi menghasilkan SPL: 4a-2b+c=6, c=2, 4a+2b+c=6. Bentuk SPL dapat diselesaikan secara simbolik menggunakan Maxima.

```text
>&solve([4*aa-2*bb+cc=6,cc=2,4*aa+2*bb+cc=6],[aa,bb,cc])
```

```text
[[aa = 1, bb = 0, cc = 2]]
```

Hasil: a=1,b=0,c=2, sehingga y=x^2+2.

```text
>A2=[-2,6]; B2=[0,2]; C2=[2,6];
>plot2d("x^2+2",a=-3,b=3,c=0,d=12,title="Parabola melalui A, B, C");
>plotPoint(A2,"A"); plotPoint(B2,"B"); plotPoint(C2,"C"):
```

![Parabola melalui A, B, C](../EMT/Images/TugasAplikom7Godalvo25030630094-140.png)

Periksa ketiga titik dengan menghitung selisih y-f(x):

```text
>A2[2]-(A2[1]^2+2), B2[2]-(B2[1]^2+2), C2[2]-(C2[1]^2+2)
```

```text
0
0
0
```

Ketiga residu harus nol. Dengan absis berbeda, parabola vertikal berderajat maksimal dua yang melalui ketiga titik adalah tunggal.

### Latihan Akhir 3: Segiempat Garis Singgung

Suatu segiempat cembung disebut segiempat singgung jika terdapat lingkaran yang menyinggung keempat ruas sisinya. Keempat garis bagi sudut dalam bertemu di pusat lingkaran tersebut.

Teorema Pitot (syarat perlu): AB+CD=BC+DA. Pada segiempat cembung ini, periksa kesamaan jumlah sisi berhadapan. Pusat lingkaran dan jari-jarinya ditentukan melalui proyeksi pada keempat sisi.

Ambil segiempat layang-layang dengan A=(0,3), B=(2,0), C=(0,-1), D=(-2,0), yang memenuhi syarat segiempat singgung.

```text
>A4=[0,3]; B4=[2,0]; C4=[0,-1]; D4=[-2,0];
>j4a=angleBisector(D4,A4,B4);
>j4b=angleBisector(A4,B4,C4);
>I4=lineIntersection(j4a,j4b);
>rr4=distance(I4,projectToLine(I4,lineThrough(A4,B4)));
>I4, rr4
```

```text
[0,  0.531129]
1.36948329796
```

Koordinat I4 terletak pada sumbu-y, karena sifat simetri. Nilai eksak komponen y: yI=(3\*sqrt(5)-sqrt(13))/(sqrt(5)+sqrt(13)) sekitar 0.531.

```text
>yI=(3*sqrt(5)-sqrt(13))/(sqrt(5)+sqrt(13)); yI, I4
```

```text
0.531128874149
[0,  0.531129]
```

Verifikasi bahwa jarak pusat ke EMPAT garis sisi sama.

```text
>rAB=distance(I4,projectToLine(I4,lineThrough(A4,B4)));
>rBC=distance(I4,projectToLine(I4,lineThrough(B4,C4)));
>rCD=distance(I4,projectToLine(I4,lineThrough(C4,D4)));
>rDA=distance(I4,projectToLine(I4,lineThrough(D4,A4)));
>rAB, rBC, rCD, rDA
```

**Pembanding.** empat jarak ke garis sisi masing-masing sekitar 1,369483.

Karena jaraknya sama dan keempat kaki proyeksi berada di dalam ruas yang bersangkutan, lingkaran dengan pusat I4 dan jari-jari rAB adalah lingkaran dalam segiempat ini.

```text
>setPlotRange(-3.5,3.5,-2,4);
>plotSegment(A4,B4,"AB"); plotSegment(B4,C4,"BC");
>plotSegment(C4,D4,"CD"); plotSegment(D4,A4,"DA");
>plotCircle(circleWithCenter(I4,rr4),"Lingkaran dalam");
>plotLine(j4a,"Bagi A"); plotLine(j4b,"Bagi B");
>plotPoint(A4,"A"); plotPoint(B4,"B"); plotPoint(C4,"C"); plotPoint(D4,"D");
>plotPoint(I4,"I"):
```

![Latihan Akhir 3: Segiempat Garis Singgung](../EMT/Images/TugasAplikom7Godalvo25030630094-141.png)

Uji Teorema Pitot menggunakan nilai-nilai panjang sisi.

```text
>pAB=distance(A4,B4); pBC=distance(B4,C4);
>pCD=distance(C4,D4); pDA=distance(D4,A4);
>pAB+pCD, pBC+pDA, (pAB+pCD)-(pBC+pDA)
```

**Pembanding.** kedua jumlah panjang sisi sekitar 5,841619. Selisihnya nol.

Dua jumlah berhadapan sama, keduanya sqrt(13)+sqrt(5).

Kesimpulan: konstruksi ini benar-benar merupakan segiempat singgung.

### Latihan Akhir 4: Elips dengan Kedua Fokus Diketahui

Dua fokus saja belum menentukan elips tunggal; nilai jumlah jarak harus ditentukan. Pilih F1=(-2,0), F2=(2,0), sehingga c=2. Tetapkan jumlah jarak ke kedua fokus 2a=6; diperoleh a=3 dan b=sqrt(a^2-c^2)=sqrt(5). Persamaan baku elips adalah x^2/9+y^2/5=1. Parametrisasi: x=a\*cos(t), y=b\*sin(t), 0\<=t\<=2\*pi.

```text
>F1e=[-2,0]; F2e=[2,0]; ae=3; ce=2; be=sqrt(ae^2-ce^2);
>te=linspace(0,2*pi,501); xe=ae*cos(te); ye=be*sin(te);
>plot2d(xe,ye,r=4,>square,title="Elips berfokus (-2,0) dan (2,0)");
>plotPoint(F1e,"F1"); plotPoint(F2e,"F2"):
```

![Elips berfokus (-2,0) dan (2,0)](../EMT/Images/TugasAplikom7Godalvo25030630094-142.png)

Pemeriksaan titik pada elips, misalnya T=(0,sqrt(5)).

```text
>Te=[0,sqrt(5)];
>distance(Te,F1e)+distance(Te,F2e), 2*ae
```

**Pembanding.** kedua nilai sama dengan 6.

```text
>Te[1]^2/ae^2+Te[2]^2/be^2
```

```text
1
```

Hasil harus 6 dan 1. Jadi jarak ke fokus memang berjumlah tetap. Luas elips = pi\*a\*b, yaitu 3\*pi\*sqrt(5).

```text
>pi*ae*be
```

```text
21.0744441931
```

### Latihan Akhir 5: Hiperbola dengan Kedua Fokus Diketahui

Dua fokus saja belum menentukan hiperbola tunggal; nilai mutlak selisih jarak juga harus ditetapkan. Gunakan F1=(-2,0), F2=(2,0), c=2. Pilih nilai mutlak selisih jarak ke fokus =2a=2, maka a=1, b=sqrt(c^2-a^2)=sqrt(3). Persamaan hiperbola: x^2/1-y^2/3=1. Parametrisasi cabang kanan: (a\*cosh(t),b\*sinh(t)). Cabang kiri: (-a\*cosh(t),b\*sinh(t)), t dalam bilangan real.

```text
>ah=1; ch=2; bh=sqrt(ch^2-ah^2);
>th=linspace(-1.5,1.5,501);
>xh=ah*cosh(th); yh=bh*sinh(th);
>plot2d(xh,yh,r=5,>square,title="Hiperbola dua fokus");
>plot2d(-xh,yh,>add);
>plotPoint(F1e,"F1"); plotPoint(F2e,"F2"):
```

![Hiperbola dua fokus](../EMT/Images/TugasAplikom7Godalvo25030630094-143.png)

Uji titik V=(1,0), titik puncak cabang kanan.

```text
>Vh=[1,0];
>abs(distance(Vh,F1e)-distance(Vh,F2e)), 2*ah
```

**Pembanding.** kedua nilai sama dengan 2.

```text
>Vh[1]^2/ah^2-Vh[2]^2/bh^2
```

```text
1
```

Hasil harus 2 dan 1. Asimtotnya y=+sqrt(3)\*x dan y=-sqrt(3)\*x; kedua cabang mendekati asimtot tersebut.

## Pengayaan: Geometri Analitik dan Verifikasi Hasil

### Pengayaan 1: Titik Tengah, Garis Sumbu, Garis Tinggi, dan Garis Berat

Diketahui A=(0,0), B=(4,0), C=(1,3). Titik tengah AB=(2,0). Garis berat C ke AB melalui C dan M. Garis tinggi dari C tegak lurus AB; garis sumbu AB melalui M dan tegak lurus AB. Garis bagi sudut A membagi sudut BAC sama besar.

```text
>Ag=[0,0]; Bg=[4,0]; Cg=[1,3];
>Mg=(Ag+Bg)/2;
>gs=middlePerpendicular(Ag,Bg);
>gb=lineThrough(Cg,Mg);
>gt=perpendicular(Cg,lineThrough(Ag,Bg));
>bis=angleBisector(Bg,Ag,Cg);
>Mg, gs, gb, gt, bis
```

```text
[2,  0]
[-4,  0,  -8]
[3,  1,  6]
[-4,  0,  -4]
[2.73509,  -3.79473,  0]
```

```text
>setPlotRange(-1,5,-1,5);
>plotSegment(Ag,Bg,"AB"); plotSegment(Bg,Cg,"BC"); plotSegment(Cg,Ag,"CA");
>plotPoint(Ag,"A"); plotPoint(Bg,"B"); plotPoint(Cg,"C"); plotPoint(Mg,"M");
>plotLine(gs,"Sumbu"); plotLine(gb,"Berat");
>plotLine(gt,"Tinggi"); plotLine(bis,"Bagi"):
```

![Pengayaan 1: Titik Tengah, Garis Sumbu, Garis Tinggi, dan Garis Berat](../EMT/Images/TugasAplikom7Godalvo25030630094-144.png)

Persamaan garis sumbu AB adalah x=2; garis tinggi C adalah x=1. Garis berat C-M melalui (1,3) dan (2,0), sehingga y=-3x+6. Keliling segitiga adalah AB+BC+CA, luasnya 6.

```text
>Kg=distance(Ag,Bg)+distance(Bg,Cg)+distance(Cg,Ag);
>Lg=areaTriangle(Ag,Bg,Cg);
>Kg, Lg
```

**Pembanding.** keliling 11,404918 satuan dan luas 6 satuan persegi.

### Pengayaan 2: Persamaan Lingkaran melalui Tiga Titik

Diketahui U=(0,0), V=(4,0), W=(0,3). Ketiganya membentuk segitiga siku-siku dengan hipotenusa VW, sehingga pusat lingkaran luarnya adalah titik tengah VW, yaitu (2,1.5), dan R=2.5.

```text
>U2=[0,0]; V2=[4,0]; W2=[0,3];
>cUVW=circleThrough(U2,V2,W2);
>O2=getCircleCenter(cUVW); R2=getCircleRadius(cUVW);
>O2, R2
```

**Pembanding.** absis pusat 2, ordinat pusat 1,5, dan jari-jari 2,5.

Persamaan lingkaran: (x-2)^2+(y-1.5)^2=6.25.

```text
>setPlotRange(-1,5,-1,4.5);
>plotPoint(U2,"U"); plotPoint(V2,"V"); plotPoint(W2,"W"); plotPoint(O2,"O");
>plotSegment(U2,V2); plotSegment(V2,W2); plotSegment(W2,U2);
>plotCircle(cUVW,"UVW"):
```

![Pengayaan 2: Persamaan Lingkaran melalui Tiga Titik](../EMT/Images/TugasAplikom7Godalvo25030630094-145.png)

```text
>distance(O2,U2), distance(O2,V2), distance(O2,W2)
```

**Pembanding.** ketiga jari-jari 2,5.

Ketiga jarak pusat ke titik U,V,W sama dengan 2.5.

```text
>pi*R2^2, 2*pi*R2
```

**Pembanding.** luas 19,634954 dan keliling 15,707963.

Luas lingkaran = 6.25\*pi dan keliling = 5\*pi.

### Pengayaan 3: Titik Potong Garis-Lingkaran dan Dua Lingkaran

Lingkaran satuan x^2+y^2=1 dipotong garis y=0 di (-1,0) dan (1,0).

```text
>cUnit=circleWithCenter([0,0],1);
>gH=lineThrough([-2,0],[2,0]);
>{H1,H2,jH}=lineCircleIntersections(gH,cUnit);
>H1, H2, jH
```

**Pembanding.** dua titik potong, yaitu (1, 0) dan (−1, 0).

```text
>setPlotRange(-2,2,-2,2);
>plotCircle(cUnit,"Satuan"); plotLine(gH,"y=0");
>plotPoint(H1,"H1"); plotPoint(H2,"H2"):
```

![Pengayaan 3: Titik Potong Garis-Lingkaran dan Dua Lingkaran](../EMT/Images/TugasAplikom7Godalvo25030630094-146.png)

Dua lingkaran dengan pusat (-1,0) dan (1,0) dan jari-jari sqrt(5) memiliki titik potong (0,2) dan (0,-2).

```text
>cK1=circleWithCenter([-1,0],sqrt(5));
>cK2=circleWithCenter([1,0],sqrt(5));
>{K1,K2,jK}=circleCircleIntersections(cK1,cK2);
>K1, K2, jK
```

**Pembanding.** dua titik potong, yaitu (0, 2) dan (0, −2).

```text
>setPlotRange(-4,4,-4,4);
>plotCircle(cK1,"c1"); plotCircle(cK2,"c2");
>plotPoint(K1,"K1"); plotPoint(K2,"K2"):
```

![Pengayaan 3: Titik Potong Garis-Lingkaran dan Dua Lingkaran](../EMT/Images/TugasAplikom7Godalvo25030630094-147.png)

Pemeriksaan: titik potong berjarak sqrt(5) dari kedua pusat.

```text
>distance(K1,[-1,0]), distance(K1,[1,0])
```

**Pembanding.** kedua jarak sama dengan akar 5 atau sekitar 2,236068.

### Pengayaan 4: Parabola dari Fokus dan Garis Arah

Diketahui fokus F=(0,1) dan garis arah y=-1. Setiap titik (x,y) pada parabola memenuhi sqrt(x^2+(y-1)^2)=abs(y+1). Kuadratkan dan sederhanakan menjadi x^2=4y, yakni y=x^2/4.

```text
>Fp=[0,1]; dp=lineThrough([-4,-1],[4,-1]);
>plot2d("x^2/4",a=-4,b=4,c=-2,d=5,title="Parabola fokus dan garis arah");
>plotLine(dp,"Direktriks"); plotPoint(Fp,"F"):
```

![Parabola fokus dan garis arah](../EMT/Images/TugasAplikom7Godalvo25030630094-148.png)

Uji T=(2,1): jarak TF=2 dan jarak ke direktriks=2.

```text
>Tp=[2,1];
>distance(Tp,Fp), distance(Tp,projectToLine(Tp,dp))
```

**Pembanding.** kedua jarak sama dengan 2.

### Pengayaan 5: Pemeriksaan Rumus Luas dan Jari-jari Segitiga

Untuk A=(0,0), B=(4,0), C=(0,3), sisi-sisinya 3,4,5. Semikeliling s=6, luas Heron sqrt(6\*3\*2\*1)=6, jari-jari lingkaran dalam r=L/s=1 dan jari-jari lingkaran luar R=abc/(4L)=60/24=2.5. Hal ini memverifikasi rumus-rumus utama.

```text
>AH=[0,0]; BH=[4,0]; CH=[0,3];
>aaH=distance(BH,CH); bbH=distance(CH,AH); ccH=distance(AH,BH);
>ssH=(aaH+bbH+ccH)/2;
>LH=sqrt(ssH*(ssH-aaH)*(ssH-bbH)*(ssH-ccH));
>rH=LH/ssH; RH=aaH*bbH*ccH/(4*LH);
>aaH, bbH, ccH, ssH, LH, rH, RH
```

**Pembanding.** panjang sisi 5, 3, 4. Semikeliling 6, luas 6, jari-jari dalam 1 dan jari-jari luar 2,5.

```text
>areaTriangle(AH,BH,CH), getCircleRadius(circleThrough(AH,BH,CH))
```

**Pembanding.** luas segitiga 6 dan jari-jari lingkaran luar 2,5.

Semua hasil sesuai: (5,3,4), s=6, L=6, r=1, R=2.5.

