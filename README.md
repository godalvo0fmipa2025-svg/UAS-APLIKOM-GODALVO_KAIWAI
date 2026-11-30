# UAS Aplikasi Komputer

**Godalvo Hendrison Kaiwai** · NIM 25030630094  
Matematika F · Program Studi Matematika S1 · Universitas Negeri Yogyakarta

Repositori ini menghimpun tujuh praktikum Euler Math Toolbox (EMT). Setiap baris memuat notebook, dokumen Markdown, sumber LaTeX, dan PDF hasil kompilasi.

## Daftar tugas

| Tugas | Materi | PDF akhir | Notebook EMT | LaTeX | Markdown |
| --- | --- | --- | --- | --- | --- |
| 2 | Pengenalan EMT | [PDF · 20 hlm.](docs/TugasAplikom2Godalvo25030630094.pdf) | [.en](EMT/TugasAplikom2Godalvo25030630094.en) | [.tex](LaTeX/TugasAplikom2Godalvo25030630094.tex) | [.md](Markdown/TugasAplikom2Godalvo25030630094.md) |
| 3 | Aljabar | [PDF · 36 hlm.](docs/TugasAplikom3Godalvo25030630094.pdf) | [.en](EMT/TugasAplikom3Godalvo25030630094.en) | [.tex](LaTeX/TugasAplikom3Godalvo25030630094.tex) | [.md](Markdown/TugasAplikom3Godalvo25030630094.md) |
| 4 | Grafik dua dimensi | [PDF · 102 hlm.](docs/TugasAplikom4Godalvo25030630094.pdf) | [.en](EMT/TugasAplikom4Godalvo25030630094.en) | [.tex](LaTeX/TugasAplikom4Godalvo25030630094.tex) | [.md](Markdown/TugasAplikom4Godalvo25030630094.md) |
| 5 | Grafik tiga dimensi | [PDF · 55 hlm.](docs/TugasAplikom5Godalvo25030630094.pdf) | [.en](EMT/TugasAplikom5Godalvo25030630094.en) | [.tex](LaTeX/TugasAplikom5Godalvo25030630094.tex) | [.md](Markdown/TugasAplikom5Godalvo25030630094.md) |
| 6 | Kalkulus | [PDF · 57 hlm.](docs/TugasAplikom6Godalvo25030630094.pdf) | [.en](EMT/TugasAplikom6Godalvo25030630094.en) | [.tex](LaTeX/TugasAplikom6Godalvo25030630094.tex) | [.md](Markdown/TugasAplikom6Godalvo25030630094.md) |
| 7 | Geometri | [PDF · 62 hlm.](docs/TugasAplikom7Godalvo25030630094.pdf) | [.en](EMT/TugasAplikom7Godalvo25030630094.en) | [.tex](LaTeX/TugasAplikom7Godalvo25030630094.tex) | [.md](Markdown/TugasAplikom7Godalvo25030630094.md) |
| 8 | Statistika | [PDF · 59 hlm.](docs/TugasAplikom8Godalvo25030630094.pdf) | [.en](EMT/TugasAplikom8Godalvo25030630094.en) | [.tex](LaTeX/TugasAplikom8Godalvo25030630094.tex) | [.md](Markdown/TugasAplikom8Godalvo25030630094.md) |

## Membuka berkas

- **Membaca hasil.** Pilih PDF pada tabel. Penanda halaman (*bookmarks*) di pembaca PDF mengarah ke bagian dan contoh latihan.
- **Menjalankan notebook.** Ekstrak seluruh proyek, buka berkas `.en` dari folder `EMT` melalui Euler Math Toolbox, lalu jalankan perintah secara berurutan. Folder `Images` berada tepat di samping berkas notebook. Beberapa latihan memakai Maxima atau POV-Ray.
- **Mengompilasi LaTeX.** Gunakan XeLaTeX. Dari dalam folder `LaTeX`, jalankan perintah berikut dua kali, dengan nama berkas tugas yang diinginkan. Pertahankan letak `EMT/Images` dan `LaTeX/eumat.sty`.

```sh
xelatex TugasAplikom2Godalvo25030630094.tex
```

Di Overleaf, unggah proyek lengkap, pilih salah satu berkas `.tex` di folder `LaTeX` sebagai dokumen utama dan pilih kompiler **XeLaTeX**.

## Data pendamping statistika

Delapan berkas masukan berada di folder `EMT` agar dapat dibaca dari direktori kerja notebook. Enam hasil ekspor yang disertakan berada di `EMT/hasil`. Simulasi acak dapat memberi hasil berbeda ketika dijalankan kembali. Nilai yang diberi label **Pembanding** pada bagian yang dikoreksi dihitung secara terpisah dari data atau rumus yang tercantum.

| Kegunaan | Berkas masukan |
| --- | --- |
| Tabel survei responden dan usia keluarga | [table.dat](EMT/table.dat), [table1.dat](EMT/table1.dat) |
| Membaca tabel, vektor, dan variabel | [test.dat](EMT/test.dat), [test.csv](EMT/test.csv), [test.e](EMT/test.e) |
| Data skor, deret harga, dan desimal koma | [sample.csv](EMT/sample.csv), [GOOG.csv](EMT/GOOG.csv), [excel-data.csv](EMT/excel-data.csv) |

## Referensi perangkat lunak

[Dokumentasi Euler Math Toolbox](https://eumat.sourceforge.net/documentation.html) · [Format notebook EMT](https://eumat.sourceforge.net/documentation/formats.html) · [Tutorial statistika EMT](https://eumat.sourceforge.net/Programs/12%20-%20Statistics.html). Sumber soal dan data dicantumkan di dokumen praktikum masing-masing.
