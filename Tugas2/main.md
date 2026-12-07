::: center
**Pendahuluan dan Pengenalan Cara Kerja EMT**\
Airvita Indah Permatayanto\
NIM: 25030630050
:::

# Pendahuluan dan Pengenalan Cara Kerja EMT

Selamat datang! Ini adalah pengantar pertama ke Euler Math Toolbox
(disingkat EMT atau Euler). EMT adalah sistem terintegrasi yang
merupakan perpaduan kernel numerik Euler dan program komputer aljabar
Maxima.

- Bagian numerik, GUI, dan komunikasi dengan Maxima telah dikembangkan
  oleh R. Grothmann, seorang profesor matematika di Universitas
  Eichstätt, Jerman. Banyak algoritma numerik dan pustaka software open
  source yang digunakan di dalamnya.

- Maxima adalah program open source yang matang dan sangat kaya untuk
  perhitungan simbolik dan aritmatika tak terbatas. Software ini
  dikelola oleh sekelompok pengembang di internet.

- Beberapa program lain (LaTeX, Povray, Tiny C Compiler, Python) dapat
  digunakan di Euler untuk memungkinkan perhitungan yang lebih cepat
  maupun tampilan atau grafik yang lebih baik.

## Notebook EMT

Yang sedang Anda baca (jika dibaca di EMT) ini adalah berkas notebook di
EMT. Notebook aslinya bawaan EMT (dalam bahasa Inggris) dapat dibuka
melalui menu `File`, kemudian pilih *\"Open Tutorials and Example\"*,
lalu pilih file *\"00 First Steps.en\"*. Perhatikan, file notebook EMT
memiliki ekstensi `.en`. Melalui notebook ini Anda akan belajar
menggunakan software Euler untuk menyelesaikan berbagai masalah
matematika.

Panduan ini ditulis dengan Euler dalam bentuk notebook Euler, yang
berisi teks (deskriptif), baris-baris perintah, tampilan hasil perintah
(numerik, ekspresi matematika, atau gambar/plot), dan gambar yang
disisipkan dari file gambar.

Untuk menambah jendela EMT, Anda dapat menekan `[F11]`. EMT akan
menampilkan jendela grafik di layar desktop Anda. Tekan `[F11]` lagi
untuk kembali ke tata letak favorit Anda. Tata letak disimpan untuk sesi
berikutnya. Anda juga dapat menggunakan `[Ctrl]+[G]` untuk
menyembunyikan jendela grafik. Selanjutnya Anda dapat beralih antara
grafik dan teks dengan tombol `[TAB]`.

Seperti yang Anda baca, notebook ini berisi tulisan (teks) berwarna
hijau, yang dapat Anda edit dengan mengklik kanan teks atau tekan menu
`Edit -> Edit Comment` atau tekan `[F5]`, dan juga baris perintah EMT
yang ditandai dengan `>` dan berwarna merah. Anda dapat menyisipkan
baris perintah baru dengan cara menekan tiga tombol bersamaan:
`[Shift]+[Ctrl]+[Enter]`.

# Komentar atau Teks Uraian

Komentar atau teks penjelasan dapat berisi beberapa *\"markup\"* dengan
sintaks sebagai berikut.

  **Markup**                             **Kegunaan**
  -------------------------------------- ------------------------------------------------------
  `* Judul`                              Membuat judul bagian.
  `** Sub-Judul`                         Membuat subjudul.
  `latex: F(x) = \int_a^x f(t) \, dt`    Menampilkan ekspresi matematika dengan LaTeX.
  `mathjax: \frac{x^2-1}{x-1} = x + 1`   Menampilkan ekspresi matematika menggunakan MathJax.
  `maxima: ’integrate(x^3,x) = ...`      Menampilkan ekspresi simbolik Maxima.
  `http://www.euler-math-toolbox.de`     Menyisipkan tautan situs web.
  `See: http://www.google.de | Google`   Menampilkan tautan dengan nama tertentu.
  `image: hati.png`                      Menyisipkan gambar dari folder `images` lokal.
  `---`                                  Membuat garis pemisah.

Hasil sintaks-sintaks di atas menghasilkan tampilan judul, subjudul,
persamaan matematis seperti $F(x) = \int_a^x f(t)\,dt$,
$\frac{x^2-1}{x-1} = x + 1$, dan $\int x^3\,dx = \frac{x^4}{4} + C$,
serta tautan web <http://www.euler-math-toolbox.de>. Gambar diambil dari
folder `images` di tempat file notebook berada dan tidak dapat dibaca
dari Web. Paragraf terdiri atas satu baris panjang di editor; pergantian
baris akan memulai baris baru dan paragraf harus dipisahkan dengan baris
kosong.

# Baris Perintah EMT

Mari kita tunjukkan cara menggunakan EMT sebagai kalkulator yang sangat
canggih. EMT berorientasi pada baris perintah. Anda dapat menuliskan
satu atau lebih perintah dalam satu baris perintah. Setiap perintah
harus diakhiri dengan koma atau titik koma.

- Titik koma (`;`) menyembunyikan output (hasil) dari perintah.

- Sebuah koma (`,`) mencetak hasilnya.

- Setelah perintah terakhir, koma diasumsikan secara otomatis (boleh
  tidak ditulis).

## Contoh penggunaan EMT sebagai kalkulator

Dalam contoh berikut, kita mendefinisikan variabel `r` yang diberi nilai
$1,25$. Output dari definisi ini adalah nilai variabel. Tetapi karena
tanda titik koma, nilai ini tidak ditampilkan. Pada kedua perintah di
belakangnya, hasil kedua perhitungan tersebut ditampilkan.

::: framed
    >r=1.25; pi*r^2, 2*pi*r
    4.90873852123
    7.85398163397
:::

## Aturan penulisan sintaks

Beberapa catatan yang harus Anda perhatikan tentang penulisan sintaks
perintah EMT:

1.  Pastikan untuk menggunakan titik desimal, bukan koma desimal untuk
    bilangan!

2.  Gunakan `*` untuk perkalian dan `^` untuk eksponen (pangkat).

3.  Seperti biasa, `*` dan `/` bersifat lebih kuat daripada `+` atau
    `-`.

4.  `^` mengikat lebih kuat dari `*`, sehingga `pi * r 2̂` merupakan
    rumus luas lingkaran.

5.  Jika perlu, Anda harus menambahkan tanda kurung, seperti pada
    `2 (̂2 3̂)`.

## Contoh operasi dasar

**Contoh 1: Perhitungan Luas Segitiga (Menggunakan Variabel)**

::: framed
    >alas = 10; tinggi = 12; luas = 1 / 2 * alas * tinggi
    60
:::

**Contoh 2: Perhitungan Aritmatika Bebas (Tanpa Variabel)**

::: framed
    >(105 - 25) * 7 / 2
    280
:::

**Contoh 3: Menghitung Nilai Eksponensial / Pangkat**

::: framed
    >3^9 - 30
    19653
:::

Perintah `r = 1.25` adalah menyimpan nilai ke variabel di EMT. Anda juga
dapat menulis `r := 1.25` jika mau, serta mengakhiri baris perintah
dengan komentar yang diawali dengan dua garis miring (`//`).

::: framed
    >r := 1.25 // Komentar: Menggunakan  := sebagai ganti =
    1.25
:::

## Fungsi matematika

Argumen atau input untuk fungsi ditulis di dalam tanda kurung. Fungsi
trigonometri bekerja dengan radian, dan derajat dapat diubah dengan
simbol derajat (`[F7]`) atau fungsi `deg()`. Untuk merujuk ke hasil
sebelumnya dalam baris perintah yang sama, Anda dapat menggunakan simbol
`%`.

::: framed
    >sin(45 deg), cos(pi), log(sqrt(E))
    0.707106781187
    -1
    0.5
    >(sqrt(5)+1)/2, %^2-%+1 // Memeriksa solusi x^2-x+1=0
    1.61803398875
    2
    >sin(60 deg), %^2, deg(arcsin(%))
    0.866025403784
    0.75
    48.5903778907
:::

## Contoh fungsi-fungsi matematika

**Contoh 1: Kombinasi Fungsi Trigonometri, Akar, dan Eksponensial**

::: framed
    >tan(45 deg), sqrt(16), exp(1)
    1
    4
    2.71828182846
:::

**Contoh 2: Perhitungan Logaritma dan Nilai Mutlak**

::: framed
    >log(10), abs(-25), floor(4.7)
    2.30258509299
    25
    4
:::

**Contoh 3: Fungsi Pembulatan dan Faktorial**

::: framed
    >ceil(4.2), round(3.7), 5!
    5
    4
    120
:::

## Latihan

Berikut adalah latihan contoh-contoh perhitungan menggunakan
fungsi-fungsi matematika di EMT:

**Fungsi Pembulatan dan Nilai Mutlak:**

::: framed
    >abs(-20), floor(7.8), ceil(4.6), round(6.75)
    20
    7
    5
    7
:::

**Fungsi Eksponensial dan Logaritma:**

::: framed
    >exp(3), ln(25), log10(1000)
    20.0855369232
    3.21887582487
    3
:::

**Fungsi Hiperbolik:**

::: framed
    >sinh(2), cosh(2), sinh(1.5)/cosh(1.5)
    3.62686040785
    3.76219569108
    0.905148253645
:::

# Satuan

EMT dapat mengubah unit satuan menjadi sistem standar internasional
(SI). Tambahkan satuan di belakang angka untuk konversi sederhana.

::: framed
    >1miles  // 1 mil = 1609,344 m
    1609.344
:::

Beberapa satuan yang sudah dikenal di dalam EMT diakhiri dengan tanda
dolar (`$`), namun boleh tidak perlu ditulis dengan mengaktifkan
*easyunits*:

::: framed
    kilometer$:=1000;   km$:=kilometer$;   cm$:=0.01;        mm$:=0.001;
    minute$:=60;        min$:=minute$;     minutes$:=minute$; hour$:=60*minute$;
    h$:=hour$;          hours$:=hour$;     day$:=24*hour$;    days$:=day$;
    d$:=day$;           year$:=365.2425*day$; years$:=year$;  y$:=year$;
    inch$:=0.0254;      in$:=inch$;        feet$:=12*inch$;   foot$:=feet$;
    ft$:=feet$;         yard$:=3*feet$;    yards$:=yard$;     yd$:=yard$;
    mile$:=1760*yard$;  miles$:=mile$;     kg$:=1;            sec$:=1;
    ha$:=10000;         Ar$:=100;          Tagwerk$:=3408;    Acre$:=4046.8564224;
    pt$:=0.376mm;
:::

Untuk konversi ke dan antar unit, EMT menggunakan operator khusus, yakni
`->`:

::: framed
    >4km -> miles, 4inch -> " mm"
    2.48548476895
    101.6 mm
:::

**Contoh 1: Konversi Berat (Kilogram ke Gram)**

::: framed
    >5kg -> " grams", 2kg -> " g"
    Variable grams not found!
    Error in:
    5kg -> " grams", 2kg -> " g" ...
                   ^
:::

**Contoh 2: Konversi Waktu (Menit ke Detik dan Hari ke Jam)**

::: framed
    >45minute -> " sec", 2day -> " hour"
    2700 sec
    48 hour
:::

**Contoh 3: Konversi Panjang (Inci ke Sentimeter dan Mil ke Kilometer)**

::: framed
    >12inch -> " cm" , 3mile -> " km"
    Commands must be separated by semicolon or comma!
    Found:  , 3mile -> " km" (character 32)
    You can disable this in the Options menu.
    Error in:
    12inch -> " cm" , 3mile -> " km" ...
                   ^
:::

# Format Tampilan Nilai

Akurasi internal untuk nilai bilangan di EMT adalah standar IEEE,
sekitar 16 digit desimal. Aslinya, EMT tidak mencetak semua digit suatu
bilangan untuk menghemat tempat dan agar terlihat lebih baik.

::: framed
    >pi
    3.14159265359
    >longest pi
          3.141592653589793 
    >long pi
    3.14159265359
    >short pi
    3.1416
    >shortest pi
       3.1 
    >fraction pi
    312689/99532
    >short 1200*1.03^10, long E, longest pi
    1612.7
    2.71828182846
          3.141592653589793 
:::

Format tampilan nilai dapat diatur secara global atau dikembalikan ke
format aslinya menggunakan perintah `defformat` atau `reset`, serta
hasil numerik dapat ditampilkan dalam bentuk pecahan:

::: framed
    >longestformat; pi, defformat; pi
    3.141592653589793
    3.14159265359
    >longestformat; pi, reset; pi
    3.141592653589793
    3.14159265359
    >1/7+1/4, fraction %
    0.392857142857
    11/28
:::

# Perintah Multibaris

Perintah multi-baris membentang di beberapa baris yang terhubung dengan
`...` di setiap akhir baris, kecuali baris terakhir. Gunakan tombol
`[Ctrl]+[Enter]` untuk menyambung perintah ke baris berikutnya dan
`[Ctrl]+[Backspace]` untuk menggabungkan baris.

::: framed
    >a=4; b=15; c=2; // menyelesaikan a*x^2+b*x+c=0 secara manual ...
    >D=sqrt(b^2/(a^2*4)-c/a); ...
    >-b/(2*a) + D, ...
    >-b/(2*a) - D
    -0.138444501319
    -3.61155549868
:::

# Menampilkan Daftar Variabel

Untuk menampilkan semua variabel yang sudah pernah Anda definisikan
sebelumnya (dan dapat dilihat kembali nilainya), gunakan perintah
`listvar`.

::: framed
    >listvar
    tinggi              12
    r                   1.25
    alas                10
    luas                60
    a                   4
    b                   15
    c                   2
    D                   1.73655549868123
:::

Perintah `listvar` hanya menampilkan variabel buatan pengguna. Untuk
menampilkan variabel lain yang memuat string tertentu (misalnya semua
unit yang berisi `m$`) dan menghapus variabel dengan `remvalue`:

::: framed
    >listvar m$
    km$                 1000
    cm$                 0.01
    mm$                 0.001
    nm$                 1853.24496
    gram$               0.001
    m$                  1
    hquantum$           6.62606957e-34
    atm$                101325
    >remvalue a,b,c,D
    >D
    Variable D not found!
    >listvar
    tinggi              12
    r                   1.25
    alas                10
    luas                60
:::

# Menampilkan Panduan

Untuk mendapatkan panduan tentang penggunaan perintah atau fungsi di
EMT, buka jendela panduan dengan menekan `[F1]` atau mengklik dua kali
pada nama fungsi.

::: framed
    >intrandom(10,6)
    [4,  2,  6,  2,  4,  2,  3,  2,  2,  6]
    >random(10)
    [0.270906,  0.704419,  0.217693,  0.445363,  0.308411,  0.914541,
    0.193585,  0.463387,  0.095153,  0.595017]
    >normal(10)
    [-0.495418,  1.6463,  -0.390056,  -1.98151,  3.44132,  0.308178,
    -0.733427,  -0.526167,  1.10018,  0.108453]
:::

Fungsi `random` dan `normal` juga dapat dipakai dengan berbagai bentuk
argumen (`random()`, `random(n)`, maupun `random(n,m)`):

::: framed
    >random()
    0.493453329868
    >random(5)
    [0.601344,  0.659461,  0.967468,  0.193151,  0.935921]
    >random(8)
    [0.0728753,  0.988966,  0.0104376,  0.356626,  0.52143,  0.428893,
    0.168134,  0.182742]
    >random(3,4)
         0.288048      0.750042      0.472935      0.324407 
         0.340388      0.195494       0.44607      0.216545 
         0.598477      0.729271      0.950019      0.791698 
    >normal()
    -2.47296232351
    >normal(5)
    [-0.937381,  0.836566,  -0.233827,  0.221796,  -0.541047]
    >normal(8)
    [-1.43314,  -0.169799,  -0.35052,  0.0802918,  -0.87053,  0.258553,
    0.924769,  -0.462678]
    >normal(3,4)
         0.117958      0.807923      0.119494   -0.00643429 
         -1.27853      -0.31899      0.833119     -0.951399 
          1.23042     -0.207278      -0.59449       1.27922 
:::

# Matriks dan Vektor

EMT merupakan suatu aplikasi matematika yang mengerti *\"bahasa
matriks\"*. Suatu vektor atau matriks dapat didefinisikan dengan tanda
kurung siku. Antar elemen dalam satu baris dipisahkan oleh koma (`,`),
antar baris dipisahkan oleh titik koma (`;`).

## Mendefinisikan vektor dan matriks

::: framed
    >v=[4,5,6,3,2,1]
    [4,  5,  6,  3,  2,  1]
    >A=[1,2,3;4,5,6;7,8,9]
                1             2             3 
                4             5             6 
                7             8             9 
:::

## Membuat vektor dengan rentang nilai

Vektor juga dapat didefinisikan dengan menggunakan rentang nilai dengan
interval tertentu menggunakan tanda titik dua (`:`).

::: framed
    >c=1:5
    [1,  2,  3,  4,  5]
    >w=0:0.1:1
    [0,  0.1,  0.2,  0.3,  0.4,  0.5,  0.6,  0.7,  0.8,  0.9,  1]
    >mean(w^2)
    0.35
:::

# Bilangan Kompleks

EMT juga dapat menggunakan bilangan kompleks. Bilangan imajiner
$i = \sqrt{-1}$ dituliskan dengan huruf `I` (huruf besar I), namun akan
ditampilkan dengan huruf `i` (i kecil).

- `re(x)` : bagian riil pada bilangan kompleks $x$.

- `im(x)` : bagian imajiner pada bilangan kompleks $x$.

- `complex(x)` : mengubah bilangan riil $x$ menjadi bilangan kompleks.

- `conj(x)` : konjugat untuk bilangan kompleks $x$.

- `arg(x)` : argumen (sudut dalam radian) bilangan kompleks $x$.

- `real(x)` : mengubah $x$ menjadi bilangan riil.

::: framed
    >z=2+3*I, re(z), im(z), conj(z), arg(z), deg(arg(z)), deg(arctan(3/2))
    2+3i
    2
    3
    2-3i
    0.982793723247
    56.309932474
    56.309932474
    >deg(arg(I)) // 90 deg
    90
    >sqrt(-1)
    Floating point error!
    Error in sqrt
    >sqrt(complex(-1))
    0+1i
    >complex(-1), sqrt(%)
    -1+0i 
    0+1i
:::

# Matematika Simbolik

EMT dapat melakukan perhitungan matematika simbolis (eksak) dengan
bantuan software Maxima. Untuk melakukan perhitungan matematika simbolis
di EMT, awali perintah Maxima dengan tanda `&`.

::: framed
    >&(a+b)^2
                                          2
                                   (b + a)

    >&expand((a+b)^2), &factor(x^2+5*x+6)
                                2            2
                               b  + 2 a b + a

                               (x + 2) (x + 3)

    >&solve(a*x^2+b*x+c,x) // rumus abc
                         2                         2
                 - sqrt(b  - 4 a c) - b      sqrt(b  - 4 a c) - b
            [x = ----------------------, x = --------------------]
                          2 a                        2 a

    >&(a^2-b^2)/(a+b), &ratsimp(%) // ratsimp menyederhanakan bentuk pecahan
                                    2    2
                                   a  - b
                                   -------
                                    b + a

                                    a - b

    >10! // nilai faktorial (modus EMT)
    3628800
    >&10! // nilai faktorial (simbolik dengan Maxima)
                                   3628800
:::

Untuk menggunakan perintah Maxima secara langsung awali perintah dengan
`::` (modus kompatibilitas) atau `:::` (sintaks asli Maxima), menyimpan
ekspresi simbolik dengan `&=`, substitusi dengan `with`, serta turunan
dan integral simbolik:

::: framed
    >factor(1000) // mencari semua faktor 1000 (EMT)
    [2,  2,  2,  5,  5,  5]
    >:: factor(1000) // faktorisasi prima 1000 (dengan Maxima) 
                                     3  3
                                    2  5
    >:: factor(20!)
                            18  8  4  2
                           2   3  5  7  11 13 17 19
    >::: binomial(5,2); // nilai C(5,2)
                                      10
    >::: binomial(m,4); // C(m,4)=m!/(4!(m-4)!)
                          (m - 3) (m - 2) (m - 1) m
                          -------------------------
                                     24
    >::: trigexpand(cos(x+y));
                        cos(x) cos(y) - sin(x) sin(y)
    >::: trigexpand(sin(x+y));
                        cos(x) sin(y) + sin(x) cos(y)
    >::: trigsimp(((1-sin(x)^2)*cos(x))/cos(x)^2+tan(x)*sec(x)^2)
                                           4
                               sin(x) + cos (x)
                               ----------------
                                      3
                                   cos (x)
    >p1 &= (x^3+1)/(x+1)
                                     3
                                    x  + 1
                                    ------
                                    x + 1
    >&ratsimp(p1)
                                   2
                                  x  - x + 1
    >&p1 with x=3 // (3^3+1)/(3+1)
                                      7
    >&p1 with x=a+b, &ratsimp(%) // substitusi dengan variabel baru
                                        3
                                 (b + a)  + 1
                                 ------------
                                  b + a + 1

                         2                  2
                        b  + (2 a - 1) b + a  - a + 1
    >&diff(p1,x) // turunan p1 terhadap x
                                  2      3
                               3 x      x  + 1
                               ----- - --------
                               x + 1          2
                                       (x + 1)
    >&integrate(p1,x) // integral p1 terhadap x
                                 3      2
                              2 x  - 3 x  + 6 x
                              -----------------
                                      6
:::

# Tampilan Matematika Simbolik dengan LaTeX

Anda dapat menampilkan hasil perhitungan simbolik secara lebih bagus
menggunakan LaTeX. Untuk melakukan hal ini, tambahkan tanda dolar (`$`)
di depan tanda `&` pada setiap perintah Maxima. Perhatikan, hal ini
hanya dapat menghasilkan tampilan yang diinginkan apabila komputer Anda
sudah terpasang software LaTeX.

::: framed
    >$&(a+b)^2
:::

::: center
:::

::: framed
    >$&expand((a+b)^2), $&factor(x^2+5*x+6)
:::

::: center
:::

::: center
:::

::: framed
    >$&solve(a*x^2+b*x+c,x) // rumus abc
:::

::: center
:::

::: framed
    >$&(a^2-b^2)/(a+b), $&ratsimp(%)
:::

::: center
:::

::: center
:::

# Latihan dan Penutup

Baik, itulah sekilas pengantar penggunaan software EMT. Berikut adalah
penyelesaian 6 soal latihan yang dikerjakan menggunakan
perintah-perintah EMT pada notebook:

## Latihan Soal

**1. Perhitungan Aritmatika dan Trigonometri**\
Hitung luas lingkaran $\pi r^2$ dan keliling $2\pi r$ untuk $r = 5$,
serta nilai $\sin(45^\circ) + \cos(\pi/3)$:

::: framed
    >r:=5; pi*r^2, 2*pi*r
    78.5398163397
    31.4159265359
    >sin(45 deg)+cos(pi/3)
    1.20710678119
:::

**2. Konversi Satuan**\
Konversikan jarak $15\text{ km}$ ke meter dan $8\text{ inci}$ ke
sentimeter:

::: framed
    >15km -> " m"
    15000 m
    >8inch -> " cm"
    20.32 cm
:::

**3. Vektor, Matriks, dan Statistik Sederhana**\
Buat vektor $v$ dari $0$ sampai $20$ dengan interval $2$, hitung
rata-rata, lalu definisikan matriks $B$ berukuran $3 \times 2$:

::: framed
    >v=0:2:20
    [0,  2,  4,  6,  8,  10,  12,  14,  16,  18,  20]
    >mean(v)
    10
    >B=[2,4 ; 6,8 ; 10,12]
                2             4 
                6             8 
               10            12 
:::

**4. Operasi Bilangan Kompleks**\
Tentukan bagian riil, bagian imajiner, konjugat, dan argumen (dalam
derajat) dari bilangan kompleks $z = 5 + 3i$:

::: framed
    >z=5+3*I
    5+3i
    >re(z), im(z), conj(z), deg(arg(z))
    5
    3
    5-3i
    30.9637565321
:::

**5. Matematika Simbolik (Ekspresi Aljabar dan Faktorisasi)**\
Jabarkan bentuk $(x-3)^4$ dan faktorkan $x^2 + 7x + 12$ menggunakan
Maxima:

::: framed
    >&expand((x-3)^4)
                        4       3       2
                       x  - 12 x  + 54 x  - 108 x + 81

    >&factor(x^2 + 7*x + 12)
                               (x + 3) (x + 4)
:::

**6. Turunan, Integral, dan Substitusi Simbolik**\
Tentukan penyederhanaan, turunan, dan integral dari fungsi
$q(x) = \frac{x^2 + 4x + 4}{x + 2}$ terhadap $x$, lalu substitusikan
$x = 3$:

::: framed
    >q &= (x^2+4*x+4)/(x+2)
                                  2
                                 x  + 4 x + 4
                                 ------------
                                    x + 2
    >&ratsimp(q)
                                    x + 2
    >&diff(q,x)
                                       2
                            2 x + 4   x  + 4 x + 4
                            ------- - ------------
                             x + 2             2
                                        (x + 2)
    >&integrate(q,x)
                                    2
                                   x  + 4 x
                                   --------
                                      2
    >&q with x=3
                                      5
:::

## Kesimpulan

Berdasarkan materi pada notebook *First Steps*, Euler Math Toolbox (EMT)
merupakan perangkat lunak yang memadukan komputasi numerik Euler dan
komputasi simbolik Maxima untuk membantu menyelesaikan berbagai
permasalahan matematika, mulai dari aritmatika dasar, fungsi
trigonometri, konversi satuan, pengaturan format tampilan bilangan,
perintah multibaris, pengelolaan variabel, operasi matriks dan vektor,
bilangan kompleks, hingga aljabar simbolik dan tampilan LaTeX.
