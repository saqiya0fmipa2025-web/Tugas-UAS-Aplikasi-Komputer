# TugasApkom3-4_SaqiyaNurAzizah_250306301013
Nama : Saqiya Nur Azizah


Kelas : Matematika F


NIM : 250630103


Penggunaan Software EMT untuk Aljabar


# Dasar-dasar EMT

# Baris perintah

Satu baris perintah Euler terdiri dari satu atau beberapa perintah yang diakhiri titik koma (;) atau koma (,).
Titik koma mencegah hasil dicetak. Tanda % menyatakan hasil perhitungan terakhir, dan ekspresi ditulis dalam
bentuk satu baris dengan tanda kurung yang tepat.


\>r:=2; h:=4; pi\*r^2\*h/3 // 16.7551608191


    16.7551608191

\>E^2\*(1/(3+4\*log(0.6))+1/7) // 8.77908249441


    8.77908249441

\>2^3^4, (2^3)^4, 2^(3^4) // 2^3^4 sama dengan 2^(3^4)


Konstanta e ditulis E, bilangan pi ditulis pi, fungsi akar adalah sqrt(x), dan ln(x) sama dengan log(x). Sudut
dapat ditulis dalam derajat, misalnya sin(30Â°) = 0.5.


# Ekspresi simbolik dengan Maxima

Ekspresi yang diawali tanda &amp; dihitung secara simbolik oleh Maxima, sedangkan tanda $ menampilkannya dengan
format LaTeX. Pemberian nilai simbolik memakai &amp;=, nilai numerik memakai :=, dan substitusi memakai kata with.


\>$&6\*x^(-3)\*y^5\*-7\*x^2\*y^(-9) // -42/(x y^4)

\>$&expand((6\*x^(-3)+y^5)\*(-7\*x^2-y^(-9)))

\>$&factor(diff(fx,x)) // diff: turunan, factor: faktor

\>$&binomial(x,3) with x=10 // 120


# Uraian Materi: Bentuk Aljabar

Bentuk aljabar adalah ekspresi yang memuat variabel, konstanta, dan operasi hitung. Operasi utama adalah
menjabarkan (expand), menyederhanakan (ratsimp), dan memfaktorkan (factor). Sifat-sifat pangkat bulat yang
dipakai:


* 
  aáµâ€…â‹…â€…aâ¿â€„=â€„aáµâºâ¿ dan aáµ/aâ¿â€„=â€„aáµâ»â¿


* 
  (aáµ)â¿â€„=â€„aáµâ¿ dan aâ»â¿â€„=â€„1/aâ¿


* 
  aâ°â€„=â€„1 untuk aâ€„â‰ â€„0


* 
  (a+b)Â²â€„=â€„aÂ²â€…+â€…2abâ€…+â€…bÂ² dan (aâˆ’b)(a+b)â€„=â€„aÂ²â€…âˆ’â€…bÂ²


* 
  aÂ³â€…Â±â€…bÂ³â€„=â€„(aÂ±b)(aÂ²âˆ“ab+bÂ²)


Strategi pemfaktoran: (A) keluarkan faktor persekutuan terbesar lebih dahulu; (B) lihat banyak suku: dua suku
(selisih kuadrat atau jumlah/selisih kubus), tiga suku (kuadrat sempurna atau trinomial), empat suku atau
lebih (pengelompokan); (C) faktorkan sampai tuntas.


\>$&expand((a+b)^2), $&factor(a^2-b^2), $&factor(a^3+b^3)

\>$&factor(x^4-1) // (x-1)(x+1)(x^2+1)


# Fungsi dan Grafiknya

Fungsi dalam EMT didefinisikan dengan perintah function. Tanda := membuat fungsi numerik, &amp;= membuat fungsi
simbolik, dan &amp;&amp;= membuat fungsi simbolik murni. Fungsi dapat diberi parameter default, misalnya function
f(x,a=1) := a*x^2.


\>function f(x) := x\*sqrt(x^2+1)

\>function P(x,n) &= (2\*x-1)^n; function Q(x,n) &= (x+2)^n;

\>$&expand(P(x,4)+Q(x,3)) // 16x^4-31x^3+30x^2+4x+9


Grafik digambar dengan plot2d. Empat grafik berikut dibuat dengan perintah EMT yang sepadan (gambar dibuat
terpisah dan dapat dibandingkan dengan keluaran EMT).


\>plot2d("x^2-2\*x-3",-3,5):


Parabola membuka ke atas karena koefisien xÂ² positif. Titik potong sumbu x adalah akar dari (x âˆ’ 3)(x + 1) =
0, yaitu x = âˆ’1 dan x = 3, dan titik puncaknya (1, âˆ’4).


\>plot2d("x^3-x",-2,2):


Fungsi memotong sumbu x di âˆ’1, 0, dan 1 (faktor x(x âˆ’ 1)(x + 1)) dan simetris terhadap titik asal karena f(âˆ’x)
= âˆ’f(x).


\>plot2d("x^2",-2,2); plot2d("x^3",-2,2,\>add,color=red); plot2d("x^4",-2,2,\>add,color=blue):


Pangkat genap menghasilkan kurva simetris terhadap sumbu y dan tidak negatif, sedangkan pangkat ganjil
melewati titik asal dari bawah ke atas. Semua kurva berpotongan di x = âˆ’1, 0, dan 1.


\>plot2d("(x+3)/(x^2+1)",-6,6):


Penyebut xÂ² + 1 tidak pernah nol, sehingga fungsi terdefinisi untuk semua bilangan real. Untuk |x| besar nilai
fungsi mendekati 0, jadi sumbu x adalah asimtot datar.


# Persamaan, Pertidaksamaan, dan Bilangan Kompleks

# Menyelesaikan persamaan

Perintah solve di Maxima menyelesaikan persamaan secara simbolik dan hasilnya berupa daftar penyelesaian.
Solve numerik di Euler memerlukan nilai awal, misalnya solve("x^2+x",1,y=4).


---

---

No   Soal                     Perintah EMT                        Hasil dan penjelasan


---

---

1    xÂ² + x = 4               &gt;$&amp;solve(x^2+x=4,x)                 x = (âˆ’1 Â± âˆš17)/2 â‰ˆ 1,5616 dan âˆ’2,5616.


2    x + y = 3, xÂ² + yÂ² = 5   &gt;$&amp;solve([x+y=3,x^2+y^2=5],[x,y])   (x, y) = (2, 1) dan (1, 2); keduanya
memenuhi kedua persamaan.


3    axÂ² + bx + c = 0         &gt;$&amp;solve(a*x^2+b*x+c=0,x)           Rumus kuadrat x = (âˆ’b Â± âˆš(bÂ² âˆ’ 4ac))/(2a).


---

---

# Menyelesaikan pertidaksamaan

Pertidaksamaan diselesaikan secara eksak dengan fungsi Maxima fourier_elim(), yang harus dimuat dengan
perintah &gt;&amp;load(fourier_elim).


---

No   Soal              Perintah EMT                     Hasil dan penjelasan


---

1    xÂ² âˆ’ 1 &gt; 0        &gt;$&amp;fourier_elim([x^2-1&gt;0],[x])   x &lt; âˆ’1 atau x &gt; 1.


2    xÂ² âˆ’ 1 &lt; 0        &gt;$&amp;fourier_elim([x^2-1&lt;0],[x])   âˆ’1 &lt; x &lt; 1.


3    x &lt; 1 dan x &gt; 1   &gt;$&amp;fourier_elim([x&lt;1,x&gt;1],[x])   Himpunan kosong (emptyset).


---

# Bilangan kompleks

Bilangan kompleks z = a + bi dengan iÂ² = âˆ’1 ditulis dengan I di EMT. Fungsi re, im, conj, abs, dan arg memberi
bagian real, bagian imajiner, sekawan, modulus, dan argumen.


---

---

No    Soal                Perintah EMT                                      Hasil dan penjelasan


---

---

1     z = 3 + 4i          &gt;z=3+4*I; re(z), im(z), conj(z), abs(z), arg(z)   re = 3, im = 4, sekawan 3 âˆ’ 4i,
modulus 5, argumen â‰ˆ 0,9273 rad.


2     (3 + 4i)(1 âˆ’ 2i)    &gt;(3+4*I)*(1-2*I)                                  11 âˆ’ 2i, sebab 3 âˆ’ 6i + 4i âˆ’ 8iÂ² =
11 âˆ’ 2i.


3     (3 + 4i)/(1 âˆ’ 2i)   &gt;$&amp;rectform((3+4*I)/(1-2*I))                      âˆ’1 + 2i, dengan mengalikan
penyebut sekawan 1 + 2i.


4     xÂ² + 2x + 5 = 0     &gt;$&amp;solve(x^2+2*x+5=0,x)                           x = âˆ’1 + 2i dan x = âˆ’1 âˆ’ 2i
(diskriminan negatif).


5     (1 + i)â¸            &gt;(1+I)^8                                          16, karena (1 + i)Â² = 2i sehingga
(2i)â´ = 16.


---

---

# Matriks dan Vektor

Matriks ditulis dengan kurung siku, elemen dipisah koma dan baris dipisah titik koma. Hasilkali matriks
memakai titik (.), sedangkan * dan ^ bekerja elemen demi elemen. Dengan A = [1,2;3,4] dan b = [3;4]:


---

---

No   Soal                                       Perintah EMT                Hasil dan penjelasan


---

---

1    Aâ»Â¹                                        &gt;inv(A)                     [âˆ’2, 1; 1,5, âˆ’0,5]; determinan A
adalah âˆ’2.


2    A Â· b                                      &gt;A.b                        [11; 25].


3    Ax = b (b = [5;6])                         &gt;A\b                        Untuk b = [5;6]: x = [âˆ’4; 4,5].


4    A Â· A                                      &gt;A.A                        [7, 10; 15, 22]; berbeda dengan
A^2 yang memangkatkan tiap elemen.


5    det matriks simbolik [a,1,1;1,a,1;1,1,a]   &gt;$&amp;det(A), $&amp;factor(%)      (a âˆ’ 1)Â²(a + 2).


6    Nilai eigen [a,1;1,a]                      &gt;$&amp;eigenvalues([a,1;1,a])   a âˆ’ 1 dan a + 1, masing-masing
berkelipatan 1.


---

---

# Penerapan: Bunga Majemuk

Modal K = 5000 dengan bunga 3% per tahun memiliki faktor pertumbuhan q = 1,03. Setelah n tahun nilainya KÂ·qâ¿.
Bahasa matriks EMT dapat menghitung semua tahun sekaligus.


\>K=5000; q=1+3%; K\*q^10 // 6719.58

\>K\*q^(0:10) // nilai tahun ke-0 sampai 10


Jika tiap tahun ditarik 200, dana habis pada tahun ke-47 (sisa akhir âˆ’19,83). Agar dana habis tepat setelah 50
tahun diperlukan suku bunga sekitar 3,15% per tahun, dan agar habis setelah 20 tahun pada bunga 3% penarikan
tahunan harus sekitar 336,08. Rumus tertutupnya memakai deret geometri:


Kâ‚™ = qâ¿K + R(qâ¿ âˆ’ 1)/(q âˆ’ 1), dengan q = 1 + P/100.


# Latihan R.2: Eksponen, Notasi Ilmiah, dan Urutan Operasi

---

---

No   Soal                                 Perintah EMT                        Hasil dan penjelasan


---

---

25   (6xâ»Â³yâµ)(âˆ’7xÂ²yâ»â¹)                    &gt;$&amp;(6*x^(-3)*y^5)*(-7*x^2*y^(-9))   âˆ’42/(x yâ´). Koefisien 6Â·(âˆ’7) =
âˆ’42, pangkat x: âˆ’3 + 2 = âˆ’1, pangkat y: 5 âˆ’ 9 = âˆ’4.


3    xâ»âµ / yâ»â´ (tanpa eksponen negatif)   &gt;$&amp;x^(-5)/y^(-4)                    yâ´/xâµ. Faktor berpangkat negatif
dipindah ke seberang garis pecahan.


51   16.500.000 (notasi ilmiah)           &gt;16500000/10^7                      1,65 Ã— 10â·.


53   0,000000437                          &gt;0.000000437*10^7                   4,37 Ã— 10â»â·.


71   (4,2Ã—10â·)(3,2Ã—10â»Â²)                  &gt;4.2e7*3.2e-2                       1.344.000 = 1,344 Ã— 10â¶.


72   (8,3Ã—10â»Â¹âµ)(7,7Ã—10â´)                 &gt;8.3e-15*7.7e4                      6,391 Ã— 10â»Â¹â°.


75   (6,4Ã—10â»â·)/(8,0Ã—10â¶)                 &gt;6.4e-7/8.0e6                       8 Ã— 10â»Â¹â´.


77   (1,8Ã—10â»Â³)/(7,2Ã—10â»â¹)                &gt;1.8e-3/7.2e-9                      2,5 Ã— 10âµ.


87   5Â·3 + 8Â·3Â² + 4(6 âˆ’ 2)                &gt;5*3+8*3^2+4*(6-2)                  103. Urutan: kurung, pangkat,
kali, jumlah (15 + 72 + 16).


89   16 Ã· 4 Â· 4 Ã· 2 Â· 256                 &gt;16/4*4/2*256                       2048. Kali dan bagi dikerjakan
dari kiri ke kanan.


93   $3225, 3,1%, semesteran, 4 tahun     &gt;3225*(1+0.031/2)^(2*4)             $3.647,28 dengan A = P(1 +
r/n)^(nt).


94   $7550, 2,8%, semesteran, 5 tahun     &gt;7550*(1+0.028/2)^(2*5)             $8.676,14.


95   $4100, 2,3%, triwulanan, 6 tahun     &gt;4100*(1+0.023/4)^(4*6)             $4.704,84.


---

---

# Latihan R.3: Perkalian Polinomial

---

No   Soal                      Perintah EMT                         Hasil dan penjelasan


---

8a   (4x + 1)Â²                 &gt;$&amp;expand((4*x+1)^2)                 16xÂ² + 8x + 1 (kuadrat binomial).


8b   (3yÂ² âˆ’ 2)Â²                &gt;$&amp;expand((3*y^2-2)^2)               9yâ´ âˆ’ 12yÂ² + 4.


8c   (xÂ² + 3y)(xÂ² âˆ’ 3y)        &gt;$&amp;expand((x^2+3*y)*(x^2-3*y))       xâ´ âˆ’ 9yÂ² (selisih dua kuadrat).


17   (a âˆ’ b)(2aÂ³ âˆ’ ab + 3bÂ²)   &gt;$&amp;expand((a-b)*(2*a^3-a*b+3*b^2))   2aâ´ âˆ’ 2aÂ³b âˆ’ aÂ²b + 4abÂ² âˆ’ 3bÂ³.


18   (n + 1)(nÂ² âˆ’ 6n âˆ’ 4)      &gt;$&amp;expand((n+1)*(n^2-6*n-4))         nÂ³ âˆ’ 5nÂ² âˆ’ 10n âˆ’ 4.


19   (y âˆ’ 3)(y + 5)            &gt;$&amp;expand((y-3)*(y+5))               yÂ² + 2y âˆ’ 15.


21   (x + 6)(x + 3)            &gt;$&amp;expand((x+6)*(x+3))               xÂ² + 9x + 18.


---

# Latihan R.4: Pemfaktoran

---

---

No   Soal                      Perintah EMT                        Hasil dan penjelasan


---

---

9    3xÂ³ âˆ’ xÂ² + 18x âˆ’ 6        &gt;$&amp;factor(3*x^3-x^2+18*x-6)         (3x âˆ’ 1)(xÂ² + 6), pengelompokan dua-dua.


13   24xÂ³ âˆ’ 36xÂ² + 72x âˆ’ 108   &gt;$&amp;factor(24*x^3-36*x^2+72*x-108)   12(2x âˆ’ 3)(xÂ² + 3): faktor persekutuan 12
dahulu, lalu pengelompokan.


14   5aÂ³ âˆ’ 10aÂ² + 25a âˆ’ 50     &gt;$&amp;factor(5*a^3-10*a^2+25*a-50)     5(a âˆ’ 2)(aÂ² + 5).


15   xÂ³ âˆ’ xÂ² âˆ’ 5x + 5          &gt;$&amp;factor(x^3-x^2-5*x+5)            (x âˆ’ 1)(xÂ² âˆ’ 5).


16   tÂ³ + 6tÂ² âˆ’ 2t âˆ’ 12        &gt;$&amp;factor(t^3+6*t^2-2*t-12)         (t + 6)(tÂ² âˆ’ 2).


19   wÂ² âˆ’ 7w + 10              &gt;$&amp;factor(w^2-7*w+10)               (w âˆ’ 5)(w âˆ’ 2): dua bilangan berjumlah âˆ’7
dan berhasilkali 10.


20   pÂ² + 6p + 8               &gt;$&amp;factor(p^2+6*p+8)                (p + 2)(p + 4).


22   xÂ² âˆ’ 8x + 12              &gt;$&amp;factor(x^2-8*x+12)               (x âˆ’ 6)(x âˆ’ 2).


â€”    16yÂ³ âˆ’ 250                &gt;$&amp;factor(16*y^3-250)               2(2y âˆ’ 5)(4yÂ² + 10y + 25): selisih kubus
setelah mengeluarkan 2.


â€”    xÂ² âˆ’ x + 7                &gt;$&amp;factor(x^2-x+7)                  Tidak dapat difaktorkan atas bilangan bulat
(prima).


---

---

# Kesimpulan

* 
  Komputasi Numerik &amp; Simbolik Terpadu: Euler Math Toolbox (EMT) memungkinkan penyelesaian masalah
*   matematika secara numerik (seperti :=, plot2d, matriks, dan operasi vektor/elemen) sekaligus simbolik
*   melalui integrasi Maxima (dengan awalan &amp;, $, expand, factor, solve, dan fourier_elim).


* 
  Manipulasi Aljabar &amp; Fungsi: Berbagai operasi dasar aljabarâ€”mulai dari sifat eksponen, notasi ilmiah,
*   urutan operasi, penjabaran polinomial, hingga pemfaktoran bertahapâ€”dapat diverifikasi dan divisualisasikan
*   grafiknya secara cepat menggunakan plot2d.


* 
  Persamaan, Pertidaksamaan &amp; Bilangan Kompleks: EMT mendukung pencarian solusi eksak maupun numerik untuk
*   persamaan dan sistem persamaan, analisis himpunan penyelesaian pertidaksamaan, serta pengolahan bilangan
*   kompleks (bagian real/imajiner, sekawan, modulus, argumen, dan bentuk rektangular).


* 
  Matriks &amp; Aplikasi Nyata: Penggunaan operator matriks (., \, inv, det, eigenvalues) mempermudah komputasi
*   aljabar linear dan pemodelan praktis seperti pertumbuhan dan penarikan dana pada bunga majemuk secara
*   serentak untuk banyak periode.


