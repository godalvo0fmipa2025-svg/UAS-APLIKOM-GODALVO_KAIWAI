# Statistika dengan Euler Math Toolbox

**Tugas 8 · Aplikasi Komputer**  
Godalvo Hendrison Kaiwai · NIM 25030630094 · Matematika F, Universitas Negeri Yogyakarta

Membaca data, menangani nilai hilang, membandingkan distribusi, dan menafsirkan hasil regresi serta uji statistik. Perhitungan pembanding pada tabel survei dan berkas CSV menggunakan data lampiran.

[Buka PDF](../docs/TugasAplikom8Godalvo25030630094.pdf) · [Notebook EMT](../EMT/TugasAplikom8Godalvo25030630094.en) · [Sumber LaTeX](../LaTeX/TugasAplikom8Godalvo25030630094.tex)

Mata kuliah Aplikasi Komputer, Matematika S1, Universitas Negeri Yogyakarta Pekan 13-14 | Notebook latihan dan penyelesaian soal

### Isi notebook

Bagian 1-8 mencakup deskriptif, tabel, distribusi, visualisasi, regresi, simulasi, dan uji statistika. Bagian 9 memperkenalkan sintaks EMT bagi pengguna R. Bagian 10 memuat pembacaan dan penulisan berkas, bingkai data berlabel, serta analisis data dari Internet. Bagian 11 berisi tiga soal tambahan dengan teori, perhitungan, dan interpretasi.

## 01 | Statistika deskriptif dan data berkelompok

Vektor satu baris dapat menyimpan satu variabel, sedangkan matriks dapat menyimpan beberapa variabel. Untuk tabulasi data, setiap baris biasanya mewakili satu pengamatan dan setiap kolom mewakili satu variabel. Fungsi mean() dan dev() bekerja per baris, sehingga data pada satu kolom sering perlu ditranspos atau diambil dengan tablecol().

Rata-rata diperoleh dari jumlah nilai dibagi banyaknya pengamatan. Median adalah nilai tengah setelah pengurutan. Simpangan baku sampel mengukur sebaran terhadap rata-rata dengan pembagi n-1 pada ragam sampel.

Dari sepuluh hasil pengukuran berikut, hitung median, rata-rata, dan simpangan baku sampelnya.

```text
> M=[1000,1004,998,997,1002,1001,998,1004,998,997]; ...
>median(M), mean(M), dev(M),
```

```text
999
999.9
2.72641400622
```

Ringkasan lima angka di bawah memakai median dari masing-masing separuh data. Jangkauan antarkuartil (IQR) adalah Q3 dikurangi Q1.

```text
>statLima=quartiles(M,outliers=none);
>writetable(statLima,labc=["Min","Q1","Median","Q3","Maks"])
```

```text
Min        Q1    Median        Q3      Maks
997       998       999      1002      1004
```

```text
>statLima[4]-statLima[2]
```

```text
4
```

Diagram kotak memperlihatkan median, kuartil, ujung kumis, dan pencilan. Data ini tidak memiliki pencilan menurut aturan 1,5 kali jangkauan antarkuartil.

```text
>aspect(1.75); boxplot(M,["Hasil pengukuran"]):
```

![01 | Statistika deskriptif dan data berkelompok](../EMT/Images/TugasAplikom8Godalvo25030630094-001.png)

Dengan pendekatan distribusi normal, kita taksir peluang hasil pengukuran melebihi 1005. Fungsi normaldis(x,m,d) memberikan peluang kumulatif P(X \<= x) untuk rata-rata m dan simpangan baku d. Peluang ekor kanan adalah 1 dikurangi peluang kumulatif.

$$
\text{normaldis}(x,m,d)=\int_{-\infty}^x \frac{1}{d\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{t-m}{d})^2}\,dt.
$$

Fungsi print() menampilkan hasil dalam persen dengan dua angka desimal.

```text
>print((1-normaldis(1005,mean(M),dev(M)))*100,2,unit=" %")
```

```text
3.07 %
```

Contoh berikut memuat frekuensi tinggi badan pria dalam delapan kelas.

```text
>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];
```

Gambar histogram frekuensi dengan batas kelas pada sumbu mendatar.

```text
>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\/", ...
>  title="Distribusi tinggi badan",xl="Tinggi badan",yl="Frekuensi"):
```

![Distribusi tinggi badan](../EMT/Images/TugasAplikom8Godalvo25030630094-002.png)

Susun tabel dengan tiga kolom yang memuat batas bawah, batas atas, dan frekuensi tiap kelas. Judul kolom diberikan sebagai vektor teks.

```text
>T:=r[1:8]' | r[2:9]' | v'; writetable(T,labc=["BB","BA","Frek"])
```

```text
   BB        BA      Frek
155.5     159.5        22
159.5     163.5        71
163.5     167.5       136
167.5     171.5       169
171.5     175.5       139
175.5     179.5        71
179.5     183.5        32
183.5     187.5         8
```

Frekuensi relatif diperoleh dengan membagi frekuensi kelas dengan total pengamatan. Kolom terakhir mengakumulasi persentase dari kelas pertama sampai kelas berjalan.

```text
>statFrekRel=100*v/sum(v); statFrekKum=cumsum(statFrekRel);
>writetable(T|statFrekRel'|statFrekKum', ...
>  labc=["BB","BA","Frek","Relatif %","Kumulatif %"],wc=13,dc=2)
```

```text
   BB           BA         Frek    Relatif %  Kumulatif %
155.5        159.5           22          3.4          3.4
159.5        163.5           71        10.96        14.35
163.5        167.5          136        20.99        35.34
167.5        171.5          169        26.08        61.42
171.5        175.5          139        21.45        82.87
175.5        179.5           71        10.96        93.83
179.5        183.5           32         4.94        98.77
183.5        187.5            8         1.23          100
```

Ada 648 pengamatan. Kelas dengan frekuensi terbesar adalah 167,5 sampai kurang dari 171,5, dengan 169 pengamatan. Rata-rata data berkelompok dapat ditaksir dengan mengganti setiap pengamatan di dalam kelas dengan titik tengah kelasnya. Gunakan rata-rata dari dua batas kelas untuk memperoleh titik tengah.

Operator | menggabungkan kolom secara mendatar. Fungsi writetable() menampilkan tabel dengan judul kolom yang diberikan melalui labc.

```text
>(T[,1]+T[,2])/2 // Titik tengah setiap kelas
```

```text
157.5
161.5
165.5
169.5
173.5
177.5
181.5
185.5
```

Cara lain memperoleh titik tengah adalah memakai fold() dengan bobot \[0.5,0.5\] pada dua batas yang bersebelahan.

```text
>M=fold(r,[0.5,0.5])
```

```text
[157.5,  161.5,  165.5,  169.5,  173.5,  177.5,  181.5,  185.5]
```

Hitung rata-rata dan simpangan baku dengan memasukkan frekuensi sebagai bobot titik tengah. Kedua hasil merupakan taksiran untuk data berkelompok.

```text
>{m,d}=meandev(M,v); m, d,
```

```text
169.901234568
5.98912964449
```

Tambahkan kurva normal di atas histogram. Fungsi kerapatan normal dengan rata-rata m dan simpangan baku d adalah sebagai berikut.

$$
f(x)=\frac{1}{d\sqrt{2\pi}}e^{-\frac{(x-m)^2}{2d^2}}.
$$

Luas kurva kerapatan adalah 1. Untuk membandingkannya dengan histogram frekuensi berlebar kelas sama, kalikan kerapatan dengan banyak pengamatan dan lebar kelas, yaitu 4. Tinggi kurva yang terbentuk mendekati frekuensi harapan per kelas di sekitar titik tersebut.

```text
>plot2d("qnormal(x,m,d)*sum(v)*4", ...
>  xmin=min(r),xmax=max(r),thickness=3,add=1):
```

![01 | Statistika deskriptif dan data berkelompok](../EMT/Images/TugasAplikom8Godalvo25030630094-003.png)

## 02 | Membaca dan meringkas tabel

Berkas table.dat di folder notebook berisi hasil survei. Data diambil dari buku Einfuhrung in die Statistik mit R karya A. Handl, sebagaimana disebutkan di modul. Lihat empat baris awal, termasuk judul kolom.

```text
>printfile("table.dat",4);
```

**Pembanding.** tabel memiliki tujuh kolom. Tiga responden pertama berusia 30, 23, dan 26 tahun.

Tiga baris pertama dari berkas table.dat.

```text
Person Sex  Age Titanic Evaluation  Tip Problem
     1   m   30       n          . 1.80       n
     2   f   23       y          g 1.80       n
     3   f   26       y          g 1.80       y
```

Tabel berisi tujuh kolom angka atau token, yaitu kode kategori berbentuk teks. Tetapkan daftar token untuk kolom kategoris. Fungsi strtokens() memecah sebuah teks menjadi vektor token.

```text
>mf:=["m","f"]; yn:=["y","n"]; ev:=strtokens("g vg m b vb");
```

Saat membaca tabel, tok2, tok4, dan seterusnya menentukan pemetaan token untuk kolom yang bersangkutan. Gunakan := pada argumen tambahan tersebut karena nama-nama itu berada di luar daftar parameter formal readtable().

```text
>{MT,hd}=readtable("table.dat",tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);
>load over statistics;
```

Gunakan daftar token yang sama saat menampilkan sepuluh pengamatan awal.

```text
>writetable(MT[1:10],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);
```

**Pembanding.** sepuluh baris pertama mencakup responden 1–10. Usia responden ke-10 adalah 26 tahun.

Titik menandai data yang hilang. Jika daftar kategori belum diketahui, cukup sebutkan nomor kolom kategoris dengan ctok. EMT akan mencari dan memberi kode untuk token yang dijumpai.

```text
>ctok=[2,4,5,7]; {MT,hd,tok}=readtable("table.dat",ctok=ctok);
```

Fungsi readtable() juga mengembalikan daftar token yang ditemukan.

```text
>tok
```

**Pembanding.** kategori yang dijumpai meliputi m dan f, y dan n, serta g, vg, dan m. Tanda titik menyatakan nilai hilang.

Di dalam matriks, kategori disimpan sebagai kode numerik. Secara bawaan, teks "." dibaca sebagai nilai hilang dan disimpan sebagai NAN. Parameter NA dan NAval memungkinkan penanda atau nilai pengganti lain.

```text
>MT[1]
```

**Pembanding.** baris pertama memuat responden 1, jenis kelamin m, usia 30, Titanic n, evaluasi kosong, tip 1,80 dan masalah n.

Tampilkan matriks kode tanpa memetakan kembali kategori ke label aslinya.

```text
>writetable(MT,wc=5)
```

**Pembanding.** tabel memiliki 25 baris dan 7 kolom.

Hasil lengkap readtable() dapat disimpan dalam koleksi bernama Table.

```text
>Table={{readtable("table.dat",ctok=ctok)}};
```

Untuk menampilkan kembali label kategori, gunakan ctok dan tok yang sama. Jika memakai koleksi Table, daftar token sudah tersimpan di dalamnya.

```text
>writetable(Table,ctok=ctok,wc=5);
```

Fungsi tablecol() mengembalikan kolom yang dipilih sebagai baris serta indeks pengamatan yang lengkap pada semua kolom tersebut. Baris dengan NAN pada salah satu kolom pilihan dilewati.

```text
>{c,i}=tablecol(MT,[5,6]);
```

**Pembanding.** 16 baris memiliki penilaian dan tip sekaligus.

Gunakan indeks tersebut untuk menampilkan nomor responden, penilaian, dan tip hanya pada baris yang lengkap.

```text
>j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok)
```

Ambil matriks data dari elemen pertama koleksi Table.

```text
>MT=Table[1];
```

Rata-rata tip dihitung dari 24 nilai yang tersedia. Nilai yang hilang dilewati dan hasil rata-ratanya 2,175 dalam satuan data.

```text
>mean(tablecol(MT,6))
```

**Pembanding.** rata-rata 24 tip yang tersedia adalah 2,175.

Fungsi getstatistics() mengembalikan kode unik dan banyak kemunculan tiap kode. Terapkan pada kolom kedua yang berisi kategori m dan f.

```text
>{xu,count}=getstatistics(tablecol(MT,2)); xu, count,
```

Tampilkan frekuensi dengan label kategori semula sebagai judul baris.

```text
>writetable(count',labr=tok[xu])
```

**Pembanding.** frekuensi m = 12 dan f = 13.

Fungsi selectrows() memilih indeks baris dengan kategori tertentu. Cari dahulu kode untuk penilaian g dan vg di vektor token.

```text
>v:=indexof(tok,["g","vg"])
```

Pilih pengamatan yang kode penilaiannya termasuk dalam v, lalu urutkan berdasarkan kolom kelima.

```text
>MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5);
```

**Pembanding.** 15 responden memberikan penilaian g atau vg.

Tampilkan hasil seleksi dengan label kategori aslinya.

```text
>writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7);
```

Untuk membuat tabulasi silang, ambil kolom 2 dan 4. Urutkan dahulu menurut kode pada kedua kolom itu untuk melihat pasangan kategori.

```text
>i=sortedrows(MT,[2,4]);  ...
>  writetable(tablecol(MT[i],[2,4])',ctok=[1,2],tok=tok)
```

Gunakan getstatistics() dengan dua vektor untuk menghitung banyaknya pengamatan pada setiap pasangan kategori.

```text
>MT24=tablecol(MT,[2,4]); ...
>{xu1,xu2,count}=getstatistics(MT24[1],MT24[2]); ...
>writetable(count,labr=tok[xu1],labc=tok[xu2])
```

**Pembanding.** untuk m, 5 responden berada di kategori y dan 7 di n. Untuk f, 12 di y dan 1 di n.

Simpan tabel silang ke berkas keluaran khusus latihan.

```text
>filename="hasil/Tugas8_silang.dat"; ...
>writetable(count,labr=tok[xu1],labc=tok[xu2],file=filename);
```

Baca kembali tabel dengan judul kolom dan label baris.

```text
>{MT2,hd,tok2,hdr}=readtable(filename,>clabs,>rlabs); ...
>writetable(MT2,labr=hdr,labc=hd)
```

Berkas latihan yang baru dibuat dapat dihapus dengan fileremove().

```text
>fileremove(filename);
```

## 03 | Distribusi kontinu dan pembangkitan sampel

Fungsi normal(1,1000) membuat sampel 1.000 nilai normal baku. Mode distribution pada plot2d() menampilkan histogram dalam skala kerapatan. Tambahkan kurva kerapatan normal baku sebagai pembanding.

```text
>p=normal(1,1000);
>plot2d(p,distribution=20,style="\/", ...
>  title="Sampel normal baku",xl="Nilai",yl="Kerapatan");
>plot2d("qnormal(x,0,1)",color=red,thickness=2,>add):
```

![Sampel normal baku](../EMT/Images/TugasAplikom8Godalvo25030630094-004.png)

Tinggi batang berubah jika sampel diambil ulang, sedangkan kurva teoritis tetap. Ulangi ketiga perintah dari pembangkitan sampel untuk membandingkan.

Berikut dua sampel baru, masing-masing berukuran 1.000. Rata-rata sampel biasanya dekat 0 dan simpangan bakunya dekat 1. Nilai tepatnya berubah pada setiap pengambilan, sedangkan parameter populasi tetap.

```text
>simNormal=normal(2,1000);
>writetable(mean(simNormal)|dev(simNormal), ...
>  labc=["Rata-rata","Simpangan"],labr=["Sampel A","Sampel B"],dc=4)
```

```text
         Rata-rata Simpangan
Sampel A    0.0239    1.0301
Sampel B    0.0494    0.9589
```

Bandingkan sepuluh sampel normal, masing-masing berisi 1.000 nilai. Kotak mencakup kuartil pertama sampai ketiga. Garis di dalam kotak adalah median. Titik setelah ujung kumis menunjukkan pencilan menurut aturan yang digunakan oleh boxplot().

```text
>p=normal(10,1000); boxplot(p):
```

![03 | Distribusi kontinu dan pembangkitan sampel](../EMT/Images/TugasAplikom8Godalvo25030630094-005.png)

Fungsi intrandom() membangkitkan bilangan bulat acak berpeluang sama. Simulasikan 6.000 lemparan dadu bersisi enam. Fungsi getmultiplicities(v,x) menghitung kemunculan tiap unsur v dalam x. Fungsi columnsplot() menampilkan frekuensi dan garis merah menandai frekuensi harapan 1.000 untuk setiap sisi.

```text
>k=intrandom(1,6000,6);  ...
>columnsplot(getmultiplicities(1:6,k));  ...
>ygrid(1000,color=red):
```

![03 | Distribusi kontinu dan pembangkitan sampel](../EMT/Images/TugasAplikom8Godalvo25030630094-006.png)

Untuk bilangan bulat dengan peluang yang ditetapkan sendiri, gunakan randpint(). Di sini peluang untuk hasil 1, 2, dan 3 berturut-turut adalah 0,4, 0,1, dan 0,5.

```text
>randpint(1,1000,[0.4,0.1,0.5]); getmultiplicities(1:3,%)
```

```text
[418,  93,  489]
```

EMT juga dapat membuat sampel dari distribusi eksponensial. Kerapatannya untuk x \>= 0 ditentukan oleh laju positif lambda. Di luar daerah tersebut, kerapatannya nol.

$$
f_X(x)=\lambda e^{-\lambda x},\qquad \lambda=1/\mu.
$$

Fungsi randexponential() menerima rata-rata mu. Contoh memakai mu=2, sehingga lajunya 0,5.

```text
>plot2d(randexponential(1,1000,2),>distribution):
```

![03 | Distribusi kontinu dan pembangkitan sampel](../EMT/Images/TugasAplikom8Godalvo25030630094-007.png)

Fungsi distribusi kumulatif F(x) memberikan peluang P(X \<= x). Fungsi inversnya memberikan kuantil pada peluang kumulatif tertentu.

```text
>plot2d("normaldis",-4,4, ...
>  title="Distribusi kumulatif normal baku",xl="x",yl="P(X <= x)"):
```

![Distribusi kumulatif normal baku](../EMT/Images/TugasAplikom8Godalvo25030630094-008.png)

Gambar kerapatan normal dengan rata-rata 1 dan simpangan baku 1,5. Arsir selang dari 2 hingga 5 untuk melihat daerah peluangnya.

```text
>plot2d("qnormal(x,1,1.5)",-4,6);  ...
>plot2d("qnormal(x,1,1.5)",a=2,b=5,>add,>filled):
```

![03 | Distribusi kontinu dan pembangkitan sampel](../EMT/Images/TugasAplikom8Godalvo25030630094-009.png)

Hitung peluang daerah yang diarsir melalui selisih peluang kumulatif pada kedua batas.

```text
>normaldis(5,1,1.5)-normaldis(2,1,1.5)
```

```text
0.248662156979
```

Peluang yang sama dapat dihitung dengan integral numerik kerapatan.

$$
\int_2^5 \frac{1}{1.5\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{x-1}{1.5})^2}\,dx.
$$

```text
>gauss("qnormal(x,1,1.5)",2,5)
```

```text
0.248662156979
```

Bandingkan kuantil 95% binomial dengan kuantil normal yang mempunyai rata-rata dan simpangan baku sama. Fungsi invbindis() menginterpolasi nilai antarbatas bulat. Kuantil binomial bulat terkecil dengan peluang kumulatif sekurang-kurangnya 0,95 adalah 526.

```text
>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5*sqrt(1000))
```

```text
525.516721219
526.007419394
```

Fungsi qchidis() menghitung kerapatan khi-kuadrat. Vektor kolom derajat bebas menghasilkan beberapa kurva sekaligus, untuk 5, 10, hingga 50.

```text
>plot2d("qchidis(x,(5:5:50)')",0,50):
```

![03 | Distribusi kontinu dan pembangkitan sampel](../EMT/Images/TugasAplikom8Godalvo25030630094-010.png)

Bandingkan keluaran chidis() dengan integral numerik kerapatan qchidis(). Keduanya menghitung P(X \<= 1,5) pada derajat bebas 2.

Gunakan invchidis() untuk mencari kuantil dari peluang kumulatif dan chicdis() untuk menghitung peluang ekor kanan.

```text
>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)
```

```text
0.527633447259
0.527633447259
```

## 04 | Distribusi diskret

Pembangkitan dari distribusi diskret dapat dilakukan melalui peluang kumulatif. Tentukan batas dari 0 sampai 1, lalu cari selang tempat nilai acak seragam jatuh.

```text
>wd = 0|((1:6)+[-0.01,0.01,0,0,0,0])/6
```

```text
[0,  0.165,  0.335,  0.5,  0.666667,  0.833333,  1]
```

Peluang munculnya sisi i adalah selisih wd\[i+1\] dan wd\[i\]. Pada dadu ini, peluang sisi kedua sedikit lebih tinggi dari 1/6. Fungsi find(v,x) mengembalikan indeks selang tempat x jatuh pada v yang terurut. Argumen x dapat berupa vektor.

```text
>function wrongdice (n,m) := find(wd,random(n,m))
```

Simulasi yang besar membantu memperlihatkan penyimpangan kecil itu.

```text
>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):
```

![04 | Distribusi diskret](../EMT/Images/TugasAplikom8Godalvo25030630094-011.png)

Aturan eksplorasi berikut menghitung selisih absolut terbesar antara frekuensi relatif dan 1/K, dengan K jumlah sisi. Nilai 1 menunjukkan selisih terbesar di bawah ambang delta/sqrt(n). Aturan ini dipakai untuk ilustrasi dan belum dikalibrasi sebagai uji hipotesis pada taraf tertentu.

$$
\max_i\left|f_i-\frac{1}{K}\right|<\frac{\delta}{\sqrt{n}}.
$$

```text
>function checkrandom (v, K=6, delta=1) ...
   n=cols(v);
   fr=getmultiplicities(1:K,v);
   return max(abs(fr/n-1/K))<delta/sqrt(n);
   endfunction
```

Dadu berbobot cenderung menghasilkan 0 pada simulasi ini.

```text
>checkrandom(wrongdice(1,1000000))
```

```text
0
```

Bandingkan dengan dadu seragam bawaan. Hasil dapat berubah saat diulang.

```text
>checkrandom(intrandom(1,1000000,6))
```

```text
1
```

Fungsi bindis(i,n,p) menghasilkan peluang paling banyak i sukses dalam n percobaan Bernoulli independen dengan peluang sukses p.

```text
>bindis(410,1000,0.4)
```

```text
0.751401349654
```

Interval Clopper-Pearson untuk p diperoleh dengan membalik peluang ekor binomial, yang berkaitan dengan kuantil distribusi beta. Untuk 410 keberhasilan dari 1.000 percobaan, interval 95% adalah sekitar \[0,3793, 0,4412\].

```text
>clopperpearson(410,1000)
```

```text
[0.37932,  0.441212]
```

Periksa peluang kumulatif dengan menjumlahkan peluang setiap nilai. Untuk n besar, bindis() lebih efisien dan lebih stabil daripada penjumlahan langsung.

```text
>p=0.4; i=0:410; n=1000; sum(bin(n,i)*p^i*(1-p)^(n-i))
```

```text
0.751401349655
```

Gunakan invbindis() untuk memperoleh kuantil binomial terinterpolasi.

```text
>invbindis(0.75,1000,0.4)
```

```text
409.932733047
```

Dalam permainan bridge, lima kartu yang dicari tersebar di dua tangan lawan (masing-masing 13 kartu). Hitung peluang pembagian 0 lawan 5 atau 1 lawan 4 beserta pasangan sebaliknya, memakai distribusi hipergeometrik.

```text
>2*hypergeomsum(1,5,13,26)
```

```text
0.321739130435
```

Fungsi randmultinomial() menyimulasikan tiga kategori sekaligus. Setiap baris berikut memuat frekuensi kategori dari 1.000 percobaan.

```text
>randmultinomial(10,1000,[0.4,0.1,0.5])
```

```text
416            87           497
430           105           465
411           104           485
393           100           507
390           111           499
423            82           495
411            97           492
394            94           512
390           112           498
409           121           470
```

## 05 | Visualisasi data dan pilihan diagram

Data jumlah kursi hasil pemilu parlemen Jerman sejak 1990 digunakan untuk membandingkan bentuk penyajian yang berbeda.

```text
>BW := [ ...
>1990,662,319,239,79,8,17; ...
>1994,672,294,252,47,49,30; ...
>1998,669,245,298,43,47,36; ...
>2002,603,248,251,47,55,2; ...
>2005,614,226,222,61,51,54; ...
>2009,622,239,146,93,68,76; ...
>2013,631,311,193,0,63,64];
```

Simpan singkatan lima kelompok partai sebagai vektor teks.

```text
>P:=["CDU/CSU","SPD","FDP","Gr","Li"];
```

Kolom pertama berisi tahun. Kolom kedua berisi jumlah kursi parlemen. Kolom ketiga sampai ketujuh berisi kursi lima kelompok yang ditampilkan. Fungsi sum(BT) menghitung jumlah kursi kelima kelompok per tahun.

```text
>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]';
```

Tampilkan persentase dengan nama partai sebagai judul kolom dan tahun sebagai label baris. Lebar kolom ditetapkan melalui wc. Kolom dapat diperlebar secara otomatis agar label terbaca.

```text
>writetable(BT*100,wc=6,dc=0,>fixed,labc=P,labr=YT)
```

```text
     CDU/CSU   SPD   FDP    Gr    Li
1990      48    36    12     1     3
1994      44    38     7     7     4
1998      37    45     6     7     5
2002      41    42     8     9     0
2005      37    36    10     8     9
2009      38    23    15    11    12
2013      49    31     0    10    10
```

Perkalian matriks berikut menjumlahkan persentase CDU/CSU dan SPD. Pangsa gabungan kedua kelompok pada 2009 lebih kecil daripada pada 1990. Persentase pada tabel merujuk pada total lima kelompok yang ditampilkan.

```text
>BT1:=(BT.[1;1;0;0;0])'*100
```

```text
[84.29,  81.25,  81.1659,  82.7529,  72.9642,  61.8971,  79.8732]
```

Pakai statplot() untuk menampilkan titik dan garis sekaligus. Efek serupa dapat dibuat dengan dua panggilan plot2d() dan opsi \>add.

```text
>statplot(YT,BT1,"b",xl="Tahun pemilu",yl="Pangsa kursi gabungan (%)"):
```

![05 | Visualisasi data dan pilihan diagram](../EMT/Images/TugasAplikom8Godalvo25030630094-012.png)

Tentukan satu warna untuk setiap kelompok partai.

```text
>CP:=[rgb(0.5,0.5,0.5),red,yellow,green,rgb(0.8,0,0)];
```

Susun dua panel dengan figure(). Panel pertama menampilkan jumlah kursi tahun 2009. Panel kedua menampilkan perubahan dari 2005 sampai 2009.

```text
>figure(2,1);  ...
>figure(1); columnsplot(BW[6,3:7],P,color=CP); ...
>figure(2); columnsplot(BW[6,3:7]-BW[5,3:7],P,color=CP);  ...
>figure(0):
```

![05 | Visualisasi data dan pilihan diagram](../EMT/Images/TugasAplikom8Godalvo25030630094-013.png)

Satukan beberapa deret persentase dalam satu grafik dan beri legenda.

```text
>J:=BW[,1]'; DP:=BW[,3:7]'; ...
>dataplot(YT,BT',color=CP);  ...
>labelbox(P,colors=CP,styles="[]",>points,w=0.2,x=0.3,y=0.4):
```

![05 | Visualisasi data dan pilihan diagram](../EMT/Images/TugasAplikom8Godalvo25030630094-014.png)

Diagram kolom tiga dimensi memakai label baris, label kolom, dan sudut pandang yang diatur melalui angle.

```text
>columnsplot3d(BT,scols=P,srows=YT, ...
>  angle=rad(30),ccols=CP):
```

![05 | Visualisasi data dan pilihan diagram](../EMT/Images/TugasAplikom8Godalvo25030630094-015.png)

Diagram mosaik memperlihatkan komposisi kursi dari beberapa tahun. Ukuran tampilan disesuaikan di sekitar diagram agar label terbaca.

```text
>shrinkwindow(>smaller);  ...
>mosaicplot(BT',srows=YT,scols=P,color=CP,style="#"); ...
>shrinkwindow():
```

![05 | Visualisasi data dan pilihan diagram](../EMT/Images/TugasAplikom8Godalvo25030630094-016.png)

Gunakan diagram lingkaran untuk komposisi 2009. Urutan irisan disusun agar CDU/CSU dan FDP, dua kelompok koalisi, berdekatan.

```text
>i=[1,3,5,4,2]; piechart(BW[6,3:7][i],color=CP[i],lab=P[i]):
```

![05 | Visualisasi data dan pilihan diagram](../EMT/Images/TugasAplikom8Godalvo25030630094-017.png)

Diagram bintang memperlihatkan besarnya tiap nilai lewat panjang sinar.

```text
>starplot(normal(1,10)+4,lab=1:10,>rays):
```

![05 | Visualisasi data dan pilihan diagram](../EMT/Images/TugasAplikom8Godalvo25030630094-018.png)

Diagram impuls dapat menggambarkan satu nilai pada tiap titik diskret. Contoh memakai tinggi acak seragam dari 0 sampai 1.

```text
>plot2d(makeimpulse(1:10,random(1,10)),>bar):
```

![05 | Visualisasi data dan pilihan diagram](../EMT/Images/TugasAplikom8Godalvo25030630094-019.png)

Skala logaritmik memberi ruang bagi tinggi impuls yang berbeda jauh. Contoh memakai sampel dari distribusi eksponensial.

```text
>logimpulseplot(1:10,-log(random(1,10))*10):
```

![05 | Visualisasi data dan pilihan diagram](../EMT/Images/TugasAplikom8Godalvo25030630094-020.png)

Fungsi columnsplot() memakai vektor nilai dan label yang dapat diatur. Contoh berikut menghitung banyak kemunculan setiap huruf a sampai z dalam satu kalimat yang memuat seluruh abjad.

```text
>v=strtochar("the quick brown fox jumps over the lazy dog"); ...
>w=ascii("a"):ascii("z"); x=getmultiplicities(w,v); ...
>cw=[]; for k=w; cw=cw|char(k); end; ...
>columnsplot(x,lab=cw,width=0.05):
```

![05 | Visualisasi data dan pilihan diagram](../EMT/Images/TugasAplikom8Godalvo25030630094-021.png)

Sumbu dan teks grafik dapat diatur sendiri, seperti pada diagram fungsi massa peluang binomial berikut.

```text
>n=10; p=0.4; i=0:n; x=bin(n,i)*p^i*(1-p)^(n-i); ...
>columnsplot(x,lab=i,width=0.05,<frame,<grid); ...
>yaxis(0,0:0.1:1,style="->",>left); xaxis(0,style="."); ...
>label("p",0,0.25), label("i",11,0); ...
>textbox(["Distribusi binomial","dengan p=0.4"]):
```

![05 | Visualisasi data dan pilihan diagram](../EMT/Images/TugasAplikom8Godalvo25030630094-022.png)

Bangkitkan sepuluh bilangan bulat dari 1 sampai 10. Frekuensi sampel dapat dilihat dengan membuat diagram kolom.

```text
>v:=intrandom(1,10,10)
```

```text
[9,  7,  7,  7,  9,  5,  9,  8,  8,  9]
```

Ambil semua nilai yang unik dalam v.

```text
>vu:=unique(v)
```

```text
[5,  7,  8,  9]
```

Hitung frekuensi dan beri batang label sesuai nilai yang muncul.

```text
>columnsplot(getmultiplicities(vu,v),lab=vu,style="/"):
```

![05 | Visualisasi data dan pilihan diagram](../EMT/Images/TugasAplikom8Godalvo25030630094-023.png)

Bandingkan dua cara menampilkan sebaran sampel yang sama.

```text
>x=normal(1,20);
```

Fungsi empdist(x,vs) membutuhkan vektor sampel vs yang sudah terurut. Urutkan sampel sebelum menghitung distribusi empiris.

```text
>xs=sort(x);
```

Panel pertama menunjukkan proporsi pengamatan di bawah atau sama dengan x. Panel kedua menunjukkan bentuk histogram melalui garis bergerigi.

```text
>figure(2,1); ...
>figure(1); plot2d("empdist",-4,4;xs); ...
>figure(2); plot2d(histo(x,v=-4:0.2:4,<bar));  ...
>figure(0):
```

![05 | Visualisasi data dan pilihan diagram](../EMT/Images/TugasAplikom8Godalvo25030630094-024.png)

Diagram pencar dapat dibuat dengan opsi \>points pada plot2d(). Contoh ini membandingkan x dan x ditambah versi x yang digeser. Keduanya cenderung berkorelasi positif karena berbagi komponen x.

```text
>x=normal(1,100); plot2d(x,x+rotright(x),>points,style=".."):
```

![05 | Visualisasi data dan pilihan diagram](../EMT/Images/TugasAplikom8Godalvo25030630094-025.png)

Grafik kuantil-kuantil memasangkan nilai pada tingkat kuantil yang sama. Contoh membandingkan sampel Student-t dengan 5 derajat bebas dan sampel normal dengan rata-rata serta simpangan baku yang disamakan.

```text
>x=randt(1,1000,5); y=randnormal(1,1000,mean(x),dev(x)); ...
>plot2d("x",r=6,style="--",yl="Normal",xl="Student-t",>vertical); ...
>plot2d(sort(x),sort(y),>points,color=red,style="x",>add):
```

![05 | Visualisasi data dan pilihan diagram](../EMT/Images/TugasAplikom8Godalvo25030630094-026.png)

Kuantil ekstrem Student-t cenderung lebih jauh dari pusat. Penyimpangan di kedua ujung grafik menunjukkan perbedaan ketebalan ekornya.

Jika ukuran kedua sampel berbeda, samakan banyaknya kuantil yang dibandingkan. Fungsi berikut mengambil kuantil pada peluang yang tersebar merata dari 0 hingga 1.

```text
>function medianexpand (x,n) := median(x,p=linspace(0,1,n-1));
```

Bandingkan dua sampel berbeda dari distribusi seragam yang sama. Titik-titik diharapkan berada dekat garis diagonal.

```text
>x=random(1000); y=random(400); ...
>plot2d("x",0,1,style="--"); ...
>plot2d(sort(medianexpand(x,400)),sort(y),>points,color=red,style="x",>add):
```

![05 | Visualisasi data dan pilihan diagram](../EMT/Images/TugasAplikom8Godalvo25030630094-027.png)

## 06 | Regresi dan korelasi

Regresi linear sederhana menaksir rata-rata respons y pada suatu x dengan fungsi y taksiran = a + b\*x. Metode kuadrat terkecil memilih garis yang meminimumkan jumlah kuadrat selisih antara data dan taksiran. Fungsi polyfit(x,y,1) memberikan koefisien \[a,b\].

```text
>x=1:10; y=[2,3,1,5,6,3,7,8,9,8]; writetable(x'|y',labc=["x","y"])
```

```text
 x         y
 1         2
 2         3
 3         1
 4         5
 5         6
 6         3
 7         7
 8         8
 9         9
10         8
```

Jadikan pemodelan tanpa bobot sebagai pembanding.

```text
>p=polyfit(x,y,1)
```

```text
[0.733333,  0.812121]
```

Berikan bobot yang lebih besar pada pengamatan di dekat x=10.

```text
>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))
```

```text
[4.71566,  0.38319]
```

Bandingkan titik serta kedua garis regresi pada panel pertama. Panel kedua memperlihatkan fungsi bobot yang digunakan.

```text
>figure(2,1);  ...
>figure(1); statplot(x,y,"b",xl="Regresi"); ...
>  plot2d("evalpoly(x,p)",>add,color=blue,style="--"); ...
>  plot2d("evalpoly(x,pw)",5,10,>add,color=red,style="--"); ...
>figure(2); plot2d(w,1,10,>filled,style="/",fillcolor=red,xl="Bobot"); ...
>figure(0):
```

![06 | Regresi dan korelasi](../EMT/Images/TugasAplikom8Godalvo25030630094-028.png)

Baca survei table1.dat yang memuat usia mahasiswa, usia orang tua, dan banyak saudara kandung. Gunakan tok2 untuk menetapkan kode m dan f pada kolom kedua.

```text
>{MS,hd}:=readtable("table1.dat",tok2:=["m","f"]);  ...
>writetable(MS,labc=hd,tok2:=["m","f"]);
```

**Pembanding.** 20 keluarga tercatat dengan 6 kolom.

Plot pasangan usia untuk memeriksa pola hubungan antarkolom.

```text
>scatterplots(tablecol(MS,3:5),hd[3:5]):
```

Gambar pembanding dihitung dari data lampiran.

![Pasangan usia pada 20 keluarga dalam table1.dat.](../EMT/Images/Tugas8-usia-pasangan.png)

*Pasangan usia pada 20 keluarga dalam table1.dat.*

Regresikan usia ayah (s) pada usia ibu (t) untuk merangkum hubungan linear yang terlihat pada sampel.

```text
>cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1)
```

**Pembanding.** intersep 17,378916 dan kemiringan 0,740964 tahun per tahun.

Garis regresi bebas mempunyai kemiringan sekitar 0,74. Model lain mempertahankan kemiringan 1 dan menaksir pergeseran d dari rata-rata selisih berpasangan s-t. Kedua model menjawab pertanyaan yang berbeda. Pergeseran d menaksir selisih usia rata-rata ayah dan ibu.

```text
>da:=mean(cs[2]-cs[1])
```

**Pembanding.** rata-rata usia ayah dikurangi usia ibu adalah 3,65 tahun.

Tampilkan titik, regresi bebas, dan model pergeseran rata-rata pada diagram pencar yang sama.

```text
>plot2d(cs[1],cs[2],>points);  ...
>plot2d("evalpoly(x,ps)",color=red,style=".",>add);  ...
>plot2d("x+da",color=blue,>add):
```

Gambar pembanding dihitung dari data lampiran.

![Usia ayah terhadap usia ibu, dengan garis regresi dan model selisih rata-rata.](../EMT/Images/Tugas8-regresi-usia.png)

*Usia ayah terhadap usia ibu, dengan garis regresi dan model selisih rata-rata.*

Diagram kotak memperlihatkan perbedaan sebaran usia pada kedua kelompok.

```text
>boxplot(cs,["Ibu","Ayah"]):
```

Gambar pembanding dihitung dari data lampiran.

![Distribusi usia ibu dan ayah pada 20 keluarga.](../EMT/Images/Tugas8-kotak-usia.png)

*Distribusi usia ibu dan ayah pada 20 keluarga.*

Bandingkan selisih median masing-masing kelompok dengan rata-rata selisih berpasangan. Kedua ukuran menjelaskan aspek yang berbeda.

```text
>median(cs[2])-median(cs[1])
```

**Pembanding.** selisih median adalah 1,5 tahun.

Koefisien korelasi Pearson merangkum arah dan kekuatan hubungan linear.

```text
>correl(cs[1],cs[2])
```

**Pembanding.** korelasi Pearson = 0,758831.

Korelasi peringkat Spearman merangkum kecenderungan nilai pada kedua variabel untuk naik bersama berdasarkan urutannya.

```text
>rankcorrel(cs[1],cs[2])
```

**Pembanding.** korelasi Spearman = 0,758925 (peringkat rata-rata untuk nilai yang sama).

### Fungsi kemencengan

Bahasa EMT memungkinkan kita mendefinisikan fungsi statistik sendiri. Contoh berikut memakai koefisien momen ketiga terstandar, dengan m rata-rata vektor x dan n banyaknya pengamatan.

$$
g_1=\frac{\sqrt{n}\sum_i (x_i-m)^3}{\left(\sum_i (x_i-m)^2\right)^{3/2}}.
$$

Koefisien positif menunjukkan kecenderungan berekor ke kanan.

```text
>function skew (x:vector) ...
 m=mean(x);
 return sqrt(cols(x))*sum((x-m)^3)/(sum((x-m)^2))^(3/2);
 endfunction
```

Bentuk vektor memungkinkan operasi pada seluruh pengamatan sekaligus. Hitung koefisien untuk vektor data yang dibangkitkan.

```text
>data=normal(20); skew(data)
```

```text
0.136336187287
```

Pembandingnya adalah koefisien kemencengan Pearson kedua, yaitu tiga kali selisih rata-rata dan median dibagi simpangan baku.

```text
>function skew1 (x) := 3*(mean(x)-median(x))/dev(x)
>skew1(data)
```

```text
0.360836010691
```

## 07 | Simulasi Monte Carlo

Simulasi Monte Carlo mengulang percobaan acak untuk menaksir peluang atau besaran statistik. Pada contoh ini, simulasikan 1.000 percobaan. Pada setiap percobaan, tiga dadu adil dilempar dan hasilnya dijumlahkan.

```text
>ds:=sum(intrandom(1000,3,6))';  fs=getmultiplicities(3:18,ds)
```

```text
[4,  22,  28,  43,  66,  92,  125,  127,  116,  122,  94,  77,  42,
31,  9,  2]
```

Gambar frekuensi untuk setiap jumlah dari 3 sampai 18.

```text
>columnsplot(fs,lab=3:18):
```

![07 | Simulasi Monte Carlo](../EMT/Images/TugasAplikom8Godalvo25030630094-029.png)

Untuk mendapatkan pembanding teoretis, hitung banyaknya urutan yang berjumlah k. Fungsi rekursif berikut memecah masalah menjadi jumlah k-j pada n-1 dadu untuk setiap kemungkinan nilai j pada dadu terakhir. Satu dadu mempunyai tepat satu cara jika k termasuk 1 sampai m.

```text
>function map countways (k; n, m) ...
   if n==1 then return k>=1 && k<=m
   else
     sum=0;
     loop 1 to m; sum=sum+countways(k-#,n-1,m); end;
     return sum;
   end;
 endfunction
```

Hitung banyak cara untuk lima dadu bersisi lima, lalu untuk kasus awal, yaitu tiga dadu bersisi enam.

```text
>countways(5:25,5,5)
```

```text
[1,  5,  15,  35,  70,  121,  185,  255,  320,  365,  381,  365,  320,
255,  185,  121,  70,  35,  15,  5,  1]
```

```text
>cw=countways(3:18,3,6)
```

```text
[1,  3,  6,  10,  15,  21,  25,  27,  27,  25,  21,  15,  10,  6,  3,
1]
```

Peluang setiap jumlah adalah banyaknya cara dibagi 6^3. Kalikan dengan 1.000 untuk memperoleh frekuensi harapan pada diagram.

```text
>plot2d(cw/6^3*1000,>add); plot2d(cw/6^3*1000,>points,>add):
```

![07 | Simulasi Monte Carlo](../EMT/Images/TugasAplikom8Godalvo25030630094-030.png)

Jika n nilai normal baku saling bebas, simpangan baku rata-ratanya adalah 1/sqrt(n). Nilai teoretis untuk n=10 adalah sekitar 0,3162.

```text
>longformat; 1/sqrt(10)
```

```text
0.316227766017
```

Buat 10.000 sampel, masing-masing berisi 10 nilai. Bandingkan simpangan baku rata-rata sampel antarsimulasi dengan nilai teoretis.

```text
>M=normal(10000,10); dev(mean(M)')
```

```text
0.313254597883
```

```text
>plot2d(mean(M)',>distribution):
```

![07 | Simulasi Monte Carlo](../EMT/Images/TugasAplikom8Godalvo25030630094-031.png)

Pada simulasi ini, median sampel biasanya memiliki simpangan baku antarsimulasi yang lebih besar daripada rata-rata sampel.

```text
>dev(median(M)')
```

```text
0.368303561229
```

Gerak Brown atau proses Wiener dapat didekati dengan menjumlahkan kenaikan normal independen. Simulasikan 1.000 lintasan, masing-masing 1.000 langkah. Bandingkan rata-rata dan simpangan baku antarlintasan dengan nilai teoretis 0 dan sqrt(t) yang ditandai merah.

```text
>n=1000; m=1000; M=cumsum(normal(n,m)/sqrt(m)); ...
>t=(1:m)/m; figure(2,1); ...
>figure(1); plot2d(t,mean(M')'); plot2d(t,0,color=red,>add); ...
>figure(2); plot2d(t,dev(M')'); plot2d(t,sqrt(t),color=red,>add); ...
>figure(0):
```

![07 | Simulasi Monte Carlo](../EMT/Images/TugasAplikom8Godalvo25030630094-032.png)

## 08 | Uji hipotesis dan perbandingan sampel

Tetapkan hipotesis nol H0, alternatif H1, dan taraf signifikansi sebelum membandingkan hasil. Nilai p adalah peluang memperoleh statistik uji setidaknya sama ekstrem dengan yang teramati jika H0 dan asumsi uji berlaku. Untuk contoh ini gunakan alpha = 0,05 sebagai acuan keputusan.

Dari 600 lemparan dadu, uji apakah keenam sisi konsisten dengan peluang yang sama. Frekuensi harapan setiap sisi adalah 100.

```text
>chitest([90,103,114,101,103,89],dup(100,6)')
```

```text
0.498830517952
```

Opsi \>montecarlo menghitung nilai p dari simulasi di bawah H0. Opsi \>p menandai argumen kedua sebagai peluang kategori. Nilai p simulasi berubah ketika perintah dijalankan ulang.

```text
>chitest([90,103,114,101,103,89],dup(1/6,6)',>p,>montecarlo)
```

```text
0.479
```

Nilai p sekitar 0,50, sehingga data belum memberi bukti yang cukup untuk menolak hipotesis peluang yang sama pada taraf 5%.

Selanjutnya bangkitkan 6.000 lemparan virtual. Fungsi count() membagi bilangan acak seragam yang dikali 6 ke enam interval berlebar satu.

```text
>n=1000; t=random([1,n*6]); chitest(count(t*6,6),dup(n,6)')
```

```text
0.259024116111
```

Gunakan uji t satu sampel untuk menguji H0 bahwa rata-rata populasi sama dengan 200. Simulasikan 100 pengamatan normal di sekitar 200.

```text
>s=200+normal([1,100])*10; ...
>ttest(mean(s),dev(s),100,200)
```

```text
0.00961896883055
```

Fungsi ttest() menerima rata-rata sampel, simpangan baku sampel, banyak pengamatan, dan rata-rata menurut H0.

Gunakan tcomparedata() untuk membandingkan rata-rata dua sampel normal yang independen. Tolak H0 kesamaan rata-rata jika nilai p \< 0,05.

```text
>tcomparedata(normal(1,10),normal(1,10))
```

```text
0.11493446362
```

Geser rata-rata salah satu populasi sebesar 2. Ulangi dua simulasi dan bandingkan seberapa sering keduanya menghasilkan nilai p \< 0,05.

```text
>tcomparedata(normal(1,10),normal(1,10)+2)
```

```text
0.00137880911495
```

Simulasikan 100 rangkaian, masing-masing berisi 20 lemparan dadu. Catat banyaknya sisi 1 pada setiap rangkaian. Nilai harapan teoretisnya 20/6, sekitar 3,33 per rangkaian.

```text
>R=random(100,20); R=sum(R*6<=1)'; mean(R)
```

```text
3.02
```

Jika lemparan independen dengan peluang sisi 1 sebesar 1/6, jumlahnya berdistribusi binomial. Lihat bentuk frekuensi dari hasil simulasi.

```text
>plot2d(R,distribution=max(R)+1,even=1,style="\/", ...
>  title="Banyaknya sisi 1 dari 20 lemparan",xl="Jumlah sisi 1"):
```

![Banyaknya sisi 1 dari 20 lemparan](../EMT/Images/TugasAplikom8Godalvo25030630094-033.png)

```text
>t=count(R,21);
```

Hitung frekuensi harapan untuk tiap nilai binomial dari 0 sampai 20.

```text
>n=0:20; b=bin(20,n)*(1/6)^n*(5/6)^(20-n)*100;
```

Gabungkan nilai 0-1 dan 6-20. Dengan pembagian ini, setiap frekuensi harapan melebihi 5, sesuai pedoman untuk pendekatan khi-kuadrat.

```text
>t1=sum(t[1:2])|t[3:6]|sum(t[7:21]); ...
>b1=sum(b[1:2])|b[3:6]|sum(b[7:21]);
>round(min(b1),4)
```

```text
10.184
```

Bandingkan frekuensi observasi dan harapan dengan chitest(). Nilai p bergantung pada sampel yang dibangkitkan.

```text
>chitest(t1,b1)
```

```text
0.400602248035
```

Tabel berikut menunjukkan pilihan enam partai dari dua kelompok pemilih dengan kode m dan f.

```text
>A=[23,37,43,52,64,74;27,39,41,49,63,76];  ...
>  writetable(A,wc=6,labr=["m","f"],labc=1:6)
```

```text
      1     2     3     4     5     6
m    23    37    43    52    64    74
f    27    39    41    49    63    76
```

Uji independensi pilihan partai dan kelompok pemilih menggunakan tabletest(). Nilai p yang tinggi menunjukkan data ini belum memberi bukti hubungan pada taraf 5%.

```text
>tabletest(A)
```

```text
0.990701632326
```

Hitung frekuensi harapan dari hasil kali total baris dan total kolom dibagi total pengamatan, sesuai H0 independensi.

```text
>writetable(expectedtable(A),wc=6,dc=1,labr=["m","f"],labc=1:6)
```

```text
      1     2     3     4     5     6
m  24.9  37.9  41.9  50.3  63.3  74.7
f  25.1  38.1  42.1  50.7  63.7  75.3
```

Koefisien kontingensi meringkas kekuatan asosiasi kategoris. Nilai sekitar 0,043 menunjukkan asosiasi yang kecil pada tabel yang diamati.

```text
>contingency(A)
```

```text
0.0427225484717
```

### ANOVA, uji median, dan uji peringkat

ANOVA satu arah membandingkan rata-rata tiga kelompok atau lebih. Statistik F membandingkan variasi antarkelompok dengan variasi di dalam kelompok. Untuk ANOVA klasik, asumsikan sampel independen, galat mendekati normal, dan ragam kelompok sebanding. Di EMT gunakan varanalysis().

```text
>x1=[109,111,98,119,91,118,109,99,115,109,94]; mean(x1),
```

```text
106.545454545
```

```text
>x2=[120,124,115,139,114,110,113,120,117]; mean(x2),
```

```text
119.111111111
```

```text
>x3=[120,112,115,110,105,134,105,130,121,111]; mean(x3)
```

```text
116.3
```

```text
>varanalysis(x1,x2,x3)
```

```text
0.0138048221371
```

Nilai p sekitar 0,0138 memberi bukti bahwa setidaknya satu rata-rata berbeda pada taraf 5%. Perbandingan lanjutan diperlukan untuk mengidentifikasi pasangan kelompok yang berbeda.

Uji median memakai median gabungan untuk membandingkan proporsi pengamatan dari tiap kelompok yang berada pada kedua sisinya.

```text
>a=[56,66,68,49,61,53,45,58,54];
>b=[72,81,51,73,69,78,59,67,65,71,68,71];
>mediantest(a,b)
```

```text
0.0241724220052
```

Uji peringkat membandingkan urutan nilai antarkelompok. Penggunaan lebih banyak informasi peringkat dapat meningkatkan kepekaan.

```text
>ranktest(a,b)
```

```text
0.00199969612469
```

Kedua distribusi seragam berikut memiliki rata-rata 0,5 dan lebar selang yang berbeda. Uji peringkat mempertimbangkan susunan nilai dari kedua sampel.

```text
>ranktest(random(1,100),random(1,50)*3-1)
```

```text
0.169330089792
```

Dua vektor berikut memuat respons untuk dua perlakuan. Unsur dengan indeks yang sama harus berasal dari orang atau unit yang sama.

```text
>a=[8.0,7.4,5.9,9.4,8.6,8.2,7.6,8.1,6.2,8.9];
>b=[6.8,7.1,6.8,8.3,7.9,7.2,7.4,6.8,6.8,8.1];
```

Uji tanda satu sisi menghitung apakah perlakuan a cenderung memberi respons lebih tinggi daripada b, dengan membandingkan arah selisih.

```text
>signtest(a,b)
```

```text
0.0546875
```

Nilai p uji tanda sekitar 0,0547, sehingga H0 belum ditolak pada taraf 5%. Uji Wilcoxon bertanda juga memperhitungkan urutan besar selisih absolut. Untuk menafsirkan uji Wilcoxon sebagai uji pergeseran lokasi, distribusi selisih pasangan diasumsikan simetris. Di EMT, wilcoxon(a,b) pada contoh ini juga satu sisi. Nilai p sekitar 0,0297 memberi bukti pergeseran ke arah a yang lebih tinggi jika asumsi uji Wilcoxon terpenuhi.

```text
>wilcoxon(a,b)
```

```text
0.0296680599405
```

Ulangi uji pada pasangan acak, dengan pergeseran lokasi sebesar 1 pada contoh pertama dan tanpa pergeseran pada contoh kedua.

```text
>wilcoxon(normal(1,20),normal(1,20)-1)
```

```text
0.00179591078701
```

```text
>wilcoxon(normal(1,20),normal(1,20))
```

```text
0.354452654738
```

### Jarak antarkejadian pada bilangan acak

Bangkitkan 1.000.000 bilangan seragam pada \[0,1\]. Jadikan nilai kurang dari 0,05 sebagai penanda sukses dan pelajari jarak antarsukses.

```text
>n:=1000000; r:=random(1,n);
```

Fungsi nonzeros() mengambil indeks yang memenuhi syarat. Fungsi differences() mengambil selisih antara dua indeks berurutan.

```text
>a:=0.05; d:=differences(nonzeros(r<a));
```

Jarak antarsukses mempunyai peluang geometrik a\*(1-a)^(x-1). Kurva merah merupakan pendekatan frekuensi berdasarkan sekitar n\*a jarak yang teramati.

```text
>m=getmultiplicities(1:100,d); plot2d(m); ...
>  plot2d("n*(1-a)^(x-1)*a^2",color=red,>add):
```

![Jarak antarkejadian pada bilangan acak](../EMT/Images/TugasAplikom8Godalvo25030630094-034.png)

Bebaskan variabel penyimpan simulasi agar memori dapat dipakai kembali.

```text
>remvalue n,r,a,d,m;
```

## 09 | Sintaks EMT bagi pengguna R

Bagian ini membahas vektor, indeks, pengelompokan, tabel dan koleksi untuk pembaca yang sudah mengenal R. EMT menyediakan fungsi numerik, grafik dan aljabar komputer. Contoh berikut menunjukkan cara menyesuaikan beberapa operasi R ke bahasa matriks EMT. Contoh perbandingan ini berfokus pada sintaks yang dipakai di notebook.

### Vektor, deret dan operator dasar

Operator : membentuk deret dengan format awal:langkah:akhir jika langkah diberikan. Prioritas operator ini rendah, sehingga gunakan tanda kurung bila menyisipkannya ke dalam ekspresi yang lebih panjang.

```text
>n=10; 0:n/20:n-1
```

```text
[0,  0.5,  1,  1.5,  2,  2.5,  3,  3.5,  4,  4.5,  5,  5.5,  6,  6.5,
7,  7.5,  8,  8.5,  9]
```

Jadikan beberapa nilai atau vektor sebagai satu vektor baris memakai kurung siku. Contoh diadaptasi dari panduan An Introduction to R.

```text
>x=[10.4, 5.6, 3.1, 6.4, 21.7]; [x,0,x]
```

```text
[10.4,  5.6,  3.1,  6.4,  21.7,  0,  10.4,  5.6,  3.1,  6.4,  21.7]
```

Fungsi seq() di R dapat ditiru menggunakan deret dengan langkah di EMT.

```text
>function seq(a,b,c) := a:b:c; ...
>seq(0,-0.1,-1)
```

```text
[0,  -0.1,  -0.2,  -0.3,  -0.4,  -0.5,  -0.6,  -0.7,  -0.8,  -0.9,  -1]
```

Pengulangan vektor seperti rep() di R dapat dibuat melalui dup() dan flatten() di EMT.

```text
>function rep(x:vector,n:index) := flatten(dup(x,n)); ...
>rep(x,2)
```

```text
[10.4,  5.6,  3.1,  6.4,  21.7,  10.4,  5.6,  3.1,  6.4,  21.7]
```

Gunakan = atau := untuk menetapkan nilai. Operator -\> melakukan konversi satuan.

```text
>125km -> " miles"
```

```text
77.6713990297 miles
```

Ekspresi a\<-4 di EMT dibaca sebagai perbandingan a \< -4. Nilai 0 menunjukkan hasil salah untuk a=2.

```text
>a=2; a<-4
```

```text
0
```

Di R, tanda \<- lazim digunakan untuk penugasan. Di EMT, ekspresi logika menghasilkan 0 untuk salah dan 1 untuk benar. Hasil tersebut dapat dipakai sebagai bilangan dalam operasi aritmetika.

```text
>x<5, %*x
```

```text
[0,  0,  1,  0,  0]
[0,  0,  3.1,  0,  0]
```

Perintah errors off dapat membuat operasi numerik tak terdefinisi mengembalikan NAN. Setelah demonstrasi, aktifkan kembali errors on.

```text
>errors off; 0/0, isNAN(sqrt(-1)), errors on;
```

```text
NAN
1
```

EMT mendukung teks biasa dan bentuk u"..." untuk teks Unicode. Bentuk ini dapat memuat entitas HTML, misalnya tanda hak cipta. Tampilan karakter bergantung pada pengodean dan jenis huruf.

```text
>u"&#169; Ren&#233; Grothmann"
```

```text
© René Grothmann
```

Fungsi chartoutf() membentuk karakter dari kode Unicode. Tampilan karakter bergantung pada jenis huruf yang tersedia.

```text
>chartoutf([480])
```

```text
Ǡ
```

Operator + menggabungkan teks. Nilai bilangan yang digabungkan diubah ke teks sesuai format angka yang sedang aktif.

```text
>"pi = "+pi
```

```text
pi = 3.14159265359
```

### Indeks vektor dan seleksi

Posisi pertama memakai indeks 1. Indeks negatif di EMT dihitung dari akhir vektor. Contohnya, x\[-2\] mengambil unsur kedua dari kanan.

```text
>x, x[1:3], x[-2]
```

```text
[10.4,  5.6,  3.1,  6.4,  21.7]
[10.4,  5.6,  3.1]
6.4
```

Untuk membuang posisi tertentu seperti pengindeksan negatif di R, pakai drop().

```text
>drop(x,2)
```

```text
[10.4,  3.1,  6.4,  21.7]
```

Untuk memilih nilai berdasarkan kondisi, ubah vektor logika menjadi vektor indeks memakai nonzeros().

```text
>x, x>5, x[nonzeros(x>5)]
```

```text
[10.4,  5.6,  3.1,  6.4,  21.7]
[1,  1,  0,  1,  1]
[10.4,  5.6,  6.4,  21.7]
```

Vektor indeks boleh memuat posisi yang berulang.

```text
>x[[1,2,2,1]]
```

```text
[10.4,  5.6,  5.6,  10.4]
```

Akses unsur berdasarkan nama dapat ditiru dengan dua vektor. Satu vektor berisi nilai dan vektor lain berisi label yang sejajar. Fungsi indexof() mencari posisi label yang diminta.

```text
>s=["pertama","kedua","ketiga","keempat"];
>x[indexof(s,["pertama","ketiga"])]
```

**Pembanding.** pemilihan label pertama dan ketiga memberikan 10,4 dan 3,1.

### Tipe data dan konversi

Vektor numerik EMT berukuran tetap saat dibuat. Penggabungan vektor dapat memperbesar ukurannya, dengan biaya penyalinan setiap kali suatu unsur ditambahkan.

```text
>v=[]; for i=1 to 10000; v=v|i; end;
```

Cara yang lebih efisien adalah mengalokasikan vektor dengan panjang yang dibutuhkan memakai zeros(), lalu mengisi elemennya.

```text
>v=zeros(10000); for i=1 to 10000; v[i]=i; end;
```

Gunakan complex() untuk mengubah tipe bilangan riil menjadi kompleks.

```text
>complex(1:4)
```

```text
[ 1+0i ,  2+0i ,  3+0i ,  4+0i  ]
```

Penggabungan bilangan skalar dengan teks mengikuti format yang aktif. Fungsi print() dan frac() memberi kendali atas cara penulisan. Fungsi berikut menerapkan format yang sama ke setiap unsur vektor.

```text
>function tostr (v) ...
 s="[";
 loop 1 to length(v);
    s=s+print(v[#],2,0);
    if #<length(v) then s=s+","; endif;
 end;
 return s+"]";
 endfunction
>tostr(linspace(0,1,10))
```

```text
[0.00,0.10,0.20,0.30,0.40,0.50,0.60,0.70,0.80,0.90,1.00]
```

Fungsi convertmxm() membentuk representasi ekspresi yang dapat diteruskan ke Maxima, termasuk untuk vektor.

```text
>convertmxm(1:10)
```

```text
[1,2,3,4,5,6,7,8,9,10]
```

Fungsi tex() menghasilkan kode LaTeX untuk ekspresi simbolik.

```text
>tex(&[1,2,3])
```

```text
\left[ 1 , 2 , 3 \right]
```

### Faktor dan ringkasan menurut kelompok

Dalam panduan An Introduction to R, contoh faktor menggunakan kode negara bagian dan teritori Australia untuk 30 pengamatan.

```text
>austates = ["tas", "sa", "qld", "nsw", "nsw", "nt", "wa", "wa", ...
>"qld", "vic", "nsw", "vic", "qld", "qld", "sa", "tas", ...
>"sa", "nt", "wa", "vic", "qld", "nsw", "nsw", "wa", ...
>"sa", "act", "nsw", "vic", "vic", "act"];
```

Vektor berikut menyimpan nilai pendapatan sesuai urutan kode wilayah.

```text
>incomes = [60, 49, 40, 61, 64, 60, 59, 54, 62, 69, 70, 42, 56, ...
>61, 61, 61, 58, 51, 48, 65, 49, 49, 41, 48, 52, 46, ...
>59, 46, 58, 43];
```

Hitung rata-rata pendapatan per kode wilayah. Mula-mula ambil dan urutkan daftar wilayah yang unik, lalu petakan setiap kode asli ke indeks di daftar tersebut. Ini meniru langkah pengodean faktor dalam R.

```text
>auterr=sort(unique(austates)); f=indexofsorted(auterr,austates)
```

```text
[6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]
```

Fungsi berikut mengambil data untuk wilayah yang diminta dan menerapkan fungsi ringkasan, misalnya mean().

```text
>function map tappl (i; f$:call, cat, x) ...
 u=sort(unique(cat));
 f=indexof(u,cat);
 return f$(x[nonzeros(f==indexof(u,i))]);
 endfunction
```

Daftar wilayah unik dicari kembali pada setiap pemanggilan. Untuk analisis berulang, simpan daftar dan indeksnya sekali.

```text
>tappl(auterr,"mean",austates,incomes)
```

```text
[44.5,  57.3333333333,  55.5,  53.6,  55,  60.5,  56,  52.25]
```

Argumen pertama dapat berisi beberapa wilayah pilihan sekaligus.

```text
>tappl(["act","nsw"],"mean",austates,incomes)
```

```text
[44.5,  57.3333333333]
```

Tampilkan rata-rata dengan kode wilayah sebagai judul kolom. Fungsi readtable() dan writetable() memungkinkan pertukaran tabel berlabel dengan berkas lain.

```text
>writetable(tappl(auterr,"mean",austates,incomes),labc=auterr,wc=7)
```

```text
 act    nsw     nt    qld     sa    tas    vic     wa
44.5  57.33   55.5   53.6     55   60.5     56  52.25
```

Simpan data kategori, daftar kategori unik, dan indeks hasil pemetaan di dalam satu koleksi agar dapat digunakan ulang.

```text
>function makef (t) ...
 ## Data kategori.
 ## Mengembalikan data asal, kategori unik, dan indeks kategori.
 ## Lihat fungsi tapply.
 u=sort(unique(t));
 return {{t,u,indexofsorted(u,t)}};
 endfunction
>statef=makef(austates);
```

Elemen ketiga koleksi berisi indeks kategori tiap pengamatan.

```text
>statef[3]
```

```text
[6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]
```

Fungsi tapply() berikut meringkas nilai menurut kategori dan mengembalikan koleksi berisi angka ringkasan serta judul kolom.

```text
>function tapply (t:vector,tf,f$:call) ...
 ## Meringkas data berdasarkan kategori.
 ## tf adalah koleksi yang dihasilkan oleh makef().
 ## Lihat fungsi makef.
 uf=tf[2]; f=tf[3]; x=zeros(length(uf));
 for i=1 to length(uf);
    ind=nonzeros(f==i);
    if length(ind)==0 then x[i]=NAN;
    else x[i]=f$(t[ind]);
    endif;
 end;
 return {{x,uf}};
 endfunction
```

Kategori kosong diberi NAN. Vektor pengamatan dan kategori harus sejajar dan sama panjang. Gunakan writetable() untuk menampilkan hasil koleksi sebagai tabel berlabel.

```text
>writetable(tapply(incomes,statef,"mean"),wc=7)
```

```text
 act    nsw     nt    qld     sa    tas    vic     wa
44.5  57.33   55.5   53.6     55   60.5     56  52.25
```

### Matriks dan operasi pada larik

Larik numerik EMT berbentuk matriks dua dimensi. Vektor baris merupakan matriks dengan satu baris. Fungsi redim() menyusun ulang unsur vektor menjadi matriks. Di R, larik juga dapat memiliki lebih dari dua dimensi.

```text
>shortformat; X=redim(1:20,4,5)
```

```text
 1         2         3         4         5
 6         7         8         9        10
11        12        13        14        15
16        17        18        19        20
```

Ambil submatriks dengan menentukan rentang indeks baris atau kolom. Indeks baris yang kosong berarti seluruh baris.

```text
>X[,2:3]
```

```text
 2         3
 7         8
12        13
17        18
```

Untuk mengubah sejumlah sel berdasarkan pasangan indeks baris dan kolom, gunakan perulangan pada pasangan tersebut.

```text
>function setmatrixvalue (M, i, j, v) ...
 loop 1 to max(length(i),length(j),length(v))
    M[i{#},j{#}] = v{#};
 end;
 endfunction
```

Matriks dalam contoh ini diteruskan dengan referensi sehingga perubahan di dalam fungsi terlihat pada matriks asal. Buat salinan terlebih dahulu saat kedua versi dibutuhkan.

```text
>setmatrixvalue(X,1:3,3:-1:1,0); X,
```

```text
 1         2         0         4         5
 6         0         8         9        10
 0        12        13        14        15
16        17        18        19        20
```

Perkalian luar dilakukan dengan mengalikan vektor kolom dan vektor baris. Hasilnya adalah semua kombinasi hasil kali unsur.

```text
>(1:5)*(1:5)'
```

```text
1         2         3         4         5
2         4         6         8        10
3         6         9        12        15
4         8        12        16        20
5        10        15        20        25
```

Dalam panduan R, salah satu latihan meminta distribusi ab-cd, dengan a, b, c, d dipilih secara independen dari 0 sampai 6. Susun seluruh hasil kali ab dan cd dalam vektor, lalu gunakan pengurangan elemen dengan bentuk baris dan kolom untuk menghitung semua selisih. Fungsi flatten() meratakan hasil ke satu vektor.

```text
>a=0:6; b=a'; p=flatten(a*b); q=flatten(p-p'); ...
>u=sort(unique(q)); f=getmultiplicities(u,q); ...
>statplot(u,f,"h"):
```

![Matriks dan operasi pada larik](../EMT/Images/TugasAplikom8Godalvo25030630094-035.png)

Hitung frekuensi nilai tepat dengan getmultiplicities() dan frekuensi menurut interval dengan getfrequencies().

```text
>getfrequencies(q,-50:10:50)
```

```text
[0,  23,  132,  316,  602,  801,  333,  141,  53,  0]
```

Opsi distribution menampilkan gambaran sebaran secara langsung.

```text
>plot2d(q,distribution=11):
```

![Matriks dan operasi pada larik](../EMT/Images/TugasAplikom8Godalvo25030630094-036.png)

Fungsi histo() dapat menghitung frekuensi untuk batas kelas yang ditentukan. Bagi frekuensi dengan jumlah pengamatan dan lebar kelas agar luas batang keseluruhan sama dengan 1.

```text
>{x,y}=histo(q,v=-55:10:55); y=y/sum(y)/differences(x); ...
>plot2d(x,y,>bar,style="/"):
```

![Matriks dan operasi pada larik](../EMT/Images/TugasAplikom8Godalvo25030630094-037.png)

### Daftar dan koleksi

Koleksi EMT dapat memuat elemen dari berbagai tipe, misalnya teks, bilangan, dan vektor. Elemen koleksi diakses melalui indeks angka. Gunakan tanda kurung kurawal ganda ketika membentuk koleksi.

```text
>L={{"Fred","Flintstone",40,[1990,1992]}}
```

```text
Fred
Flintstone
40
[1990,  1992]
```

Gunakan tanda kurung untuk mengakses unsur di dalam suatu elemen koleksi. Contoh berikut mengambil unsur kedua dari vektor pada L\[4\].

```text
>(L[4])[2]
```

```text
1992
```

```text
>shortformat;
```

## 10 | Berkas data, bingkai data, dan data web

### Masukan dan keluaran dasar

Fungsi writematrix() dan readmatrix() memindahkan data numerik antara EMT dan berkas. Coba tulis vektor acak ke berkas teks, baca kembali, lalu bandingkan statistiknya.

```text
>a=random(1,100); mean(a), dev(a),
```

```text
0.50202
0.27788
```

Berkas latihan ditulis ke folder kerja notebook. Gunakan folder yang dapat ditulisi agar perintah ekspor dapat dijalankan.

```text
>filename="hasil/Tugas8_vektor.dat";
```

Transpos a' mengubah vektor baris menjadi kolom. Saat disimpan, setiap nilai berada pada baris tersendiri.

```text
>writematrix(a',filename);
```

Gunakan readmatrix() untuk membaca data, lalu transpos kembali.

```text
>a=readmatrix(filename)';
```

Hapus berkas sementara setelah selesai membacanya.

```text
>fileremove(filename);
>mean(a), dev(a),
```

```text
0.50202
0.27788
```

Pilih tanda pemisah dan desimal sesuai format program tujuan. Contoh berikut memakai pemisah titik koma dan opsi \>comma untuk memakai desimal koma, sesuai pengaturan yang lazim pada lembar kerja di Indonesia.

```text
>filename="hasil/Tugas8_desimal_koma.csv"; ...
>writematrix(random(5,3),file=filename,>comma,separator=";");
```

Lihat tiga baris hasil untuk memeriksa format, lalu hapus berkas yang baru dibuat.

```text
>printfile(filename,3); fileremove(filename);
```

```text
0,5923886538264507;0,4111523157674571;0,7408814369584071
0,8646366700968319;0,3576998675262968;0,2730886788165838
0,2236213916949082;0,3358974389505024;0,2476285491364201
```

Dua deret token berikut dijadikan contoh tabulasi sederhana.

```text
>s1:="f m m f m m m f f f m m f";  ...
>s2:="f f f m m f f";
```

Tetapkan daftar token yang akan dihitung.

```text
>tok:=["f","m"]
```

```text
f
m
```

Hitung kemunculan setiap token di tiap deret dan gabungkan frekuensi menjadi matriks dua baris.

```text
>M:=getmultiplicities(tok,strtokens(s1))_ ...
>  getmultiplicities(tok,strtokens(s2));
```

Gunakan token sebagai judul kolom tabel.

```text
>writetable(M,labc=tok,labr=1:2,wc=8)
```

```text
        f       m
1       6       7
2       5       2
```

Tulis tabel angka dengan judul A, B, dan C ke berkas baru.

```text
>file="hasil/Tugas8_tabel.dat"; open(file,"w"); ...
>writeln("A,B,C"); writematrix(random(3,3)); ...
>close();
```

Periksa isi berkas hasil ekspor.

```text
>printfile(file)
```

```text
A,B,C
0.9217368021363523,0.2382330178515085,0.5955224137843611
0.2529334847346629,0.9316705857366322,0.08699239156877309
0.01774819312086162,0.2326790843055221,0.7140705300010718
```

Perintah readtable() dengan \>list menghasilkan koleksi berisi matriks data dan informasi label.

```text
>L=readtable(file,>list);
```

Koleksi tersebut dapat ditampilkan memakai writetable().

```text
>writetable(L,wc=10,dc=5)
```

```text
      A         B         C
0.92174   0.23823   0.59552
0.25293   0.93167   0.08699
0.01775   0.23268   0.71407
```

Elemen pertama koleksi adalah matriks. Fungsi mean() pada matriks menghitung rata-rata per baris. Untuk rata-rata tiap variabel, transpos matriks agar variabel berada pada baris.

```text
>mean(L[1])
```

```text
0.58516
0.42387
 0.3215
```

### Berkas CSV

Buat matriks acak 3 x 3 dan tulis ke CSV di folder kerja.

```text
>file="hasil/Tugas8_matriks.csv"; ...
>M=random(3,3); writematrix(M,file);
```

Tampilkan isi berkas untuk memeriksa tanda pemisahnya.

```text
>printfile(file)
```

```text
0.8296944552678749,0.8545915864595607,0.462572618536033
0.6912965796702585,0.877999015445782,0.8372033970254886
0.8781905503227361,0.4659211074948749,0.665480904078985
```

CSV berdesimal titik dapat diimpor ke Excel dengan pengaturan pemisah yang sesuai. Pada EMT, tanda titik merupakan desimal bawaan. Berkas numerik seperti ini dibaca dengan readmatrix().

```text
>readmatrix(file)
```

```text
0.82969   0.85459   0.46257
 0.6913     0.878    0.8372
0.87819   0.46592   0.66548
```

Mode "w" membuka berkas untuk ditulis. Tanpa mode tambahan, open() membukanya untuk dibaca. Satu berkas dapat memuat beberapa matriks.

```text
>open(file,"w"); writematrix(M); writematrix(M'); close();
```

Baris kosong memisahkan matriks. Setelah satu kali open(), panggil readmatrix() untuk setiap matriks secara berurutan. Bandingkan matriks pertama dengan transpos dari matriks kedua.

```text
>open(file); A=readmatrix(); B=readmatrix(); close(); A==B',
```

```text
1         1         1
1         1         1
1         1         1
```

Pada Excel atau aplikasi lembar kerja lainnya, pilih format CSV saat menyimpan tabel data. Periksa pemisah dan tanda desimal yang dihasilkan sebelum membacanya di EMT.

Berkas excel-data.csv menunjukkan format dengan desimal koma.

```text
>printfile("excel-data.csv")
```

**Pembanding.** 11 baris memuat tiga kolom. Baris pertama berisi 0, 1000, dan 1000.

Pada file ini, pemisah kolom adalah titik koma dan tanda desimal adalah koma. Opsi \>comma membuat readmatrix() membaca koma sebagai tanda desimal.

```text
>M=readmatrix("excel-data.csv",>comma)
```

**Pembanding.** baris terakhir berisi 10, 1648,72127, dan 2013,75271.

Plot kedua kolom nilai terhadap kolom pertama. Warna hijau dan merah membedakan kedua deret.

```text
>plot2d(M'[1],M'[2:3],>points,color=[red,green]', ...
>  title="Dua deret dari excel-data.csv",xl="Kolom 1",yl="Nilai"):
```

Gambar pembanding dihitung dari data lampiran.

![Dua deret asli dalam excel-data.csv terhadap kolom pertama.](../EMT/Images/Tugas8-deret-excel.png)

*Dua deret asli dalam excel-data.csv terhadap kolom pertama.*

Berkas juga dapat dibaca baris demi baris. Fungsi getvectorline() membaca angka dari satu baris. Tanda desimal bawaannya titik. Fungsi setdecimaldot(",") dapat dipakai jika formatnya desimal koma. Contoh berikut membaca matriks pertama dari berkas CSV hasil ekspor dan menutup berkas sebelum mengembalikan matriks. Pembacaan berhenti saat menjumpai baris kosong.

```text
>function myload (file) ...
 open(file);
 M=[];
 repeat
    until eof();
    v=getvectorline(3);
    if length(v)>0 then M=M_v; else break; endif;
 end;
 close();
 return M;
 endfunction
>myload(file)
```

```text
0.82969         0   0.85459         0   0.46257
 0.6913         0     0.878         0    0.8372
0.87819         0   0.46592         0   0.66548
```

Sebagai pilihan lain, getvector() membaca deret angka. Gunakan sembilan angka awal untuk membentuk kembali matriks 3 x 3.

```text
>open(file); v=getvector(9); close(); redim(v,3,3)
```

```text
0.82969         0   0.85459
      0   0.46257    0.6913
      0     0.878         0
```

Vektor panjang dapat ditulis satu angka per baris. Setelah dibaca kembali, rata-ratanya sama sampai batas presisi berkas.

```text
>v=random(1000); mean(v)
```

```text
0.48019
```

```text
>writematrix(v',"hasil/Tugas8_deret_acak.csv"); ...
>mean(readmatrix("hasil/Tugas8_deret_acak.csv")')
```

```text
0.48019
```

### Tabel dengan judul kolom

Tulis matriks bersama tiga judul kolom dengan writetable(). Hasilnya berupa tabel teks yang dipisahkan koma.

```text
>file="hasil/Tugas8_tabel_berlabel.tab"; M=random(3,3); ...
>open(file,"w");  ...
>writetable(M,separator=",",labc=["Satu","Dua","Tiga"]); ...
>close(); ...
>printfile(file)
```

```text
Satu,Dua,Tiga
       0.8,      0.75,       0.5
       0.2,      0.82,      0.53
      0.39,       0.9,       0.8
```

Berkas tersebut dapat diimpor ke aplikasi lembar kerja. Di EMT, readtable() mengambil matriks dan judul kolomnya.

```text
>{M,headings}=readtable(file,>clabs); ...
>writetable(M,labc=headings)
```

```text
Satu       Dua      Tiga
 0.8      0.75       0.5
 0.2      0.82      0.53
0.39       0.9       0.8
```

### Membaca berkas asli test.dat, test.csv, dan test.e

Baik berkas asli maupun hasil ekspor dapat dibaca kembali. Tampilkan tabel asli test.dat dan hitung rata-rata setiap kolom. File asli test.csv berisi satu deret tanpa judul. Skrip test.e menetapkan M.

```text
>ujiTabel=readtable("test.dat",>clabs,>list,separator=",");
>writetable(ujiTabel,wc=12,dc=5)
```

**Pembanding.** tabel terdiri atas tiga baris dan tiga kolom numerik A, B, dan C.

Tiga kolom masukan asli dalam test.dat.

```text
      A       B       C
0.87027 0.02481 0.46604
0.30263 0.62209 0.93671
0.74669 0.73688 0.34198
```

```text
>round(mean(ujiTabel[1]'),6)
```

**Pembanding.** rata-rata setiap kolom berturut-turut 0,639864 / 0,461261 / 0,581576.

```text
>ujiVektor=readmatrix("test.csv")';
>[cols(ujiVektor),round(mean(ujiVektor),6),round(dev(ujiVektor),6)]
```

**Pembanding.** n = 1000, rata-rata 0,512668, dan simpangan baku sampel 0,291329.

Dalam lampiran test.e, M ditulis sebagai lima angka pada lima baris. Lewati baris pembuka, lalu baca lima nilai numeriknya. Contoh load() untuk skrip keluaran EMT tersedia pada bagian penyimpanan variabel.

```text
>open("test.e"); judulUji=getline(); ujiSkrip=getvector(5); close();
>[cols(ujiSkrip),round(mean(ujiSkrip),6)]
```

**Pembanding.** lima nilai tersimpan dengan rata-rata 0,699824.

### Bingkai data berlabel dari sample.csv

Satu baris mewakili satu pengamatan. Simpan matriks dan informasi label kolom dalam satu koleksi. Elemen pertama adalah matriks data dan elemen kedua memuat nama variabel yang berasal dari kepala CSV.

```text
>sampFrame=readtable("sample.csv",>clabs,>list,separator=",");
>sampData=sampFrame[1]; size(sampData)
```

**Pembanding.** 200 pengamatan dan 6 variabel.

```text
>writetable(sampData[1:8],labc=sampFrame[2],wc=11,dc=0)
```

Delapan pengamatan awal dari sample.csv.

```text
female  read  write  math  hon  femalexmath
     0    57     52    41    0            0
     1    68     59    53    0           53
     0    44     33    54    0            0
     0    63     44    47    0            0
     0    47     52    57    0            0
     0    44     52    51    0            0
     0    50     59    42    0            0
     0    34     46    45    0            0
```

Transpos kolom read, write, dan math agar fungsi statistik merangkum masing-masing variabel. Diagram kotak memperlihatkan pusat dan sebaran skor ketiga variabel.

```text
>sampSkor=sampData[,2:4]';
>writetable(mean(sampSkor)_median(sampSkor)_dev(sampSkor), ...
>  labc=["Membaca","Menulis","Matematika"], ...
>  labr=["Rata-rata","Median","Simpangan baku"],wc=12,dc=3)
```

**Pembanding.** urutan membaca, menulis, matematika. Rata-rata = 52,230 / 52,775 / 52,645. Median = 50,0 / 54,0 / 52,0. Simpangan baku sampel = 10,253 / 9,479 / 9,368.

```text
>boxplot(sampSkor,["Membaca","Menulis","Matematika"]):
```

Gambar pembanding dihitung dari data lampiran.

![Perbandingan tiga skor dari 200 pengamatan dalam sample.csv.](../EMT/Images/Tugas8-kotak-skor.png)

*Perbandingan tiga skor dari 200 pengamatan dalam sample.csv.*

Dari 200 pengamatan, rata-rata ketiga skor ada di sekitar 52 sampai

53. Skor membaca memiliki simpangan baku paling besar pada sampel ini. Untuk berlatih memilih baris, bandingkan rata-rata skor menulis menurut kode 0 dan 1 pada kolom female.

```text
>sampInd0=nonzeros(sampData[,1]'==0); sampInd1=nonzeros(sampData[,1]'==1);
>sampTabel=[cols(sampInd0),mean(sampData[sampInd0,3]'); ...
>  cols(sampInd1),mean(sampData[sampInd1,3]')];
>writetable(sampTabel,labc=["Jumlah","Rata-rata"],labr=["Kode 0","Kode 1"],dc=3)
```

**Pembanding.** kode 0: 91 pengamatan, rata-rata 50,121. Kode 1: 109 pengamatan, rata-rata 54,991.

Selisih rata-rata sekitar 4,87 poin menggambarkan kelompok dalam sampel. Untuk menilai perbedaan populasi, diperlukan rancangan sampling dan analisis inferensial yang sesuai.

### Deret waktu dari GOOG.csv

Baca tanggal dan harga penutupan historis. Parameter date=1 mengubah kolom tanggal ke nomor hari. Penanda null dibaca sebagai NAN. Fungsi tablecol() menyaring baris yang tidak memiliki tanggal atau harga penutupan. Gunakan jarak dari tanggal pertama dalam satuan minggu untuk sumbu waktu.

```text
>ggData=readtable("GOOG.csv",>clabs,separator=",",NA="null",date=1);
>ggKol=tablecol(ggData,[1,5]); ggTanggal=ggKol[1]; ggTutup=ggKol[2];
>ggMinggu=(ggTanggal-ggTanggal[1])/7;
>[rows(ggData),cols(ggTutup),round(mean(ggTutup),4)]
```

**Pembanding.** 54 baris, 53 harga tersedia, rata-rata USD 1414,6783.

```text
>round([ggTutup[1],ggTutup[-1],100*(ggTutup[-1]/ggTutup[1]-1)],4)
```

**Pembanding.** harga awal USD 1311,3700, harga akhir USD 1638,3500, perubahan 24,9342%.

```text
>plot2d(ggMinggu,ggTutup,color=blue,thickness=2, ...
>  title="Harga penutupan GOOG",xl="Minggu sejak 4 Nov 2019", ...
>  yl="Harga penutupan (USD)"):
```

Gambar pembanding dihitung dari data lampiran.

![Harga penutupan GOOG pada 53 baris yang memiliki nilai.](../EMT/Images/Tugas8-penutupan-GOOG.png)

*Harga penutupan GOOG pada 53 baris yang memiliki nilai.*

Tersisa 53 harga penutupan dari 54 baris. Baris tanpa harga pada 2 November 2020 dilewati dan pengamatan bertanggal sama yang memiliki harga tetap dipakai. Harga penutupan terakhir sekitar 24,93% lebih tinggi daripada yang pertama dalam periode data lampiran.

### Memilah isi satu baris

Data teks campuran bisa diproses per baris. Contoh berikut memuat tanggal, kode hari, dan bilangan dengan pemisah ribuan.

```text
>line="2020-11-03,Tue,1'114.05"
```

```text
2020-11-03,Tue,1'114.05
```

Pisahkan ketiga isian menjadi token berdasarkan koma.

```text
>vt=strtokens(line)
```

```text
2020-11-03
Tue
1'114.05
```

Ubah tanggal ke nomor hari internal EMT, cari indeks hari dalam pekan, lalu hapus tanda petik pemisah ribuan sebelum mengubah isian terakhir ke bilangan.

```text
>day(vt[1]),  ...
>indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2])),  ...
>strrepl(vt[3],"'","")()
```

```text
7.3816e+05
2
1114
```

Ekspresi reguler dapat mengambil bagian tertentu dari satu baris. Contoh ini memakai potongan HTML berisi nilai tabel.

```text
>line="<tr><td>1145.45</td><td>5.6</td><td>-4.5</td></tr>"
```

```text
<tr><td>1145.45</td><td>5.6</td><td>-4.5</td></tr>
```

Pola mencari teks di antara karakter \> dan \<. Dua pasang tanda kurung menangkap isi dua sel. Pengulangan .+? melewati markup di antaranya dengan pencocokan terpendek yang memungkinkan.

```text
>{pos,s,vt}=strxfind(line,">([^<>]+)<.+?>([^<>]+)<");
```

Hasil strxfind() meliputi posisi, teks yang cocok, dan vektor isi subpola yang tertangkap.

```text
>for k=1:length(vt); vt[k](), end;
```

```text
1145.5
5.6
```

Fungsi berikut mengekstrak teks di dalam setiap pasangan tag \<td\> dan \</td\>, termasuk isi yang bukan bilangan.

```text
>function readtd (line) ...
 v=[]; cp=0;
 repeat
    {pos,s,vt}=strxfind(line,"<td.*?>(.+?)</td>",cp);
    until pos==0;
    if length(vt)>0 then v=v|vt[1]; endif;
    cp=pos+strlen(s)-1;
 end;
 return v;
 endfunction
>readtd(line+"<td>bukan angka</td>")
```

```text
1145.45
5.6
-4.5
bukan angka
```

### Membaca data dari Internet

Fungsi urlopen(), urlgetline(), urleof(), dan urlclose() membaca berkas teks daring baris demi baris. Contoh berikut memakai dataset kalibrasi Norris dari NIST. Bagian angka dimulai setelah baris "Data: y x", dengan urutan kolom respons y dan prediktor x.

```text
>function bacaNorris () ...
   alamat="https://www.itl.nist.gov/div898/strd/lls/data/";
   urlopen(alamat+"LINKS/DATA/Norris.dat");
   data=[]; mulai=0;
   pola="^ *([0-9]+[.][0-9]+) +([0-9]+[.][0-9]+) *$";
   repeat
     until urleof();
     baris=urlgetline();
     if mulai==0 then
       if strxfind(baris,"^Data: +y +x")>0 then mulai=1; endif;
     else
       {pos,cocok,nilai}=strxfind(baris,pola);
       if pos>0 then data=data_[nilai[1](),nilai[2]()]; endif;
     endif;
   end;
   urlclose();
   return data;
 endfunction
```

Sumber data dan nilai pembanding resmi. <https://www.itl.nist.gov/div898/strd/lls/data/Norris.shtml> <https://www.itl.nist.gov/div898/strd/lls/data/LINKS/v-Norris.shtml>

Nilai 1 mencoba pembacaan daring. Gunakan 0 ketika bekerja tanpa Internet. Jika pembacaan daring gagal atau jumlah baris tidak tepat, fungsi memakai salinan 36 pasangan dari berkas NIST yang sama.

```text
>norrisDaring=1;
>norrisSalinan=[ ...
>  0.1,0.2;338.8,337.4;118.1,118.2;888.0,884.6;9.2,10.1;228.1,226.5; ...
>  668.5,666.3;998.5,996.3;449.1,448.6;778.9,777.0;559.2,558.2;0.3,0.4; ...
>  0.1,0.6;778.1,775.5;668.8,666.9;339.3,338.0;448.9,447.5;10.8,11.6; ...
>  557.7,556.0;228.3,228.1;998.0,995.8;888.8,887.6;119.6,120.2;0.3,0.3; ...
>  0.6,0.3;557.6,556.8;339.3,339.1;888.0,887.2;998.5,999.0;778.9,779.0; ...
>  10.2,11.1;117.6,118.3;228.9,229.2;668.4,669.1;449.2,448.9;0.2,0.5];
>function dataNorris (daring, salinan) ...
   if daring==0 then return {salinan,"Salinan NIST (luring)"}; endif;
   {kode,data}=errorlevel("bacaNorris()");
   if kode==0 then
     if rows(data)==36 && cols(data)==2 then
       return {data,"Norris.dat (daring)"};
     endif;
   else
     errorlevel("urlclose()");
   endif;
   return {salinan,"Salinan NIST (pembacaan daring gagal atau tidak lengkap)"};
 endfunction
>{norrisData,norrisAsal}=dataNorris(norrisDaring,norrisSalinan); norrisAsal,
```

```text
Norris.dat (daring)
```

```text
>size(norrisData)
```

```text
[36,  2]
```

Lakukan regresi y terhadap x dan periksa hasil terhadap nilai acuan. Gunakan residu (respons dikurangi taksiran) untuk memeriksa kesesuaian garis pada skala yang lebih kecil.

```text
>norrisX=norrisData[,2]'; norrisY=norrisData[,1]';
>norrisP=polyfit(norrisX,norrisY,1);
>norrisGalat=norrisY-evalpoly(norrisX,norrisP);
>norrisR2=1-sum(norrisGalat^2)/sum((norrisY-mean(norrisY))^2);
>norrisSR=sqrt(sum(norrisGalat^2)/(cols(norrisX)-2));
>writetable(norrisP|norrisR2|norrisSR, ...
>  labc=["Intersep","Kemiringan","R^2","SD residu"],wc=14,dc=8)
```

```text
 Intersep    Kemiringan           R^2     SD residu
-0.262323       1.00212      0.999994      0.884796
```

```text
>plot2d(norrisX,norrisGalat,>points,style="o",color=blue, ...
>  title="Residu regresi kalibrasi Norris",xl="Prediktor x",yl="Residu");
>plot2d([min(norrisX),max(norrisX)],[0,0],color=red,style="--",>add):
```

![Residu regresi kalibrasi Norris](../EMT/Images/TugasAplikom8Godalvo25030630094-039.png)

Nilai yang dihitung cocok sampai pembulatan dengan nilai sertifikasi NIST. Kemiringan 1,0021 menunjukkan perubahan sekitar satu satuan respons per satu satuan prediktor pada rentang data. Sebaran residu tetap perlu diperiksa untuk menilai kesesuaian model kalibrasi.

### Menyimpan dan memuat variabel EMT

Fungsi writevar() menulis nilai sebagai perintah definisi variabel EMT ke notebook atau ke berkas skrip.

```text
>writevar(pi,"mypi");
```

```text
mypi = 3.141592653589793;
```

Buat skrip .e untuk mendefinisikan sebuah matriks acak 2 x 2.

```text
>file="hasil/Tugas8_variabel.e"; ...
>writevar(random(2,2),"M",file); ...
>printfile(file,3)
```

```text
M = [ ..
0.004357004244972654, 0.9491859305094946;
0.8598918491466004, 0.4453389308665922];
```

Perintah load() menjalankan definisi di skrip .e sehingga matriks M tersedia sebagai variabel.

```text
>load(file); show M,
```

```text
M =
 0.004357   0.94919
  0.85989   0.44534
```

Jika nama pengganti tidak ditentukan, writevar() dapat memakai nama variabel yang diberikan sebagai argumen.

```text
>writevar(M); writevar(inch$)
```

```text
M = [ ..
0.004357004244972654, 0.9491859305094946;
0.8598918491466004, 0.4453389308665922];
inch$ = 0.0254;
```

Mode "a" menambah isi di akhir berkas. Contoh ini menyimpan M1 dan M2 sebagai dua definisi tambahan di dalam skrip.

```text
>open(file,"a"); ...
>writevar(random(2,2),"M1"); ...
>writevar(random(3,1),"M2"); ...
>close();
>load(file); show M1; show M2;
```

```text
M1 =
 0.061096   0.78394
  0.22346   0.48799
M2 =
  0.84029
  0.55313
  0.22929
```

Gunakan fileremove() untuk menghapus skrip keluaran contoh.

```text
>fileremove(file);
```

Penulisan angka satu per baris juga dapat dipakai untuk mendefinisikan vektor. Gunakan writeln() untuk menulis kurung pembuka, setiap nilai, dan kurung penutup.

```text
>open(file,"w"); writeln("M = ["); ...
>for i=1 to 5; writeln(""+random()); end; ...
>writeln("];"); close(); ...
>printfile(file)
```

```text
M = [
0.730138394545
0.617171624424
0.140759854561
0.406876367789
0.9984170575
];
```

```text
>load(file); M
```

```text
[0.73014,  0.61717,  0.14076,  0.40688,  0.99842]
```

## 11 | Penyelesaian soal dari referensi statistika

### Soal 1 | Ringkasan data dan kuartil

Data diambil dari Illowsky dan Dean, Introductory Statistics 2e, OpenStax, bagian 2.3, contoh 14 pengamatan untuk pengukuran letak data. <https://openstax.org/books/introductory-statistics-2e/pages/2-3-measures-of-the-location-of-the-data>

Masalah. Tentukan rata-rata, simpangan baku sampel, median, dan kuartil dari 14 pengamatan pada contoh. Periksa pencilan dengan aturan IQR.

Teori. Q1 dan Q3 dihitung sebagai median separuh bawah dan separuh atas dari data terurut. IQR = Q3 - Q1. Nilai di luar pagar Q1 - 1,5\*IQR atau Q3 + 1,5\*IQR ditandai sebagai calon pencilan. Simpangan baku sampel memakai pembagi n-1 pada ragam.

Penyelesaian. Urutkan nilai dan bagi menjadi dua bagian berukuran tujuh. Untuk median keseluruhan, indeks tengahnya 7 dan 8.

```text
>osData=[1,11.5,6,7.2,4,8,9,10,6.8,8.3,2,2,10,1];
>osUrut=sort(osData)
```

```text
[1,  1,  2,  2,  4,  6,  6.8,  7.2,  8,  8.3,  9,  10,  10,  11.5]
```

```text
>osN=cols(osUrut); osBatas=osN/2;
>osQ1=median(osUrut[1:osBatas]); osMed=median(osUrut);
>osQ3=median(osUrut[(osBatas+1):osN]); osIQR=osQ3-osQ1;
>osPagar=[osQ1-1.5*osIQR,osQ3+1.5*osIQR];
>osPencilan=sum((osUrut<osPagar[1])+(osUrut>osPagar[2]));
>writetable([mean(osUrut),dev(osUrut),osQ1,osMed,osQ3,osIQR], ...
>  labc=["Rata-rata","S. baku","Q1","Median","Q3","IQR"],wc=11,dc=4)
```

```text
Rata-rata    S. baku         Q1     Median         Q3        IQR
      6.2     3.5955          2          7          9          7
```

```text
>[osPagar,osPencilan]
```

```text
[-8.5,  19.5,  0]
```

```text
>boxplot(osUrut,["14 pengamatan"]):
```

![Soal 1 | Ringkasan data dan kuartil](../EMT/Images/TugasAplikom8Godalvo25030630094-040.png)

Interpretasi. Separuh tengah data berada dari 2 sampai 9. Semua pengamatan berada di antara pagar -8,5 dan 19,5, sehingga tidak ada calon pencilan menurut aturan ini. Median 7 lebih besar daripada rata-rata 6,2.

### Soal 2 | Uji t satu sampel pada wafer silikon

Data diambil dari NIST/SEMATECH e-Handbook of Statistical Methods, bagian 7.2.2, contoh jumlah partikel pada 10 wafer silikon. <https://itl.nist.gov/div898/handbook/prc/section2/prc22.htm>

Masalah. Rata-rata proses historis adalah 50 partikel per wafer. Apakah rata-rata saat ini berbeda dari 50 pada taraf 5%?

Teori. Hipotesis H0 adalah mu=50 dan H1 adalah mu tidak sama dengan

50. Ketika sigma tidak diketahui, uji t memakai galat baku s/sqrt(n). Dengan pengamatan independen dan populasi mendekati normal, statistik t di bawah H0 mengikuti distribusi t dengan n-1 derajat bebas.

Penyelesaian. Hitung rata-rata, simpangan baku sampel, statistik uji, nilai p dua sisi, dan interval kepercayaan 95%. Simetri distribusi t memungkinkan nilai p dihitung dari dua kali peluang di ekor kiri pada -|t|.

```text
>waf=[50,48,44,56,61,52,53,55,67,51]; wafN=cols(waf); wafDB=wafN-1;
>wafMu=50; wafAlpha=0.05; wafMean=mean(waf); wafSD=dev(waf);
>wafSE=wafSD/sqrt(wafN); wafT=(wafMean-wafMu)/wafSE;
>wafP=2*tdis(-abs(wafT),wafDB);
>wafKritis=invtdis(1-wafAlpha/2,wafDB);
>wafIK=wafMean+[-1,1]*wafKritis*wafSE;
>writetable([wafN,wafMean,wafSD,wafT,wafDB,wafP], ...
>  labc=["n","Rata-rata","S. baku","t","db","p"],wc=11,dc=5)
```

```text
 n  Rata-rata    S. baku          t         db          p
10       53.7    6.56675    1.78177          9    0.10847
```

```text
>round(wafIK,4)
```

```text
[49.002,  58.398]
```

Interpretasi. Nilai p sekitar 0,1085 lebih besar dari 0,05. Sampel ini belum memberikan bukti perubahan rata-rata. Interval 95% sekitar \[49,00, 58,40\] partikel per wafer mencakup nilai historis 50.

### Soal 3 | Regresi nilai ujian

Data diambil dari Illowsky dan Dean, Introductory Statistics 2e, OpenStax, bagian 12.3, Contoh 12.6, Tabel 12.3. <https://openstax.org/books/introductory-statistics-2e/pages/12-3-the-regression-equation>

Masalah. Gunakan data 11 mahasiswa untuk menaksir nilai ujian akhir (y, maksimum 200) jika nilai ujian ketiga (x, maksimum 80) adalah 73.

Teori. Garis kuadrat terkecil y taksiran = a+b\*x meminimumkan jumlah kuadrat residu. Korelasi Pearson r mengukur arah dan kekuatan hubungan linear. Pada regresi sederhana dengan intersep, R^2 = r^2 dan dapat dihitung sebagai 1 dikurangi perbandingan SSE terhadap SST.

Penyelesaian. Susun x dan y sesuai pasangan mahasiswa. Hitung koefisien, korelasi, R^2, dan prediksi. Gunakan dua ujung rentang x untuk menggambar garis di atas diagram pencar.

```text
>regX=[65,67,71,71,66,75,67,70,71,69,69];
>regY=[175,133,185,163,126,198,153,163,159,151,159];
>regP=polyfit(regX,regY,1); regR=correl(regX,regY);
>regSSE=sum((regY-evalpoly(regX,regP))^2); regSST=sum((regY-mean(regY))^2);
>regR2=1-regSSE/regSST; reg73=evalpoly(73,regP);
>regRingkas=regP|regR|regR2|reg73;
>regJudul=["Intersep","Kemiringan","r","R^2","Prediksi 73"];
>writetable(regRingkas,labc=regJudul,wc=14,dc=5)
```

```text
Intersep    Kemiringan             r           R^2   Prediksi 73
-173.513       4.82739       0.66309       0.43969       178.886
```

```text
>regRentang=[min(regX),max(regX)];
>plot2d(regX,regY,>points,style="o",color=blue, ...
>  title="Regresi nilai ujian",xl="Nilai ujian ketiga",yl="Nilai ujian akhir");
>plot2d(regRentang,evalpoly(regRentang,regP),color=red,thickness=2,>add):
```

![Regresi nilai ujian](../EMT/Images/TugasAplikom8Godalvo25030630094-041.png)

Interpretasi. Kenaikan satu poin pada ujian ketiga berkaitan dengan kenaikan taksiran sekitar 4,83 poin pada ujian akhir. Model menjelaskan sekitar 44% variasi nilai akhir dalam sampel. Untuk nilai 73, model menaksir sekitar 178,89. Nilai 73 berada dalam rentang pengamatan 65-75, sehingga taksiran ini merupakan interpolasi.

### Ekspor dan verifikasi hasil regresi

Tulis lima hasil ringkasan ke CSV berjudul kolom. Baca kembali file tersebut dan periksa bahwa selisih maksimum karena pembulatan lebih kecil dari 0,0000001.

```text
>regBerkas="hasil/Tugas8_hasil_regresi.csv";
>writetable(regRingkas,labc=regJudul,file=regBerkas,separator=",",dc=8,>fixed);
>{regBaca,regJudulBaca}=readtable(regBerkas,>clabs,separator=",");
>max(abs(regBaca-regRingkas))<1e-7
```

```text
1
```

### Rujukan modul dan dokumentasi

Modul EMT4Statistika.en dan EMT4Statistika.pdf.

Referensi fungsi statistika Euler Math Toolbox. <https://eumat.sourceforge.net/reference/statistics.html>

Referensi format notebook dan cara menyisipkan grafik. <https://eumat.sourceforge.net/documentation/formats.html>

