# TugasApkom13-14_SaqiyaNurAzizah_25030630103
Nama : Saqiya Nur Azizah


NIM : 25030630103


Kelas : Matematika F


Menggunakan EMT untuk Statistika


1.  Pendahuluan


Konvensi penting pada EMT untuk statistika:


* 
  Fungsi distribusi kumulatif (CDF) berakhiran "dis": normaldis, bindis, chidis, dan sebagainya.
*   Kebalikannya (kuantil) berawalan "inv": invnormaldis, invbindis, invchidis. Fungsi kepadatan/massa peluang
*   berawalan "q": qnormal, qchidis. Komplemen (ekor atas) berakhiran "cdis": chicdis.


* 
  Fungsi pembangkit bilangan acak: random, normal, intrandom, randpint, randexponential, randt,
*   randmultinomial.


* 
  Semua uji hipotesis di EMT (chitest, ttest, varanalysis, ranktest, dll.) mengembalikan nilai-p, yaitu
*   peluang kesalahan bila hipotesis nol ditolak. Hipotesis nol ditolak bila nilai-p kurang dari tingkat
*   signifikansi (umumnya 0,05).


* 
  Fungsi statistik dasar: mean (rata-rata), median, dev (simpangan baku sampel, pembagi n âˆ’ 1), meandev
*   (rata-rata dan simpangan untuk data berfrekuensi).


2.  Statistika Deskriptif


2.1 Landasan teori


Statistika deskriptif meringkas data dengan ukuran pemusatan (rata-rata, median, modus), ukuran penyebaran
(rentang, varians, simpangan baku, kuartil), dan grafik. Untuk data xâ‚, â€¦, xâ‚™:


$$x\bar{} = (1/n)\Sigma xáµ¢,sÂ² = \left( 1/(n - 1) \right)\Sigma\left( xáµ¢ - x\bar{} \right)Â²,s = \sqrt{}sÂ²$$


Median adalah nilai tengah data terurut. Kuartil Qâ‚ dan Qâ‚ƒ membagi data menjadi empat bagian yang sama banyak;
diagram kotak-garis (box-and-whiskers plot) menampilkan median, Qâ‚, Qâ‚ƒ, nilai minimum dan maksimum, serta
pencilan (outlier) sebagai titik tersendiri. Pada distribusi normal N(Î¼, ÏƒÂ²) kepadatan peluangnya adalah


$$f(x) = 1/\left( \sigma\sqrt{}(2\pi) \right) \cdot exp\left( - (x - \mu)Â²/(2\sigma Â²) \right)$$


dan peluang P(Xâ‰¤x)= normaldisÂ Â (x,Î¼,Ïƒ).


2.2 Rata-rata, median, simpangan baku, dan diagram kotak


Misalkan hasil pengukuran berikut. Kita ingin menghitung nilai tengah (median), rata-rata, dan simpangan baku
terukur.


\>M=[1000,1004,998,997,1002,1001,998,1004,998,997]; ...  
\>   median(M), mean(M), dev(M),


999


999.9


2.72641400622


Penjelasan hasil: Data terurut: 997, 997, 998, 998, 998, 1000, 1001, 1002, 1004, 1004 (10 data). Median =
rata-rata dua data tengah (998 dan 1000) = 999. Rata-rata = 9999/10 = 999,9. Simpangan baku sampel $s =
\sqrt{}\left( \Sigma\left( xáµ¢ - x\bar{} \right)Â²/9 \right) = \sqrt{}7,4333 \approx 2,7264$(varians 7,4333;
pembagi n âˆ’ 1 = 9, bukan 10).


Diagram kotak-garis data tersebut:


\>aspect(1.75); boxplot(M):


Penjelasan hasil: Kotak membentang dari kuartil pertama (sekitar 998) sampai kuartil ketiga (sekitar 1002),
garis di dalam kotak adalah median (999), dan "kumis" menuju nilai minimum (997) dan maksimum (1004). Pada
data ini tidak ada pencilan, sehingga tidak ada titik tersendiri di luar kumis.2.3 Peluang pada distribusi
normal


3.  Peluang pada distribusi normal


Kita hitung peluang bahwa nilai lebih besar dari 1005, dengan mengandaikan nilai-nilai terukur berasal dari
distribusi normal. Semua fungsi distribusi di Euler berakhiran ...dis dan menghitung fungsi distribusi
kumulatif (CDF):


$$normaldis(x,m,d) = \int_{- \infty}^{x}1/\left( d\sqrt{}(2\pi) \right) \cdot exp\left( - Â½\left( (t - m)/d
\right)Â² \right)dt$$


Hasil dicetak dalam persen dengan dua angka desimal memakai fungsi print:


\>print((1-normaldis(1005,mean(M),dev(M)))\*100,2,unit=" %")


3.07 %


Penjelasan hasil: Dengan xÌ„ = 999,9 dan s = 2,7264, nilai z = (1005 âˆ’ 999,9)/2,7264 â‰ˆ 1,871. Peluang ekor atas
P(X &gt; 1005) = 1 âˆ’ Î¦(1,871) â‰ˆ 0,0307 = 3,07%. Hasil ini sama dengan perhitungan terpisah (3,0701%). Artinya,
bila pengukuran mengikuti distribusi normal dengan parameter sampel tadi, hanya sekitar 3 dari 100 pengukuran
yang melebihi 1005.


Untuk contoh berikut, kita andaikan banyaknya pria pada rentang ukuran tinggi badan tertentu. Batas kelas
dibuat dengan operator rentang a:langkah:b.


\>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];

\>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\\/"):


Penjelasan hasil: r berisi sembilan batas kelas 155,5; 159,5; â€¦; 187,5 (lebar kelas 4) dan v berisi frekuensi
delapan kelas, dengan total 648 pria. Grafik batang membentuk lonceng: kelas terbanyak adalah 167,5â€“171,5
dengan 169 orang.


Data mentah dapat disusun dalam tabel. Tabel adalah salah satu cara menyimpan data statistika. Tabel kita
berisi tiga kolom: batas bawah (BB), batas atas (BA), dan frekuensi. Tabel dicetak dengan judul kolom memakai
vektor string; tanda "|" memisahkan/menyambung kolom dan writetable menulis tabel, dengan opsi labc untuk
judul kolom.


\>T:=r[1:8]' | r[2:9]' | v'; writetable(T,labc=["BB","BA","Frek"])


BB BA Frek


155.5 159.5 22


159.5 163.5 71


163.5 167.5 136


167.5 171.5 169


171.5 175.5 139


175.5 179.5 71


179.5 183.5 32


183.5 187.5 8


Penjelasan hasil: r[1:8]' mengambil delapan batas bawah (sebagai kolom karena tanda petik), r[2:9]' delapan
batas atas, dan v' frekuensi. Hasilnya matriks 8 Ã— 3 yang dicetak berjudul kolom BB, BA, Frek.


Untuk menghitung rata-rata dan statistik lain dari tinggi badan, kita perlu titik tengah tiap kelas, yang
dapat dihitung dari dua kolom pertama tabel:


\>(T[,1]+T[,2])/2 // titik tengah setiap interval


157.5


161.5


165.5


169.5


173.5


177.5


181.5


185.5


Namun lebih mudah dengan melipat (fold) rentang menggunakan vektor [1/2, 1/2]:


\>M=fold(r,[0.5,0.5])


[157.5, 161.5, 165.5, 169.5, 173.5, 177.5, 181.5, 185.5]


Penjelasan hasil: fold(r,[0.5,0.5]) menghitung 0,5Â·ráµ¢ + 0,5Â·ráµ¢â‚Šâ‚ untuk setiap pasangan batas yang berurutan,
yaitu titik tengah kelas. Hasilnya sama dengan kolom di atas.


Sekarang rata-rata dan simpangan baku sampel berfrekuensi:


\>{m,d}=meandev(M,v); m, d,


169.901234568


5.98912964449


Penjelasan hasil: Rata-rata terboboti m = Î£ váµ¢Máµ¢ / Î£ váµ¢ = 169,90 cm, dan simpangan baku d = 5,989 cm (pembagi
n âˆ’ 1 = 647; dengan pembagi n akan diperoleh 5,9845). Jadi tinggi rata-rata pria pada data ini sekitar 169,9
cm dengan simpangan sekitar 6 cm.


Selanjutnya kita tambahkan kurva distribusi normal dengan rata-rata m dan simpangan baku d pada plot batang di
atas. Rumus kepadatan normal ada pada Subbab 2.1. Karena nilainya antara 0 dan 1, supaya dapat digambar pada
plot batang nilainya harus dikalikan 4 kali banyaknya data (4 adalah lebar kelas).


\>plot2d("qnormal(x,m,d)\*sum(v)\*4", ...  
\>    xmin=min(r),xmax=max(r),thickness=3,add=1):


Penjelasan hasil: Kurva normal (tebal) mengikuti batang histogram dengan sangat baik: data tinggi badan ini
hampir berdistribusi normal. Pengali sum(v)*4 membuat luas di bawah kurva sama dengan luas semua batang (648 Ã—
4).


3.  Tabel Data


3.1 Membaca tabel dari file


Pada folder notebook terdapat file tabel hasil survei. Data berasal dari buku daring berbahasa Jerman
"EinfÃ¼hrung in die Statistik mit R" karya A. Handl. Berikut empat baris pertama file:


\>printfile("table.dat",4);


Person Sex Age Titanic Evaluation Tip Problem


1 m 30 n . 1.80 n


2 f 23 y g 1.80 n


3 f 26 y g 1.80 y


Penjelasan hasil: printfile menampilkan isi file teks (di sini 4 baris: judul dan tiga baris data). Tabel
punya tujuh kolom berisi angka atau token (string): Person (nomor), Sex (m/f), Age (umur), Titanic (pernah
menonton film Titanic: y/n), Evaluation (penilaian: g = good, vg = very good, m = medium, b = bad, vb = very
bad), Tip (uang tip), dan Problem (y/n).


Himpunan token didefinisikan lebih dahulu; strtokens() mengambil vektor token dari sebuah string.


\>mf:=["m","f"]; yn:=["y","n"]; ev:=strtokens("g vg m b vb");

\>{MT,hd}=readtable("table.dat",tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);

\>load over statistics;


Penjelasan hasil: Argumen tok2, tok4, dst. adalah terjemahan token untuk kolom ke-2, ke-4, dst. Argumen itu
tidak ada di daftar parameter readtable(), sehingga harus diberikan dengan ":=". MT adalah matriks angka dan
hd adalah judul kolom. "load over statistics" memuat paket statistik tambahan.


\>writetable(MT[1:10],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);


Person Sex Age Titanic Evaluation Tip Problem


1 m 30 n . 1.8 n


2 f 23 y g 1.8 n


3 f 26 y g 1.8 y


4 m 33 n . 2.8 n


5 m 37 n . 1.8 n


6 m 28 y g 2.8 y


7 f 31 y vg 2.8 n


8 m 23 n . 0.8 n


9 f 24 y vg 1.8 y


10 m 26 n . 1.8 n


Penjelasan hasil: Tanda titik "." menandai nilai yang tidak tersedia (Not Available). Untuk mencetak, kumpulan
token yang sama harus diberikan. Di sini hanya 10 baris pertama yang dicetak (MT[1:10]); wc=5 mengatur lebar
kolom.


Bila kita tidak ingin menentukan token terlebih dahulu, cukup tentukan kolom mana yang berisi token (bukan
angka):


\>ctok=[2,4,5,7]; {MT,hd,tok}=readtable("table.dat",ctok=ctok);

\>tok


m


n


f


y


g


vg


Penjelasan hasil: readtable sekarang mengembalikan himpunan token tok = {m, n, f, y, g, vg} menurut urutan
kemunculan di file. Karena itu "m" bernomor 1, "n" bernomor 2, "f" bernomor 3, dan seterusnya.


\>MT[1]


[1, 1, 30, 2, NAN, 1.8, 2]


Penjelasan hasil: Baris pertama tabel setelah token diterjemahkan ke angka: Person 1; Sex m = 1; Age 30;
Titanic n = 2; Evaluation "." menjadi NAN (bukan angka); Tip 1,8; Problem n = 2. String khusus NA="."
diterjemahkan sebagai NAN; hal ini dapat diubah dengan parameter NA dan NAval.


\>writetable(MT,wc=5)


1 1 30 2 . 1.8 2


2 3 23 4 5 1.8 2


3 3 26 4 5 1.8 4


4 1 33 2 . 2.8 2


5 1 37 2 . 1.8 2


... (25 baris seluruhnya)


25 1 27 2 . 2.8 4


Penjelasan hasil: Isi tabel tanpa terjemahan token: semua token tampil sebagai nomor


Agar praktis, keluaran readtable() dapat dimasukkan ke dalam sebuah list (collection). Dengan ctok dan tok
yang sama kita dapat mencetak tabel; atau cukup memberikan list Table:


\>Table={{readtable("table.dat",ctok=ctok)}};

\>writetable(Table,ctok=ctok,wc=5);


Person Sex Age Titanic Evaluation Tip Problem


1 m 30 n . 1.8 n


2 f 23 y g 1.8 n


... (25 baris)


Penjelasan hasil: Isi tercetak sama dengan hasil sebelumnya, sekarang dengan token asli. Notasi {{ ... }}
membuat collection (list tak dapat diubah) yang berisi matriks data, judul kolom, dan token.


3.2 Mengambil kolom dan baris


Fungsi tablecol() mengambil kolom-kolom tabel dengan membuang semua baris yang memuat NAN ("." pada file), dan
juga mengembalikan indeks baris yang dipakai:


\>{c,i}=tablecol(MT,[5,6]);

\>j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok)


Person Evaluation Tip


2 g 1.8


3 g 1.8


6 g 2.8


7 vg 2.8


... (16 baris)


24 m 1.8


Penjelasan hasil: Dari 25 responden, hanya 16 yang memiliki nilai Evaluation dan Tip sekaligus (baris dengan
NAN di salah satu kolom dibuang), misalnya responden nomor 1, 4, 5, 8, 10 dst. tidak tampil. Dengan indeks i,
kita membuat tabel baru yang berisi kolom Person, Evaluation, dan Tip saja.


\>MT=Table[1];

\>mean(tablecol(MT,6))


2.175


Penjelasan hasil: Rata-rata Tip dari semua baris yang memuat nilai Tip adalah 2,175. (Responden nomor 18 tidak
punya nilai Tip dan tidak dihitung.)


\>{xu,count}=getstatistics(tablecol(MT,2)); xu, count,

\>writetable(count',labr=tok[xu])


[1, 3]


[12, 13]


m 12


f 13


Penjelasan hasil: getstatistics() mengembalikan unsur-unsur berbeda pada vektor dan banyaknya. Di kolom Sex
terdapat dua unsur: nomor token 1 ("m") sebanyak 12 dan nomor token 3 ("f") sebanyak 13. Jadi 12 pria dan 13
wanita.


\>v:=indexof(tok,["g","vg"])

\>MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5);

\>writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7);


[5, 6]


Person Sex Age Titanic Evaluation Tip Problem


2 f 23 y g 1.8 n


3 f 26 y g 1.8 y


... (15 baris; dahulu semua g, lalu semua vg)


11 f 23 y vg 1.8 y


Penjelasan hasil: indexof(tok$,\lbrack"g","vg"\rbrack)$mencari nomor token g dan vg, yaitu [5, 6].
selectrows(MT,5,v) memilih baris yang kolom ke-5-nya bernilai 5 atau 6, dan sortedrows mengurutkan baris
menurut kolom tersebut. Hasil: 15 responden dengan penilaian good atau very good, 9 di antaranya "g" dan 6
"vg".


3.3 Tabel kontigensi dua faktor


Untuk menghubungkan dua kolom tabel, kita ambil kolom 2 (Sex) dan 4 (Titanic), lalu urutkan:


\>i=sortedrows(MT,[2,4]); ...  
\>    writetable(tablecol(MT[i],[2,4])',ctok=[1,2],tok=tok)


m n (7 baris m-n)


m y (5 baris m-y)


f n (1 baris f-n)


f y (12 baris f-y)


Penjelasan hasil: Keluaran notebook memuat 25 baris pasangan (Sex, Titanic) yang terurut: 7 pria tidak
menonton Titanic, 5 pria menonton, 1 wanita tidak menonton, dan 12 wanita menonton. (Disingkat di sini.)


\>MT24=tablecol(MT,[2,4]); ...  
\>   {xu1,xu2,count}=getstatistics(MT24[1],MT24[2]); ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2])


n y


m 7 5


f 1 12


Penjelasan hasil: Dengan dua vektor, getstatistics() menghitung tabel kontingensi (tabulasi silang): baris
adalah jenis kelamin dan kolom adalah jawaban n/y. Mayoritas wanita (12 dari 13) menonton Titanic, sedangkan
pada pria kurang dari separuh (5 dari 12). Sepintas tampak ada hubungan antara jenis kelamin dan menonton
film, yang dapat diuji dengan uji chi-kuadrat (lihat Bab 9).


Tabel dapat ditulis ke file, dibaca kembali, lalu file dihapus:


\>filename="test.dat"; ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2],file=filename);

\>{MT2,hd,tok2,hdr}=readtable(filename,\>clabs,\>rlabs); ...  
\>   writetable(MT2,labr=hdr,labc=hd)

\>fileremove(filename);


n y


m 7 5


f 1 12


Penjelasan hasil: Opsi &gt;clabs dan &gt;rlabs membuat readtable menganggap baris pertama sebagai judul kolom dan
kolom pertama sebagai judul baris. Tabel yang dibaca kembali identik dengan aslinya, dan fileremove menghapus
file perantara.


4.  Distribusi


4.1 Landasan teori


Peubah acak adalah fungsi yang memetakan hasil percobaan acak ke bilangan real. Peubah acak diskret punya
fungsi massa peluang p(x)â€„=â€„P(X=x); peubah acak kontinu punya fungsi kepadatan f(x) dengan
P(aâ‰¤Xâ‰¤b)â€„=â€„âˆ«â‚áµ‡f(x)dx. Fungsi distribusi kumulatif F(x)â€„=â€„P(Xâ‰¤x).


---

Distribusi           Parameter, rumus, fungsi EMT


---

Normal N(Î¼, ÏƒÂ²)      f(x) = exp(âˆ’(xâˆ’Î¼)Â²/2ÏƒÂ²)/(Ïƒâˆš2Ï€); normaldis, qnormal, invnormaldis, normal(n,m)


Binomial B(n, p)     P(X=k) = C(n,k) páµ (1âˆ’p)^{nâˆ’k}; bindis, invbindis, bin(n,k)


Hipergeometrik       sampel tanpa pengembalian; hypergeomsum


Chi-kuadrat Ï‡Â²(k)    jumlah kuadrat k normal baku; chidis, qchidis, invchidis, chicdis


Eksponensial(Î»)      f(x) = Î»e^{âˆ’Î»x}, x &gt; 0, mean 1/Î»; randexponential


t-Student            randt, ttest


Multinomial          k kategori; randmultinomial


---

# 4.2 Membuat dan menggambar distribusi data acak

Dengan plot2d terdapat cara yang sangat mudah untuk menggambar distribusi data hasil percobaan. normal(1,1000)
membangkitkan 1000 sampel acak berdistribusi normal baku; opsi distribution=20 menggambar histogram dengan 20
kelas.


\>p=normal(1,1000); //1000 sampel acak berdistribusi normal

\>plot2d(p,distribution=20,style="\\/"); // plot sampel acak p

\>plot2d("qnormal(x,0,1)",add=1): // tambahkan plot distribusi normal baku


Penjelasan hasil: Histogram (sampel) dan kurva normal baku (distribusi sesungguhnya) berbeda sedikit karena
variasi acak. Ulangi ketiga perintah (ENTER) untuk melihat hasil pengambilan sampel lain; makin besar sampel,
makin mirip batang dengan kurva.


Berikut perbandingan 10 simulasi masing-masing 1000 nilai berdistribusi normal menggunakan boxplot. Plot ini
memperlihatkan median, kuartil 25% dan 75%, nilai minimum dan maksimum, dan pencilan.


\>p=normal(10,1000); boxplot(p):


Penjelasan hasil: Sepuluh kotak hampir identik: median mendekati 0, kotak kira-kira dari âˆ’0,67 sampai 0,67
(kuartil distribusi normal baku), dan beberapa titik pencilan muncul di ujung (nilai di luar sekitar Â±2,7).


Untuk membangkitkan bilangan bulat acak, Euler memiliki intrandom. Mari mensimulasikan lemparan dadu dan
menggambar distribusinya. getmultiplicities(v,x) menghitung berapa kali unsur-unsur v muncul di x, lalu
hasilnya digambar dengan columnsplot().


\>k=intrandom(1,6000,6); ...  
\>   columnsplot(getmultiplicities(1:6,k)); ...  
\>   ygrid(1000,color=red):


Penjelasan hasil: Pada 6000 lemparan, setiap sisi diharapkan muncul 1000 kali (garis merah). Batang-batang di
sekitar 1000 dengan simpangan alami Â± sekitar 29 (âˆš(6000Â·(1/6)(5/6)) â‰ˆ 28,9).


intrandom(n,m,k) menghasilkan bilangan bulat 1..k yang berdistribusi seragam. Untuk distribusi bilangan bulat
lain digunakan randpint(). Pada contoh berikut peluang 1, 2, 3 berturut-turut 0,4; 0,1; dan 0,5:


\>randpint(1,1000,[0.4,0.1,0.5]); getmultiplicities(1:3,%)


[402, 90, 508]


Penjelasan hasil: Dari 1000 bilangan, 402 bernilai 1, 90 bernilai 2, dan 508 bernilai 3, dekat dengan harapan
400, 100, dan 500. Hasil Anda akan sedikit berbeda.


Euler dapat membangkitkan bilangan acak dari banyak distribusi lain (lihat Referensi). Sebagai contoh
distribusi eksponensial. Peubah acak kontinu X berdistribusi eksponensial bila fungsi kepadatannya


f_(X)(x)â€„=â€„Î»e^(âˆ’Î»x),â€†xâ€„&gt;â€„0,â€†Î»â€„&gt;â€„0,â€†denganÎ»â€„=â€„1/Î¼(Î¼rataâˆ’rata),â€†XÂ Eksponensial(Î»)


\>plot2d(randexponential(1,1000,2),\>distribution):


Penjelasan hasil: Histogramnya turun cepat dari kiri ke kanan, ciri khas distribusi eksponensial; sebagian
besar nilai kecil dan ekor kanan panjang. Parameter 2 adalah rata-rata Î¼â€„=â€„2(Î»=0,5).


4.3 Fungsi distribusi dan kuantil


Untuk banyak distribusi, Euler dapat menghitung fungsi distribusinya dan inversnya. Contoh: fungsi distribusi
normal baku.


\>plot2d("normaldis",-4,4):


Penjelasan hasil: Kurva berbentuk S yang naik dari 0 ke 1 dan bernilai 0,5 di x = 0 (simetri normal baku).


Berikut salah satu cara menggambar suatu kuantil (peluang) sebagai daerah di bawah kurva kepadatan:


\>plot2d("qnormal(x,1,1.5)",-4,6); ...  
\>   plot2d("qnormal(x,1,1.5)",a=2,b=5,\>add,\>filled):


Penjelasan hasil: Daerah hijau di bawah kurva N(1; 1,5Â²) antara x = 2 dan x = 5 menggambarkan peluang P(2 â‰¤ X
â‰¤ 5).


Peluang daerah hijau (yaitu selisih dua nilai CDF):


\>normaldis(5,1,1.5)-normaldis(2,1,1.5)


0.248662156979


Penjelasan hasil: P(2 â‰¤ X â‰¤ 5) = Î¦((5âˆ’1)/1,5) âˆ’ Î¦((2âˆ’1)/1,5) = Î¦(2,667) âˆ’ Î¦(0,667) = 0,9962 âˆ’ 0,7475 = 0,2487;
jadi sekitar 24,9%.


Nilai ini juga dapat dihitung secara numerik dengan integral


$$\int â‚‚âµ1/\left( 1,5\sqrt{}(2\pi) \right) \cdot exp\left( - Â½\left( (x - 1)/1,5 \right)Â² \right)dx$$


\>gauss("qnormal(x,1,1.5)",2,5)


0.248662156979


Penjelasan hasil: Integral numerik dengan kuadratur Gauss memberi hasil yang sama persis dengan selisih CDF,
sebagai pemeriksaan.


Bandingkan distribusi binomial dengan distribusi normal yang rata-rata dan simpangannya sama. Fungsi
invbindis() menyelesaikan interpolasi linear di antara bilangan bulat.


\>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5\*sqrt(1000))


525.516721219


526.007419394


Penjelasan hasil: Untuk B(1000; 0,5): rata-rata 500 dan simpangan baku 0,5âˆš1000 = 15,81. Kuantil 95% binomial
= 525,52 dan kuantil 95% normal hampiran = 526,01. Kedua hampir sama: distribusi binomial dengan n besar
dihampiri dengan baik oleh distribusi normal (teorema limit pusat).


Fungsi qchidis() adalah kepadatan distribusi chi-kuadrat. Seperti biasa, Euler memetakan vektor ke fungsi ini,
sehingga kita dengan mudah mendapat gambar semua distribusi chi-kuadrat berderajat bebas 5 sampai 50
(kelipatan 5):


\>plot2d("qchidis(x,(5:5:50)')",0,50):


Penjelasan hasil: Sepuluh kurva: derajat bebas kecil puncaknya tinggi dan dekat 0, sedangkan derajat bebas
besar puncaknya rendah, makin ke kanan, dan makin simetris (mendekati normal). Puncak (modus) chi-kuadrat ada
di derajat bebas âˆ’ 2.


Euler memiliki fungsi akurat untuk mengevaluasi distribusi. Mari periksa chidis() dengan integral. Penamaan
berusaha konsisten: distribusi chi-kuadrat = chidis(), inversnya = invchidis(), kepadatannya = qchidis(), dan
komplemennya (ekor atas) = chicdis().


\>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)


0.527633447259


0.527633447259


Penjelasan hasil: P(Ï‡Â²â‚‚â‰¤1,5)â€„=â€„1â€…âˆ’â€…e^(âˆ’0,â€†75)â€„=â€„0,â€†5276. Perhitungan lewat CDF dan lewat integral numerik
kepadatan menghasilkan nilai yang sama, sehingga fungsi-fungsi EMT konsisten.


4.4 Distribusi diskret


Untuk mendefinisikan distribusi diskret sendiri, pertama kita tetapkan fungsi distribusinya.


\>wd = 0|((1:6)+[-0.01,0.01,0,0,0,0])/6


[0, 0.165, 0.335, 0.5, 0.666667, 0.833333, 1]


Penjelasan hasil: Artinya, dengan peluang wd[i+1] âˆ’ wd[i] kita menghasilkan nilai acak i. Di sini peluang sisi
1 adalah 0,165 (bukan 1/6 = 0,1667) dan sisi 2 adalah 0,17 (bukan 0,1667): dadu "hampir" seragam.


Kita buat pembangkit bilangan acak untuk distribusi ini. Fungsi find(v,x) mencari nilai x pada vektor v dan
juga bekerja untuk vektor x.


\>function wrongdice (n,m) := find(wd,random(n,m))

\>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):


Penjelasan hasil: Kesalahan ini sangat halus sehingga baru terlihat pada banyak iterasi (di sini satu juta).
Batang sisi 1 dan 3 sedikit lebih rendah (â‰ˆ 165 000) dan sisi 2 sedikit lebih tinggi (â‰ˆ 170 000) daripada sisi
lain (â‰ˆ 166 667).


Berikut fungsi sederhana untuk menguji keseragaman nilai-nilai 1â€¦K pada v. Hasil diterima bila untuk semua
frekuensi relatif fáµ¢ berlaku


$$|fáµ¢ - 1/K| &lt; \delta/\sqrt{}n$$


\>function checkrandom (v, delta=1) ...  
\>  
$ K=max(v); n=cols(v);


$ fr=getfrequencies(v,1:K);


$ return max(fr/n-1/K)&lt;delta/sqrt(n);


$ endfunction


\>checkrandom(wrongdice(1,1000000))

\>checkrandom(intrandom(1,1000000,6))


0


1


Penjelasan hasil: Fungsi mengembalikan 1 (benar) bila distribusi dapat diterima sebagai seragam dan 0 bila
ditolak. Dadu "salah" ditolak (0), sedangkan pembangkit acak bawaan EMT diterima (1). Pada sisi 2, selisih f âˆ’
1/6 â‰ˆ 0,0033 melebihi batas 1/âˆš10â¶ = 0,001, sehingga ditolak.


4.5 Distribusi Binomial dan hipergeometrik


Distribusi binomial menghitung banyaknya sukses dalam n percobaan bebas dengan peluang sukses p. bindis(i,n,p)
mengembalikan peluang i atau kurang sukses dari n percobaan:


\>bindis(410,1000,0.4)


0.751401349654


Penjelasan hasil: P(X â‰¤ 410) untuk X ~ B(1000; 0,4) = 0,7514. Nilai ini sama dengan perhitungan lain
(0,75140135).


Fungsi Beta invers digunakan untuk menghitung selang kepercayaan Clopper-Pearson bagi parameter p. Tingkat
bawaan adalah alpha. Artinya, bila p di luar selang ini, hasil pengamatan 410 dari 1000 jarang terjadi.


\>clopperpearson(410,1000)


[0.37932, 0.441212]


Penjelasan hasil: Selang kepercayaan 95% bagi peluang p dengan proporsi sampel 410/1000 = 0,41 adalah [0,3793;
0,4412]. Karena p = 0,4 ada di dalam selang, pengamatan 410 dari 1000 wajar bila p = 0,4.


Perintah berikut adalah cara langsung untuk memperoleh hasil di atas. Untuk n besar, penjumlahan langsung
kurang akurat dan lambat.


\>p=0.4; i=0:410; n=1000; sum(bin(n,i)\*p^i\*(1-p)^(n-i))

\>invbindis(0.75,1000,0.4)


0.751401349655


409.932733047


Penjelasan hasil: Penjumlahan langsung 411 suku binomial menghasilkan 0,751401349655 (berbeda pada angka
desimal ke-12 akibat galat pembulatan). invbindis(0,75; 1000; 0,4) adalah kebalikannya: nilai i dengan P(X â‰¤
i) = 0,75, yaitu 409,93 (hampir 410).


Pada permainan Bridge, andaikan 5 kartu penting (dari 52) tersebar pada dua tangan (masing-masing 26 kartu).
Hitung peluang sebaran yang lebih buruk daripada 3:2, misalnya 0:5, 1:4, 4:1, atau 5:0:


\>2\*hypergeomsum(1,5,13,26)


0.321739130435


Penjelasan hasil: Peluang bahwa 5 kartu tersebut terbagi 0:5, 1:4, 4:1, atau 5:0 adalah 0,3217 (sekitar 32%).
Jadi sebaran 3:2 atau 2:3 terjadi sekitar 68% waktu. Hasil ini sesuai dengan perhitungan distribusi
hipergeometrik terpisah (0,3217391).


Terdapat juga simulasi distribusi multinomial:


\>randmultinomial(10,1000,[0.4,0.1,0.5])


366 117 517


400 109 491


395 98 507


... (10 baris)


423 98 479


Penjelasan hasil: Setiap baris adalah satu percobaan 1000 kali dengan tiga kategori berpeluang 0,4; 0,1; dan
0,5; jumlah tiap baris 1000. Nilai tiap kolom berkisar di sekitar 400, 100, dan 500; kolom pertama pada baris
pertama (366) tergolong agak jauh dari harapan 400, kira-kira 2 simpangan baku (âˆš(1000Â·0,4Â·0,6) = 15,5).


5.  Menggambar Data (Plot Statistik)


5.1 Data hasil pemilu dan tabel persentase


Untuk mencoba plot data, kita pakai hasil pemilihan umum Jerman sejak 1990 yang diukur dalam kursi parlemen.
Kolom matriks BW: tahun, total kursi, kursi CDU/CSU, SPD, FDP, Gr (Hijau), dan Li (Kiri).


\>BW := [ ...  
\>   1990,662,319,239,79,8,17; ...  
\>   1994,672,294,252,47,49,30; ...  
\>   1998,669,245,298,43,47,36; ...  
\>   2002,603,248,251,47,55,2; ...  
\>   2005,614,226,222,61,51,54; ...  
\>   2009,622,239,146,93,68,76; ...  
\>   2013,631,311,193,0,63,64];

\>P:=["CDU/CSU","SPD","FDP","Gr","Li"];


Penjelasan hasil: BW berukuran 7 Ã— 7 (tujuh pemilu). P adalah vektor nama partai untuk label.


Kita cetak persentase secara rapi. Pertama kita ambil kolom yang diperlukan: kolom 3 sampai 7 adalah kursi
tiap partai dan kolom 1 adalah tahun. Lalu bagi dengan jumlah baris. Judul kolom dipakai nama partai dan judul
baris tahun; lebar kolom bawaan wc=10 dipersempit.


\>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]';

\>writetable(BT\*100,wc=6,dc=0,\>fixed,labc=P,labr=YT)


CDU/CSU SPD FDP Gr Li


1990 48 36 12 1 3


1994 44 38 7 7 4


1998 37 45 6 7 5


2002 41 42 8 9 0


2005 37 36 10 8 9


2009 38 23 15 11 12


2013 49 31 0 10 10


Penjelasan hasil: sum(BT) menjumlahkan setiap baris, sehingga BT/sum(BT) menjadi proporsi kursi lima partai
terhadap jumlah kursi kelimanya (bukan total parlemen). Tiap baris berjumlah 100% (pembulatan dc=0 membuat
jumlah dapat bergeser Â±1). Misalnya tahun 1990: CDU/CSU 319/(319+239+79+8+17) = 48,2%.


Perkalian matriks berikut mengambil jumlah persentase dua partai besar (kolom 1 dan 2). Hasilnya menunjukkan
bahwa partai kecil mendapat pijakan di parlemen sampai 2009:


\>BT1:=(BT.[1;1;0;0;0])'\*100


[84.29, 81.25, 81.1659, 82.7529, 72.9642, 61.8971, 79.8732]


Penjelasan hasil: Jumlah kursi CDU/CSU dan SPD berkurang dari 84,29% (1990) menjadi 61,90% (2009), kemudian
naik lagi menjadi 79,87% pada 2013, ketika FDP tidak lagi mendapat kursi (0 kursi).


5.2 Plot garis, batang dan lainnya


Terdapat plot statistik sederhana yang menampilkan garis dan titik sekaligus (alternatifnya memanggil plot2d
dua kali dengan &gt;add).


\>statplot(YT,BT1,"b"):


Penjelasan hasil: Kurva menurun dari 84% (1990) ke 62% (2009) lalu naik kembali ke 80% (2013). Setiap tahun
pemilu ditandai satu titik.


Kita tentukan warna tiap partai, lalu gambar hasil pemilu 2009 dan perubahannya terhadap 2005 dalam satu
gambar dengan figure.


\>CP:=[rgb(0.5,0.5,0.5),red,yellow,green,rgb(0.8,0,0)];

\>figure(2,1); ...  
\>   figure(1); columnsplot(BW[6,3:7],P,color=CP); ...  
\>   figure(2); columnsplot(BW[6,3:7]-BW[5,3:7],P,color=CP); ...  
\>   figure(0):


Penjelasan hasil: Gambar atas: jumlah kursi tiap partai pada 2009 (CDU/CSU 239, SPD 146, FDP 93, Gr 68, Li
76). Gambar bawah: perubahan dari 2005 ke 2009: CDU/CSU +13, SPD âˆ’76 (turun paling besar), FDP +32, Gr +17, Li
+22.


Dataplot menggabungkan baris-baris data statistik dalam satu plot:


\>J:=BW[,1]'; DP:=BW[,3:7]'; ...  
\>   dataplot(YT,BT',color=CP); ...  
\>   labelbox(P,colors=CP,styles="[]",\>points,w=0.2,x=0.3,y=0.4):


Penjelasan hasil: Lima garis berwarna memperlihatkan perkembangan persentase tiap partai dari tahun ke tahun,
dengan kotak keterangan (labelbox) berisi nama dan warna partai.


Plot kolom tiga dimensi menampilkan baris data statistik sebagai kolom. Kita memberi label baris dan kolom;
angle adalah sudut pandang.


\>columnsplot3d(BT,scols=P,srows=YT, ...  
\>    angle=30Â°,ccols=CP):


Penjelasan hasil: Setiap kotak adalah satu persentase partai pada satu tahun; tinggi kotak sebanding dengan
persentase.


Representasi lain adalah plot mosaik. Kolom pada plot mewakili kolom matriks. Karena label CDU/CSU panjang,
jendela dikecilkan.


\>shrinkwindow(\>smaller); ...  
\>   mosaicplot(BT',srows=YT,scols=P,color=CP,style="#"); ...  
\>   shrinkwindow():


Penjelasan hasil: Lebar kolom sama (satu kolom per tahun), tinggi tiap blok warna sebanding dengan persentase
partai pada tahun tersebut.


Kita juga dapat membuat diagram lingkaran. Karena hitam dan kuning membentuk koalisi, urutan unsur diubah.


\>i=[1,3,5,4,2]; piechart(BW[6,3:7][i],color=CP[i],lab=P[i]):


Penjelasan hasil: Diagram lingkaran kursi 2009: CDU/CSU (abu-abu) 239 kursi â‰ˆ 38,4% dari 622 kursi (lima
partai ini menguasai semua 622 kursi). Urutan baru [1,3,5,4,2] menempatkan partai-partai yang berkoalisi
(CDU/CSU dan FDP) berdampingan.


Plot bintang (starplot):


\>starplot(normal(1,10)+4,lab=1:10,\>rays):


Penjelasan hasil: Sepuluh nilai acak (normal dengan rata-rata 4) digambar sebagai sinar dari pusat; panjang
sinar sebanding dengan nilai.


Beberapa plot di plot2d baik untuk statistika. Berikut plot impuls dari data acak berdistribusi seragam di
[0,1]:


\>plot2d(makeimpulse(1:10,random(1,10)),\>bar):


Penjelasan hasil: Sepuluh batang tipis dengan tinggi acak antara 0 dan 1.


Untuk data berdistribusi eksponensial, kita perlu plot logaritmik:


\>logimpulseplot(1:10,-log(random(1,10))\*10):


Penjelasan hasil: -log(random) berdistribusi eksponensial; sumbu-y logaritmik sehingga nilai yang jauh berbeda
tetap dapat dibandingkan. Batang ke bawah menandakan nilai di bawah 1.


Fungsi columnsplot() lebih mudah digunakan karena hanya memerlukan vektor nilai, dan labelnya dapat diatur
sesuka hati. Berikut aplikasi lain: menghitung huruf pada sebuah kalimat dan menggambar statistiknya.


\>v=strtochar("the quick brown fox jumps over the lazy dog"); ...  
\>   w=ascii("a"):ascii("z"); x=getmultiplicities(w,v); ...  
\>   cw=[]; for k=w; cw=cw|char(k); end; ...  
\>   columnsplot(x,lab=cw,width=0.05):


Penjelasan hasil: Kalimat "the quick brown fox jumps over the lazy dog" adalah pangram (memuat semua huruf).
Karena itu setiap huruf muncul minimal sekali; huruf "o" paling banyak (4 kali), lalu "e" (3), "h", "r", "t",
dan "u" (2 kali); sisanya 1 kali.


Sumbu juga dapat diatur manual:


\>n=10; p=0.4; i=0:n; x=bin(n,i)\*p^i\*(1-p)^(n-i); ...  
\>   columnsplot(x,lab=i,width=0.05,<frame,<grid); ...  
\>   yaxis(0,0:0.1:1,style="-\>",\>left); xaxis(0,style="."); ...  
\>   label("p",0,0.25), label("i",11,0); ...  
\>   textbox(["Binomial distribution","with p=0.4"]):


Penjelasan hasil: Distribusi binomial B(10; 0,4): peluang tertinggi pada i = 4 (P â‰ˆ 0,2508), kemudian i = 3
dan 5 (â‰ˆ 0,2150 dan 0,2007). Opsi &lt;frame dan &lt;grid menonaktifkan bingkai dan grid, sedangkan yaxis/xaxis
menggambar sumbu sendiri.


Berikut cara menggambar frekuensi bilangan-bilangan pada sebuah vektor. Kita buat vektor bilangan bulat acak 1
sampai 10, lalu ambil bilangan-bilangan berbeda (unik):


\>v:=intrandom(1,10,10)

\>vu:=unique(v)

\>columnsplot(getmultiplicities(vu,v),lab=vu,style="/"):


[2, 3, 6, 4, 8, 8, 10, 10, 5, 10]


[2, 3, 4, 5, 6, 8, 10]
Penjelasan hasil: Dari 10 bilangan acak muncul 7 nilai berbeda: 2, 3, 4, 5, 6, 8, dan 10. Frekuensinya: 10
muncul 3 kali, 8 muncul 2 kali, yang lain 1 kali. (Acak: hasil Anda berbeda.)


5.3 Distribusi empiris, sebar, dan kuanti-kuantil


Fungsi empdist(x,vs) memerlukan larik terurut, sehingga x harus diurutkan lebih dulu. Kita gambar distribusi
empiris dan batang kepadatan dalam satu plot (kurva gigi gergaji, bukan batang).


\>x=normal(1,20); xs=sort(x);

\>figure(2,1); ...  
\>   figure(1); plot2d("empdist",-4,4;xs); ...  
\>   figure(2); plot2d(histo(x,v=-4:0.2:4,<bar)); ...  
\>   figure(0):


Penjelasan hasil: Gambar atas: fungsi distribusi empiris FÌ‚(x) = (banyak data â‰¤ x)/20, berbentuk tangga yang
naik 1/20 pada tiap data. Gambar bawah: histogram dengan lebar kelas 0,2 untuk 20 data, sehingga banyak kelas
hanya berisi 0 atau 1 data.


Plot sebar (scatter) mudah dibuat dengan plot titik biasa. Gambar berikut menunjukkan bahwa X dan X+Y jelas
berkorelasi positif.


\>x=normal(1,100); plot2d(x,x+rotright(x),\>points,style=".."):


Penjelasan hasil: rotright(x) menggeser x satu posisi sehingga berfungsi seperti Y yang bebas dari X. Titik-
titik (X, X+Y) membentuk awan miring ke kanan atas, yakni korelasi positif; korelasi teoretisnya 1/âˆš2 â‰ˆ 0,71.


Sering kali kita ingin membandingkan dua sampel dari distribusi berbeda. Hal ini dapat dilakukan dengan plot
kuantil-kuantil (QQ-plot). Sebagai uji kita coba distribusi t-Student dengan 5 derajat bebas dan normal.


\>x=randt(1,1000,5); y=randnormal(1,1000,mean(x),dev(x)); ...  
\>   plot2d("x",r=6,style="--",yl="normal",xl="student-t",\>vertical); ...  
\>   plot2d(sort(x),sort(y),\>points,color=red,style="x",\>add):


Penjelasan hasil: Titik-titik merah (kuantil sampel normal terhadap kuantil sampel t) berada dekat garis y = x
di tengah, tetapi pada kedua ujung menyimpang: nilai normal cenderung lebih kecil pada ujung ekstrem. Itu
karena distribusi t memiliki ekor yang lebih tebal daripada distribusi normal.


Bila kedua distribusi berbeda ukuran, kita dapat memperluas yang kecil atau memperkecil yang besar. Fungsi
berikut baik untuk keduanya: mengambil median dengan persentase antara 0 dan 1.


\>function medianexpand (x,n) := median(x,p=linspace(0,1,n-1));

\>x=random(1000); y=random(400); ...  
\>   plot2d("x",0,1,style="--"); ...  
\>   plot2d(sort(medianexpand(x,400)),sort(y),\>points,color=red,style="x",\>add):


Penjelasan hasil: Dua sampel seragam berbeda ukuran (1000 dan 400) dibandingkan setelah sampel besar diciutkan
menjadi 400 kuantil. Titik-titik jatuh hampir tepat pada garis diagonal, sehingga kedua sampel berasal dari
distribusi yang sama (seragam).


6.  Regresi dan Korelasi


6.1 Landasan teori


Regresi linear sederhana mencocokkan garis y = a + b x pada data (xáµ¢, yáµ¢) dengan metode kuadrat terkecil,
yaitu meminimumkan Î£(yáµ¢âˆ’aâˆ’bxáµ¢)Â². Penyelesaiannya:


$$b = \Sigma\left( xáµ¢ - x\bar{} \right)(yáµ¢ - È³)/\Sigma\left( xáµ¢ - x\bar{} \right)Â²,a = È³ - bx\bar{}$$


Koefisien korelasi Pearson $r = \Sigma\left( xáµ¢ - x\bar{} \right)(yáµ¢ - È³)/\sqrt{}\left( \Sigma\left( xáµ¢ -
x\bar{} \right)Â²\Sigma(yáµ¢ - È³)Â² \right)$ bernilai antara âˆ’1 dan 1. Korelasi peringkat (Spearman) adalah r yang
dihitung dari peringkat data dan mengukur keserupaan urutan.


6.2 Regresi linear dengan polyfit


Regresi linear dapat dikerjakan dengan polyfit() atau berbagai fungsi fit lain. Mula-mula kita cari garis
regresi data univariat dengan polyfit(x,y,1):


\>x=1:10; y=[2,3,1,5,6,3,7,8,9,8]; writetable(x'|y',labc=["x","y"])

\>p=polyfit(x,y,1)


x y


1 2


2 3


3 1


4 5


5 6


6 3


7 7


8 8


9 9


10 8


[0.733333, 0.812121]


Penjelasan hasil: polyfit mengembalikan koefisien mulai dari suku konstan: p = [0,7333; 0,8121], yaitu garis y
= 0,7333 + 0,8121 x. Jadi setiap kenaikan x sebesar 1 diikuti kenaikan rata-rata y sebesar 0,81 satuan. Hasil
sama dengan rumus kuadrat terkecil.


Kita bandingkan regresi tanpa bobot dengan regresi berbobot yang menekankan nilai-nilai terakhir. Bobot:
w(x)â€„=â€„exp(âˆ’(xâˆ’10)Â²/10).


\>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))


[4.71566, 0.38319]


Penjelasan hasil: Bobot besar untuk x mendekati 10 dan kecil untuk x kecil (w(1)=e^(âˆ’8,â€†1)â‰ˆ0,0003).Karena itu
garis berbobot,yâ€„=â€„4,â€†716â€…+â€…0,â€†383x, lebih mengikuti data x besar (kemiringan lebih landai, 0,383 dibanding
0,812).


Semuanya dimasukkan dalam satu plot: titik data dan garis regresi, serta bobot yang dipakai.


\>figure(2,1); ...  
\>   figure(1); statplot(x,y,"b",xl="Regression"); ...  
\>    plot2d("evalpoly(x,p)",\>add,color=blue,style="--"); ...  
\>    plot2d("evalpoly(x,pw)",5,10,\>add,color=red,style="--"); ...  
\>   figure(2); plot2d(w,1,10,\>filled,style="/",fillcolor=red,xl=w); ...  
\>   figure(0):


Penjelasan hasil: Gambar atas: titik data (biru), garis regresi tanpa bobot (biru putus-putus) dan garis
berbobot (merah, hanya pada x = 5 sampai 10). Gambar bawah: kurva bobot yang naik mendekati 1 di x = 10.


6.3 data survey mahasiswa


Sebagai contoh lain kita baca hasil survei mahasiswa: umur mereka, umur orang tua, dan banyaknya saudara
kandung. Tabel memuat "m" dan "f" pada kolom kedua; kita memakai tok2 untuk menentukan terjemahan yang tepat,
bukan membiarkan readtable() mengumpulkannya.


\>{MS,hd}:=readtable("table1.dat",tok2:=["m","f"]); ...  
\>   writetable(MS,labc=hd,tok2:=["m","f"]);


Person Sex Age Mother Father Siblings


1 m 29 58 61 1


2 f 26 53 54 2


3 m 24 49 55 1


4 f 25 56 63 3


... (20 baris seluruhnya)


20 f 23 54 55 1


Penjelasan hasil: Tabel berisi 20 mahasiswa (ke-1 s.d. ke-20) dengan enam kolom. Mother dan Father adalah umur
ibu dan ayah masing-masing. Umur mahasiswa berkisar 23 sampai 29 tahun.


Bagaimana umur-umur itu saling bergantung? Kesan pertama diperoleh dari plot sebar berpasangan:


\>scatterplots(tablecol(MS,3:5),hd[3:5]):


Penjelasan hasil: Matriks plot sebar untuk Age, Mother, Father. Plot Mother terhadap Father menunjukkan titik-
titik yang naik ke kanan atas; kedua umur orang tua terkait. Umur mahasiswa tampak tidak begitu terkait dengan
umur orang tua.


Jelas bahwa umur ayah dan ibu saling bergantung. Mari kita tentukan dan gambar garis regresinya:


\>cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1)


[17.3789, 0.740964]


Penjelasan hasil: Ini jelas model yang salah. Garis regresinya s = 17,38 + 0,741 t dengan t umur ibu dan s
umur ayah, sehingga seorang ibu berumur 50 tahun mendapat suami 54,4 tahun, sedangkan ibu 60 tahun suami 61,8
tahun. Selisih umur mungkin sedikit bergantung pada umur, tetapi tidak sebesar itu; pencocokan dengan
kemiringan 0,74 dan konstanta 17 hanya memanfaatkan sebaran sempit data (umur ibu 45â€“61).


Sebaliknya kita menduga fungsi berbentuk s = a + t. Maka a adalah rata-rata dari s âˆ’ t, yaitu rata-rata
selisih umur ayah dan ibu.


\>da:=mean(cs[2]-cs[1])


3.65


Penjelasan hasil: Rata-rata, ayah 3,65 tahun lebih tua daripada ibu pada 20 pasangan ini.


Kita gambarkan semuanya dalam satu plot sebar:


\>plot2d(cs[1],cs[2],\>points); ...  
\>   plot2d("evalpoly(x,ps)",color=red,style=".",\>add); ...  
\>   plot2d("x+da",color=blue,\>add):


Penjelasan hasil: Garis merah (titik-titik) adalah regresi kuadrat terkecil dan garis biru adalah model s = t
+ 3,65. Kedua garis berpotongan dan mirip di tengah data; di ujung-ujung terlihat bedanya. Titik data lebih
dekat ke garis regresi karena garis itu meminimumkan jumlah kuadrat selisih.


Berikut diagram kotak dari kedua umur. Ini hanya menunjukkan bahwa umurnya berbeda.


\>boxplot(cs,["mothers","fathers"]):


Penjelasan hasil: Kotak umur ayah berada lebih ke atas daripada kotak umur ibu: umur ayah cenderung lebih
besar.


Menarik bahwa selisih median tidak sebesar selisih rata-rata:


\>median(cs[2])-median(cs[1])


1.5


Penjelasan hasil: Selisih median 1,5 tahun, sedangkan selisih rata-rata 3,65 tahun. Rata-rata dipengaruhi
nilai ekstrem (ayah yang jauh lebih tua dari ibu, misalnya 63 versus 56), sedangkan median tahan terhadap
nilai ekstrem.


Koefisien korelasi memberi kesan korelasi positif:


\>correl(cs[1],cs[2])


0.7588307236


Penjelasan hasil: r = 0,759: hubungan linear positif yang cukup kuat (rÂ² = 0,576, atau 57,6% variasi umur ayah
dijelaskan oleh umur ibu).


Korelasi peringkat merupakan ukuran keserupaan urutan pada kedua vektor. Ini juga cukup positif:


\>rankcorrel(cs[1],cs[2])


0.758925292358


Penjelasan hasil: Korelasi Spearman 0,759, hampir sama dengan korelasi Pearson; urutan umur ibu dan ayah
cenderung sama (ibu yang lebih muda biasanya bersuami lebih muda).


7.  Membuat Fungsi Statistik Baru


Bahasa EMT dapat dipakai untuk memprogram fungsi baru. Misalnya kita definisikan fungsi kemencengan
(skewness):


$$sk(x) = \sqrt{}n\Sigma(xáµ¢ - m)Â³/\left( \Sigma(xáµ¢ - m)Â² \right)^{3/2},m = rata - ratax$$


\>function skew (x:vector) ...  
\>  
$m=mean(x);


$return sqrt(cols(x))*sum((x-m)^3)/(sum((x-m)^2))^(3/2);


$endfunction


\>data=normal(20); skew(normal(10))


-0.442260891308


Penjelasan hasil: Dengan bahasa matriks, implementasinya sangat pendek dan efisien: tidak perlu loop karena
(xâˆ’m)^3 dikerjakan elemen demi elemen dan sum menjumlahkannya. Kemencengan sampel normal acak bernilai di
sekitar 0; di sini âˆ’0,44 (sampel kecil, 10 data; nilai acak). Nilai negatif berarti ekor kiri lebih panjang,
dan positif berarti ekor kanan lebih panjang.


Berikut fungsi lain, koefisien kemencengan Pearson:


\>function skew1 (x) := 3\*(mean(x)-median(x))/dev(x)

\>skew1(data)


-0.0512737797453


Penjelasan hasil: skew1 = 3(rata-rata âˆ’ median)/simpangan baku. Nilai âˆ’0,05 dekat nol, artinya data hampir
simetris (sampel acak, hasil bervariasi).


8.  Simulasi Monte Carlo


Euler dapat dipakai untuk mensimulasikan kejadian acak. Contoh sederhana sudah kita lihat. Berikut simulasi
1000 kali tiga lemparan dadu dengan pertanyaan tentang distribusi jumlah mata:


\>ds:=sum(intrandom(1000,3,6))'; fs=getmultiplicities(3:18,ds)


[2, 13, 33, 44, 61, 109, 126, 125, 118, 114, 92, 76, 41, 36, 9, 1]


Penjelasan hasil: Vektor fs memuat frekuensi jumlah 3, 4, â€¦, 18 (16 nilai) dari 1000 percobaan; jumlah seluruh
frekuensi = 1000. Jumlah 9 (126) dan 10 (125) paling sering, dan jumlah 3 dan 18 jarang. (Acak.)


\>columnsplot(fs,lab=3:18):


Penjelasan hasil: Histogram berbentuk lonceng simetris dengan puncak di sekitar 10 sampai 11.


Menentukan distribusi harapan tidak mudah. Kita gunakan rekursi lanjutan: fungsi berikut menghitung banyaknya
cara bilangan k dapat dinyatakan sebagai jumlah n bilangan pada rentang 1 sampai m. Ia bekerja secara
rekursif:


\>function map countways (k; n, m) ...  
\>  
$ if n==1 then return k&gt;=1 &amp;&amp; k&lt;=m


$ else


$ sum=0;


$ loop 1 to m; sum=sum+countways(k-#,n-1,m); end;


$ return sum;


$ end;


$endfunction


\>countways(5:25,5,5)

\>cw=countways(3:18,3,6)


[1, 5, 15, 35, 70, 121, 185, 255, 320, 365, 381, 365, 320, 255, 185, 121, 70, 35, 15, 5, 1]


[1, 3, 6, 10, 15, 21, 25, 27, 27, 25, 21, 15, 10, 6, 3, 1]


Penjelasan hasil: Untuk n = 1, hasilnya 1 bila 1 â‰¤ k â‰¤ m. Untuk n &gt; 1, jumlahkan banyak cara menyatakan k âˆ’ j
dengan n âˆ’ 1 bilangan untuk j = 1â€¦m. Hasil tiga dadu: ada 1 cara memperoleh jumlah 3, 3 cara jumlah 4, â€¦, 27
cara jumlah 10 dan 11, â€¦, 1 cara jumlah 18; total 6Â³ = 216. Perhatikan simetri sekitar 10,5.


Nilai harapan ditambahkan ke plot (nilai harapan frekuensi = cw/216 Ã— 1000):


\>plot2d(cw/6^3\*1000,\>add); plot2d(cw/6^3\*1000,\>points,\>add):


Penjelasan hasil: Titik-titik dan garis nilai harapan mengikuti batang hasil simulasi. Misalnya untuk jumlah
10 harapan 27/216 Ã— 1000 = 125, dan simulasi memberi 125; untuk jumlah 3 harapan 4,63 dan simulasi 2.


Contoh simulasi lain: simpangan baku rata-rata n peubah acak normal baku adalah 1/âˆšn.


\>longformat; 1/sqrt(10)

\>M=normal(10000,10); dev(mean(M)')


0.316227766017


0.312808356044


Penjelasan hasil: Teori: 1/âˆš10 = 0,3162. Simulasi dengan 10000 vektor berisi 10 bilangan acak: simpangan baku
rata-ratanya 0,3128, hampir sama. (mean(M) menghitung rata-rata setiap baris M, 10000 baris.)


\>plot2d(mean(M)',\>distribution):


Penjelasan hasil: Distribusi rata-rata sampel berbentuk lonceng normal dengan simpangan baku 0,316 dan pusat
0.


Median dari 10 bilangan acak normal baku memiliki simpangan yang lebih besar:


\>dev(median(M)')


0.365189017877


Penjelasan hasil: Simpangan baku median (0,365) lebih besar daripada simpangan baku rata-rata (0,313): untuk
data normal, rata-rata adalah penduga pusat yang lebih efisien daripada median (rasio simpangan sekitar âˆš(Ï€/2)
â‰ˆ 1,25 untuk n besar).


Karena kita dapat dengan mudah membangkitkan jalan acak, kita dapat mensimulasikan proses Wiener. Kita ambil
1000 langkah untuk 1000 proses, lalu menggambar simpangan baku dan rata-rata langkah ke-n bersama nilai
harapan (merah).


\>n=1000; m=1000; M=cumsum(normal(n,m)/sqrt(m)); ...  
\>   t=(1:n)/n; figure(2,1); ...  
\>   figure(1); plot2d(t,mean(M')'); plot2d(t,0,color=red,\>add); ...  
\>   figure(2); plot2d(t,dev(M')'); plot2d(t,sqrt(t),color=red,\>add); ...  
\>   figure(0):


Penjelasan hasil: Untuk proses Wiener W(t): rata-rata E[W(t)] = 0 dan simpangan baku âˆšt. Gambar atas: rata-
rata dari 1000 jalur berfluktuasi kecil di sekitar 0 (garis merah). Gambar bawah: simpangan baku mengikuti
kurva akar âˆšt (merah).


9.  Uji Hipotesis


9.1 Landasan teori


Uji hipotesis memutuskan apakah data mendukung hipotesis nol Hâ‚€ terhadap hipotesis alternatif Hâ‚. Nilai-p
adalah peluang memperoleh hasil seekstrem data bila Hâ‚€ benar. Kita menolak Hâ‚€ bila nilai-p &lt; Î± (tingkat
signifikansi, biasanya 0,05). Menolak Hâ‚€ berarti ada bukti terhadap Hâ‚€; tidak menolak bukan berarti Hâ‚€
terbukti benar.


* 
  Uji chi-kuadrat kecocokanâ€„:â€„Ï‡Â²â€„=â€„Î£(Oáµ¢âˆ’Eáµ¢)Â²/Eáµ¢dengan derajat bebas k âˆ’ 1 (k kelas).


* 
  Uji-t: $t = \left( x\bar{} - \mu â‚€ \right)/\left( s/\sqrt{}n \right)$dengan n âˆ’ 1 derajat bebas.


* 
  Uji chi-kuadrat independensi pada tabel
*   râ€…Ã—â€…câ€„:â€„Eáµ¢â±¼â€„=â€„(jumlahbarisi)(jumlahkolomj)/n,â€†derajatbebas(râˆ’1)(câˆ’1).


* 
  ANOVA (uji F) membandingkan rata-rata beberapa kelompok dengan membandingkan variasi antarkelompok dan
*   dalam kelompok.


Di Euler banyak uji telah diimplementasikan. Semua uji mengembalikan galat (nilai-p) yang kita terima bila
menolak hipotesis nol.


9.2 Uji chi-kuadrat untuk dadu


Sebagai contoh, kita uji lemparan dadu untuk distribusi seragam. Pada 600 lemparan diperoleh frekuensi
berikut, yang kita masukkan ke uji chi-kuadrat.


\>chitest([90,103,114,101,103,89],dup(100,6)')


0.498830517952


Penjelasan hasil: Frekuensi harapan tiap sisi = 100 (dup(100,6) membuat enam nilai
100).Ï‡Â²â€„=â€„((âˆ’10)Â²+3Â²+14Â²+1Â²+3Â²+(âˆ’11)Â²)/100â€„=â€„436/100â€„=â€„4,â€†36dengan 5 derajat bebas, nilai-p =
P(Ï‡Â²â‚…â‰¥4,36)â€„=â€„0,â€†4988. Karena nilai-p jauh di atas 0,05 hipotesis seragam tidak ditolak.


Uji chi-kuadrat juga memiliki mode yang memakai simulasi Monte Carlo untuk menguji statistik. Hasilnya hampir
sama. Parameter &gt;p menafsirkan vektor y sebagai vektor peluang.


\>chitest([90,103,114,101,103,89],dup(1/6,6)',\>p,\>montecarlo)


0.529


Penjelasan hasil: Nilai-p simulasi 0,529 (acak; berbeda sedikit tiap kali) mendekati nilai analitik 0,4988.
Nilai ini jauh lebih besar dari 0,05, sehingga kita tidak dapat menolak distribusi seragam. Ini tidak
membuktikan bahwa dadu kita adil, tetapi hanya bahwa hipotesis kita tidak dapat ditolak.


Selanjutnya kita bangkitkan 1000 lemparan dadu dengan pembangkit bilangan acak dan lakukan uji yang sama:


\>n=1000; t=random([1,n\*6]); chitest(count(t\*6,6),dup(n,6)')


0.471366391089


Penjelasan hasil: Dibangkitkan 6000 bilangan acak, dikelompokkan ke 6 kelas dengan count. Nilai-p 0,47 (acak)
jauh di atas 0,05: sesuai harapan, pembangkit acak EMT diterima sebagai seragam.


9.3 Uji-t


Kita uji nilai rata-rata 100 dengan uji-t. ttest() memerlukan rata-rata, simpangan baku, banyak data, dan
rata-rata yang diuji.


\>s=200+normal([1,100])\*10; ...  
\>   ttest(mean(s),dev(s),100,200)


0.226642848601


Penjelasan hasil: Sampel dibangkitkan dengan rata-rata sebenarnya 200 dan simpangan 10, n = 100; yang diuji
adalah Hâ‚€: Î¼ = 200 (argumen ketiga, 100, adalah banyak data, dan argumen keempat, 200, adalah nilai rata-rata
yang diuji). Nilai-p 0,2266 &gt; 0,05, Hâ‚€ tidak ditolak, sesuai karena data memang dibangkitkan dengan rata-rata
200. (Acak.)


Sekarang kita periksa dua pengukuran untuk rata-rata yang sama. Hipotesis bahwa rata-ratanya sama ditolak bila
hasilnya &lt; 0,05.


\>tcomparedata(normal(1,10),normal(1,10))


0.122700802664


Penjelasan hasil: Dua sampel dari distribusi yang sama menghasilkan nilai-p 0,12 &gt; 0,05: tidak ditolak. (Dalam
5% pengulangan akan terjadi penolakan keliru; ulangi ENTER untuk melihatnya.)


Bila kita menambahkan bias pada salah satu distribusi, lebih sering terjadi penolakan. Ulangi simulasi ini
beberapa kali untuk melihat pengaruhnya.


\>tcomparedata(normal(1,10),normal(1,10)+2)


6.05989394731e-06


Penjelasan hasil: Beda rata-rata sebesar 2 (setara 2 simpangan baku) pada n = 10 menghasilkan nilai-p sangat
kecil (6Ã—10â»â¶ â‰ª 0,05): Hâ‚€ ditolak dengan tegas. (Acak; nilai tepatnya berubah-ubah, tetapi umumnya sangat
kecil.)


9.4 Uji kecocokan terhadap distribusi binomial


Pada contoh berikut, kita membangkitkan 20 lemparan dadu sebanyak 100 kali dan menghitung banyaknya angka
satu. Rata-ratanya harus 20/6 = 3,33.


\>R=random(100,20); R=sum(R\*6<=1)'; mean(R)


3.39


Penjelasan hasil: R berisi 100 bilangan (banyak angka satu pada tiap kelompok 20 lemparan). Rata-ratanya 3,39
dekat dengan harapan 3,33. (Acak.)


Kita bandingkan banyaknya angka satu dengan distribusi binomial. Pertama kita gambar distribusinya:


\>plot2d(R,distribution=max(R)+1,even=1,style="\\/"):


Penjelasan hasil: Histogram frekuensi banyaknya angka satu: puncaknya di sekitar 3, dengan ekor ke kanan
sampai sekitar 8.


Kemudian frekuensi harapan dihitung. Kita kumpulkan beberapa kelas supaya cukup besar (aturan umum: frekuensi
harapan â‰¥ 5).


\>t=count(R,21);

\>n=0:20; b=bin(20,n)\*(1/6)^n\*(5/6)^(20-n)\*100;

\>t1=sum(t[1:2])|t[3:7]|sum(t[8:21]); ...  
\>   b1=sum(b[1:2])|b[3:7]|sum(b[8:21]);

\>chitest(t1,b1)


0.216232784449


Penjelasan hasil: t adalah frekuensi hasil simulasi untuk 0, 1, â€¦, 20 angka satu; b adalah frekuensi harapan
binomial B(20; 1/6) untuk 100 percobaan. Kelas 0â€“1 dan 8â€“20 digabung supaya frekuensi harapan tidak terlalu
kecil. Nilai-p 0,216 &gt; 0,05, sehingga hipotesis bahwa distribusi hasil adalah binomial tidak ditolak. (Acak.)


9.5 Uji independensi tabel (chi-kuadrat)


Contoh berikut memuat hasil dua kelompok orang (misalnya pria dan wanita) yang memilih satu dari enam partai.


\>A=[23,37,43,52,64,74;27,39,41,49,63,76]; ...  
\>    writetable(A,wc=6,labr=["m","f"],labc=1:6)


1 2 3 4 5 6


m 23 37 43 52 64 74


f 27 39 41 49 63 76


Penjelasan hasil: Jumlah pemilih pria = 293 dan wanita = 295 (total 588).


Kita ingin menguji independensi pilihan dari jenis kelamin. Uji tabel chi-kuadrat melakukannya. Hasilnya
terlalu besar untuk menolak independensi, jadi dari data ini kita tidak dapat mengatakan apakah pilihan
bergantung pada jenis kelamin.


\>tabletest(A)


0.990701632326


Penjelasan hasil: Ï‡Â² = 0,537 dengan (2âˆ’1)(6âˆ’1) = 5 derajat bebas; nilai-p 0,9907 â‰ˆ 1: pria dan wanita memilih
hampir persis sesuai proporsi total. Hipotesis independensi tidak ditolak.


Berikut tabel harapan jika kita mengasumsikan frekuensi pilihan hasil pengamatan:


\>writetable(expectedtable(A),wc=6,dc=1,labr=["m","f"],labc=1:6)


1 2 3 4 5 6


m 24.9 37.9 41.9 50.3 63.3 74.7


f 25.1 38.1 42.1 50.7 63.7 75.3


Penjelasan hasil: Frekuensi harapan Eáµ¢â±¼ = (jumlah baris)(jumlah kolom)/total. Misalnya kolom 1: jumlahnya 50,
pria 293/588 = 49,83% sehingga E = 50 Ã— 0,4983 = 24,9. Nilai harapan sangat dekat dengan pengamatan, sehingga
Ï‡Â² kecil.


Kita dapat menghitung koefisien kontingensi terkoreksi. Karena sangat dekat dengan 0, disimpulkan bahwa
pilihan tidak bergantung pada jenis kelamin.


\>contingency(A)


0.0427225484717


Penjelasan hasil: Koefisien kontingensi C = âˆš(Ï‡Â²/(n + Ï‡Â²)) = 0,0302; koreksi dengan faktor âˆš(k/(k âˆ’ 1)), k =
min(baris, kolom) = 2, memberi 0,0302 Ã— âˆš2 = 0,0427. Nilai â‰ˆ 0 berarti hampir tidak ada keterkaitan.


10. Beberapa Uji Lain


10.1 Analisis variansi (ANOVA)


Selanjutnya kita menggunakan analisis variansi (uji-F) untuk menguji tiga sampel data berdistribusi normal
terhadap kesamaan rata-rata. Metode ini disebut ANOVA. Di Euler, fungsi varanalysis() dipakai.


\>x1=[109,111,98,119,91,118,109,99,115,109,94]; mean(x1),

\>x2=[120,124,115,139,114,110,113,120,117]; mean(x2),

\>x3=[120,112,115,110,105,134,105,130,121,111]; mean(x3)

\>varanalysis(x1,x2,x3)


106.545454545


119.111111111


116.3


0.0138048221371


Penjelasan hasil: Rata-rata ketiga kelompok: 106,55 (n = 11), 119,11 (n = 9), dan 116,3 (n = 10). Statistik F
= 5,04 dengan derajat bebas 2 dan 27, nilai-p = 0,0138. Karena kurang dari 0,05, kita menolak hipotesis bahwa
ketiganya memiliki rata-rata sama, dengan peluang galat 1,4% (notebook menulis 1,3%).


10.2 Uji median, uji peringkat, uji tanda, dan uji Wilcoxon


Ada juga uji median, yang menolak sampel data dengan distribusi rata-rata berbeda dengan menguji median sampel
gabungan.


\>a=[56,66,68,49,61,53,45,58,54];

\>b=[72,81,51,73,69,78,59,67,65,71,68,71];

\>mediantest(a,b)


0.0241724220052


Penjelasan hasil: Sampel a (n = 9) rata-rata 56,7 dan b (n = 12) rata-rata 68,75. Nilai-p 0,024 &lt; 0,05: sampel
menolak kesamaan, yaitu sampel b cenderung lebih besar.


Uji persamaan lain adalah uji peringkat (rank test). Ini jauh lebih tajam daripada uji median.


\>ranktest(a,b)


0.00199969612469


Penjelasan hasil: Nilai-p 0,0020 jauh lebih kecil daripada uji median (0,024): bukti untuk perbedaan lebih
kuat, karena uji peringkat memakai seluruh informasi urutan data, bukan hanya posisi terhadap median gabungan.


Pada contoh berikut kedua distribusi memiliki rata-rata sama:


\>ranktest(random(1,100),random(1,50)\*3-1)


0.153721132329


Penjelasan hasil: Sampel pertama seragam di [0,1] dan sampel kedua seragam di [âˆ’1,2]: keduanya berpusat di
0,5. Nilai-p 0,15 &gt; 0,05 sehingga perbedaan tidak terdeteksi (hanya penyebaran yang berbeda). (Acak.)


Kita simulasikan dua perlakuan a dan b yang diberikan pada orang yang berbeda:


\>a=[8.0,7.4,5.9,9.4,8.6,8.2,7.6,8.1,6.2,8.9];

\>b=[6.8,7.1,6.8,8.3,7.9,7.2,7.4,6.8,6.8,8.1];

\>signtest(a,b)


0.0546875


Penjelasan hasil: Uji tanda memutuskan apakah a lebih baik daripada b. Di 8 dari 10 pasangan nilai a &gt; b
(hanya pasangan ke-3 dan ke-9 sebaliknya). Peluang 8 atau lebih sukses dari 10 dengan p = 0,5 adalah (45 + 10
+ 1)/1024 = 0,0547. Ini terlalu besar (&gt; 0,05) sehingga kita tidak dapat menolak bahwa a sama baiknya dengan
b.


Uji Wilcoxon lebih tajam dibandingkan uji tanda, tetapi bergantung pada nilai kuantitatif selisihnya:


\>wilcoxon(a,b)


0.0296680599405


Penjelasan hasil: Uji Wilcoxon memberi 0,0297 &lt; 0,05: kini kita menolak bahwa a sama dengan b. Perbedaan
kesimpulan terhadap uji tanda terjadi karena uji Wilcoxon memanfaatkan besar selisih (ukuran peringkat),
sedangkan uji tanda hanya menghitung arah.


Dua uji lagi dengan deret yang dibangkitkan:


\>wilcoxon(normal(1,20),normal(1,20)-1)

\>wilcoxon(normal(1,20),normal(1,20))


0.000445901348481


0.814869364774


Penjelasan hasil: Dengan bias sebesar 1 simpangan baku dan n = 20 nilai-p sangat kecil (4,5 Ã— 10â»â´): perbedaan
terdeteksi. Pada dua sampel dari distribusi yang sama nilai-p besar (0,81): tidak ada bukti perbedaan. (Acak.)


11. Menguji Bilangan Acak


Berikut ujian untuk pembangkit bilangan acak. Euler memakai pembangkit yang sangat baik, sehingga kita tidak
perlu mengharapkan masalah. Pertama, kita bangkitkan sepuluh juta bilangan acak di [0,1]:


\>n:=10000000; r:=random(1,n);


Kemudian kita hitung jarak antara dua bilangan yang kurang dari 0,05. Jarak itu mengikuti distribusi
geometrik: peluang jarak k adalah (1âˆ’a)^(kâ€…âˆ’â€…1)a.


\>a:=0.05; d:=differences(nonzeros(r<a));


Penjelasan hasil: nonzeros(r&lt;a) memberi indeks bilangan yang &lt; 0,05 (sekitar 500 000 bilangan). differences
menghitung selisih indeks berurutan, yaitu jarak antara kejadian berturutan.


Akhirnya kita gambar berapa kali tiap jarak terjadi, dan bandingkan dengan nilai harapan nâ€…â‹…â€…aÂ²(1âˆ’a)^(xâ€…âˆ’â€…1):


\>m=getmultiplicities(1:100,d); plot2d(m); ...  
\>    plot2d("n\*(1-a)^(x-1)\*a^2",color=red,\>add):


Penjelasan hasil: Kurva hitam (hasil simulasi) berimpit dengan kurva merah (teori) pada seluruh rentang; jarak
1 muncul sekitar 25 000 kali (nÂ·aÂ² = 10â· Ã— 0,0025), lalu menurun secara eksponensial. Pembangkit acak EMT
lolos uji ini.


\>remvalue n;


Penjelasan hasil: remvalue menghapus variabel n (bernilai 10 juta) dari memori.


12. Pengantar bagi Pengguna R


EMT jelas tidak bersaing dengan R sebagai paket statistika. Namun banyak prosedur dan fungsi statistika
tersedia pula di EMT, sehingga EMT dapat memenuhi kebutuhan dasar. Lagi pula EMT dilengkapi paket numerik dan
sistem aljabar komputer (Maxima). Bab ini untuk Anda yang sudah mengenal R tetapi perlu tahu perbedaan sintaks
EMT dan R; kita bahas hal-hal yang jelas maupun yang kurang jelas. Selain itu dibahas pertukaran data antara
kedua sistem. (Bagian ini masih dalam pengembangan menurut penulis notebook.)


12.1 Sintaks dasar


Hal pertama yang dipelajari di R adalah membuat vektor. Di EMT, perbedaan utamanya: operator ":" dapat memakai
ukuran langkah, dan daya ikatnya rendah.


\>n=10; 0:n/20:n-1


[0, 0.5, 1, 1.5, 2, 2.5, 3, 3.5, 4, 4.5, 5, 5.5, 6, 6.5, 7, 7.5, 8, 8.5, 9]


Penjelasan hasil: 0:n/20â€„:â€„nâ€…âˆ’â€…1berarti 0 sampai (n âˆ’ 1) = 9 dengan langkah n/20â€„=â€„0,â€†5; hasilnya 19 bilangan.
Karena daya ikat ":" rendah, n/20 dan nâˆ’1 dihitung lebih dahulu.


Fungsi c() tidak ada di EMT; vektor dapat dipakai untuk menggabungkan sesuatu. Contoh berikut, seperti banyak
lainnya, berasal dari "An Introduction to R" yang menyertai proyek R.


\>x=[10.4, 5.6, 3.1, 6.4, 21.7]; [x,0,x]


[10.4, 5.6, 3.1, 6.4, 21.7, 0, 10.4, 5.6, 3.1, 6.4, 21.7]


Penjelasan hasil: [x,0,x] menyambung x, bilangan 0, dan x lagi: 5 + 1 + 5 = 11 unsur, setara dengan c(x,0,x)
di R.


Operator ":" EMT dengan langkah diganti fungsi seq() di R. Kita dapat menulis fungsi ini di EMT:


\>function seq(a,b,c) := a:b:c; ...  
\>   seq(0,-0.1,-1)


[0, -0.1, -0.2, -0.3, -0.4, -0.5, -0.6, -0.7, -0.8, -0.9, -1]


Penjelasan hasil: Di EMT urutan a:langkah:b, jadi seq(0,-0.1,-1) bermakna dari 0 ke âˆ’1 dengan langkah âˆ’0,1:
sebelas bilangan.


Fungsi rep() R tidak ada di EMT. Untuk masukan vektor dapat ditulis sebagai berikut:


\>function rep(x:vector,n:index) := flatten(dup(x,n)); ...  
\>   rep(x,2)


[10.4, 5.6, 3.1, 6.4, 21.7, 10.4, 5.6, 3.1, 6.4, 21.7]


Penjelasan hasil: dup(x,2) menggandakan x menjadi matriks 2 baris dan flatten meratakannya menjadi satu
vektor: x diulang dua kali.


Perhatikan bahwa "=" atau ":=" dipakai untuk penugasan. Operator "-&gt;" digunakan untuk satuan di EMT. Operator
"&lt;-" untuk penugasan di R membingungkan; berikut ini membandingkan a dan âˆ’4 di EMT:


\>125km -\> " miles"

\>a=2; a<-4


77.6713990297 miles


0


Penjelasan hasil: 125 km = 77,67 mil. Ekspresi a&lt;-4 berarti "a &lt; âˆ’4" (salah, hasil 0), bukan penugasan. Di R,
"a&lt;-4&lt;3" berfungsi tetapi "a&lt;-4&lt;-3" tidak; EMT berusaha menghindari ambiguitas seperti itu.


EMT dan R memiliki vektor bertipe boolean, tetapi di EMT bilangan 0 dan 1 dipakai untuk salah dan benar. Pada
R nilai true/false dapat dipakai dalam aritmetika biasa, seperti di EMT.


\>x<5, %\*x

\>errors off; 0/0, isNAN(sqrt(-1)), errors on;


[0, 0, 1, 0, 0]


[0, 0, 3.1, 0, 0]


NAN


1


Penjelasan hasil: xâ€„&lt;â€„5 menghasilkan [0,0,1,0,0] (hanya 3,1 yang kurang dari 5); % adalah hasil sebelumnya
sehingga %*x = [0,0,3.1,0,0]. EMT memberikan galat atau NAN tergantung penanda "errors": dengan errors off,
0/0 menghasilkan NAN dan sqrt(âˆ’1) tidak real sehingga isNAN bernilai 1.


String sama di R dan EMT, keduanya mengikuti locale saat ini, bukan Unicode. Di EMT string dapat berupa string
Unicode (u"...") yang bisa diterjemahkan ke encoding lokal dan sebaliknya, dan dapat memuat entitas HTML.


\>u"&#169; Ren&eacut; Grothmann"

\>chartoutf([480])

\>"pi = "+pi


Â© RenÃ© Grothmann (di notebook tertampil berantakan karena perbedaan encoding)


Ç  (A dengan titik dan garis di atasnya, tergantung font)


pi = 3.14159265359


Penjelasan hasil: Tampilan karakter khusus bergantung pada font dan encoding sistem (pada keluaran notebook
muncul "Ã‚Â© RenÃƒÂ©" karena kekeliruan encoding). Penyambungan string dilakukan dengan "+" atau "|" dan dapat
memuat bilangan, yang dicetak dalam format saat ini.


12.2 Pengindeksan


Biasanya bekerja seperti di R. Hanya saja EMT menafsirkan indeks negatif dari belakang vektor, sedangkan R
menafsirkan x[âˆ’n] sebagai x tanpa unsur ke-n.


\>x, x[1:3], x[-2]

\>drop(x,2)


[10.4, 5.6, 3.1, 6.4, 21.7]


[10.4, 5.6, 3.1]


6.4


[10.4, 3.1, 6.4, 21.7]


Penjelasan hasilâ€„:â€„x[â€…âˆ’â€…2] di EMT = unsur kedua dari belakang = 6,4. Perilaku R (membuang unsur ke-2)
dilakukan dengan drop(x,2): [10,4; 3,1; 6,4; 21,7].


Vektor logika tidak diperlakukan khusus sebagai indeks di EMT, berbeda dari R; kita perlu mengambil dulu unsur
tak-nol:


\>x, x\>5, x[nonzeros(x\>5)]

\>x[[1,2,2,1]]


[10.4, 5.6, 3.1, 6.4, 21.7]


[1, 1, 0, 1, 1]


[10.4, 5.6, 6.4, 21.7]


[10.4, 5.6, 5.6, 10.4]


Penjelasan hasil: x&gt;5 memberi [1,1,0,1,1]; nonzeros(x&gt;5) memberi indeks [1,2,4,5], dan x[...] mengambil unsur-
unsurnya. Seperti di R, vektor indeks boleh berisi pengulangan: x[[1,2,2,1]] = [10,4; 5,6; 5,6; 10,4].


Nama untuk indeks tidak dimungkinkan di EMT, padahal dalam paket statistik hal itu sering diperlukan. Untuk
meniru, kita definisikan fungsi:


\>function sel (v,i,s) := v[indexof(s,i)]; ...  
\>   s=["first","second","third","fourth"]; sel(x,["first","third"],s)


[10.4, 3.1]


Penjelasan hasil: indexof(s,i) mencari posisi "first" dan "third" di s, yaitu 1 dan 3, lalu v mengambil unsur
ke-1 dan ke-3.


12.3 Tipe data


EMT memiliki lebih banyak tipe data tetap dibanding R. Di R ada vektor yang dapat tumbuh; di EMT tidak mungkin
menetapkan v[17] pada vektor kosong. Cara berikut kurang efisien, karena EMT harus membuat vektor baru dengan
v dan i di stack, lalu menyalin kembali ke v:


\>v=[]; for i=1 to 10000; v=v|i; end;

\>v=zeros(10000); for i=1 to 10000; v[i]=i; end; // cara yang lebih efisien

\>complex(1:4)


[ 1+0i , 2+0i , 3+0i , 4+0i ]


Penjelasan hasil: Cara kedua menyiapkan vektor berukuran tetap lebih dahulu, sehingga jauh lebih cepat. Untuk
mengubah tipe data dipakai fungsi seperti complex(), yang di sini mengubah bilangan real menjadi kompleks.


Konversi ke string hanya mungkin untuk tipe data dasar. Format saat ini digunakan untuk penyambungan string
sederhana. Namun ada fungsi seperti print() atau frac(). Untuk vektor kita dapat menulis fungsi sendiri:


\>function tostr (v) ...  
\>  
$s="[";


$loop 1 to length(v);


$ s=s+print(v[#],2,0);


$ if #&lt;length(v) then s=s+","; endif;


$end;


$return s+"]";


$endfunction


\>tostr(linspace(0,1,10))

\>convertmxm(1:10)

\>tex(&[1,2,3])


[0.00,0.10,0.20,0.30,0.40,0.50,0.60,0.70,0.80,0.90,1.00]


[1,2,3,4,5,6,7,8,9,10]


\left[ 1 , 2 , 3 \right]


Penjelasan hasil: tostr menyusun string "[0.00,0.10,â€¦,1.00]" dengan dua desimal. convertmxm() mengubah vektor
ke bentuk yang dipahami Maxima (berguna juga untuk memformat keluaran), dan tex(&amp;[1,2,3]) menghasilkan kode
LaTeX untuk vektor.


12.4 Faktor dan tabel


Dalam pengantar R terdapat contoh faktor. Berikut daftar teritori dari 30 negara bagian (Australia) dan
pendapatan masing-masing.


\>austates = ["tas", "sa", "qld", "nsw", "nsw", "nt", "wa", "wa", ...  
\>   "qld", "vic", "nsw", "vic", "qld", "qld", "sa", "tas", ...  
\>   "sa", "nt", "wa", "vic", "qld", "nsw", "nsw", "wa", ...  
\>   "sa", "act", "nsw", "vic", "vic", "act"];

\>incomes = [60, 49, 40, 61, 64, 60, 59, 54, 62, 69, 70, 42, 56, ...  
\>   61, 61, 61, 58, 51, 48, 65, 49, 49, 41, 48, 52, 46, ...  
\>   59, 46, 58, 43];


Kita ingin menghitung rata-rata pendapatan pada tiap teritori. Sebagai program statistika, R memiliki factor()
dan tapply(). EMT dapat melakukannya dengan mencari indeks teritori pada daftar teritori unik.


\>auterr=sort(unique(austates)); f=indexofsorted(auterr,austates)


[6, 5, 4, 2, 2, 3, 8, 8, 4, 7, 2, 7, 4, 4, 5, 6, 5, 3, 8, 7, 4, 2, 2, 8,


5, 1, 2, 7, 7, 1]


Penjelasan hasil: auterr berisi delapan teritori terurut: act, nsw, nt, qld, sa, tas, vic, wa. f memberi nomor
tiap data: "tas" = 6, "sa" = 5, "qld" = 4, "nsw" = 2, dan seterusnya.


Kita dapat menulis fungsi loop sendiri untuk satu faktor, atau meniru tapply() sebagai berikut:


\>function map tappl (i; f$:call, cat, x) ...  
\>  
$u=sort(unique(cat));


$f=indexof(u,cat);


$return f$(x[nonzeros(f==indexof(u,i))]);


$endfunction


\>tappl(auterr,"mean",austates,incomes)

\>tappl(["act","nsw"],"mean",austates,incomes)

\>writetable(tappl(auterr,"mean",austates,incomes),labc=auterr,wc=7)


[44.5, 57.3333333333, 55.5, 53.6, 55, 60.5, 56, 52.25]


[44.5, 57.3333333333]


act nsw nt qld sa tas vic wa


44.5 57.33 55.5 53.6 55 60.5 56 52.25


Penjelasan hasil: Rata-rata pendapatan per teritori: act 44,5; nsw 57,33; nt 55,5; qld 53,6; sa 55; tas 60,5;
vic 56; wa 52,25. Fungsi agak tidak efisien karena menghitung teritori unik untuk tiap i, tetapi bekerja untuk
setiap vektor teritori. Argumen f$:call memungkinkan nama fungsi ("mean") dikirim sebagai string.


Paket statistik EMT mendefinisikan tabel seperti di R. Untuk meniru perilaku R sepenuhnya, faktor disimpan
dalam collection berisi data, kategori, dan indeks yang sudah dihitung:


\>function makef (t) ...  
\>  
$## Factor data


$## Returns a collection with data t, unique data, indices.


$## See: tapply


$u=sort(unique(t));


$return {{t,u,indexofsorted(u,t)}};


$endfunction


\>statef=makef(austates);

\>statef[3]


[6, 5, 4, 2, 2, 3, 8, 8, 4, 7, 2, 7, 4, 4, 5, 6, 5, 3, 8, 7, 4, 2, 2, 8,


5, 1, 2, 7, 7, 1]


Penjelasan hasil: Elemen ketiga collection berisi indeks. Komentar yang diawali "##" pada fungsi dipakai
sebagai teks bantuan (help) fungsi.


\>function tapply (t:vector,tf,f$:call) ...  
\>  
$## Makes a table of data and factors


$## tf : output of makef()


$## See: makef


$uf=tf[2]; f=tf[3]; x=zeros(length(uf));


$for i=1 to length(uf);


$ ind=nonzeros(f==i);


$ if length(ind)==0 then x[i]=NAN;


$ else x[i]=f$(t[ind]);


$ endif;


$end;


$return {{x,uf}};


$endfunction


\>writetable(tapply(incomes,statef,"mean"),wc=7)


act nsw nt qld sa tas vic wa


44.5 57.33 55.5 53.6 55 60.5 56 52.25


Penjelasan hasil: Fungsi tapply meniru tapply() R: untuk tiap kategori ia menghitung f$ dari data yang
bersesuaian dan mengembalikan tabel (collection nilai dan nama kategori). Hasilnya sama dengan sebelumnya.
Penulis tidak menambahkan banyak pemeriksaan tipe; kategori tanpa data mendapat NAN.


12.5 Larik (matriks)


EMT hanya mempunyai dua dimensi untuk larik; tipe datanya disebut matriks. R mempunyai lebih dari dua dimensi
(larik adalah vektor dengan bidang dimensi). Di EMT, vektor adalah matriks satu baris yang dapat dijadikan
matriks dengan redim().


\>shortformat; X=redim(1:20,4,5)

\>X[,2:3]


1 2 3 4 5


6 7 8 9 10


11 12 13 14 15


16 17 18 19 20


2 3


7 8


12 13


17 18


Penjelasan hasil: redim(1:20,4,5) menyusun 1â€¦20 menjadi matriks 4 Ã— 5 baris demi baris. X[,2:3] mengambil
semua baris dan kolom 2 dan 3, serupa dengan X[,2:3] di R.


Di R dimungkinkan menetapkan nilai pada daftar indeks tertentu pada sebuah vektor; di EMT hal serupa hanya
dengan loop. Fungsi berikut sekaligus memperlihatkan bahwa matriks dikirim sebagai referensi di EMT; bila
tidak ingin mengubah matriks aslinya, salin dahulu di dalam fungsi.


\>function setmatrixvalue (M, i, j, v) ...  
\>  
$loop 1 to max(length(i),length(j),length(v))


$ M[i{#},j{#}] = v{#};


$end;


$endfunction


\>setmatrixvalue(X,1:3,3:-1:1,0); X,


1 2 0 4 5


6 0 8 9 10


0 12 13 14 15


16 17 18 19 20


Penjelasan hasil: Elemen (1,3), (2,2), dan (3,1) diganti 0 (pasangan indeks baris 1:3 dan kolom 3:âˆ’1:1), dan
perubahan tampak pada X di luar fungsi karena matriks dikirim sebagai referensi.


Perkalian luar di EMT hanya dapat dilakukan antarvektor; otomatis karena bahasa matriksnya. Satu vektor harus
vektor kolom dan yang lain vektor baris.


\>(1:5)\*(1:5)'


1 2 3 4 5


2 4 6 8 10


3 6 9 12 15


4 8 12 16 20


5 10 15 20 25


Penjelasan hasil: Hasilnya tabel perkalian 5 Ã— 5: unsur (i,j) = iÂ·j.


Pada pengantar R terdapat contoh yang menghitung distribusi ab âˆ’ cd untuk a, b, c, d dipilih acak dari 0
sampai n. Solusi R membentuk matriks 4 dimensi dan menjalankan table() atasnya. Di EMT kita meratakan
perkalian ab dan membuat matriks ab âˆ’ cd (loop kurang efektif di EMT maupun R).


\>a=0:6; b=a'; p=flatten(a\*b); q=flatten(p-p'); ...  
\>   u=sort(unique(q)); f=getmultiplicities(u,q); ...  
\>   statplot(u,f,"h"):


Penjelasan hasil: p berisi 49 hasil kali ab (a, b dari 0 sampai 6) dan q berisi 49 Ã— 49 selisih
p_(i)â€…âˆ’â€…p_(j).Plot menunjukkan frekuensi tiap nilai selisih; frekuensi tertinggi di 0 dan simetris di kiri-
kanan (puncak tinggi di nol).


\>getfrequencies(q,-50:10:50)

\>plot2d(q,distribution=11):


[0, 23, 132, 316, 602, 801, 333, 141, 53, 0]
Penjelasan hasil: getfrequencies menghitung banyaknya nilai q pada sepuluh selang lebar 10 dari âˆ’50 sampai 50:
terbanyak 801 pada selang [0, 10) (selang ke-6), dan total 23 + 132 + 316 + 602 + 801 + 333 + 141 + 53 = 2401
= 49Â². Cara termudah menggambarnya sebagai distribusi adalah plot2d dengan opsi distribution.


Kita juga dapat menghitung banyaknya pada selang terpilih lebih dahulu. Fungsi histo() mengembalikan
frekuensi, sehingga perlu diskalakan supaya luas di bawah grafik batang sama dengan 1.


\>{x,y}=histo(q,v=-55:10:55); y=y/sum(y)/differences(x); ...  
\>   plot2d(x,y,\>bar,style="/"):


Penjelasan hasil: y/sum(y) mengubah frekuensi menjadi proporsi dan pembagian dengan lebar selang (10) menjadi
kepadatan, sehingga luas semua batang = 1.


12.6 Daftar (list)


EMT mempunyai dua jenis daftar: daftar global yang dapat diubah, dan tipe daftar yang tidak dapat diubah. Yang
kedua disebut collection. Ia berperilaku seperti struct pada C, tetapi unsurnya hanya bernomor, tidak bernama.


\>L={{"Fred","Flintstone",40,[1990,1992]}}

\>(L[4])[2]


Fred


Flintstone


40


[1990, 1992]


1992


Penjelasan hasil: L berisi empat unsur: dua string, bilangan 40, dan vektor [1990, 1992]. L[4] mengambil
vektor itu, dan indeks [2] mengambil unsur kedua, yaitu 1992.


13. Membaca dan Menulis Data (File)


Seringkali kita perlu mengimpor matriks data dari sumber lain ke EMT. Fungsi sederhana adalah writematrix()
dan readmatrix().


13.1 Vektor bilangan ke file


\>a=random(1,100); mean(a), dev(a),

\>filename="test.dat";

\>writematrix(a',filename);

\>a=readmatrix(filename)';

\>fileremove(filename);

\>mean(a), dev(a),


0.55269


0.29344


0.55269


0.29344


Penjelasan hasil: Karena banyak pengguna tidak punya hak menulis di folder notebook, kasus ini bisa menulis ke
folder home. a' (vektor kolom) ditulis satu bilangan per baris. Setelah dibaca kembali, rata-rata dan
simpangan baku sama dengan sebelumnya, sehingga data tersimpan utuh. (Teoretis: seragam [0,1] punya rata-rata
0,5 dan simpangan baku âˆš(1/12) = 0,2887.)


Fungsi writematrix() atau writetable() dapat dikonfigurasi untuk bahasa lain. Misalnya pada sistem Indonesia
(titik desimal berupa koma) Excel memerlukan nilai dengan koma desimal yang dipisahkan titik koma pada file
csv (bawaan: nilai dipisahkan koma). File "test.csv" berikut akan muncul di folder kerja Anda.


\>filename="test.csv"; ...  
\>   writematrix(random(5,3),file=filename,separator=",");

\>fileremove(filename);


Penjelasan hasil: File yang dihasilkan dapat dibuka langsung oleh Excel versi Indonesia. Pada contoh file
langsung dihapus kembali.


Kadang-kadang kita memiliki string dengan token seperti berikut. Kita tokenisasi dengan vektor token lalu
menghitung banyaknya masing-masing token dan memasukkan hasilnya ke tabel.


\>s1:="f m m f m m m f f f m m f"; ...  
\>   s2:="f f f m m f f";

\>tok:=["f","m"]

\>M:=getmultiplicities(tok,strtokens(s1))\_ ...  
\>    getmultiplicities(tok,strtokens(s2));

\>writetable(M,labc=tok,labr=1:2,wc=8)


f


m


f m


1 6 7


2 5 2


Penjelasan hasil: Pada s1 terdapat 6 huruf f dan 7 huruf m; pada s2 ada 5 f dan 2 m. Operator "_" menyambung
dua vektor baris menjadi matriks dua baris.


13.2 Tabel dengan judul kolom


Untuk statistika, EMT dapat membaca dan menulis tabel. Kita buat file bertabel dengan judul kolom (A,B,C) dan
tiga baris bilangan acak:


\>file="test.dat"; open(file,"w"); ...  
\>   writeln("A,B,C"); writematrix(random(3,3)); ...  
\>   close();

\>printfile(file)


A,B,C


0.870270022178512,0.02481087162574944,0.466040156601655


0.3026325231063014,0.6220889584522515,0.9367082489748491


0.7466896392724567,0.7368844620115959,0.3419781863075429


Penjelasan hasil: File yang sama (test.dat) ada di data lampiran. Baris pertama adalah judul kolom dan tiga
baris berikutnya adalah matriks 3 Ã— 3.


Fungsi readtable() dalam bentuk paling sederhana dapat membacanya dan mengembalikan collection nilai dan baris
judul. Collection ini dapat dicetak dengan writetable() ke notebook atau ke file.


\>L=readtable(file,\>list);

\>writetable(L,wc=10,dc=5)

\>mean(L[1])


A B C


0.87027 0.02481 0.46604


0.30263 0.62209 0.93671


0.74669 0.73688 0.34198


0.45371


0.62048


0.60852


Penjelasan hasil: Matriks nilai adalah elemen pertama L. Catatan: mean() di EMT menghitung rata-rata baris
matriks: baris 1: (0,87027 + 0,02481 + 0,46604)/3 = 0,45371; baris 2: 0,62048; baris 3: 0,60852.


13.3 File CSV


Pertama kita tulis matriks ke dalam file (di folder kerja saat ini):


\>file="test.csv"; ...  
\>   M=random(3,3); writematrix(M,file);

\>printfile(file)

\>readmatrix(file)


0.8644485191805866,0.823403481389068,0.790241662026635


0.5906186300341895,0.1676904904906134,0.6263113968244143


0.2579517401409792,0.8455384857350826,0.721718522415531


0.86445 0.8234 0.79024


0.59062 0.16769 0.62631


0.25795 0.84554 0.72172


Penjelasan hasil: File CSV dapat dibuka dengan klik ganda di Excel pada sistem berbahasa Inggris. Pada sistem
Jerman (atau Indonesia) data harus diimpor dengan memperhatikan titik/koma desimal. Titik desimal adalah
format bawaan EMT, sehingga readmatrix(file) langsung membaca matriks tersebut (dicetak dengan 5 angka
signifikan).


Beberapa matriks dapat ditulis ke satu file. Perintah open() dapat membuka file untuk menulis dengan parameter
"w" (bawaan "r" untuk membaca). Matriks dipisahkan baris kosong. Untuk membaca, buka file lalu panggil
readmatrix() beberapa kali.


\>open(file,"w"); writematrix(M); writematrix(M'); close();

\>open(file); A=readmatrix(); B=readmatrix(); A==B, close();


1 0 0


0 1 0


0 0 1


Penjelasan hasil: A adalah M dan B adalah transpose M. A==B bernilai 1 hanya pada diagonal (unsur diagonal
sama), dan 0 di luar diagonal (karena M tidak simetris).


Pada Excel atau spreadsheet serupa, Anda dapat mengekspor matriks sebagai CSV. (Di Excel 2007: "Save as",
"Other formats", lalu pilih "CSV"; pastikan lembar hanya memuat data yang akan diekspor.) Berikut contohnya:


\>printfile("excel-data.csv")


0;1000;1000


1;1051,271096;1072,508181


2;1105,170918;1150,273799


3;1161,834243;1233,67806


... (sampai baris 10)


10;1648,721271;2013,752707


Penjelasan hasil: Sistem Jerman penulis memakai titik koma sebagai pemisah dan koma sebagai desimal. Pemisah
dapat diubah di pengaturan sistem atau di Excel, tetapi tidak diperlukan untuk membaca ke EMT. Isi file ini:
kolom 2 = 1000Â·e^{0,05t} (misalnya 1051,27 pada t = 1) dan kolom 3 = 1000Â·e^{0,07t} (1072,51 pada t = 1).


\>M=readmatrix("excel-data.csv",\>comma)


0 1000 1000


1 1051.3 1072.5


2 1105.2 1150.3


3 1161.8 1233.7


4 1221.4 1323.1


5 1284 1419.1


6 1349.9 1522


7 1419.1 1632.3


8 1491.8 1750.7


9 1568.3 1877.6


10 1648.7 2013.8


Penjelasan hasil: Parameter &gt;comma mengganti semua koma dengan titik; untuk CSV Inggris, parameter itu
dihilangkan. Hasilnya matriks 11 Ã— 3 (waktu, pertumbuhan 5% kontinu, pertumbuhan 7% kontinu). Nilai kedua pada
t = 10 adalah 1000â€…â‹…â€…e^(0,â€†5)â€„=â€„1648,â€†72dan ketiga 1000â€…â‹…â€…e^(0,â€†7)â€„=â€„2013,â€†75.


\>plot2d(M'[1],M'[2:3],\>points,color=[red,green]'):


Penjelasan hasil: Dua deret titik tumbuh eksponensial dari 1000 pada t = 0: deret hijau (7%) naik lebih cepat
daripada merah (5%). Pada t = 10 selisihnya sekitar 365.


13.4 Membaca baris demi baris


Ada cara yang lebih elementer untuk membaca data file. Anda dapat membuka file dan membaca angka-angkanya
baris demi baris. Fungsi getvectorline() membaca angka dari sebuah baris data. Bawaannya mengharapkan titik
desimal, tetapi dapat menggunakan koma desimal bila setdecimaldot(",") dipanggil lebih dulu. Contoh fungsi
berikut berhenti di akhir file atau baris kosong.


\>function myload (file) ...  
\>  
$open(file);


$M=[];


$repeat


$ until eof();


$ v=getvectorline(3);


$ if length(v)&gt;0 then M=M_v; else break; endif;


$end;


$return M;


$close(file);


$endfunction


\>myload(file)


0.86445 0.8234 0.79024


0.59062 0.16769 0.62631


0.25795 0.84554 0.72172


Penjelasan hasil: Fungsi membaca tiga bilangan dari tiap baris dan menumpuknya (operator "_") menjadi matriks
3 Ã— 3, sampai file habis atau bertemu baris kosong (pemisah matriks pertama dan kedua).


Semua bilangan dalam file itu juga dapat dibaca dengan getvector(). Dengan demikian sangat mudah menyimpan
vektor nilai, satu nilai per baris, dan membacanya kembali:


\>open(file); v=getvector(10000); close(); redim(v[1:9],3,3)

\>v=random(1000); mean(v)

\>writematrix(v',file); mean(readmatrix(file)')


0.86445 0.8234 0.79024


0.59062 0.16769 0.62631


0.25795 0.84554 0.72172


0.51267


0.51267


Penjelasan hasil: getvector(10000) membaca sampai 10000 bilangan (di file hanya 18 bilangan: M dan
transposenya). Sembilan pertama dibentuk menjadi matriks 3 Ã— 3. Rata-rata 1000 bilangan acak tetap 0,51267
setelah ditulis lalu dibaca kembali: tidak ada informasi yang hilang. File test.csv pada lampiran memuat 1000
bilangan dengan rata-rata 0,51267 yang sama.


13.5 Memakai tabel


Tabel dapat dipakai untuk membaca dan menulis data numerik. Sebagai contoh, kita tulis tabel dengan judul
baris dan kolom ke file:


\>file="test.tab"; M=random(3,3); ...  
\>   open(file,"w"); ...  
\>   writetable(M,separator=",",labc=["one","two","three"]); ...  
\>   close(); ...  
\>   printfile(file)

\>{M,headings}=readtable(file,\>clabs); ...  
\>   writetable(M,labc=headings)


one,two,three


0.91, 0.19, 0.01


0.9, 0.05, 0.94


0.16, 0.81, 0.37


one two three


0.91 0.19 0.01


0.9 0.05 0.94


0.16 0.81 0.37


Penjelasan hasil: File dapat diimpor ke Excel. Untuk membacanya kembali di EMT dipakai readtable() dengan
&gt;clabs, yang menganggap baris pertama sebagai judul kolom. Tabel hasilnya sama dengan yang ditulis (dibulatkan
dua angka).


13.6 Menganalisis satu baris dan ekspresi reguler


Anda bahkan dapat mengevaluasi tiap baris secara manual. Misalkan terdapat sebuah baris berformat berikut:


\>line="2020-11-03,Tue,1'114.05"

\>vt=strtokens(line)

\>day(vt[1]), ...  
\>   indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2])), ...  
\>   strrepl(vt[3],"'","")()


2020-11-03,Tue,1'114.05


2020-11-03


Tue


1'114.05


7.3816e+05


2


1114


Penjelasan hasil: strtokens memecah baris menjadi tiga token (tanggal, hari, dan nilai). day() mengubah
tanggal menjadi nomor hari (7,3816 Ã— 10âµ hari sejak awal kalender), indexof memberi nomor hari dalam seminggu
(selasa = 2), dan strrepl menghapus tanda kutip pemisah ribuan sehingga "1'114.05" dapat dievaluasi dengan ()
menjadi bilangan (di keluaran notebook 1114 karena format tampilan pendek).


Dengan ekspresi reguler, dimungkinkan mengekstrak hampir semua informasi dari sebuah baris data. Misalkan ada
baris dokumen HTML berikut. Ekspresi reguler mencari tanda kurung penutup &gt;, string tanpa tanda kurung sebagai
sub-cocokan "(...)", sepasang tanda kurung dengan penyelesaian terpendek, string tanpa kurung lagi, dan tanda
kurung buka &lt;.


\>line="<tr\><td\>1145.45</td\><td\>5.6</td\><td\>-4.5</td\><tr\>"

\>{pos,s,vt}=strxfind(line,"\>([^<\>]+)<.+?\>([^<\>]+)<");

\>for k=1:length(vt); vt[k](), end;


&lt;tr&gt;&lt;td&gt;1145.45&lt;/td&gt;&lt;td&gt;5.6&lt;/td&gt;&lt;td&gt;-4.5&lt;/td&gt;&lt;tr&gt;


1145.5


5.6


Penjelasan hasil: Hasil strxfind: posisi kecocokan, string yang cocok, dan vektor string sub-kecocokan (dua
tanda kurung): 1145.45 dan 5.6 (ditampilkan 1145.5 karena format pendek). Ekspresi reguler agak sulit
dipelajari tetapi sangat kuat.


Berikut fungsi yang membaca semua item numerik di antara &lt;td&gt; dan &lt;/td&gt;:


\>function readtd (line) ...  
\>  
$v=[]; cp=0;


$repeat


$ {pos,s,vt}=strxfind(line,"&lt;td.*?&gt;(.+?)&lt;/td&gt;",cp);


$ until pos==0;


$ if length(vt)&gt;0 then v=v|vt[1]; endif;


$ cp=pos+strlen(s);


$end;


$return v;


$endfunction


\>readtd(line+"<td\>non-numerical</td\>")


1145.45


5.6


-4.5


non-numerical


Penjelasan hasil: Fungsi terus mencari pasangan &lt;td&gt;...&lt;/td&gt; mulai dari posisi cp sampai tidak ada lagi (pos =
0) dan menyimpan isinya. Ada empat sel, termasuk satu yang berisi teks bukan angka.


Selanjutnya kita bangkitkan 1000 lemparan dadu dengan pembangkit bilangan acak dan lakukan uji yang sama:


13.7 Membaca dari web


Situs web atau file dengan URL dapat dibuka di EMT dan dibaca baris demi baris. Pada contoh, versi terkini
dibaca dari situs EMT memakai ekspresi reguler untuk mencari "Version ..." pada judul.


\>function readversion () ...  
\>  
$urlopen("http://www.euler-math-toolbox.de/Programs/Changes.html");


$repeat


$ until urleof();


$ s=urlgetline();


$ k=strfind(s,"Version ",1);


$ if k&gt;0 then substring(s,k,strfind(s,"&lt;",k)-1), break; endif;


$end;


$urlclose();


$endfunction


\>readversion


Version 2021-04-30


Penjelasan hasil: Fungsi membutuhkan koneksi internet; keluaran adalah versi EMT yang terbit pada saat
notebook dibuat (30 April 2021). Hasil Anda mengikuti versi terbaru di situs.


13.8 Menulis dan membaca variabel


Variabel dapat ditulis dalam bentuk definisi Euler ke file atau ke baris perintah:


\>writevar(pi,"mypi");

\>file="test.e"; ...  
\>   writevar(random(2,2),"M",file); ...  
\>   printfile(file,3)

\>load(file); show M,


mypi = 3.141592653589793;


M = [ ..


0.106576066957305, 0.3792882958611032;


0.7685505432667192, 0.8279275951785248];


M =


0.10658 0.37929


0.76855 0.82793


Penjelasan hasil: writevar menulis "mypi = 3,141592653589793;" (nilai dengan 16 angka). File test.e berisi
definisi matriks M yang dapat dimuat kembali dengan load(file); variabel M terdefinisi lagi, dan "show M"
mencetak nama dan nilainya. (Matriks acak, nilai Anda berbeda.)


Bila writevar() dipakai pada suatu variabel, ia mencetak definisi variabel itu dengan nama variabelnya. Kita
juga dapat membuka file baru atau menambah file yang ada ("a" = append):


\>writevar(M); writevar(inch$)

\>open(file,"a"); ...  
\>   writevar(random(2,2),"M1"); ...  
\>   writevar(random(3,1),"M2"); ...  
\>   close();

\>load(file); show M1; show M2;

\>fileremove(file);


M = [ ..


0.106576066957305, 0.3792882958611032;


0.7685505432667192, 0.8279275951785248];


inch$ = 0.0254;


M1 =


0.87558 0.40272


0.010018 0.99217


M2 =


0.66841


0.91819


0.3323


Penjelasan hasil: inch$ adalah variabel satuan: 1 inci = 0,0254 m. Setelah ditambahkan dua matriks lagi (M1
berukuran 2 Ã— 2 dan M2 3 Ã— 1) ke file yang sama, load(file) memuat ketiganya. fileremove menghapus file kerja.


Vektor baris dalam file tidak memerlukan koma bila tiap bilangan berada di baris baru. Kita buat file seperti
itu dengan menulis tiap baris satu per satu dengan writeln():


\>open(file,"w"); writeln("M = ["); ...  
\>   for i=1 to 5; writeln(""+random()); end; ...  
\>   writeln("];"); close(); ...  
\>   printfile(file)

\>load(file); M


M = [


0.699685893708


0.56495656726


0.566012751828


0.913964584324


0.75449923013


];


[0.69969, 0.56496, 0.56601, 0.91396, 0.7545]


Penjelasan hasil: Isi file persis sama dengan file test.e pada lampiran. load(file) mengeksekusi file sebagai
program Euler sehingga M menjadi vektor lima bilangan, ditampilkan dengan lima angka signifikan.


14. Analisis Data Tambahan


Bab ini menambahkan analisis data statistika dari file data yang dilampirkan pada tugas (sample.csv, GOOG.csv,
test.csv) dan dari data pengukuran pada Bab 2. Buku statistika di Google Drive tidak dapat diakses penyusun,
sehingga contoh disusun dengan pendekatan buku statistika dasar (statistika deskriptif, selang kepercayaan,
uji-t, regresi, uji independensi). Angka berasal dari perhitungan Python terpisah; perintah EMT yang diberikan
adalah padanan dari fungsi yang sudah dipakai di notebook dan perlu dijalankan Anda sendiri.


14.1 Selang kepercayaan dan uji-t untuk data pengukuran


Soal T1


% latex: Data $M=\{1000,1004,998,997,1002,1001,998,1004,998,997\}$. Hitung selang kepercayaan 95\% bagi rata-
rata populasi dan ujilah $H_0:\mu=1000$.


\>M=[1000,1004,998,997,1002,1001,998,1004,998,997]; n=10;

\>se=dev(M)/sqrt(n) // galat baku rata-rata

\>tc=2.262157 // kuantil t 0,975 dengan 9 derajat bebas

\>mean(M)-tc\*se, mean(M)+tc\*se

\>t=(mean(M)-1000)/se // statistik uji

\>ttest(mean(M),dev(M),n,1000) // nilai-p dari EMT (bandingkan)


se = 0.862168


997.95


1001.85


t = -0.115987


(perhitungan terpisah, dua sisi: nilai-p = 0,910)


Penjelasan hasil: Galat baku rata-rata s/âˆšn = 2,7264/âˆš10 = 0,8622. Dengan tâ‚€,â‚‰â‚‡â‚… (9 db) = 2,2622 diperoleh
selang kepercayaan 95%: 999,9 Â± 2,2622 Ã— 0,8622 = [997,95; 1001,85]. Statistik uji t = (999,9 âˆ’ 1000)/0,8622 =
âˆ’0,116 dan nilai-p dua sisi â‰ˆ 0,91, jauh di atas 0,05. Jadi Hâ‚€: Î¼ = 1000 tidak ditolak: rata-rata pengukuran
tidak berbeda nyata dari 1000 (nilai 1000 terletak di dalam selang kepercayaan).


14.2 Nilai ujian siswa (sample.csv)


File sample.csv berisi 200 siswa dengan variabel female (1 = perempuan, 0 = laki-laki), read, write, math
(nilai membaca, menulis, matematika), hon (1 bila masuk kelas honors), dan femalexmath (= female Ã— math). Data
seperti ini merupakan contoh klasik dalam buku statistika terapan. Kita baca dan ringkas.


\>{D,hd}=readtable("sample.csv",\>clabs,separator=","); // padanan: file CSV dengan judul kolom

\>female=D[,1]'; read=D[,2]'; write=D[,3]'; math=D[,4]'; hon=D[,5]';

\>mean(read), dev(read), mean(write), dev(write), mean(math), dev(math)


read : rata-rata 52,230 simpangan baku 10,253


write: rata-rata 52,775 simpangan baku 9,479


math : rata-rata 52,645 simpangan baku 9,368


(n = 200; 109 perempuan dan 91 laki-laki)


Penjelasan hasil: Rata-rata ketiga nilai berdekatan (52â€“53) dengan simpangan baku sekitar 9â€“10, yaitu skala
nilai standar (rata-rata 50). Dari 200 siswa, 109 perempuan (54,5%) dan 91 laki-laki.


Soal T2: perbandingan dua kelompok


% latex: Apakah rata-rata nilai menulis siswa perempuan berbeda dari siswa laki-laki?


\>tcomparedata(write[nonzeros(female==1)],write[nonzeros(female==0)])

\>mean(write[nonzeros(female==1)]), mean(write[nonzeros(female==0)])


perempuan: rata-rata 54,991, simpangan 8,134 (n = 109)


laki-laki: rata-rata 50,121, simpangan 10,305 (n = 91)


(perhitungan terpisah, uji-t Welch: t = 3,656; db = 169,7; nilai-p = 0,00034)
Penjelasan hasil: Rata-rata nilai menulis perempuan (54,99) lebih tinggi 4,87 poin daripada laki-laki (50,12).
Uji-t Welch menghasilkan nilai-p 0,0003 â‰ª 0,05, sehingga perbedaan itu signifikan secara statistik: perempuan
cenderung menulis lebih baik pada data ini. Diagram kotak (kanan) memperlihatkan kotak perempuan lebih tinggi
dan lebih sempit. (Pada nilai membaca dan matematika perbedaannya kecil: rata-rata read 52,8 vs 51,7 dan math
52,9 vs 52,4.)


Soal T3: korelasi dan regresi


% latex: Tentukan korelasi dan garis regresi nilai matematika terhadap nilai membaca.


\>correl(read,math), correl(write,math), correl(read,write)

\>p=polyfit(read,math,1)


correl(read,math) = 0,6623


correl(write,math) = 0,6174


correl(read,write) = 0,5968


p = [21.038, 0.60515]


RÂ² = 0,4386


Penjelasan hasil: Ketiga nilai berkorelasi positif cukup kuat (0,60â€“0,66). Garis regresi: math = 21,04 + 0,605
Ã— read. Setiap tambahan 1 poin nilai membaca diikuti tambahan rata-rata 0,605 poin nilai matematika; RÂ² =
0,4386 berarti 43,9% variasi nilai matematika dapat dijelaskan oleh nilai membaca. Nilai-p kemiringan (â‰ˆ
10â»Â²â¶) sangat kecil, sehingga hubungannya sangat signifikan. Garis merah pada gambar kiri adalah garis regresi
tersebut.


Soal T4: uji independensi dua variabel kategorik


% latex: Apakah masuk kelas honors bergantung pada jenis kelamin?


\>A=[74,17;77,32]; writetable(A,labr=["laki","perempuan"],labc=["bukan","honors"])

\>tabletest(A)


bukan honors


laki 74 17


perempuan 77 32


(perhitungan terpisah: Ï‡Â² = 3,056; db = 1; nilai-p = 0,0804)


Penjelasan hasil: Proporsi honors laki-laki 17/91 = 18,7% dan perempuan 32/109 = 29,4%. Uji chi-kuadrat
independensi menghasilkan Ï‡Â² = 3,056 (1 derajat bebas), nilai-p 0,080 &gt; 0,05, sehingga pada tingkat 5% kita
tidak dapat menolak independensi, meskipun selisihnya cukup besar. (Dengan koreksi kontinuitas Yates, nilai-p
akan sedikit lebih besar.) Perhatikan bahwa "tidak signifikan" tidak berarti "tidak ada perbedaan".


14.3 Harga saham mingguan (GOOG.csv)


File GOOG.csv berisi harga mingguan saham Google (Alphabet) dari 4 November 2019 sampai 2 November 2020: kolom
Date, Open, High, Low, Close, Adj Close, Volume. Perhatikan bahwa file memuat satu baris "null" (data kosong)
pada 2020-11-02 yang harus dibuang sebelum perhitungan (readtable memberi NAN, yang dibuang dengan tablecol);
setelah itu tersisa 53 minggu.


Soal T5: return mingguan


% latex: Hitung return logaritmik mingguan $r_t=\ln(P_t/P_{t-1})$ dari harga penutupan, lalu rata-rata,
simpangan baku, dan kemencengannya. Ujilah $H_0:E[r]=0$.


\>c=...; // vektor harga penutupan (kolom Close) tanpa baris null

\>r=log(c[2:cols(c)]/c[1:cols(c)-1]);

\>mean(r), dev(r), skew(r), min(r), max(r)

\>ttest(mean(r),dev(r),cols(r),0)


jumlah return = 52


mean(r) = 0,004281 dev(r) = 0,040709


skew(r) = -0,735 min(r) = -0,1288 max(r) = 0,0984


(perhitungan terpisah, dua sisi: t = 0,758; nilai-p = 0,452)
Penjelasan hasil: Harga naik dari 1311,37 (pekan 2019-11-04) menjadi 1638,35 (pekan 2020-11-02) dengan
penurunan tajam pada Maret 2020 (minggu 2020-03-16: 1072,32). Rata-rata return mingguan 0,43% dengan simpangan
baku 4,07%. Kemencengan negatif (âˆ’0,735, dihitung dengan rumus sk pada Bab 7): ekor kiri lebih panjang karena
beberapa pekan jatuh besar (minimum âˆ’12,9%, jauh lebih besar daripada kenaikan maksimum 9,8%). Uji-t untuk Hâ‚€:
rata-rata return = 0 menghasilkan t = 0,758 dan nilai-p 0,45, jadi rata-rata return positif ini belum cukup
untuk dibedakan dari nol karena volatilitas besar.


14.4 Menguji keseragaman bilangan acak (test.csv)


Soal T6


% latex: File test.csv berisi 1000 bilangan acak di $[0,1]$. Ujilah dengan chi-kuadrat apakah bilangan-
bilangan itu berdistribusi seragam.


\>v=readmatrix("test.csv")';

\>mean(v), dev(v)

\>fr=count(v\*10,10) // banyak bilangan pada 10 selang sama lebar

\>chitest(fr,dup(100,10)')


mean(v) = 0,51267 dev(v) = 0,29133


fr = [97, 102, 83, 101, 100, 111, 93, 89, 107, 117]


(perhitungan terpisah: nilai-p chi-kuadrat = 0,408)
Penjelasan hasil: Rata-rata 0,5127 dan simpangan baku 0,2913 dekat nilai seragam [0,1] (0,5 dan 0,2887).
Frekuensi tiap sepersepuluh selang berkisar antara 83 dan 117 (harapan 100). Ï‡Â²â€„=â€„Î£(Oâˆ’E)Â²/Eâ€„=â€„932/100â€„=â€„9,â€†32
dengan 9 db, nilai-p = 0,408 &gt; 0,05: distribusi seragam tidak ditolak. Berarti data tersebut konsisten dengan
bilangan acak seragam.


15. Latihan Soal


Soal L1: statistik deskriptif


% latex: Data $x=\{4,8,6,5,3,7,9,5\}$. Hitung rata-rata, median, varians, simpangan baku, dan jangkauan.


\>x=[4,8,6,5,3,7,9,5]; mean(x), median(x), dev(x)^2, dev(x), max(x)-min(x)


5.875


5.5


4.125


2.03100960116


6


Penjelasan hasil: Rata-rata = 47/8 = 5,875. Data terurut 3, 4, 5, 5, 6, 7, 8, 9; median = (5 + 6)/2 = 5,5.
$\Sigma\left( x - x\bar{} \right)Â² = 28,875$, varians = 28,875/7 = 4,125, simpangan baku 2,031, dan jangkauan
= 9 âˆ’ 3 = 6.


Soal L2: distribusi binomial


% latex: $X\sim B(10;0{,}4)$. Hitung $P(X\le 3)$, $P(X=4)$, dan $P(X\ge 6)$.


\>bindis(3,10,0.4), bin(10,4)\*0.4^4\*0.6^6, 1-bindis(5,10,0.4)


0.382280601600


0.250822656000


0.166238617600


Penjelasan hasil: P(X â‰¤ 3) = 0,3823; P(X = 4) = C(10,4)Â·0,4â´Â·0,6â¶ = 210 Ã— 0,0256 Ã— 0,046656 = 0,2508 (peluang
terbesar, sesuai Gambar binomial pada Bab 5); P(X â‰¥ 6) = 1 âˆ’ P(X â‰¤ 5) = 0,1662.


Soal L3: distribusi normal


% latex: Nilai ujian $X\sim N(100;15^2)$. Hitung $P(90&lt;X&lt;110)$, $P(X&gt;130)$, dan nilai $x$ sehingga $P(X\le
x)=0{,}975$.


\>normaldis(110,100,15)-normaldis(90,100,15)

\>1-normaldis(130,100,15)

\>invnormaldis(0.975,100,15)


0.495014924906


0.0227501319482


129.399459768


Penjelasan hasil: P(90 &lt; X &lt; 110) = 2Î¦(0,667) âˆ’ 1 = 0,4950 (sekitar 49,5%). P(X &gt; 130) = 1 âˆ’ Î¦(2) = 0,02275
(aturan 2 simpangan baku: sekitar 2,3%). Kuantil 97,5% = 100 + 1,96 Ã— 15 = 129,4.


Soal L4: uji-t satu sampel


% latex: Berat ($kg$) delapan kemasan: $5{,}1;\ 4{,}9;\ 5{,}3;\ 5{,}0;\ 5{,}2;\ 4{,}8;\ 5{,}4;\ 5{,}1$. Ujilah
$H_0:\mu=5{,}0$.


\>w=[5.1,4.9,5.3,5.0,5.2,4.8,5.4,5.1]; mean(w), dev(w)

\>ttest(mean(w),dev(w),8,5.0)


mean(w) = 5.1


dev(w) = 0.2


(perhitungan terpisah: t = 1,414; db = 7; nilai-p dua sisi = 0,2002)


Penjelasan hasil: Rata-rata 5,1 dan simpangan baku 0,2. t = (5,1 âˆ’ 5,0)/(0,2/âˆš8) = 1,414 dengan 7 db, nilai-p
0,20 &gt; 0,05, jadi Hâ‚€â€„:â€„Î¼â€„=â€„5,â€†0tidak ditolak: tidak ada bukti bahwa berat rata-rata kemasan berbeda dari 5,0
kg.


Soal L5: chi-kuadrat


% latex: Hitung $P(\chi^2_1&gt;3{,}84)$ dan kuantil 95\% distribusi $\chi^2$ dengan 5 derajat bebas.


\>1-chidis(3.84,1), invchidis(0.95,5)


0.0500435212487


11.0704976935


Penjelasan hasil: Nilai kritis 3,84 adalah kuantil 95% Ï‡Â² satu derajat bebas, sehingga ekor atasnya 0,05.
Kuantil 95% untuk 5 db adalah 11,07; statistik uji Ï‡Â²â€„&gt;â€„11,â€†07 pada uji dengan 5 db ditolak pada tingkat 5%.
Pada contoh dadu Bab 9 (Ï‡Â²=4,36&lt;11,07) hipotesis seragam tidak ditolak.


Soal L6: simulasi


% latex: Simulasikan 10000 pasang lemparan dua dadu dan hitung proporsi jumlah 7. Bandingkan dengan peluang
teoretis $6/36$.


\>s=sum(intrandom(10000,2,6))'; sum(s==7)/10000, 6/36


(acak, Â± 0,17) contoh: 0.1679


0.166666666667


Penjelasan hasil: Peluang teoretis jumlah 7 = 6/36 = 0,1667. Hasil simulasi akan berbeda tiap kali tetapi
berkisar 0,1667 Â± 0,0037 (simpangan baku âˆš(0,1667 Ã— 0,8333/10000) = 0,0037), kira-kira 0,16â€“0,17. Nilai 0,1679
hanyalah contoh.


15. Ringkasan


* 
  Statistika deskriptif: mean, median, dev, meandev (data berfrekuensi), boxplot, plot2d dengan &gt;bar atau
*   distribution.


* 
  Distribusi: CDF berakhiran "dis", kuantil berawalan "inv", kepadatan berawalan "q"; pembangkit acak
*   normal, intrandom, randpint, randexponential, randt, randmultinomial.


* 
  Tabel: readtable, writetable, tablecol, getstatistics, selecttable, sortedrows; token menerjemahkan data
*   kategori; "." = data hilang (NAN).


* 
  Plot statistik: columnsplot, statplot, dataplot, piechart, mosaicplot, starplot, scatterplots, plot
*   kuantil-kuantil, empdist, histo.


* 
  Regresi dan korelasi: polyfit (berbobot atau tidak), correl, rankcorrel.


* 
  Uji: chitest, ttest, tcomparedata, varanalysis (ANOVA), mediantest, ranktest, signtest, wilcoxon,
*   tabletest, contingency; semuanya mengembalikan nilai-p.


* 
  Simulasi Monte Carlo (dadu, rata-rata sampel, proses Wiener) menunjukkan sifat distribusi secara empiris;
*   perintah acak memberi hasil berbeda tiap ENTER.


* 
  Untuk pengguna R: perbedaan sintaks (indeks negatif, vektor logika, collection) dan cara membaca/menulis
*   data (readmatrix, readtable, writevar).


