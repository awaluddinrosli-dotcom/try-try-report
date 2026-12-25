[README.md](https://github.com/user-attachments/files/36831621/README.md)[U# Isi Report

App untuk isi apa-apa borang guna tulisan tangan sendiri. Upload borang kosong sekali, tandakan tempat yang perlu diisi, kemudian isi report di telefon atau laptop dan muat turun sebagai PDF.

Panduan ini untuk versi **v2**. Nama butang di bawah ikut paparan Bahasa Melayu.

## Kandungan

1. [Mula cepat](#1-mula-cepat)
2. [Install dan kemas kini](#2-install-dan-kemas-kini)
3. [Skrin utama](#3-skrin-utama)
4. [Buat template](#4-buat-template)
5. [Reka: tandakan tempat isian](#5-reka-tandakan-tempat-isian)
6. [Tetapan medan](#6-tetapan-medan)
7. [Bulatan pilihan](#7-bulatan-pilihan-normalabnormal-yesno)
8. [Borang dengan beberapa lajur atau unit](#8-borang-dengan-beberapa-lajur-atau-unit)
9. [Isi report](#9-isi-report)
10. [Tandatangan](#10-tandatangan)
11. [Export PDF](#11-export-pdf)
12. [Tulisan dan bahasa](#12-tulisan-dan-bahasa)
13. [Sandaran dan tukar peranti](#13-sandaran-dan-tukar-peranti)
14. [Masalah biasa](#14-masalah-biasa)
15. [Fail dalam repository](#15-fail-dalam-repository)

## Istilah

| Istilah | Maksud |
|---|---|
| **Template** | Borang kosong bersama semua tempat isian yang sudah ditanda. Buat sekali sahaja. |
| **Medan** | Satu tempat isian pada borang, contohnya Location, Date atau satu baris Normal/Abnormal. |
| **Report** | Satu borang yang diisi. Satu template boleh ada banyak report. |
| **Unit** | Satu peralatan dalam report, untuk borang yang ada lajur berulang. |

## 1. Mula cepat

1. Tekan **Template baru dari PDF** dan pilih borang kosong.
2. Dalam skrin Reka, pilih alat **Petak** dan seret atas setiap ruang kosong. Beri nama dan jenis medan.
3. Untuk pilihan bercetak seperti Normal/Abnormal, tekan **Auto bulatan…**, kemudian **Cari & cipta**. Kalau tiada yang dijumpai, guna alat **Bulatan**.
4. Tekan **Contoh** untuk semak kedudukan tulisan.
5. Tekan **Report** di penjuru kanan atas, kemudian **Report baru**.
6. Isi, semak **Pratonton** di bawah, dan tekan **Muat turun PDF**.

## 2. Install dan kemas kini

### Install di telefon (Chrome Android)

1. Buka link GitHub Pages app ini.
2. Tekan menu **⋮**, kemudian **Install app** atau **Add to Home screen**.
3. Buka app dari ikon **Isi Report**.

### Install di laptop

Buka link yang sama di Chrome atau Edge, kemudian tekan ikon install di bar alamat. App juga boleh terus diguna dalam browser tanpa install.

Selepas dibuka sekali dengan internet, app berfungsi **tanpa internet**.

### Kemas kini app

1. Ganti fail baru dalam repository GitHub. Setiap versi baru perlu nombor versi baru dalam `sw.js` (contoh `isireport-v2` jadi `isireport-v3`).
2. Tunggu seminit dua, kemudian buka app dengan internet.
3. Tutup app dan buka sekali lagi. Versi baru akan dipaparkan.

Template dan report kekal selepas kemas kini. Jangan **clear site data** atau uninstall app sebelum buat sandaran.

## 3. Skrin utama

| Butang | Fungsi |
|---|---|
| Nama template | Buka senarai report template itu. Di bawah nama ada bilangan muka, medan dan report. |
| **Template baru dari PDF** | Mulakan template dari fail PDF |
| **Template baru dari gambar** | Mulakan template dari foto atau scan |
| **Import template** | Buka fail template `.json` |
| **Sandaran semua data** | Simpan semua template dan report dalam satu fail |
| **Buka sandaran** | Masukkan semula data dari fail sandaran |
| **Tulisan** (atas kanan) | Tetapan tulisan tangan, tandatangan dan bahasa |
| **‹** (atas kiri) | Kembali ke skrin sebelumnya. Butang back telefon juga boleh. |

Butang yang memadam akan bertukar jadi **Tekan lagi**. Tekan sekali lagi untuk sahkan. Dalam kotak dialog, **Batal** atau **Tutup** keluar tanpa meneruskan.

## 4. Buat template

**Dari PDF.** Paling tajam, dan app boleh baca teks bercetak. Semua muka surat dimasukkan sekali.

**Dari gambar.** Boleh pilih beberapa gambar sekali gus, setiap gambar jadi satu muka. Ambil gambar tegak dan rata, dan lebarnya sekurang-kurangnya 300 piksel. Untuk tambah muka kemudian, guna **Tambah muka** di bawah panel Reka. Butang ini hanya ada pada template gambar.

**Import template.** Buka fail yang dibuat dengan **Export template**. Hasilnya sentiasa template baru, jadi template sedia ada tidak ditimpa.

> PDF hasil scan sama seperti gambar: tiada teks untuk dibaca. **Auto bulatan** dan **Perkataan** tidak berfungsi padanya, tetapi **Petak** dan **Bulatan** boleh.

## 5. Reka: tandakan tempat isian

Buka template, kemudian tekan **Reka** di atas kanan. Setiap perubahan disimpan sendiri.

### Alat

| Alat | Cara guna |
|---|---|
| **Pilih** | Tekan medan untuk memilihnya. Seret untuk gerakkan. Seret penjuru kanan bawah untuk ubah saiz. Tekan ruang kosong untuk lepaskan pilihan. |
| **Petak** | Seret atas ruang kosong untuk buat medan baru. Medan bermula sebagai jenis Teks. |
| **Perkataan** | Tekan satu perkataan bercetak untuk jadikannya pilihan bulat. Tekan perkataan lain untuk tambah pilihan pada medan yang sama. Perlu PDF yang ada teks. |
| **Bulatan** | Tandakan sendiri set pilihan bulat. Lihat [bahagian 7](#7-bulatan-pilihan-normalabnormal-yesno). |
| **Auto bulatan…** | Cari dan tandakan semua set pilihan secara automatik. Lihat [bahagian 7](#7-bulatan-pilihan-normalabnormal-yesno). |

Dengan alat **Perkataan**, untuk mula medan yang baru selepas satu set siap, tukar ke **Pilih**, tekan ruang kosong, kemudian kembali ke **Perkataan**.

### Paparan

| Butang | Fungsi |
|---|---|
| **‹** dan **›** | Tukar muka surat |
| **−** dan **+** | Zum keluar dan masuk |
| **⤢** | Muatkan lebar borang pada skrin |
| **Contoh** | Tunjuk tulisan contoh dalam semua medan, untuk semak saiz dan kedudukan |

Di telefon, guna dua jari untuk gerak dan zum. Di laptop, guna Ctrl + roda tetikus untuk zum.

### Panel medan

Panel di kanan (laptop) atau di bawah borang (telefon) memaparkan tetapan medan yang dipilih dan senarai medan muka itu. Tekan nama dalam senarai untuk terus ke medan tersebut.

- **Gerak ↑ ↓ ← →** dan **Lebar/Tinggi − +** untuk laraskan sedikit demi sedikit (0.5 pt setiap tekan).
- **Duplikat** buat salinan di bawah medan asal. Beri nama baru pada salinan.
- **Salin ke lajur…** salin medan ke lajur sebelah. Lihat [bahagian 8](#8-borang-dengan-beberapa-lajur-atau-unit).
- **Padam medan** perlu ditekan dua kali.
- **Nama template** ditukar di bahagian bawah panel.

### Papan kekunci (laptop)

| Kekunci | Fungsi |
|---|---|
| Anak panah | Gerakkan medan |
| Shift + anak panah | Ubah lebar atau tinggi |
| Delete atau Backspace | Padam medan **terus tanpa tanya** |
| Esc | Lepaskan pilihan |

## 6. Tetapan medan

### Jenis medan

| Jenis | Kegunaan |
|---|---|
| **Teks** | Satu baris tulisan. Teks yang terlalu panjang dikecilkan supaya muat. |
| **Nombor** | Sama seperti Teks, dengan papan kekunci nombor di telefon |
| **Tarikh** | Pilih dari kalendar. Format: `1/12/2026`, `01/12/2026`, `01/12/26` atau `1 Dec 2026` |
| **Masa** | Format: `15:00` atau `3:00pm` |
| **Teks panjang** | Beberapa baris, contohnya Remarks. Baris yang melebihi tinggi petak **tidak ditulis**, jadi semak Pratonton. |
| **Pilihan bulat** | Bulatkan satu pilihan yang bercetak |
| **Tanda ✓** | Tanda betul dalam kotak |
| **Tandatangan** | Tandatangan sendiri atau orang lain |

### Tetapan lain

| Tetapan | Fungsi |
|---|---|
| **Nama medan** | Label semasa isi report. Medan yang **sama nama** diisi sekali dan muncul di semua tempatnya, contohnya Location di setiap muka. Pastikan jenisnya sama. |
| **Bahagian** | **Sekali setiap report** untuk maklumat umum, atau **Setiap unit (lajur)** untuk data setiap peralatan |
| **Kongsi dengan semua report** | Satu nilai untuk semua report template itu, contohnya nama syarikat. Menukarnya dalam satu report akan menukar semua report, termasuk yang lama. Nilai lalai tidak dipakai untuk medan ini; isi sekali dalam mana-mana report. |
| **Saiz tulisan (pt)** | Biar kosong untuk saiz automatik |
| **Jajaran** | Kiri, Tengah atau Kanan |
| **Jarak baris (pt)** | Untuk Teks panjang. Padankan dengan garisan pada borang. |
| **Warna dakwat** | Biru atau Hitam |
| **Nilai lalai** | Diisi sendiri dalam setiap report baru. Untuk Tarikh taip `2026-12-01`, untuk Masa taip `15:00`. |

> **Penting:** tetapkan nama medan dan nama pilihan **sebelum** mula isi report. Kalau ditukar kemudian, isian dalam report lama tidak lagi muncul. Tukar semula kepada nama asal untuk dapatkannya kembali.

## 7. Bulatan pilihan (Normal/Abnormal, Yes/No)

### Cara 1: Auto bulatan

1. Tekan **Auto bulatan…**
2. Taip perkataan pilihan dipisah dengan `/`, contohnya `Normal / Abnormal`. Ikut susunan bercetak dari kiri ke kanan.
3. Pilih **Muka ini** atau **Semua muka**, kemudian **Cari & cipta**.

App menandakan setiap baris yang sepadan, mengambil nama dari teks di kiri baris, dan mengasingkan lajur sendiri kalau set yang sama berulang ke kanan. Pilihan pertama jadi nilai lalai, kecuali kalau ia `-`. Semak nama yang diberi sebelum mula isi.

Kalau tiada padanan, app terus membuka alat Bulatan dengan set yang sama.

### Cara 2: Bulatan manual

Boleh diguna pada semua borang, termasuk scan dan gambar.

1. Pilih alat **Bulatan**.
2. Taip set pilihan, atau tekan set siap: `-/Yes/No`, `Normal/Abnormal`, `Yes/No/N/A`. `N/A` dikira satu pilihan.
3. Tetapkan **Nilai lalai** dan **Bahagian** jika perlu.
4. Pilih cara tanda:
   - **Sekali seret:** seret dari pilihan pertama hingga pilihan terakhir. App membahagikannya jadi satu bulatan setiap pilihan.
   - **Satu-satu:** seret satu bulatan untuk setiap pilihan, ikut giliran yang dipaparkan. Sesuai kalau pilihan bercetak jauh atau tidak sebaris. **Batal set ini** untuk mula semula.
5. Untuk baris seterusnya, **tekan sekali di tengah pilihan pertama**. Set yang sama diletak di situ.

### Laraskan bulatan

Pilih medan bulatan, kemudian dalam panel:

- **◎** pilih satu bulatan. Seret untuk gerak, atau tarik penjuru kanan bawah untuk ubah saiz.
- **Pilihan ini** atau **Semua pilihan** menentukan sama ada satu bulatan atau seluruh set yang bergerak.
- **+ Tambah pilihan** tambah satu bulatan, dan **Buang** membuangnya.
- Nama pilihan boleh ditaip semula di kotak sebelahnya.

## 8. Borang dengan beberapa lajur atau unit

Guna ini untuk borang yang ada satu lajur bagi setiap peralatan.

1. Tandakan semua medan untuk peralatan pertama. Tetapkan **Bahagian** kepada **Lajur 1**.
2. Tekan **Salin semua medan lajur 1 ke lajur lain…** untuk satu muka, atau **Salin ke lajur…** untuk satu medan.
3. Isi **Jumlah lajur** (termasuk lajur 1) dan **Jarak antara lajur (pt)**, kemudian **Salin**.
4. Semak dengan **Contoh**. Medan yang sudah ada di lajur itu tidak disalin dua kali.

Jarak ialah ukuran dari lajur 1 ke lajur 2. Sebagai panduan, 1 cm lebih kurang 28.3 pt. Kalau Auto bulatan mengesan beberapa lajur, jaraknya diisi sendiri.

Bilangan unit dalam report tidak terhad kepada lajur pada borang. Contohnya borang 2 lajur dengan 3 unit akan jadi 2 set borang: unit 1 dan 2 pada set pertama, unit 3 pada set kedua.

## 9. Isi report

Buka template dan tekan **Report baru**. Report baru bermula dengan nilai lalai, dan setiap isian disimpan sendiri.

- **Tajuk report** jadi nama fail PDF, jadi guna nama yang jelas seperti lokasi atau asset tag.
- **Unit:** tekan **+ Tambah unit** atau **Padam unit** (tekan dua kali).
- **Pilihan bulat setiap unit** dipaparkan sebagai jadual. Tekan satu petak untuk bertukar ke pilihan seterusnya, hingga kosong, kemudian berulang.
- **⋯** di atas lajur menetapkan **semua item** unit itu kepada pilihan pertama, contohnya semua Normal. Ia menimpa pilihan yang sudah dibuat, jadi tekan dahulu sebelum tukar item yang Abnormal.
- **Kosong** atau **–** bermaksud tiada bulatan. Kalau borang ada pilihan bercetak `-`, pilihan itu berasingan dan akan dibulatkan.
- **Pratonton** menunjukkan semua muka seperti dalam PDF.
- **Gaya baru** menukar variasi huruf supaya nampak lain. Ia terpakai pada semua report.

| Butang | Fungsi |
|---|---|
| **Tandakan siap** | Tukar status dari Draf ke Siap. Report masih boleh diubah; tekan semula untuk kembali ke Draf. |
| **Muat turun PDF** | Simpan report ini sebagai PDF |
| **Duplikat report** | Salin semua isian ke report baru sebagai Draf. Tandatangan yang dibuat dalam report tidak disalin. |
| **Padam report** | Tekan dua kali. Tidak boleh dikembalikan. |

### Senarai report

- **Cari report…** mencari ikut tajuk. Report terbaru di atas.
- Label **Siap** atau **Draf** menunjukkan status.
- Untuk template yang ada unit, label merah seperti **2 Abnormal** menunjukkan berapa item diisi dengan pilihan kedua.
- **Padam** di bawah memadam **template bersama semua reportnya**. Tekan dua kali, dan tidak boleh dikembalikan.

## 10. Tandatangan

**Tandatangan sendiri**

1. Di skrin utama, tekan **Tulisan**, kemudian **Tandatangan di sini**.
2. Tandatangan dalam kotak, atau tekan **Atau upload gambar tandatangan**. Guna gambar di atas kertas putih; latar kertas dibuang sendiri.
3. Tekan **Sahkan** untuk simpan, **Padam semula** untuk kosongkan kotak dan cuba lagi, atau **Batal** untuk keluar.
4. Dalam Reka, buat medan jenis **Tandatangan** dan pilih **Saya (tandatangan tersimpan)**.

Tandatangan ini akan muncul dalam semua report. Kalau ia ditukar, report lama pun ikut berubah apabila PDF dimuat turun semula.

**Tandatangan orang lain**

Pilih **Isi setiap report** pada medan itu. Dalam setiap report akan ada butang **Tandatangan di sini**. **Tandatangan semula** untuk menggantikannya, dan **Buang** untuk memadamnya. Butang dalam kotak tandatangan sama seperti di atas.

## 11. Export PDF

**Satu report:** buka report dan tekan **Muat turun PDF**.

**Banyak report:**

1. Dalam senarai report, tekan **Export PDF…**
2. Tandakan report. Report berstatus Siap sudah ditanda. Butang **Siap**, **Semua** dan **Kosongkan** untuk pilih cepat.
3. Pilih **Satu PDF gabungan** atau **ZIP · satu PDF setiap report**.
4. Tekan **Export**. Fail masuk ke folder Downloads.

Untuk template PDF, borang asal kekal tajam kerana tulisan ditambah di atasnya.

## 12. Tulisan dan bahasa

Tekan **Tulisan** di skrin utama. Tetapan di sini terpakai pada semua template dan report, termasuk yang lama.

| Tetapan | Fungsi |
|---|---|
| **Bahasa** | BM atau EN |
| **Tandatangan saya** | Lihat [bahagian 10](#10-tandatangan) |
| **Uji tulisan** | Taip apa-apa untuk tengok hasilnya |
| **Saiz tulisan** | 70% hingga 140% |
| **Kesan tulisan tangan** | 0 untuk kemas, 2 untuk paling tidak sekata |
| **Ketebalan pen** | 0 hingga 4 |
| **Huruf dari helaian kau** | Tekan huruf yang tidak cantik hingga merah supaya app guna versi lain huruf itu. Kalau semua versinya merah, huruf itu tetap diguna. |

Aksara yang tiada dalam set huruf, seperti `<`, `>` dan `µ`, ditinggalkan kosong.

## 13. Sandaran dan tukar peranti

Semua data disimpan **dalam peranti dan browser itu sahaja**. Data di telefon tidak muncul di laptop dengan sendirinya, dan tiada salinan di internet.

| Fail | Kandungan |
|---|---|
| **Sandaran semua data** | Semua template dan report |
| **Export template** | Satu template tanpa report. Sesuai untuk dikongsi. Nilai medan "Kongsi dengan semua report" ikut sekali. |

### Pindah ke peranti lain

1. Peranti lama: tekan **Sandaran semua data** dan simpan fail `.json`.
2. Hantar fail itu ke peranti baru.
3. Peranti baru: tekan **Buka sandaran** dan pilih fail tersebut.
4. Buat semula **Tandatangan saya** dan tetapan dalam **Tulisan**, kerana kedua-duanya **tidak termasuk** dalam sandaran.

> Buka sandaran pada peranti yang masih ada data akan menghasilkan **template berganda**. Report sedia ada tidak ditimpa. Ia bukan cara untuk segerakkan dua peranti.

Fail sandaran mengandungi tandatangan dalam report. Jangan simpan dalam repository GitHub yang public.

## 14. Masalah biasa

| Masalah | Penyelesaian |
|---|---|
| `Failed to fetch dynamically imported module … lib/pdf.min.mjs` | Folder `lib` tiada dalam repository. Seret folder `lib` itu sendiri ke halaman upload GitHub, supaya nama fail bermula dengan `lib/`. |
| Auto bulatan tidak jumpa apa-apa | Borang itu mungkin scan, atau ejaan tidak sama dengan yang bercetak. Guna alat **Bulatan**. |
| Alat Perkataan kata "tiada perkataan dijumpai" | Tekan tepat atas perkataan yang berwarna. Kalau tiada warna langsung, muka itu tiada teks; guna **Bulatan**. |
| "Seret dahulu untuk set pertama" | Seret satu set dahulu. Tekan sekali hanya untuk baris seterusnya. |
| Isian lama hilang selepas ubah Reka | Nama medan atau pilihan sudah ditukar. Kembalikan nama asal. |
| Tulisan terlalu kecil | Petak terlalu sempit untuk teks itu. Lebarkan petak atau pendekkan teks. |
| Remarks terpotong | Tinggikan petak, atau kecilkan **Saiz tulisan** atau **Jarak baris**. |
| Tandatangan saya tidak keluar | Simpan dahulu dalam **Tulisan**, dan pastikan medan ditetapkan kepada **Saya**. |
| App masih versi lama | Buka dengan internet, tutup, kemudian buka semula. Pastikan nombor versi dalam `sw.js` sudah dinaikkan. |

## 15. Fail dalam repository

| Fail | Fungsi |
|---|---|
| `index.html` | Seluruh app |
| `sw.js` | Membolehkan app berfungsi tanpa internet; nombor versi ada di sini |
| `manifest.json` | Maklumat untuk install |
| `icon-192.png`, `icon-512.png` | Ikon app |
| `lib/` | pdf.js (Apache-2.0) untuk baca PDF dan pdf-lib (MIT) untuk hasilkan PDF. Susunan folder mesti kekal. |

Letak app ini dalam folder atau repository sendiri, berasingan dari app lain.
ploading README.md…]()
