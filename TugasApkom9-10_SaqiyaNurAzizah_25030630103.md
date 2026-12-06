# TugasApkom9-10_SaqiyaNurAzizah_25030630103
Nama : Saqiya Nur Azizah


NIM : 25030630103


Kelas : Matematika F


Kegiatan belajar menggunakan EMT untuk Kalkulus


1.  Pendahuluan


Materi kalkulus mencakup fungsi (aljabar, trigonometri, eksponensial, logaritma, komposisi fungsi), limit
fungsi, turunan fungsi, integral tak tentu, integral tentu beserta aplikasinya, serta barisan dan deret
(kekonvergenan barisan dan deret).


1.1 Peta perintah


---

Perintah                    Kegunaan


---

function f(x) := ...        fungsi numerik


function f(x) &amp;= ...        fungsi simbolik (Maxima), tetap dapat dihitung numerik


function f(x) &amp;&amp;= ...       fungsi simbolik murni (tidak dapat dihitung langsung)


limit(f,x,a[,plus|minus])   limit (Maxima); a boleh inf atau minf


diff(f,x[,n])               turunan simbolik (Maxima) ke-n


integrate(f,x[,a,b])        integral tak tentu/tentu (Maxima); integrate("f",a,b) = integral numerik EMT


taylor(f,x,a,n)             deret Taylor


iterate, sequence           iterasi dan barisan


solve, bisect, newton       akar persamaan


---

2.  Mendefinisikan Fungsi


2.1 Landasan teori


Fungsi f dari himpunan D (daerah asal/domain) ke himpunan bilangan real adalah aturan yang mengaitkan setiap x
di D dengan tepat satu nilai f(x). Himpunan semua nilai f(x) disebut daerah hasil (range). Grafik fungsi
adalah himpunan titik (x, f(x)).


Komposisi fungsi f dan g didefinisikan sebagai (fâˆ˜g)(x) = f(g(x)), dengan daerah asal semua x di domain g yang
nilai g(x)-nya berada di domain f. Pada umumnya fâˆ˜g â‰  gâˆ˜f. Fungsi sepotong (piecewise) memakai rumus berbeda
pada selang berbeda.


Terdapat beberapa cara mendefinisikan fungsi pada EMT:


* 
  format nama_fungsi := rumus (fungsi numerik),


* 
  format nama_fungsi &amp;= rumus (fungsi simbolik, tetapi dapat dihitung secara numerik),


* 
  format nama_fungsi &amp;&amp;= rumus (fungsi simbolik murni, tidak dapat dihitung langsung),


* 
  fungsi sebagai program EMT.


Setiap format harus diawali dengan perintah function (bukan sebagai ekspresi). Berikut contoh-contohnya.
Fungsi pertama:


f(x)â€„=â€„2xÂ²â€…+â€…e^(sinx)


\>function f(x) := 2\*x^2+exp(sin(x)) // fungsi numerik

\>f(0), f(1), f(pi)


1


4.31977682472


20.7392088022


Penjelasan hasil:
f(0)â€„=â€„2â€…â‹…â€…0â€…+â€…eâ°â€„=â€„1;â€†f(1)â€„=â€„2â€…+â€…e^(sin1)â€„â‰ˆâ€„4,â€†3198;â€†f(Ï€)â€„=â€„2Ï€Â²â€…+â€…eâ°â€„=â€„2Ï€Â²â€…+â€…1â€„â‰ˆâ€„20,â€†7392.Sesuai hitungan
manual.


\>f(a) // tidak dapat dihitung nilainya


Variable or function a not found.


Error in:


f(a) // tidak dapat dihitung nilainya ...


Penjelasan hasil: Karena f didefinisikan secara numerik (:=) dan variabel a belum punya nilai, EMT menolak
menghitung f(a). Untuk nilai simbolik, definisikan fungsi dengan &amp;= (lihat 2.3).


Tugas dari notebook: plot kurva fungsi f.


Kode :


\>aspect(1.5); plot2d("f(x)",-4,4):


Penjelasan hasil: f(x)â€„=â€„2xÂ²â€…+â€…e^(sinx) selalu positif (karena 2xÂ²â€„â‰¥â€„0 dan e^(sinx)â€„â‰¥â€„1/e) dan simetris
mendekati parabola 2xÂ²;faktor e^(sinx) menambah riak kecil bernilai antara 0,â€†37 dan 2,72.


Berikutnya kita definisikan fungsi


$$g(x) = \sqrt{}(xÂ² - 3x)/(x + 1)$$


\>function g(x) := sqrt(x^2-3\*x)/(x+1)

\>g(3)

\>g(0)

\>g(1) // kompleks, tidak dapat dihitung oleh fungsi numerik


0


0


Floating point error!


Error in sqrt


Try "trace errors" to inspect local variables after errors.


Penjelasan hasil: Domain g adalah xÂ²â€…âˆ’â€…3xâ€„â‰¥â€„0dan xâ€„â‰ â€„â€…âˆ’â€…1, yaitu xâ€„â‰¤â€„0 atauxâ€„â‰¥â€„3 (kecuali xâ€„=â€„â€…âˆ’â€…1).
g(3)â€„=â€„g(0)â€„=â€„0 karena pembilangnya nol. Pada x = 1, nilai xÂ²â€…âˆ’â€…3xâ€„=â€„â€…âˆ’â€…2 negatif sehingga akar tidak real;
fungsi numerik EMT menghasilkan galat. Pada grafik (merah, gambar di atas) tidak ada kurva untuk 0â€„&lt;â€„xâ€„&lt;â€„3dan
ada lubang di xâ€„=â€„â€…âˆ’â€…1.


\>f(g(5)) // komposisi fungsi

\>g(f(5))

\>function h(x) := f(g(x)) // definisi komposisi fungsi

\>h(5) // sama dengan f(g(5))


2.20920171961


0.950898070639


2.20920171961


Penjelasan hasil: $g(5) = \sqrt{}10/6 \approx 0,527$sehingga
f(g(5))â€„=â€„2(0,527)Â²â€…+â€…e^(sin0,â€†527)â€„â‰ˆâ€„2,â€†2092.Â Sebaliknya g(f(5))â€„=â€„g(50,38)â€„â‰ˆâ€„0,â€†9509. Hasilnya berbeda, jadi
fâ€…âˆ˜â€…gâ€„â‰ â€„gâ€…âˆ˜â€…f.


Tugas dari notebook: plot h(x)â€„=â€„f(g(x))dan u(x)â€„=â€„g(f(x)) bersama-sama kurva f dan g dalam satu bidang
koordinat. Kodenya:


\>function u(x) := g(f(x))

\>plot2d("f(x)",-4,4,-2,30); plot2d("g(x)",\>add,color=red); ...  
\>    plot2d("h(x)",\>add,color=blue,style="--"); plot2d("u(x)",\>add,color=green,style="-."):


Penjelasan hasilâ€„:â€„h(x)â€„=â€„f(g(x))hanya ada di domain g(xâ‰¤0atauxâ‰¥3),dan nilainya mendekati f(1)â€„=â€„4,â€†32 ketika
x besar sebabg(x)â€„â†’â€„1. u(x)â€„=â€„g(f(x))ada hanya jika f(x)â€„â‰¥â€„3(karena f(x) positif sehingga syarat xÂ²â€…âˆ’â€…3xâ€„â‰¥â€„0
menjadi f â‰¥ 3), yaitu untuk |x| cukup besar, dan nilainya naik menuju 1.


\>f(0:10) // nilai-nilai f(0), f(1), ..., f(10)

\>fmap(0:10) // sama dengan f(0:10), berlaku untuk semua fungsi

\>gmap(200:210)


[1, 4.31978, 10.4826, 19.1516, 32.4692, 50.3833, 72.7562, 99.929, 130.69,


163.51, 200.58]


[1, 4.31978, 10.4826, 19.1516, 32.4692, 50.3833, 72.7562, 99.929, 130.69,


163.51, 200.58]


[0.987534, 0.987596, 0.987657, 0.987718, 0.987778, 0.987837, 0.987896, 0.987954, 0.988012, 0.988069, 0.988126]


Penjelasan hasil: Fungsi dapat dipanggil dengan vektor: hasilnya vektor nilai fungsi. fmap(...) memberi hasil
yang sama dan berlaku untuk semua fungsi (memaksa pemetaan elemen demi elemen). Nilai g(200) sampai g(210)
mendekati 1 (â‰ˆ 0,9875 sampai 0,9881), sesuai lim g(x) = 1 untuk x â†’ âˆž.


2.2 Fungsi sepotong


Misalkan akan didefinisikan fungsi


f(x)â€„=â€„xÂ³jikaxâ€„&gt;â€„0;â€†f(x)â€„=â€„xÂ²jikaxâ€„â‰¤â€„0


Fungsi ini tidak dapat didefinisikan secara "inline" dengan :=, melainkan sebagai program. Kata "map" dipakai
agar fungsi dapat menerima vektor sebagai masukan dan menghasilkan vektor; tanpa "map" fungsi hanya menerima
satu nilai.


\>function map f(x) ...  
\>  
$ if x&gt;0 then return x^3


$ else return x^2


$ endif;


$endfunction


\>f(1)

\>f(-2)

\>f(-5:5)


1


4


[25, 16, 9, 4, 1, 0, 1, 8, 27, 64, 125]


\>aspect(1.5); plot2d("f(x)",-5,5):


Penjelasan hasil: f(1)â€„=â€„1Â³â€„=â€„1dan f(âˆ’2)â€„=â€„(âˆ’2)Â²â€„=â€„4. Untuk vektor âˆ’5:5, nilai di sisi kiri adalah kuadrat
(25, 16, 9, 4, 1, 0) dan di sisi kanan adalah kubik (1, 8, 27, 64, 125). Grafiknya menyatu mulus di titik asal
(kedua cabang bernilai 0 di x = 0), tetapi di kanan naik lebih cepat (kubik) sampai 125 di x = 5, sedangkan di
kiri hanya parabola sampai 25.


2.3 Fungsi simbolik


\>function f(x) &= 2\*E^x // fungsi simbolik

\>$f(a) // nilai fungsi secara simbolik

\>f(E) // nilai fungsi berupa bilangan desimal

\>$f(E), $float(%)


2 E^x


2 e^a (tampilan rumus)


30.308524483


2 e^e = 30.30852448295852


Penjelasan hasil: Dengan &amp;=,f dapat diberi argumen simbolik (hasilnya 2e^(a)) maupun numerik
(f(e)=2e^(e)â‰ˆ30,3085). float(%) mengubah hasil simbolik terakhir menjadi bilangan desimal.


\>function g(x) &= 3\*x+1

\>function h(x) &= f(g(x)) // komposisi fungsi

\>plot2d("h(x)",-1,1):


3 x + 1


3 x + 1


2 E
Penjelasan hasil: Komposisi f(g(x))â€„=â€„2e^(3xâ€…+â€…1)diperoleh secara simbolik. Nilainya naik eksponensial dari
2eâ»Â²â€„â‰ˆâ€„0,â€†27 di xâ€„=â€„â€…âˆ’â€…1 sampai 2eâ´â€„â‰ˆâ€„109,â€†2dixâ€„=â€„1.


2.4 Latihan: fungsi dan komposisi


Berikut enam fungsi berbeda jenis, nilai-nilainya, komposisi dua fungsi, dan sebuah fungsi dua variabel.


---

No    Fungsi                       Jenis


---

1     fâ‚(x) = xÂ³ âˆ’ 2x + 1          polinom


2     fâ‚‚(x) = (x + 1)/(x âˆ’ 2)      rasional


3     fâ‚ƒ(x) = âˆš(4 âˆ’ xÂ²)            akar (setengah lingkaran)


4     fâ‚„(x) = sin x + cos 2x       trigonometri


5     fâ‚…(x) = e^{âˆ’xÂ²}              eksponensial (Gauss)


6     fâ‚†(x) = ln(xÂ² + 1)           logaritma


---

\>function f1(x) := x^3-2\*x+1; function f2(x) := (x+1)/(x-2); ...  
\>   function f3(x) := sqrt(4-x^2); function f4(x) := sin(x)+cos(2\*x); ...  
\>   function f5(x) := exp(-x^2); function f6(x) := log(x^2+1);

\>f1(-2:2), f2(3), f3(1), f4(pi/6), f5(1), f6(1)

\>f6(f5(1)), f5(f6(1)), f3(f5(1)) // komposisi


[-3, 2, 1, 0, 5]


4


1.73205080757


1


0.367879441171


0.69314718056


0.126928011043


0.618503137802


1.96587505116


Penjelasan hasil: Nilai fâ‚ pada âˆ’2, âˆ’1, 0, 1, 2 adalah âˆ’3, 2, 1, 0, 5. $fâ‚‚(3) = 4/1 = 4;fâ‚ƒ(1) = \sqrt{}3
\approx 1,732;fâ‚„(\pi/6) = 0,5 + 0,5 = 1;fâ‚…(1) = e^{- 1} \approx 0,3679;fâ‚†(1) = ln2 \approx 0,6931.$
Komposisi:fâ‚†(fâ‚…(1))â€„=â€„ln(eâ»Â¹â€¦) tidak sama dengan fâ‚…(fâ‚†(1)); yang pertama â€„=â€„ln(eâ»Â²+1)â€„â‰ˆâ€„0,â€†1269sedangkan yang
kedua =e^(âˆ’(ln2)Â²)â€„â‰ˆâ€„0,â€†6185, sehingga komposisi tidak komutatif. $fâ‚ƒ\left( fâ‚…(1) \right) = \sqrt{}\left( 4 -
e^{- 2} \right) \approx 1,9659.$


\>plot2d(["f1(x)","f4(x)","f5(x)","f6(x)"],-3,3,-3,3,color=[blue,red,green,black]):


Penjelasan hasil: Panel menunjukkan: kubik fâ‚ memotong sumbu-x tiga kali; fâ‚‚ punya asimtot tegak x = 2 dan
asimtot datar yâ€„=â€„1;fâ‚ƒ setengah lingkaran jari-jari 2;fâ‚„gelombang berperiode 2Ï€;fâ‚… lonceng; dan fâ‚† berbentuk
mangkuk yang simetris.


Fungsi dua variabel:


f(x,y)â€„=â€„xÂ²yâ€…âˆ’â€…yÂ³


\>function F(x,y) := x^2\*y-y^3

\>F(1,2), F(2,1), F(3,-1)

\>plot3d("x^2\*y-y^3",r=2,\>hue,\>spectral):


-6


3


-8


Penjelasan hasil: F(1,2)â€„=â€„2â€…âˆ’â€…8â€„=â€„â€…âˆ’â€…6;â€†F(2,1)â€„=â€„4â€…âˆ’â€…1â€„=â€„3;â€†F(3,âˆ’1)â€„=â€„â€…âˆ’â€…9â€…+â€…1â€„=â€„â€…âˆ’â€…8. Grafiknya (plot3d)
berbentuk "pelana monyet" (monkey saddle) di titik asal karena Fâ€„=â€„y(xÂ²âˆ’yÂ²)â€„=â€„y(xâˆ’y)(x+y)berubah tanda
melintasi tiga garis yâ€„=â€„0,â€†yâ€„=â€„x,â€†danyâ€„=â€„â€…âˆ’â€…x.


3.  Menghitung Limit


3.1 Landasan teori


Limit fungsi f(x) ketika x mendekati a adalah L, ditulis limf(x)â€„=â€„L, bila nilai f(x) dapat dibuat sedekat
mungkin ke L dengan mengambil x cukup dekat ke a (tetapi x â‰  a). Secara formal (Îµâ€“Î´): untuk setiap Îµâ€„&gt;â€„0 ada
Î´â€„&gt;â€„0 sehingga 0â€„&lt;â€„|xâˆ’a|â€„&lt;â€„Î´ mengakibatkan |f(x)âˆ’L|â€„&lt;â€„Îµ. Limit ada bila limit kiri dan limit kanan ada dan
sama.


* 
  Sifat : limit jumlah, selisih, hasil kali, dan hasil bagi (penyebut limit â‰  0) sama dengan jumlah,
*   selisih, hasil kali, dan hasil bagi limit-limitnya.


* 
  Bentuk tak tentu : 0/0, âˆž/âˆž, âˆž âˆ’ âˆž, 0Â·âˆž, 1^âˆž, 0â°, âˆžâ°. Diselesaikan dengan faktorisasi, merasionalkan,
*   aturan L'HÃ´pital, atau limit khusus.


* 
  Limit khususÂ â€„:â€„limsinx/xâ€„=â€„1(xâ†’0);â€†lim(1+1/x)^(x)â€„=â€„e(xâ†’âˆž);â€†lim(e^(h)âˆ’1)/hâ€„=â€„1(hâ†’0).


* 
  Limit di tak hingga menentukan asimtot datar; limit tak hingga di sebuah titik menentukan asimtot tegak.


* 
  Fungsi f kontinu di a bila lim f(x)â€„=â€„f(a).


Perhitungan limit pada EMT memakai fungsi Maxima "limit". Fungsi ini dapat memakai ekspresi atau fungsi yang
sudah didefinisikan. Nilai limit dapat dihitung pada sebarang nilai atau tak hingga (inf, minf). Limit kiri
dan kanan dihitung dengan opsi "minus" atau "plus". Hasil limit dapat berupa nilai, "und" (tak terdefinisi),
"ind" (tak tentu tetapi terbatas), atau "infinity" (tak hingga kompleks). Perhatikan cara menampilkan
perhitungan secara lengkap (showev), tidak hanya hasilnya.


3.2 Contoh-contoh limit dan penjelasannya


\>$showev('limit(sqrt(x^2-3\*x)/(x+1),x,inf))


lim_{xâ†’âˆž} âˆš(xÂ²âˆ’3x)/(x+1) = 1


Penjelasan hasil: Untuk x besar,$\sqrt{}(xÂ² - 3x) \approx |x|$dan xâ€…+â€…1â€„â‰ˆâ€„x sehingga hasil bagi mendekati 1:
asimtot datar yâ€„=â€„1 (sesuai nilai g(200) â‰ˆ 0,9875 di atas).


\>$limit((x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18),x,3)


-4/5


(bentuk lengkap) lim_{xâ†’3} (xÂ³âˆ’13xÂ²+51xâˆ’63)/(xÂ³âˆ’4xÂ²âˆ’3x+18) = âˆ’4/5


Penjelasan hasil: Di xâ€„=â€„3pembilang dan penyebut sama-sama 0 (bentuk 0/0): pembilang = (xâˆ’3)Â²(xâˆ’7)dan penyebut
=(xâˆ’3)Â²(x+2). Setelah(xâˆ’3)Â²dibuang diperoleh (xâˆ’7)/(x+2)â€„â†’â€„â€…âˆ’â€…4/5. Fungsi tidak kontinu (tidak terdefinisi) di
xâ€„=â€„3 tetapi limitnya ada; grafik memperlihatkan "lubang" di titik (3, âˆ’4/5).


\>aspect(1.5); plot2d("(x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18)",0,4); plot2d(3,-4/5,\>points,style="ow",\>add):

\>$limit(2\*x\*sin(x)/(1-cos(x)),x,0)


4


Penjelasan hasil: Dengan 1â€…âˆ’â€…cosxâ€„â‰ˆâ€„xÂ²/2dansinxâ€„â‰ˆâ€„x,â€†2xsinx/(1âˆ’cosx)â€„â‰ˆâ€„2xÂ²/(xÂ²/2)â€„=â€„4. Fungsi tidak
terdefinisi di xâ€„=â€„0 tetapi mendekati 4 (lubang pada titik (0,4)).


\>plot2d("2\*x\*sin(x)/(1-cos(x))",-pi,pi); plot2d(0,4,\>points,style="ow",\>add):

\>$limit(cot(7\*h)/cot(5\*h),h,0)


5/7


(bentuk lengkap) lim_{hâ†’0} cot(7h)/cot(5h) = 5/7


Penjelasan hasil: cotâ€†(7h)/cotâ€†(5h)â€„=â€„[tan5h/tan7h]â€„â†’â€„5h/7hâ€„=â€„5/7. Fungsi tidak terdefinisi di hâ€„=â€„0 (cot 0
tak hingga), tetapi limitnya 5/7â€„â‰ˆâ€„0,â€†7143 seperti tampak pada sumbu-y grafik (0,7143).


\>plot2d("cot(7\*x)/cot(5\*x)",-0.001,0.001); plot2d(0,5/7,\>points,style="ow",\>add):

\>$showev('limit(((x/8)^(1/3)-1)/(x-8),x,8))


lim_{xâ†’8} ((x/8)^{1/3} âˆ’ 1)/(x âˆ’ 8) = 1/24


Penjelasan hasil: Ini turunan g(x)â€„=â€„(x/8)^(1/3)dixâ€„=â€„8â€„:â€„gâ€²(x)â€„=â€„(1/3)(x/8)^(âˆ’2/3)(1/8),jadi
gâ€²(8)â€„=â€„1/24â€„â‰ˆâ€„0,â€†04167. Grafiknya (panel pertama pada gambar gabungan di bawah) menunjukkan nilai fungsi
mendekati 0,0417 di x = 8.


\>$showev('limit(1/(2\*x-1),x,0))


lim_{xâ†’0} 1/(2xâˆ’1) = âˆ’1


Penjelasan hasil: Fungsi kontinu di xâ€„=â€„0 (penyebut â€…âˆ’â€…1â€„â‰ â€„0) sehingga limit sama dengan nilai fungsi:
1/(âˆ’1)â€„=â€„â€…âˆ’â€…1.


\>$showev('limit((x^2-3\*x-10)/(x-5),x,5))


lim_{xâ†’5} (xÂ²âˆ’3xâˆ’10)/(xâˆ’5) = 7


Penjelasan hasil: Pembilang â€„=â€„(xâˆ’5)(x+2), maka hasil bagi = xâ€…+â€…2 untuk xâ€„â‰ â€„5, dan limit di 5 adalah 7.
Grafik berupa garis yâ€„=â€„xâ€…+â€…2 dengan lubang di (5, 7).


\>$showev('limit(sqrt(x^2+x)-x,x,inf))


lim_{xâ†’âˆž} (âˆš(xÂ²+x) âˆ’ x) = 1/2


Penjelasan hasil: Bentuk âˆžâ€…âˆ’â€…âˆž.Dikalikan sekawan:$\left( \sqrt{}(xÂ² + x) - x \right)\left( \sqrt{}(xÂ² + x) + x
\right)/\left( \sqrt{}(xÂ² + x) + x \right) = x/\left( \sqrt{}(xÂ² + x) + x \right) = 1/\left( \sqrt{}(1 + 1/x)
+ 1 \right) \rightarrow 1/2$. Grafik naik mendekati asimtot yâ€„=â€„0,â€†5.


\>$showev('limit(abs(x-1)/(x-1),x,1,minus))


lim_{xâ†‘1} |xâˆ’1|/(xâˆ’1) = âˆ’1


Penjelasan hasil: Untuk xâ€„&lt;â€„1,â€†|xâˆ’1|â€„=â€„â€…âˆ’â€…(xâˆ’1) sehingga hasil bagi = âˆ’1. Untuk limit dari kanan (x â†“ 1)
dipakai opsi plus: |xâˆ’1|â€„=â€„xâ€…âˆ’â€…1 sehingga hasilnya 1. Karena limit kiri (âˆ’1) â‰  limit kanan (1), limit dua sisi
di x = 1 tidak ada.


\>$showev('limit(abs(x-1)/(x-1),x,1,plus)) // latihan: limit dari kanan


lim_{xâ†“1} |xâˆ’1|/(xâˆ’1) = 1


\>$showev('limit(sin(x)/x,x,0))

\>plot2d("sin(x)/x",-pi,pi); plot2d(0,1,\>points,style="ow",\>add):


lim_{xâ†’0} sin x / x = 1
Penjelasan hasil: Limit khusus yang paling mendasar. Grafik berbentuk lonceng dengan puncak 1 di xâ€„=â€„0(lubang
di titik itu) dan memotong sumbu-x di xâ€„=â€„â€…Â±â€…Ï€.


\>$showev('limit(sin(x^3)/x,x,0))


lim_{xâ†’0} sin(xÂ³)/x = 0


Penjelasan hasil: sinâ€†(xÂ³)/xâ€„â‰ˆâ€„xÂ³/xâ€„=â€„xÂ²â€„â†’â€„0.


\>$showev('limit(log(x), x, minf))

\>$showev('limit((-2)^x,x, inf))


lim_{xâ†’âˆ’âˆž} log x = infinity


lim_{xâ†’âˆž} (âˆ’2)^x = infinity


Penjelasan hasil: log x tidak terdefinisi (kompleks) untuk xâ€„&lt;â€„0,sehingga Maxima memberi "infinity" (tak
hingga kompleks). Demikian juga (âˆ’2)^(x)berosilasi tanda dengan besar tak terbatas sehingga limit riilnya
tidak ada.


\>$showev('limit(t-sqrt(2-t),t,2,minus))

\>$showev('limit(t-sqrt(2-t),t,2,plus))

\>$showev('limit(t-sqrt(2-t),t,5,plus)) // Perhatikan hasilnya

\>plot2d("x-sqrt(2-x)",0,2):


lim_{tâ†‘2} (t âˆ’ âˆš(2âˆ’t)) = 2


lim_{tâ†“2} (t âˆ’ âˆš(2âˆ’t)) = 2


lim_{tâ†“5} (t âˆ’ âˆš(2âˆ’t)) = 5 âˆ’ âˆš3 i
Penjelasan hasil: Limit kiri di tâ€„=â€„2 adalah 2â€…âˆ’â€…0â€„=â€„2. Limit kanan juga dilaporkan 2 oleh Maxima, padahal
untuk tâ€„&gt;â€„2 nilai 2â€…âˆ’â€…t negatif sehingga akarnya tidak real; secara riil fungsi hanya ada untuk tâ€„â‰¤â€„2 (limit
sepihak dari kiri). Untuk$t = 5,\sqrt{}(2 - 5) = \sqrt{}( - 3) = \sqrt{}3i$ sehingga hasilnya bilangan
kompleks $5 - \sqrt{}3i.$ Grafik hanya ada untukxâ€„â‰¤â€„2dan menanjak mendekati 2.


\>$showev('limit((x^2-9)/(2\*x^2-5\*x-3),x,3))

\>$showev('limit((1-cos(x))/x,x,0))

\>$showev('limit((x^2+abs(x))/(x^2-abs(x)),x,0))


lim_{xâ†’3} (xÂ²âˆ’9)/(2xÂ²âˆ’5xâˆ’3) = 6/7


lim_{xâ†’0} (1âˆ’cos x)/x = 0


lim_{xâ†’0} (|x|+xÂ²)/(xÂ²âˆ’|x|) = âˆ’1


Penjelasan hasil:
(xÂ²âˆ’9)/(2xÂ²âˆ’5xâˆ’3)â€„=â€„(xâˆ’3)(x+3)/((2x+1)(xâˆ’3))â€„=â€„(x+3)/(2x+1)â€„â†’â€„6/7.(1âˆ’cosx)/xâ€„â‰ˆâ€„(xÂ²/2)/xâ€„=â€„x/2â€„â†’â€„0. Pada limit
ketiga, untuk xâ€„â‰ â€„0 kecil: (|x|+xÂ²)/(xÂ²âˆ’|x|)â€„=â€„(1+|x|)/(|x|âˆ’1)â€„â†’â€„â€…âˆ’â€…1.


\>$showev('limit((1+1/x)^x,x,inf))

\>plot2d("(1+1/x)^x",0,1000):


lim_{xâ†’âˆž} (1 + 1/x)^x = e
Penjelasan hasil: Definisi bilangan e. Grafik naik cepat lalu mendatar mendekati eâ€„â‰ˆâ€„2,â€†71828;â€†padaxâ€„=â€„1000
nilainya 2,7169.


\>$showev('limit((1+k/x)^x,x,inf))

\>$showev('limit((1+x)^(1/x),x,0))

\>$showev('limit((x/(x+k))^x,x,inf))

\>$showev('limit((E^x-E^2)/(x-2),x,2))


lim_{xâ†’âˆž} (1 + k/x)^x = e^k


lim_{xâ†’0} (1 + x)^{1/x} = e


lim_{xâ†’âˆž} (x/(x+k))^x = e^{âˆ’k}


lim_{xâ†’2} (e^x âˆ’ eÂ²)/(x âˆ’ 2) = eÂ²


Penjelasan hasil: Dengan uâ€„=â€„x/k,â€†(1+k/x)^(x)â€„=â€„[(1+1/u)^(u)]^(k)â€„â†’â€„e^(k).Limit kedua adalah bentuk
(1+x)^(1/x)â€„â†’â€„e. Yang ketiga adalah kebalikan dari(1+k/x)^(x) sehingga e^(âˆ’k). Limit terakhir adalah turunan
e^(x) di xâ€„=â€„2, yaitu eÂ²â€„â‰ˆâ€„7,â€†389.


\>$showev('limit(sin(1/x),x,0))

\>$showev('limit(sin(1/x),x,inf))

\>plot2d("sin(1/x)",-0.001,0.001):


lim_{xâ†’0} sin(1/x) = ind


lim_{xâ†’âˆž} sin(1/x) = 0
Penjelasan hasil: Ketika xâ€„â†’â€„0,â€†1/xâ€„â†’â€„âˆžsehingga sinâ€†(1/x) berosilasi cepat di antara âˆ’1 dan 1 tanpa mendekati
satu nilai: limit tidak ada (Maxima: "ind" = tak tentu tetapi terbatas). Ketika xâ€„â†’â€„âˆž,â€†1/xâ€„â†’â€„0sehingga
sinâ€†(1/x)â€„â†’â€„0. Grafik di dekat 0 terlihat sebagai pita hitam padat.


\>plot2d("((x/8)^(1/3)-1)/(x-8)",7,9); plot2d(8,1/24,\>points,style="ow",\>add):

\>plot2d("sqrt(x^2+x)-x",1,200); plot2d("\>") // menuju asimtot y=1/2


Penjelasan hasil: Pada setiap panel, kurva mendekati nilai limit yang dihitung Maxima:
panel(1/24,âˆ’1,7,1/2,0,6/7,0,âˆ’1,e,eÂ²).Panel |xâˆ’1|/(xâˆ’1)memperlihatkan dua nilai berbeda (âˆ’1 di kiri, 1 di
kanan) sehingga limitnya tidak ada; panelsinâ€†(1/x) berosilasi tak terbatas di sekitar 0.


3.3 Latihan limit


Soal (dari buku Kalkulus): hitung limit berikut dengan EMT dan konfirmasikan dengan grafik.


Soal L1: faktorisasi


% latex: Hitung $\lim_{x\to 2}\dfrac{x^2-4}{x-2}$ dan gambarlah grafiknya.


\>$showev('limit((x^2-4)/(x-2),x,2))

\>plot2d("x+2",0,4); plot2d(2,4,\>points,style="ow",\>add):


lim_{xâ†’2} (xÂ²âˆ’4)/(xâˆ’2) = 4
Penjelasan hasil: (xÂ²âˆ’4)/(xâˆ’2)â€„=â€„xâ€…+â€…2untuk xâ€„â‰ â€„2 sehingga limitnya 4. Grafik berupa garis lurus dengan lubang
di (2,4) (fungsi tidak terdefinisi di x = 2).


Soal L2: limit di tak hingga (asimtot datar)


% latex: Hitung $\lim_{x\to\infty}\dfrac{3x^2+2x}{x^2+1}$.


\>$showev('limit((3\*x^2+2\*x)/(x^2+1),x,inf))

\>plot2d("(3\*x^2+2\*x)/(x^2+1)",-15,15); plot2d("3",\>add,style="--",color=red):


lim_{xâ†’âˆž} (3xÂ²+2x)/(xÂ²+1) = 3
Penjelasan hasil: Dengan membagi pembilang dan penyebut dengan xÂ²didapat (3+2/x)/(1+1/xÂ²)â€„â†’â€„3.Grafik mendekati
garisyâ€„=â€„3 baik untuk xâ€„â†’â€„âˆž maupun xâ€„â†’â€„â€…âˆ’â€…âˆž.


Soal L3 sampai L5: limit lain


% latex: (a) $\lim_{x\to 0}\dfrac{\tan 3x}{x}$, (b) $\lim_{x\to 0^+} x\ln x$, (c) $\lim_{x\to\infty} x^{1/x}$.


\>$showev('limit(tan(3\*x)/x,x,0))

\>$showev('limit(x\*log(x),x,0,plus))

\>$showev('limit(x^(1/x),x,inf))


lim_{xâ†’0} tan(3x)/x = 3


lim_{xâ†’0âº} x log x = 0


lim_{xâ†’âˆž} x^{1/x} = 1


Penjelasan hasil: (a) tan3x/xâ€„=â€„3â€…â‹…â€…(sin3x/3x)/cos3xâ€„â†’â€„3â€…â‹…â€…1/1â€„=â€„3. (b) bentuk 0â€…â‹…â€…âˆž; dengan
xlnxâ€„=â€„lnx/(1/x)dan L'HÃ´pital diperoleh(1/x)/(âˆ’1/xÂ²)â€„=â€„â€…âˆ’â€…xâ€„â†’â€„0.(c)lnâ€†(x^(1/x))â€„=â€„(lnx)/xâ€„â†’â€„0sehingga
x^(1/x)â€„â†’â€„eâ°â€„=â€„1.


4.  Turunan Fungsi


4.1 Landasan teori


Turunan fungsi f di x didefinisikan sebagai limit hasil bagi selisih:


fâ€²(x)â€„=â€„lim_(hâ€„â†’â€„0)[f(x+h)âˆ’f(x)]/h


Secara geometri,fâ€²(a) adalah kemiringan garis singgung grafik di titik (a,f(a)); persamaan garis singgungnya
yâ€„=â€„f(a)â€…+â€…fâ€²(a)(xâˆ’a). Secara fisika, turunan adalah laju perubahan sesaat.


---

Fungsi                          Turunan


---

x^n                             n x^{nâˆ’1}


sin x, cos x                    cos x, âˆ’sin x


tan x                           secÂ² x = 1/cosÂ² x


e^x, ln x                       e^x, 1/x


arcsin x                        1/âˆš(1 âˆ’ xÂ²)


sinh x, cosh x                  cosh x, sinh x


x^x                             x^x (ln x + 1)


(f g)', (f/g)', f(g(x))'        f'g + fg', (f'g âˆ’ fg')/gÂ², f'(g(x)) g'(x) (aturan rantai)


---

Titik kritis memenuhi fâ€²(x)â€„=â€„0. Uji turunan pertama: bila fâ€² berubah dari + ke âˆ’, terdapat maksimum lokal;
dari âˆ’ ke +, minimum lokal. Uji turunan kedua: fâ€³(c)â€„&gt;â€„0 minimum, fâ€³(c)â€„&lt;â€„0 maksimum.


4.2 Turunan dengan definisi (limit)


Berikut contoh menentukan turunan dengan definisi turunan (limit).


\>$showev('limit(((x+h)^2-x^2)/h,h,0)) // turunan x^2

\>p &= expand((x+h)^2-x^2)|simplify; $p //pembilang dijabarkan dan disederhanakan

\>q &=ratsimp(p/h); $q // ekspresi yang akan dihitung limitnya disederhanakan

\>$limit(q,h,0) // nilai limit sebagai turunan


lim_{hâ†’0} ((x+h)Â²âˆ’xÂ²)/h = 2x


p = 2 h x + hÂ²


q = 2 x + h


2 x


Penjelasan hasil: Langkah manualâ€„:â€„(x+h)Â²â€…âˆ’â€…xÂ²â€„=â€„2hxâ€…+â€…hÂ²;dibagi h menjadi 2xâ€…+â€…h; ketika hâ€„â†’â€„0diperoleh 2x.
Jadi (xÂ²)â€²â€„=â€„2x.


\>$showev('limit(((x+h)^n-x^n)/h,h,0)) // turunan x^n


lim_{hâ†’0} ((x+h)^n âˆ’ x^n)/h = n x^{nâˆ’1}


Penjelasan hasil: Pertanyaan notebook: mengapa hasilnya nx^(nâ€…âˆ’â€…1)? Jawab: dengan teorema binomial(x+h)^(n)â€„=â€„
x^(n)â€…+â€…nx^(nâ€…âˆ’â€…1)hâ€…+â€…C(n,2)x^(nâ€…âˆ’â€…2)hÂ²â€…+â€…â€¦â€…+â€…h^(n).Maka((x+h)^(n)âˆ’x^(n))/hâ€„=â€„nx^(nâ€…âˆ’â€…1)â€…+â€…C(n,2)x^(nâ€…âˆ’â€…2)hâ€…+â€…
â€¦â€…+â€…h^(nâ€…âˆ’â€…1). Ketika hâ€„â†’â€„0 semua suku yang memuat hhilang sehingga sisanya nx^(nâ€…âˆ’â€…1).


\>$showev('limit((sin(x+h)-sin(x))/h,h,0)) // turunan sin(x)


lim_{hâ†’0} (sin(x+h) âˆ’ sin x)/h = cos x


Penjelasan hasil: Jawab: sinâ€†(x+h)â€„=â€„sinxcoshâ€…+â€…cosxsinh.
Maka(sin(x+h)âˆ’sinx)/hâ€„=â€„sinxâ€…â‹…â€…(coshâˆ’1)/hâ€…+â€…cosxâ€…â‹…â€…(sinh)/h. Karena(sinh)/hâ€„â†’â€„1dan
(coshâˆ’1)/hâ€„=â€„â€…âˆ’â€…(sinh/h)â€…â‹…â€…(sinh/(1+cosh))â€„â†’â€„â€…âˆ’â€…1â€…â‹…â€…0â€„=â€„0, hasilnya cosx.


\>$showev('limit((log(x+h)-log(x))/h,h,0)) // turunan log(x)


lim_{hâ†’0} (log(x+h) âˆ’ log x)/h = 1/x


Penjelasan hasil: Jawab:(ln(x+h)âˆ’lnx)/hâ€„=â€„(1/h)lnâ€†(1+h/x)â€„=â€„(1/x)â€…â‹…â€…ln(1+u)/u dengan uâ€„=â€„h/x. Dengan
uâ€„â†’â€„0,â€†ln(1+u)/uâ€„=â€„ln[(1+u)^(1/u)]â€„â†’â€„lneâ€„=â€„1 (limit khusus pada Bab 3). Jadi hasilnya 1/x.


\>$showev('limit((1/(x+h)-1/x)/h,h,0)) // turunan 1/x


lim_{hâ†’0} (1/(x+h) âˆ’ 1/x)/h = âˆ’1/xÂ²


Penjelasan hasil: 1/(x+h)â€…âˆ’â€…1/xâ€„=â€„â€…âˆ’â€…h/(x(x+h)); dibagi h menjadi â€…âˆ’â€…1/(x(x+h))â€„â†’â€„â€…âˆ’â€…1/xÂ².


4.3 Turunan e^x dan trik limit pada Maxima


\>$showev('limit((E^(x+h)-E^x)/h,h,0)) // turunan f(x)=e^x


Answering "Is x an integer?" with "integer"


... (berulang)


Maxima is asking


Is x an integer?


Use assume!


Error in:


Penjelasan hasil: Maxima bermasalah dengan limit ini dan meminta informasi tambahan (apakah x bilangan bulat).
Karena itu diperlukan trik: faktorkan lebih dahulu e^(xâ€…+â€…h)â€…âˆ’â€…e^(x)â€„=â€„e^(x)(e^(h)âˆ’1),lalu hitung limit
(e^(h)âˆ’1)/h secara terpisah.


\>$showev('limit((E^h-1)/h,h,0))

\>$showev('factor(E^(x+h)-E^x))

\>$showev('limit(factor((E^(x+h)-E^x)/h),h,0)) // turunan f(x)=e^x


lim_{hâ†’0} (e^h âˆ’ 1)/h = 1


factor(e^{x+h} âˆ’ e^x) = (e^h âˆ’ 1) e^x


(lim_{hâ†’0} (e^h âˆ’ 1)/h) e^x = e^x


Penjelasan hasil: Hasilâ€„:â€„(e^(x))â€²â€„=â€„e^(x), karenalimâ€†(e^(h)âˆ’1)/hâ€„=â€„1 (limit khusus; sama dengan turunan
e^(x)dixâ€„=â€„0).


4.4 Turunan x^x dan penggunaan asumsi


\>function f(x) &= x^x

\>$showev('limit(f(x),x,0))


x^x


lim_{xâ†’0} x^x = 1


Tugas notebook: gambar kurva yâ€„=â€„x^(x).


\>plot2d("x^x",0,3):


Penjelasan hasil: x^(x)terdefinisi untukxâ€„&gt;â€„0, nilainya mendekati 1 ketika x â†’ 0âº, turun sampai minimum
(1/e)^(1/e)â€„â‰ˆâ€„0,â€†6922 di xâ€„=â€„1/eâ€„â‰ˆâ€„0,â€†3679, lalu naik cepat melewati 1 di xâ€„=â€„1dan 27 di xâ€„=â€„3.


\>$showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x


lim_{hâ†’0} ((x+h)^{x+h} âˆ’ x^x)/h = infinity


Penjelasan hasil: Di sini Maxima juga bermasalah: tanpa informasi tanda x, hasilnya salah ("infinity").
Diperlukan asumsi nilai x.


\>&assume(x\>0); $showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x

\>&forget(x\>0) // jangan lupa, lupakan asumsi untuk kembali ke semula

\>&forget(x<0)

\>&facts()


lim_{hâ†’0} ((x+h)^{x+h} âˆ’ x^x)/h = x^x (log x + 1)


[x &gt; 0]


[x &lt; 0]


[]


Penjelasan hasil: Jawab (mengapa x^(x)(lnx+1)):misalkan yâ€„=â€„x^(x), makalnyâ€„=â€„xlnx. Turunkan kedua ruas:
yâ€²/yâ€„=â€„lnxâ€…+â€…1, sehingga yâ€²â€„=â€„x^(x)(lnx+1). Turunannya nol dilnxâ€„=â€„â€…âˆ’â€…1, yaitu xâ€„=â€„1/e, titik minimum yang
tampak pada grafik. &amp;forget menghapus asumsi sehingga &amp;facts() kembali kosong [].


4.5 Turunan fungsi invers trigonometri dan tan


\>$showev('limit((asin(x+h)-asin(x))/h,h,0)) // turunan arcsin(x)

\>$showev('limit((tan(x+h)-tan(x))/h,h,0)) // turunan tan(x)


lim_{hâ†’0} (asin(x+h) âˆ’ asin x)/h = 1/âˆš(1 âˆ’ xÂ²)


lim_{hâ†’0} (tan(x+h) âˆ’ tan x)/h = 1/cosÂ² x


Penjelasan hasil: arcsin: misalkan y = arcsin x, maka sin y = x. Turunkan: cos y Â· y' = 1, sehingga y' = 1/cos
y = 1/âˆš(1 âˆ’ sinÂ² y) = 1/âˆš(1 âˆ’ xÂ²) (cos y â‰¥ 0 pada [âˆ’Ï€/2, Ï€/2]). tan: tan x = sin x / cos x; dengan aturan
hasil bagi (cos x Â· cos x + sin x Â· sin x)/cosÂ² x = 1/cosÂ² x = secÂ² x.


\>function f(x) &= sinh(x) // definisikan f(x)=sinh(x)

\>function df(x) &= limit((f(x+h)-f(x))/h,h,0); $df(x) // df(x) = f'(x)

\>plot2d(["f(x)","df(x)"],-pi,pi,color=[blue,red]):


sinh(x)


df(x) = e^{âˆ’x} (e^{2x} + 1)/2
Penjelasan hasil: Hasil Maxima e^(âˆ’x)(e^(2x)+1)/2â€„=â€„(e^(x)+e^(âˆ’x))/2â€„=â€„coshx. Jadi (sinh x)' = cosh x. Pada
grafik, sinh x (biru) adalah fungsi ganjil yang naik; cosh x (merah) adalah fungsi genap dengan nilai minimum
1 di x = 0 dan menyinggung nilai kemiringan sinh: di x = 0 kemiringan sinh adalah 1 = cosh 0.


4.6 Turunan dengan diff dan diffc


\>function f(x) &= sin(3\*x^5+7)^2

\>diff(f,3), diffc(f,3)


sin(3 x^5 + 7)^2


1198.32948904


1198.72863721


Penjelasan hasil: Pertanyaan notebook: apa beda diff dan diffc? Keduanya menghitung turunan secara numerik di
x = 3, tetapi hasilnya berbeda pada angka desimal ketiga. Nilai eksaknya (lihat di bawah) adalah 2430 cos 736
sin 736 = 1198,7286372; diffc memberi 1198,72863721 (sesuai), sedangkan diff memberi 1198,3295 (galat â‰ˆ 0,4).
Jadi pada contoh ini diffc lebih akurat. (Untuk perbedaan algoritmanya, lihat bantuan EMT: help diff dan help
diffc; secara umum diff memakai beda hingga dan diffc langkah kompleks.)


\>$showev('diff(f(x),x))

\>$% with x=3

\>$float(%)

\>plot2d(f,0,3.1):


d/dx sinÂ²(3xâµ + 7) = 30 xâ´ cos(3xâµ + 7) sin(3xâµ + 7)


= 2430 cos 736 sin 736 (di x = 3)


= 1198.728637211748
Penjelasan hasil: Dengan aturan rantai: d/dxsinÂ²(u)â€„=â€„2sinucosuâ€…â‹…â€…uâ€² dengan uâ€„=â€„3xâµâ€…+â€…7 dan u' = 15xâ´,
sehingga 30xâ´ sin u cos u. Di x = 3: u = 736, 30Â·81 = 2430. Grafik f(x) = sinÂ²(3xâµ + 7) pada [0, 3,1]
berosilasi semakin rapat karena argumen 3xâµ + 7 tumbuh sangat cepat (pada x kecil osilasi lambat).


\>function f(x) &=5\*cos(2\*x)-2\*x\*sin(2\*x) // mendifinisikan fungsi f

\>function df(x) &=diff(f(x),x) // fd(x) = f'(x)

\>$'f(1)=f(1), $float(f(1)), $'f(2)=f(2), $float(f(2)) // nilai f(1) dan f(2)

\>xp=solve("df(x)",1,2,0) // solusi f'(x)=0 pada interval [1, 2]

\>df(xp), f(xp) // cek bahwa f'(xp)=0 dan nilai ekstrim di titik tersebut

\>plot2d(["f(x)","df(x)"],0,2\*pi,color=[blue,red]): //grafik fungsi dan turunannya


f(x) = 5 cos(2x) âˆ’ 2x sin(2x)


df(x) = (âˆ’12 sin(2x)) âˆ’ 4x cos(2x)


f(1) = 5 cos 2 âˆ’ 2 sin 2 = âˆ’0.2410081230863468


f(2) = 5 cos 4 âˆ’ 4 sin 4 = âˆ’3.899329036387075


xp = 1.35822987384


0


-5.67530133759
Penjelasan hasil: f'(x) = âˆ’10 sin 2x âˆ’ 2 sin 2x âˆ’ 4x cos 2x = âˆ’12 sin 2x âˆ’ 4x cos 2x. solve("df(x)",1,2,0)
mencari akar f'(x) = 0 pada selang [1,2] dengan tebakan awal 0: hasilnya x â‰ˆ 1,3582, dan di titik itu f' = 0
serta f â‰ˆ âˆ’5,6753, yaitu nilai minimum lokal. Pada grafik, setiap kali kurva biru mencapai "puncak" atau
"lembah", kurva merah (turunan) memotong sumbu-x: turunan nol pada titik ekstrem.


4.7 Latihan turunan


Soal D1: titik kritis dan jenis ekstrem


% latex: Tentukan titik kritis $f(x)=x^3-3x^2+2$, jenis ekstremnya, dan titik beloknya.


\>function f(x) &= x^3-3\*x^2+2; $diff(f(x),x), $solve(diff(f(x),x)=0,x), $diff(f(x),x,2)

\>plot2d(["f(x)","diff(f(x),x)"],-1.5,3.5,color=[blue,red]):


f'(x) = 3xÂ² âˆ’ 6x


x = 0 atau x = 2


f''(x) = 6x âˆ’ 6
Penjelasan hasil: fâ€²(x)â€„=â€„3x(xâˆ’2)â€„=â€„0menghasilkan x = 0 dan x = 2.fâ€³(0)â€„=â€„â€…âˆ’â€…6â€„&lt;â€„0sehingga (0, 2) maksimum
lokal; fâ€³(2)â€„=â€„6â€„&gt;â€„0 sehingga (2, âˆ’2) minimum lokal.fâ€³(x)â€„=â€„0dixâ€„=â€„1, titik belok (1, 0): kurva berubah dari
cekung ke bawah menjadi cekung ke atas.


Soal D2: ekstrem fungsi eksponensial


% latex: Tentukan ekstrem $f(x)=x\,e^{-x}$ untuk $x\ge 0$.


\>function f(x) &= x\*exp(-x); $diff(f(x),x)

\>xm=solve("diff(f(x),x)",0.5,0)

\>f(xm)


f'(x) = (1 âˆ’ x) e^{âˆ’x}


xm = 1


0.367879441171
Penjelasan hasil: fâ€²(x)â€„=â€„(1âˆ’x)e^(âˆ’x)bernilai 0 di x = 1. Untuk x &lt; 1 turunan positif (naik), untuk x &gt; 1
negatif (turun), sehingga maksimum di (1, 1/e) â‰ˆ (1; 0,3679). Grafik menanjak lalu menurun mendekati sumbu-x.


Soal D3: garis singgung


% latex: Tentukan garis singgung $y=\sin x$ di titik $x=\pi/4$ dan gambarlah.


\>x0=pi/4; m=cos(x0); c=sin(x0);

\>plot2d("sin(x)",-0.5,3.5); plot2d("c+m\*(x-x0)",\>add,style="--",color=red); plot2d(x0,c,\>points,\>add):


m = 0.707106781187


c = 0.707106781187
Penjelasan hasil: Kemiringan $m = cos(\pi/4) = \sqrt{}2/2 \approx 0,7071$ dan titik singgung $\left(
\pi/4,\sqrt{}2/2 \right).$ Garis singgung:$y = \sqrt{}2/2 + \left( \sqrt{}2/2 \right)(x - \pi/4)$. Garis
menyentuh kurva hanya di titik itu dan berada di atas kurva sebelum puncak (kurva cekung ke bawah).


Soal D4: optimasi (kotak tanpa tutup)


% latex: Dari karton persegi $12\times12$ dipotong persegi sisi $x$ di tiap sudut untuk membuat kotak tanpa
tutup.


% latex: Tentukan $x$ yang memaksimumkan volume $V(x)=x(12-2x)^2$.


\>function V(x) &= x\*(12-2\*x)^2; $diff(V(x),x), $solve(diff(V(x),x)=0,x)

\>V(2)

\>plot2d("V(x)",0,6):


V'(x) = (12 âˆ’ 2x)(12 âˆ’ 6x) â†’ x = 2 atau x = 6


128
Penjelasan hasil: Vâ€²(x)â€„=â€„(12âˆ’2x)Â²â€…âˆ’â€…4x(12âˆ’2x)â€„=â€„(12âˆ’2x)(12âˆ’6x). Akar x = 6 menghasilkan volume 0 (tidak
mungkin), sedangkan x = 2 memberi volume maksimum 2Â·8Â² = 128 satuan volume. Grafik berbentuk bukit dengan
puncak (2, 128) pada selang [0, 6].


5.  Integral


5.1 Landasan teori


Antiturunan (integral tak tentu) Fdari fmemenuhi Fâ€²(x)â€„=â€„f(x),ditulisâˆ«f(x)dxâ€„=â€„F(x)â€…+â€…C. Integral tentu
didefinisikan sebagai limit jumlah Riemann:


âˆ«â‚áµ‡f(x)dxâ€„=â€„lim_(nâ€„â†’â€„âˆž)Î£f(xáµ¢*)Î”x,â€†Î”xâ€„=â€„(bâˆ’a)/n


Teorema Dasar Kalkulus menghubungkan keduanya: bila Fâ€²â€„=â€„f maka


âˆ«â‚áµ‡f(x)dxâ€„=â€„F(b)â€…âˆ’â€…F(a)


Integral tentu dari fungsi tak negatif adalah luas daerah di bawah kurva. Beberapa fungsi (misalnya
e^(âˆ’xÂ²),â€†x^(x),â€†sinxÂ² ) tidak memiliki antiturunan elementer; integral tentunya hanya dapat dihampiri secara
numerik (aturan trapesium, Simpson, kuadratur Gauss, Romberg).


Fungsi integrate dipakai untuk integral tentu maupun tak tentu. Integral tak tentu (simbolik) dikerjakan
Maxima; integral tentu numerik memakai algoritma kuadratur EMT (misalnya integrate$("f",a,b)$dan romberg).


5.2 Integral tak tentu dan tentu sederhana


\>$showev('integrate(x^n,x))

\>$showev('integrate(1/(1+x),x))

\>$showev('integrate(1/(1+x^2),x))

\>$showev('integrate(1/sqrt(1-x^2),x))


Answering "Is n equal to -1?" with "no"


âˆ« x^n dx = x^{n+1}/(n+1)


âˆ« 1/(x+1) dx = log(x + 1)


âˆ« 1/(xÂ²+1) dx = arctan x


âˆ« 1/âˆš(1âˆ’xÂ²) dx = arcsin x


Penjelasan hasil: Maxima menanyakan "Is n equal to âˆ’1?" dan dijawab otomatis "no" karena rumus = hanya berlaku
untuk n â‰  âˆ’1 (untuk n = âˆ’1 hasilnya ln|x|). Tiga integral berikutnya adalah antiturunan baku; hasilnya dapat
diperiksa dengan menurunkannya kembali.


\>$showev('integrate(sin(x),x,0,pi))

\>plot2d("sin(x)",0,2\*pi):

\>$showev('integrate(sin(x),x,a,b))

\>$showev('integrate(x^n,x,a,b))


âˆ«â‚€^Ï€ sin x dx = 2


âˆ«â‚áµ‡ sin x dx = cos a âˆ’ cos b


Answering "Is n positive, negative or zero?" with "positive"


âˆ«â‚áµ‡ x^n dx = b^{n+1}/(n+1) âˆ’ a^{n+1}/(n+1)
Penjelasan hasil: âˆ«â‚€^(Ï€)sinxdxâ€„=â€„[â€…âˆ’â€…cosx]â‚€^(Ï€)â€„=â€„1â€…+â€…1â€„=â€„2: luas satu "bukit" sinus. Pada [Ï€, 2Ï€] kurva
berada di bawah sumbu-x sehingga integral tentunya âˆ’2 (total [0, 2Ï€] adalah 0). Rumus umumnya cos a âˆ’ cos b.


\>$showev('integrate(x^2\*sqrt(2\*x+1),x))

\>$showev('integrate(x^2\*sqrt(2\*x+1),x,0,2))

\>$ratsimp(%)


âˆ« xÂ²âˆš(2x+1) dx = (2x+1)^{7/2}/28 âˆ’ (2x+1)^{5/2}/10 + (2x+1)^{3/2}/12


âˆ«â‚€Â² xÂ²âˆš(2x+1) dx = 2Â·5^{5/2}/21 âˆ’ 2/105


= (2Â·5^{7/2} âˆ’ 2)/105


Penjelasan hasil: Dengan substitusi uâ€„=â€„2xâ€…+â€…1(x=(uâˆ’1)/2,dx=du/2), integral berubah menjadi bentuk pangkat
u^(k/2). Nilai tentunya(2â‹…5^(7/2)âˆ’2)/105â€„â‰ˆâ€„5,â€†3049 (diperiksa numerik: 5,30492).


\>$showev('integrate((sin(sqrt(x)+a)\*E^sqrt(x))/sqrt(x),x,0,pi^2))

\>$factor(%)


âˆ«â‚€^{Ï€Â²} sin(âˆšx + a) e^{âˆšx}/âˆšx dx = (âˆ’e^Ï€ âˆ’ 1) sin a + (e^Ï€ + 1) cos a


= (âˆ’e^Ï€ âˆ’ 1)(sin a âˆ’ cos a)


Penjelasan hasil: Substitusi $u = \sqrt{}x\left( dx/\sqrt{}x = 2du \right)$mengubahnya menjadi
2âˆ«â‚€^(Ï€)sinâ€†(u+a)e^(u)du, yang dapat diselesaikan dengan integral parsial. Hasilnya diringkas oleh factor
menjadi â€…âˆ’â€…(e^(Ï€)+1)(sinaâˆ’cosa).


5.3 Fungsi tanpa antiturunan elementer


\>function map f(x) &= E^(-x^2)

\>$showev('integrate(f(x),x))


E^(âˆ’xÂ²)


âˆ« e^{âˆ’xÂ²} dx = âˆšÏ€ erf(x)/2


Penjelasan hasil: Antiturunannya tidak elementer, melainkan fungsi galat (error function$)erf(x) = \left(
2/\sqrt{}\pi \right)\int â‚€^{x}e^{- tÂ²}dt.$Karena itu teorema dasar kalkulus tidak dapat dipakai langsung untuk
batas berhingga; dipakai metode numerik (rumus kuadratur).


Misalkan akan dihitungâˆ«â‚€^(Ï€)e^(âˆ’xÂ²)dx. Integral ini dihampiri dengan jumlah luas persegi panjang di bawah
kurva (jumlah Riemann kanan dengan lebar 0,1):


\>x=0:0.1:pi-0.1; plot2d(x,f(x+0.1),\>bar); plot2d("f(x)",0,pi,\>add):

\>t &= makelist(a,a,0,pi-0.1,0.1); // t sebagai list untuk menyimpan nilai-nilai x

\>fx &= makelist(f(t[i]+0.1),i,1,length(t)); // simpan nilai-nilai f(x)

\>// jangan menggunakan x sebagai list, kecuali Anda pakar Maxima!

\>0.1\*sum(f(x+0.1)) // cek langsung dengan perhitungan numerik EMT


âˆ«â‚€^Ï€ e^{âˆ’xÂ²} dx â‰ˆ 0.1Â·Î£ fx[i] = 0.8362196102528469


0.836219610253


Penjelasan hasil: Jumlah 32 persegi panjang yang masing-masing berlebar 0,1 menghampiri integral. Nilai
hampiran 0,83622; nilai sebenarnya adalah 0,886219 (integral dari 0 sampai Ï€ hampir sama dengan âˆšÏ€/2 =
0,886227 karena sisa ekornya sangat kecil). Perbedaan 0,05 timbul karena persegi panjang (jumlah kanan) berada
di bawah kurva yang menurun. Perkecil lebar subinterval (misalnya 0,001) untuk hampiran lebih baik,
sebagaimana disarankan notebook.


\>$showev('integrate(f(x),x,0,inf))


$$\int â‚€^{\infty}e^{- xÂ²}dx = \sqrt{}\pi/2$$


Penjelasan hasil: Pertanyaan notebook: tunjukkan kebenaran hasil itu. Misalkan Iâ€„=â€„âˆ«â‚€^(âˆž)e^(âˆ’xÂ²)dx.Maka
IÂ²â€„=â€„âˆ«â‚€^(âˆž)âˆ«â‚€^(âˆž)e^(âˆ’(xÂ²+yÂ²))dxdy. Dalam koordinat kutub(x=rcosÎ¸,y=rsinÎ¸,dxdy=rdrdÎ¸) pada kuadran pertama: $IÂ²
= \int â‚€^{\pi/2}\int â‚€^{\infty}e^{- rÂ²}rdrd\theta = (\pi/2) \cdot (1/2) = \pi/4.JadiI = \sqrt{}\pi/2 \approx
0,8862,$sesuai hasil Maxima. Inilah "keajaiban" yang dimaksud notebook: batas tak hingga justru dapat dihitung
eksak, sedangkan batas berhingga tidak.


\>function f(x) &= x^x

\>$showev('integrate(f(x),x,0,1))

\>x=0:0.1:1-0.01; plot2d(x,f(x+0.01),\>bar); plot2d("f(x)",0,1,\>add):

\>t &= makelist(a,a,0,1-0.01,0.01);

\>fx &= makelist(f(t[i]+0.01),i,1,length(t));


âˆ«â‚€Â¹ x^x dx tidak dapat dihitung Maxima


âˆ«â‚€Â¹ x^x dx â‰ˆ 0.01Â·Î£ fx[i] = 0.7834935879025506
Penjelasan hasil: Maxima tidak mampu menghitung âˆ«â‚€Â¹x^(x)dx. Dengan 100 persegi panjang lebar 0,01 diperoleh
0,78349. Nilai yang lebih teliti (kuadratur Gauss) adalah 0,7834305107 sehingga hampiran tersebut cukup baik
(galat sekitar 6Ã—10â»âµ). Grafik batang pada gambar hampir berimpit dengan kurva.


\>function f(x) &= sin(3\*x^5+7)^2

\>integrate(f,0,1)

\>&showev('integrate(f(x),x,0,1))

\>$showev('integrate(x\*exp(-x),x,0,1)) // Integral tentu (eksak)


0.542581176074


(hasil simbolik panjang yang memuat fungsi gamma tak lengkap, gamma_incomplete)


âˆ«â‚€Â¹ x e^{âˆ’x} dx = 1 âˆ’ 2 e^{âˆ’1}


Penjelasan hasil: Untuk f(x) = sinÂ²(3xâµ + 7), Maxima memberi bentuk eksak yang rumit dengan fungsi gamma tidak
lengkap; nilai numerik EMT adalah 0,5426 (integral dari 0 sampai 1). Sebaliknya
âˆ«â‚€Â¹xe^(âˆ’x)dxâ€„=â€„[âˆ’(x+1)e^(âˆ’x)]â‚€Â¹â€„=â€„1â€…âˆ’â€…2/eâ€„â‰ˆâ€„0,â€†2642(integral parsial).


6.  Aplikasi Integral Tentu


6.1 Luas daerah di antara dua kurva


Bila f(x) â‰¥ g(x) pada [a, b], luas daerah di antara kedua kurva adalah âˆ«â‚áµ‡[f(x)âˆ’g(x)]dx. Batas a dan b adalah
absis titik potong kedua kurva.


\>plot2d("x^3-x",-0.1,1.1); plot2d("-x^2",\>add); ...  
\>   b=solve("x^3-x+x^2",0.5); x=linspace(0,b,200); xi=flipx(x); ...  
\>   plot2d(x|xi,x^3-x|-xi^2,\>filled,style="|",fillcolor=1,\>add): // Plot daerah antara 2 kurva

\>a=solve("x^3-x+x^2",0), b=solve("x^3-x+x^2",1) // absis titik-titik potong kedua kurva

\>integrate("(-x^2)-(x^3-x)",a,b) // luas daerah yang diarsir


0


0.61803398875


0.0758191713542


\>a &= solve((-x^2)-(x^3-x),x); $a // menentukan absis titik potong kedua kurva secara eksak

\>$showev('integrate(-x^2-x^3+x,x,0,(sqrt(5)-1)/2)) // Nilai integral secara eksak

\>$float(%)


[x = (âˆ’âˆš5 âˆ’ 1)/2, x = (âˆš5 âˆ’ 1)/2, x = 0]


âˆ«â‚€^{(âˆš5âˆ’1)/2} (âˆ’xÂ³ âˆ’ xÂ² + x) dx = (13 âˆ’ 5^{3/2})/24


= 0.07581917135421037


Penjelasan hasil: Kurva y = xÂ³ âˆ’ x dan y = âˆ’xÂ² berpotongan di xÂ³ + xÂ² âˆ’ x = 0, yaitu x(xÂ² + x âˆ’ 1) = 0 dengan
akar 0, (âˆš5 âˆ’ 1)/2 â‰ˆ 0,618 (rasio emas âˆ’ 1), dan (âˆ’âˆš5 âˆ’ 1)/2. Di antara 0 dan 0,618, kurva âˆ’xÂ² berada di atas
xÂ³ âˆ’ x, sehingga luas = $\int( - xÂ² - xÂ³ + x)dx = \left( 13 - 5\sqrt{}5 \right)/24 \approx
0,07582.$Perhitungan numerik EMT (0,0758191713542) sama dengan nilai eksak.


6.2 Panjang kurva


Panjang kurva parametrik (x(t), y(t)) untuk $a \leq t \leq b:S = \int â‚áµ‡\sqrt{}\left( x'(t)Â² + y'(t)Â²
\right)dt$. Untuk kurva$y = f(x):S = \int â‚áµ‡\sqrt{}\left( 1 + f'(x)Â² \right)dx.$ Untuk kurva kutub
râ€„=â€„r(Î¸)â€„:â€„xâ€„=â€„rcosÎ¸,â€†yâ€„=â€„rsinÎ¸, lalu dipakai rumus parametrik.


Soal: hitung panjang kurva berikut dan luas daerah di dalamnya.


Î³(t)â€„=â€„(r(t)cost,r(t)sint),â€†r(t)â€„=â€„1â€…+â€…sin(3t)/2,â€†0â€„â‰¤â€„tâ€„â‰¤â€„2Ï€


\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5): // Kita gambar kurvanya terlebih dahulu

\>function r(t) &= 1+sin(3\*t)/2; $'r(t)=r(t)

\>function fx(t) &= r(t)\*cos(t); $'fx(t)=fx(t)

\>function fy(t) &= r(t)\*sin(t); $'fy(t)=fy(t)

\>function ds(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'ds(t)=ds(t)

\>$integrate(ds(x),x,0,2\*pi) //panjang (keliling) kurva

\>integrate("ds(x)",0,2\*pi)


r(t) = sin(3t)/2 + 1


fx(t) = cos t (sin(3t)/2 + 1)


fy(t) = sin t (sin(3t)/2 + 1)


ds(t) = âˆš(4 cos(6t) + 4 sin(3t) + 9)/2


(1/2) âˆ«â‚€^{2Ï€} âˆš(4 cos 6x + 4 sin 3x + 9) dx (Maxima gagal menghitung eksak)


9.0749467823


Penjelasan hasil: Kurva berbentuk daun semanggi tiga kelopak (r berubah antara 0,5 dan 1,5 dengan frekuensi
3). Elemen panjang ds(t) disederhanakan Maxima, tetapi integralnya tidak dapat dihitung eksak; dengan
integrate numerik EMT diperoleh panjang kurva 9,0749. (Luas daerahnya dapat dihitung dengan
Aâ€„=â€„Â½âˆ«rÂ²dÎ¸â€„=â€„Â½âˆ«â‚€^(2Ï€)(1+sin3Î¸/2)Â²dÎ¸â€„=â€„Â½(2Ï€+Ï€/4)â€„=â€„9Ï€/8â€„â‰ˆâ€„3,â€†5343.)


6.3 Spiral logaritmik


xâ€„=â€„e^(at)cost,â€†yâ€„=â€„e^(at)sint


\>a=0.1; plot2d("exp(a\*x)\*cos(x)","exp(a\*x)\*sin(x)",r=2,xmin=0,xmax=2\*pi):

\>&kill(a) // hapus expresi a

\>function fx(t) &= exp(a\*t)\*cos(t); function fy(t) &= exp(a\*t)\*sin(t);

\>function df(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'df(t)=df(t)

\>S &=integrate(df(t),t,0,2\*%pi); $S // panjang kurva (spiral)

\>S(a=0.1) // Panjang kurva untuk a=0.1


fx(t) = e^{at} cos t


fy(t) = e^{at} sin t


df(t) = âˆš(aÂ² + 1) e^{at}


S = âˆš(aÂ²+1) (e^{2Ï€a}/a âˆ’ 1/a)


8.78817491636
Penjelasan hasil: Spiral berputar keluar satu putaran dari (1, 0). Elemen panjang $\sqrt{}(aÂ² +
1)e^{at}$sederhana sehingga panjangnya eksak:$S = \sqrt{}(aÂ² + 1)\left( e^{2\pi a} - 1 \right)/a$. Untuk$a =
0,1:\sqrt{}1,01 \cdot \left( e^{0,2\pi} - 1 \right)/0,1 \approx 8,788.$


Soal notebook: tunjukkan bahwa keliling lingkaran berjari-jari r adalah Kâ€„=â€„2Ï€r.Jawab: lingkaran
xâ€„=â€„rcost,â€†yâ€„=â€„rsint,â€†0â€„â‰¤â€„tâ€„â‰¤â€„2Ï€.xâ€²â€„=â€„â€…âˆ’â€…rsint,â€†yâ€²â€„=â€„rcost sehingga $\sqrt{}(x'Â² + y'Â²) = r.MakaK = \int
â‚€^{2\pi}rdt = 2\pi r.$


6.4 Panjang parabola dan hampiran dengan ruas garis


\>plot2d("x^2",xmin=-1,xmax=1):

\>$showev('integrate(sqrt(1+diff(x^2,x)^2),x,-1,1))

\>$float(%)


âˆ«â‚‹â‚Â¹ âˆš(4xÂ² + 1) dx = (asinh 2 + 2âˆš5)/2


= 2.957885715089195


\>x=-1:0.2:1; y=x^2; plot2d(x,y); ...  
\>    plot2d(x,y,points=1,style="o#",add=1):

\>i=1:cols(x)-1; sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2))


2.95191957027
Penjelasan hasil: Panjang eksak parabola y = xÂ² dari x = âˆ’1 sampai 1 adalah (asinh 2 + 2âˆš5)/2 â‰ˆ 2,9579. Jumlah
panjang 10 ruas garis yang menghubungkan titik-titik pada parabola adalah 2,9519 (sedikit lebih kecil karena
ruas garis memotong "jalan pintas"). Jika jarak antartitik diperkecil (0,1; 0,05; 0,01, ...) hasilnya
mendekati nilai eksak.


6.5 Kurva dalam koordinat Kartesius implisit (folium Descartes)


xÂ³â€…+â€…yÂ³â€…âˆ’â€…3xyâ€„=â€„0


\>z &= x^3+y^3-3\*x\*y; $z

\>plot2d(z,r=2,level=0,n=100):

\>plot2d(z,a=0,b=2,c=0,d=2,level=[-10;0],n=100,contourwidth=3,style="/"):


z = yÂ³ âˆ’ 3xy + xÂ³


\>$z with y=l\*x, sol &= solve(%,x); $sol

\>function f(l) &= rhs(sol[1]); $'f(l)=f(l)

\>plot2d(&f(x),&x\*f(x),xmin=-0.5,xmax=2,a=0,b=2,c=0,d=2,r=1.5):


sol = [x = 3l/(lÂ³+1), x = 0]


f(l) = 3l/(lÂ³ + 1)
Penjelasan hasil: Dengan substitusi y = l x (garis melalui titik asal dengan kemiringan l), persamaan menjadi
xÂ³(1 + lÂ³) âˆ’ 3l xÂ² = 0 sehingga x = 3l/(1 + lÂ³) dan y = l x. Ini memberikan representasi parametrik kurva:
(f(l), lÂ·f(l)). Gambar menunjukkan "daun" di kuadran pertama (folium) serta dua cabang yang membuka ke arah
asimtot x + y + 1 = 0.


Elemen panjang kurva: $ds = \sqrt{}\left( f'(l)Â² + \left( lf'(l) + f(l) \right)Â² \right).$


\>function ds(l) &= ratsimp(sqrt(diff(f(l),l)^2+diff(l\*f(l),l)^2)); $'ds(l)=ds(l)

\>$integrate(ds(l),l,0,1)

\>2\*integrate("ds(x)",0,1)

\>2\*romberg(&ds(x),0,1)// perintah Euler lain untuk menghitung nilai hampiran integral yang sama


ds(l) = âˆš(9lâ¸ + 36lâ¶ âˆ’ 36lâµ âˆ’ 36lÂ³ + 36lÂ² + 9) / âˆš(lÂ¹Â² + 4lâ¹ + 6lâ¶ + 4lÂ³ + 1)


(Maxima tidak dapat menghitung integralnya secara eksak)


4.91748872168


4.91748872168


Penjelasan hasil: Karena daun kurva simetris terhadap garis y = x, integral cukup dihitung untuk l dari 0
sampai 1 lalu dikali 2: panjang daun â‰ˆ 4,9175. romberg (metode Romberg) memberi nilai yang sama dengan
integrate.


\>function panjangkurva(fx,fy,a,b) ...  
\>  
$ds=mxm("sqrt(diff(@fx,x)^2+diff(@fy,x)^2)");


$return romberg(ds,a,b);


$endfunction


\>panjangkurva("x","x^2",-1,1) // cek untuk menghitung panjang kurva parabola sebelumnya

\>2\*panjangkurva(mxm("f(x)"),mxm("x\*f(x)"),0,1) // cek contoh terakhir, bandingkan hasilnya!


2.95788571509


4.91748872168


Penjelasan hasil: Fungsi panjangkurva(fx,fy,a,b) memanggil Maxima untuk menurunkan fx dan fy lalu
mengintegralkan secara numerik dengan Romberg. Hasil untuk parabola (2,95788571509) sama dengan nilai eksak di
atas, dan hasil untuk folium sama dengan sebelumnya.


\>plot2d("x\*cos(x)","x\*sin(x)",xmin=0,xmax=2\*pi,square=1):

\>panjangkurva("x\*cos(x)","x\*sin(x)",0,2\*pi)


21.2562941482


\>&kill(ds,x,fx,fy)

\>function ds(fx,fy) &&= sqrt(diff(fx,x)^2+diff(fy,x)^2)

\>sol &= ds(x\*cos(x),x\*sin(x)); $sol // Kita gunakan untuk menghitung panjang kurva terakhir di atas

\>$sol | trigreduce | expand, $integrate(%,x,0,2\*pi), %()


ds(fx,fy) = sqrt(diff(fy,x)Â² + diff(fx,x)Â²)


sol = âˆš((cos x âˆ’ x sin x)Â² + (sin x + x cos x)Â²)


(asinh(2Ï€) + 2Ï€ âˆš(4Ï€Â² + 1))/2


21.2562941482


Penjelasan hasil: Spiral Archimedes r = Î¸ pada 0 â‰¤ Î¸ â‰¤ 2Ï€ berpanjang eksak $\left( asinh(2\pi) +
2\pi\sqrt{}(4\pi Â² + 1) \right)/2 \approx 21,2563,$sama dengan hasil numerik. Fungsi ds dengan &amp;&amp;= adalah
fungsi simbolik murni yang menerima ekspresi sebagai argumen.


\>plot2d("3\*x^2-1","3\*x^3-1",xmin=-1/sqrt(3),xmax=1/sqrt(3),square=1):

\>sol &= radcan(ds(3\*x^2-1,3\*x^3-1)); $sol

\>$showev('integrate(sol,x,0,1/sqrt(3))), $2\*float(%) // panjang kurva di atas


sol = 3 x âˆš(9xÂ² + 4)


6.0 âˆ«â‚€^{0.57735} x âˆš(9xÂ² + 4) dx = 2.337835372767141
Penjelasan hasil: Kurva (3xÂ² âˆ’ 1, 3xÂ³ âˆ’ 1) berbentuk "bibir" yang bertemu di titik (âˆ’1,âˆ’1). $ds =
3x\sqrt{}(9xÂ² + 4)$sehingga panjang = $2\int â‚€^{1/\sqrt{}3}3x\sqrt{}(9xÂ² + 4)dx \approx 2,3378.$


6.6 Sikloid


Sikloid adalah lintasan sebuah titik pada lingkaran jari-jari r yang berguling pada permukaan datar. Pusat
lingkaran pada saat t adalah (rt, r) dan posisi titik (mula-mula (0,0)) adalah:


(x,y)â€„=â€„(r(tâˆ’sint),r(1âˆ’cost))


\>x &= r\*(t-sin(t))

\>y &= r\*(1-cos(t))

\>ex &= x-sin(x); ey &= 1-cos(x); aspect(1);

\>plot2d(ex,ey,xmin=0,xmax=4pi,square=1); ...  
\>    plot2d("2+cos(x)","1+sin(x)",xmin=0,xmax=2pi,\>add,color=blue); ...  
\>    plot2d([2,ex(2)],[1,ey(2)],color=red,\>add); ...  
\>    plot2d(ex(2),ey(2),\>points,\>add,color=red); ...  
\>    plot2d("2pi+cos(x)","1+sin(x)",xmin=0,xmax=2pi,\>add,color=blue); ...  
\>    plot2d([2pi,ex(2pi)],[1,ey(2pi)],color=red,\>add); ...  
\>    plot2d(ex(2pi),ey(2pi),\>points,\>add,color=red):


x = r (t âˆ’ sin t)


y = r (1 âˆ’ cos t)


\>ds &= radcan(sqrt(diff(ex,x)^2+diff(ey,x)^2)); $ds=trigsimp(ds) // elemen panjang kurva sikloid

\>ds &= trigsimp(ds); $ds

\>$showev('integrate(ds,x,0,2\*pi)) // hitung panjang sikloid satu putaran penuh

\>integrate(mxm("ds"),0,2\*pi) // hitung secara numerik

\>romberg(mxm("ds"),0,2\*pi) // cara lain hitung secara numerik


âˆš(sinÂ²x + cosÂ²x âˆ’ 2 cos x + 1) = âˆš(2 âˆ’ 2 cos x)


âˆš(2 âˆ’ 2 cos x)


âˆ«â‚€^{2Ï€} âˆš(2 âˆ’ 2 cos x) dx = 8


8


8


Penjelasan hasil: Lingkaran biru adalah lingkaran saat t = 0 (sudah di bawah), Ï€/2, dan 2Ï€; titik merah adalah
posisi titik pada lingkaran. $\sqrt{}(2 - 2cost) = 2sin(t/2)$untuk 0 â‰¤ t â‰¤ 2Ï€ sehingga panjang satu busur
sikloid â€„=â€„âˆ«â‚€^(2Ï€)2sin(t/2)dtâ€„=â€„8(untukr=1),atau 8r secara umum. Ini lebih panjang daripada keliling lingkaran
2Ï€ â‰ˆ 6,28.


7.  Kurvatur (Kelengkungan) Kurva


Kelengkungan kurva diferensiabel di titik P didefinisikan melalui lingkaran oskulasi, yaitu lingkaran yang
melalui P dan paling baik memperkirakan kurva di sekitar P. Pusat dan jari-jari kelengkungan di P adalah pusat
dan jari-jari lingkaran oskulasi. Kelengkungan adalah kebalikan jari-jari kelengkungan:


Îº = 1/R


% image: Osculating.png
Penjelasan hasil: Gambar: kurva C, titik P, garis singgung (biru), lingkaran oskulasi (biru) berjari-jari R,
dan vektor R (merah) menuju pusat kelengkungan. Setiap lingkaran berjari-jari R memiliki kurvatur 1/R di
setiap titiknya.


7.1 Definisi dengan fungsi parametrik panjang kurva


Setiap kurva diferensiabel dapat dinyatakan dengan persamaan parametrik terhadap panjang kurva $s:\gamma(s) =
\left( x(s),y(s) \right)dengan\|\gamma'(s)\| = \sqrt{}\left( x'(s)Â² + y'(s)Â² \right) = 1$. Vektor singgung
satuan T(s)â€„=â€„(xâ€²(s),yâ€²(s)).Karena Tâ€…â‹…â€…Tâ€„=â€„1 (konstan), Tâ€²â€…â‹…â€…Tâ€„=â€„0, sehingga T' tegak lurus T (normal) dan
menuju pusat kurvatur. Kurvatur:


$$\kappa(s) = \| T'(s)\| = \|\gamma''(s)\| = \sqrt{}\left( x''(s)Â² + y''(s)Â² \right),R(s) = 1/\kappa(s)$$


Bilangan riil k(s)â€„=â€„â€…Â±â€…Îº(s)disebut kelengkungan bertanda.


Contoh: kurvatur lingkaran xâ€„=â€„rcost,â€†yâ€„=â€„rsint.


\>fx &= r\*cos(t); fy &=r\*sin(t);

\>&assume(t\>0,r\>0); s &=integrate(sqrt(diff(fx,t)^2+diff(fy,t)^2),t,0,t); s // panjang busur lingkaran (s)

\>&kill(s); fx &= r\*cos(s/r); fy &=r\*sin(s/r); // definisi ulang terhadap s dengan substitusi t=s/r

\>k &= trigsimp(sqrt(diff(fx,s,2)^2+diff(fy,s,2)^2)); $k // nilai kurvatur lingkaran


s = r t


k = 1/r


Penjelasan hasil: Panjang busur lingkaran adalah sâ€„=â€„rt, sehingga tâ€„=â€„s/r.Dengan
Î³(s)â€„=â€„(rcos(s/r),rsin(s/r)),â€†Î³â€³(s)â€„=â€„â€…âˆ’â€…(1/r)(cos(s/r),sin(s/r)) yang bernorma 1/r. Jadi kurvatur lingkaran
adalah 1/r (konstan), sesuai definisi.


7.2 Kurvatur kurva parametrik umum


Misalkan xâ€„=â€„x(t),â€†yâ€„=â€„y(t)terdiferensialkan dua kali. Kurvatur didefinisikan Îºâ€„=â€„dÏ†/ds, dengan Ï†sudut
kemiringan garis singgung dan s panjang kurva. KarenatanÏ†â€„=â€„yâ€²/xâ€², diperoleh secâ€†Â²Ï†â€…â‹…â€…dÏ†/dtâ€„=â€„(xâ€²yâ€³âˆ’xâ€³yâ€²)/xâ€²Â².
DengansecÂ²Ï†â€„=â€„1â€…+â€…tanÂ²Ï†â€„=â€„(xâ€²Â²+yâ€²Â²)/xâ€²Â² didapat dÏ†/dtâ€„=â€„(xâ€²yâ€³âˆ’xâ€³yâ€²)/(xâ€²Â²+yâ€²Â²).Karena$\ ds/dt = \sqrt{}(x'Â² +
y'Â²):$


Îº(t)â€„=â€„[xâ€²(t)yâ€³(t)âˆ’xâ€³(t)yâ€²(t)]/(xâ€²(t)Â²+yâ€²(t)Â²)^(3/2)


Untuk kurva kutub xâ€„=â€„r(Î¸)cosÎ¸,â€†yâ€„=â€„r(Î¸)sinÎ¸, rumus kurvaturnya (perbaikan: penyebut notebook tertulis
râ€²Â²â€…+â€…râ€²Â²;yang benar rÂ²â€…+â€…râ€²Â²):


Îº(Î¸)â€„=â€„[r(Î¸)Â²+2râ€²(Î¸)Â²âˆ’r(Î¸)râ€³(Î¸)]/(r(Î¸)Â²+râ€²(Î¸)Â²)^(3/2)


Contoh: lingkaran
xâ€„=â€„rcost,â€†yâ€„=â€„rsintâ€„:â€„xâ€²yâ€³â€…âˆ’â€…xâ€³yâ€²â€„=â€„rÂ²(sinÂ²t+cosÂ²t)â€„=â€„rÂ²dan(xâ€²Â²+yâ€²Â²)^(3/2)â€„=â€„rÂ³,â€†jadiÎºâ€„=â€„1/r. Kurva y = f(x)
dapat dinyatakan xâ€„=â€„t,â€†yâ€„=â€„f(t)(xâ€²=1,xâ€³=0) sehingga Îºâ€„=â€„fâ€³/(1+fâ€²Â²)^(3/2).


\>function f(x) &= a\*x^2+b\*x+c; $y=f(x)

\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x) // kelengkungan parabola


y = a xÂ² + b x + c


k(x) = 2a / ((2a x + b)Â² + 1)^{3/2}


Penjelasan hasil: Untuk parabola yâ€„=â€„axÂ²â€…+â€…bxâ€…+â€…c,â€†fâ€²â€„=â€„2axâ€…+â€…bdanfâ€³â€„=â€„2a sehingga kurvatur
2a/((2ax+b)Â²+1)^(3/2).Kurvatur maksimum terjadi di puncak (f' = 0), yaitu 2a.


\>function f(x) &= x^2+x+1; $y=f(x) // plot kelengkungan parabola untuk a=b=c=1

\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x)

\>plot2d(["f(x)", "k(x)"],-2,1, color=[blue,red]); plot2d("1/k(x)",-1.5,1,color=green,\>add); ...  
\>   plot2d("-1/2+1/k(-1/2)\*cos(x)","5/4+1/k(-1/2)\*sin(x)",xmin=0,xmax=2pi,\>add,color=blue):


y = xÂ² + x + 1


k(x) = 2 / ((2x + 1)Â² + 1)^{3/2}
Penjelasan hasil: Puncak parabola y = xÂ² + x + 1 berada di (âˆ’1/2, 3/4) dengan kurvatur k = 2 dan jari-jari
kelengkungan 1/k = 1/2, sehingga pusat lingkaran oskulasi adalah (âˆ’1/2, 3/4 + 1/2) = (âˆ’1/2, 5/4). Pada gambar:
kurva biru adalah parabola, kurva merah kurvatur k(x) (berpuncak 2 di x = âˆ’1/2 lalu mengecil ke 0), kurva
hijau jari-jari kelengkungan 1/k(x) (minimum 1/2 di puncak dan membesar), dan lingkaran biru berjari-jari 1/2
menyinggung parabola di puncak.


7.3 Kurvatur kurva implisit


Untuk kurva F(x,y)â€„=â€„0berlaku F_(x)dxâ€…+â€…F_(y)dyâ€„=â€„0 sehingga dy/dxâ€„=â€„â€…âˆ’â€…F_(x)/F_(y). Kurvaturnya:


Îºâ€„=â€„(F_(y)Â²F_(x)xâˆ’2F_(x)F_(y)F_(x)y+F_(x)Â²F_(y)y)/(F_(x)Â²+F_(y)Â²)^(3/2)


\>function F(x,y) &=a\*x^2+b\*x+c-y; $F(x,y)

\>Fx &= diff(F(x,y),x), Fxx &=diff(F(x,y),x,2), Fy &=diff(F(x,y),y), Fxy &=diff(diff(F(x,y),x),y), Fyy &=diff(F(x,y),y,2)

\>function k(x) &= (Fy^2\*Fxx-2\*Fx\*Fy\*Fxy+Fx^2\*Fyy)/(Fx^2+Fy^2)^(3/2); $'k(x)=k(x) // kurvatur parabola tersebut


F = âˆ’y + a xÂ² + b x + c


Fx = 2 a x + b


Fxx = 2 a


Fy = âˆ’1


Fxy = 0


Fyy = 0


k(x) = 2a / ((2a x + b)Â² + 1)^{3/2}


Penjelasan hasil: Hasilnya sama dengan kurvatur parabola yang dihitung dari persamaan y = f(x). Memang
F_(y)â€„=â€„â€…âˆ’â€…1,â€†F_(x)yâ€„=â€„F_(y)yâ€„=â€„0,sehingga rumus implisit menjadi
F_(y)Â²F_(x)x/(F_(x)Â²+F_(y)Â²)^(3/2)â€„=â€„2a/((2ax+b)Â²+1)^(3/2).


7.4 Latihan kurvatur


Soal C1: kurvatur elips


% latex: Tentukan kurvatur elips $x=3\cos t,\ y=2\sin t$ di titik $(3,0)$ dan lingkaran oskulasinya.


\>fx &= 3\*cos(t); fy &= 2\*sin(t);

\>k &= (diff(fx,t)\*diff(fy,t,2)-diff(fx,t,2)\*diff(fy,t))/(diff(fx,t)^2+diff(fy,t)^2)^(3/2); $'k(t)=k

\>k(t=0), 1/k(t=0)


k(t) = 6 / (9 sinÂ²t + 4 cosÂ²t)^{3/2}


0.75


1.33333333333
Penjelasan hasil: Dengan xâ€²â€„=â€„â€…âˆ’â€…3sint,â€†yâ€²â€„=â€„2cost,â€†xâ€³â€„=â€„â€…âˆ’â€…3cost,â€†yâ€³â€„=â€„â€…âˆ’â€…2sint:pembilang
xâ€²yâ€³â€…âˆ’â€…xâ€³yâ€²â€„=â€„6sinÂ²tâ€…+â€…6cosÂ²tâ€„=â€„6. Di t = 0: penyebut (4)^(3/2)â€„=â€„8sehingga Îº = 6/8 = 3/4 dan R = 4/3 (sama
dengan bÂ²/aâ€„=â€„4/3). Lingkaran oskulasi berpusat di (3 âˆ’ 4/3, 0) = (5/3, 0). Elips paling melengkung di ujung
sumbu mayor (Îº=a/bÂ²=0,75)dan paling landai di ujung sumbu minor (Îº=b/aÂ²=2/9â‰ˆ0,222).


Soal C2: kurvatur y = xÂ³


% latex: Tentukan kurvatur $y=x^3$ dan hitung nilainya di $x=1$.


\>function f(x) &= x^3; function k(x) &= diff(f(x),x,2)/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x)

\>k(1), 1/k(1)

\>plot2d(["f(x)","k(x)"],-1.5,2,color=[blue,red]):


k(x) = 6x / (9xâ´ + 1)^{3/2}


0.189736659610


5.27046276695
Penjelasan hasil: f' = 3xÂ² dan f'' = 6x sehingga Îº(x)â€„=â€„6x/(1+9xâ´)^(3/2).Dixâ€„=â€„1â€„:â€„6/10^(3/2)â€„â‰ˆâ€„0,â€†1897dan
jari-jari kelengkungan â‰ˆ 5,27. Kurvatur nol di x = 0 (titik belok, kurva lurus sesaat), positif untuk x &gt; 0
(cekung ke atas), negatif untuk x &lt; 0 (cekung ke bawah), dan mengecil menuju 0 untuk |x| besar.


8.  Latihan Integral dan Aplikasinya


Soal I1: jumlah Riemann


% latex: Hampiri luas di bawah $y=x^2$ pada $[0,3]$ dengan jumlah Riemann kiri dan kanan untuk
$n=10,100,1000$.


\>function f(x) := x^2; ...  
\>   for n=[10,100,1000]; dx=3/n; k=0:n-1; ...  
\>    printf("%5d %10.4f %10.4f",n,sum(f(k\*dx))\*dx,sum(f((k+1)\*dx))\*dx); end; ...  
\>   integrate("x^2",0,3)


10 7.6950 10.3950


100 8.8655 9.1354


1000 8.9865 9.0135


9
Penjelasan hasil: Jumlah kiri selalu di bawah dan jumlah kanan di atas nilai sebenarnya (9) karena xÂ² naik
pada [0, 3]. Keduanya mendekati 9 seiring n membesar: selisihnya 2,7 (n = 10), 0,27 (n = 100), dan 0,027 (n =
1000), yaitu 27/n. Nilai eksak âˆ«â‚€Â³xÂ²dxâ€„=â€„27/3â€„=â€„9.


Soal I2: luas daerah di antara dua kurva


% latex: Hitung luas daerah yang dibatasi $y=x^2$ dan $y=2x$.


\>solve("x^2-2\*x",1), solve("x^2-2\*x",3)

\>integrate("2\*x-x^2",0,2)

\>$showev('integrate(2\*x-x^2,x,0,2))


0


2


1.33333333333


âˆ«â‚€Â² (2x âˆ’ xÂ²) dx = 4/3
Penjelasan hasil: Kedua kurva berpotongan di x = 0 dan x = 2. Pada selang itu garis y = 2x berada di atas
parabola, sehinggaluasâ€„=â€„âˆ«â‚€Â²(2xâˆ’xÂ²)dxâ€„=â€„[xÂ²â€…âˆ’â€…xÂ³/3]â‚€Â²â€„=â€„4â€…âˆ’â€…8/3â€„=â€„4/3â€„â‰ˆâ€„1,â€†3333.


Soal I3: volume benda putar


% latex: Daerah di antara $y=x$ dan $y=x^2$ diputar terhadap sumbu-$x$. Hitung volumenya dengan metode cincin.


% latex: $V=\pi\int_0^1\left(x^2-x^4\right)dx=\dfrac{2\pi}{15}$.


\>pi\*integrate("x^2-x^4",0,1)

\>2\*pi/15

\>// Latihan tambahan (Bab 6): y=sqrt(x), 0<=x<=4, diputar terhadap sumbu-x

\>pi\*integrate("x",0,4), 8\*pi


0.418879020479


0.418879020479


25.1327412287


25.1327412287
Penjelasan hasil: Metode cincin: jari-jari luar y = x, jari-jari dalam
yâ€„=â€„xÂ².Vâ€„=â€„Ï€âˆ«â‚€Â¹(xÂ²âˆ’xâ´)dxâ€„=â€„Ï€(1/3âˆ’1/5)â€„=â€„2Ï€/15â€„â‰ˆâ€„0,â€†4189. Untuk y = âˆšx pada [0, 4] diputar terhadap sumbu-x
(metode cakram), Vâ€„=â€„Ï€âˆ«â‚€â´xdxâ€„=â€„8Ï€â€„â‰ˆâ€„25,â€†13. Benda putar seperti ini dapat digambar dengan plot3d(...,
rotate=1) (lihat catatan Plot 3D).


Soal I4: panjang busur


% latex: Hitung panjang kurva $y=x^{3/2}$ dari $x=0$ sampai $x=4$.


% latex: $S=\int_0^4\sqrt{1+\tfrac94 x}\,dx=\tfrac{8}{27}\left(10^{3/2}-1\right)$.


\>integrate("sqrt(1+9/4\*x)",0,4)

\>8/27\*(10^(3/2)-1)

\>panjangkurva("x","x^(3/2)",0,4)


9.07341528939


9.07341528939


9.07341528939
Penjelasan hasil: yâ€²â€„=â€„(3/2)x^(1/2)sehingga 1â€…+â€…yâ€²Â²â€„=â€„1â€…+â€…9x/4. Substitusi uâ€„=â€„1â€…+â€…9x/4
menghasilkanSâ€„=â€„(8/27)[(1+9x/4)^(3/2)]â‚€â´â€„=â€„(8/27)(10^(3/2)âˆ’1)â€„â‰ˆâ€„9,â€†0734. Tiga cara (integrate, rumus eksak,
dan fungsi panjangkurva) menghasilkan angka yang sama. Panjang ini lebih besar daripada jarak lurus dari (0,0)
ke (4,8), yaitu âˆš80 â‰ˆ 8,944.


Soal I5: integral yang tidak elementer


% latex: Hampiri $\int_0^1\sin(x^2)\,dx$, $\int_0^1 e^{x^2}\,dx$, dan $\int_0^1 x^x\,dx$.


\>integrate("sin(x^2)",0,1), integrate("exp(x^2)",0,1), integrate("x^x",0,1)

\>romberg("sin(x^2)",0,1)


0.310268301723


1.46265174591


0.78343051071


0.310268301723


Penjelasan hasil: Ketiga fungsi tidak memiliki antiturunan elementer (sinxÂ²dane^(xÂ²)berkaitan dengan integral
Fresnel dan fungsi erfi), sehingga hanya dapat dihitung numerik. Hasil integrate dan romberg sama sampai 12
angka. Nilai âˆ«â‚€Â¹x^(x)dxâ€„â‰ˆâ€„0,â€†7834305cocok dengan hampiran jumlah Riemann pada Bab 5 (0,78349).


9.  Barisan dan Deret


9.1 Landasan teori


Barisan adalah fungsi dari bilangan asli ke bilangan real: aâ‚, aâ‚‚, aâ‚ƒ, â€¦. Barisan konvergen ke L bila
limaâ‚™â€„=â€„L(nâ†’âˆž); bila tidak, barisan divergen. Deret adalah jumlah suku-suku barisan: Î£aâ‚–. Jumlah parsial
Sâ‚™â€„=â€„aâ‚â€…+â€…â€¦â€…+â€…aâ‚™; deret konvergen bila barisan jumlah parsial konvergen, dan limitnya disebut jumlah deret.


Deret geometri Î£aâ€…â‹…â€…ráµ(k=0,1,â€¦)konvergen ke a/(1 âˆ’ r) bila |r| &lt; 1, dan divergen bila |r| â‰¥ 1.


Deret harmonik Î£ 1/k divergen; deret-p Î£ 1/káµ– konvergen bila p &gt; 1 (contoh: Î£1/kÂ²â€„=â€„Ï€Â²/6).


Uji suku ke-n: bila aâ‚™ tidak menuju 0 maka deret divergen.


Barisan rekursif aâ‚™â‚Šâ‚â€„=â€„g(aâ‚™) yang konvergen ke L memenuhi L = g(L) (titik tetap).


Barisan dapat didefinisikan di EMT dengan beberapa cara: vektor beraturan (titik dua ":"); perintah "sequence"
dan rumus suku ke-n; perintah "iterate" atau "niterate"; fungsi Maxima "create_list" atau "makelist" (barisan
simbolik); fungsi biasa dengan masukan vektor; fungsi rekursif. EMT menyediakan sum (jumlah semua elemen),
cumsum (jumlah kumulatif), dan differences (selisih berturutan).


\>1:10 // barisan sederhana

\>1:2:30


[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]


[1, 3, 5, 7, 9, 11, 13, 15, 17, 19, 21, 23, 25, 27, 29]


Penjelasan hasil: a:b menghasilkan 1, 2, ..., 10; a:c:b menghasilkan barisan aritmetika dengan beda c (di sini
1, 3, 5, ..., 29: 15 bilangan ganjil).


9.2 Iterasi dan barisan


EMT menyediakan fungsi iterate("g(x)", x0, n) untuk melakukan iterasi x_(kâ€…+â€…1)â€„=â€„g(x_(k))dimulai dari xâ‚€.
Contoh pertama menunjukkan pertumbuhan nilai awal 1000 dengan laju 5% selama 10 periode:


\>q=1.05; iterate("x\*q",1000,n=10)'


1000


1050


1102.5


1157.63


1215.51


1276.28


1340.1


1407.1


1477.46


1551.33


1628.89


Penjelasan hasil: Barisan geometri: setiap suku adalah 1,05 kali suku sebelumnya, atau 1000Â·1,05â¿. Setelah 10
periode nilainya 1628,89 (bunga majemuk).


Contoh berikutnya memperlihatkan bahaya menabung di bank: bunga tabungan 6% per tahun atau 0,5% per bulan
dipotong pajak 20%, dan biaya administrasi 10000 per bulan. Tabungan 1 juta yang tidak diambil akan habis
sekitar 10 tahun.


\>r=0.005; plot2d(iterate("(1+0.8\*r)\*x-10000",1000000,n=130)):


Penjelasan hasil: Setiap bulan saldo x menjadi (1 + 0,8Â·0,005)x âˆ’ 10000 = 1,004x âˆ’ 10000. Karena bunga bulanan
(0,004 Ã— 1.000.000 = 4000) lebih kecil dari biaya 10000, saldo menurun dan makin cepat; setelah sekitar 130
bulan (Â± 10 tahun) saldo habis.


\>$solve(0.8\*r\*A-a,A), $% with [r=0.005, a=10]

\>function saldo(x,r,a) := round((1+0.8\*r)\*x-a,2);

\>iterate({{"saldo",0.005,10}},1000,n=6)

\>iterate({{"saldo",0.005,10}},2000,n=6)

\>iterate({{"saldo",0.005,10}},2500,n=6)

\>iterate({{"saldo",0.005,10}},3000,n=6)


A = 0.8... â†’ [A = 2500.0]


[1000, 994, 987.98, 981.93, 975.86, 969.76, 963.64]


[2000, 1998, 1995.99, 1993.97, 1991.95, 1989.92, 1987.88]


[2500, 2500, 2500, 2500, 2500, 2500, 2500]


[3000, 3002, 3004.01, 3006.03, 3008.05, 3010.08, 3012.12]


Penjelasan hasil: Saldo tetap bila 0,8 r A = a, yaitu A = a/(0,8 r) = 10/(0,004) = 2500 (ribu rupiah, yaitu
2,5 juta): inilah titik tetap iterasi. Tabungan di bawah 2,5 juta lama-kelamaan berkurang meskipun tidak ada
penarikan; tabungan di atas 2,5 juta bertambah. Jawaban soal notebook "tabungan minimal agar tidak habis": 2,5
juta untuk bunga dan biaya tersebut.


9.3 Barisan Fibonacci


xâ‚™â€„=â€„xâ‚™â‚‹â‚â€…+â€…xâ‚™â‚‹â‚‚,â€†xâ‚â€„=â€„1,â€†xâ‚‚â€„=â€„1


\>sequence("x[n-1]+x[n-2]",[1,1],15)

\>$'(1+sqrt(5))/2=float((1+sqrt(5))/2)

\>plot2d(sequence("x[n-1]+x[n-2]",[1,1],250)^(1/(1:250))):

\>x=ones(500); for k=3 to 500; x[k]=x[k-1]+x[k-2]; end;

\>sequence("sum(x)",1,10)


[1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, 377, 610]


(âˆš5 + 1)/2 = 1.618033988749895


[1, 1, 2, 4, 8, 16, 32, 64, 128, 256]
Penjelasan hasil: Akar pangkat ke-n dari suku ke-n Fibonacci konvergen ke bilangan emas $\varphi = \left( 1 +
\sqrt{}5 \right)/2 \approx 1,618$(grafik naik dari 1 dan mendatar di 1,618). Barisan yang sama dapat
dihasilkan dengan loop. Pada sequence("sum(x)",1,10), tiap suku adalah jumlah semua suku sebelumnya sehingga
suku ke-n sama dengan2^(nâ€…âˆ’â€…2) untuk n â‰¥ 2.


9.4 Barisan vektor dan matriks


xâ‚™â€„=â€„Aâ€…â‹…â€…xâ‚™â‚‹â‚,â€†Aâ€„=â€„[11;â€†12]


\>A=[1,1;1,2]; function suku(x,n) := A.x[,n-1]

\>sequence("suku",[1;1],6)

\>sequence("matrixpower(A,n).[1;1]",1,6)


1 2 5 13 34 89


1 3 8 21 55 144


1 5 13 34 89 233


1 8 21 55 144 377


Penjelasan hasil: Setiap suku adalah vektor 2 x 1. Hasil kedua memakai perpangkatan matriks xâ‚™â€„=â€„A^(nâ€…âˆ’â€…1)xâ‚
(lebih cepat, hanya â‰ˆ logâ‚‚ n perkalian matriks) dan menghasilkan baris yang sama bergeser satu suku: komponen-
komponennya adalah bilangan Fibonacci berindeks ganjil dan genap.


9.5 Spiral Theodorus


Spiral Theodorus (spiral segitiga siku-siku) dapat digambar secara rekursif dengan


$$xâ‚™ = \left( 1 + i/\sqrt{}(n - 1) \right)xâ‚™â‚‹â‚,xâ‚ = 1$$


\>function g(n) := 1+I/sqrt(n)

\>x=sequence("g(n-1)\*x[n-1]",1,17); plot2d(x,r=3.5); textbox(latex("Spiral\\ Theodorus"),0.4):

\>for i=1:cols(x); plot2d([0,x[i]],\>add); end:

\>function gstep (v) ...  
\>  
$w=[-v[2];v[1]];


$return v+w/norm(w);


$endfunction


\>x=iterate("gstep",[1;0],16); plot2d(x[1],x[2],r=3.5,\>points):


Penjelasan hasil: Setiap kali, titik baru diperoleh dari titik sebelumnya dengan menambah vektor tegak lurus
yang panjangnya 1; akibatnya sisi miring segitiga ke-n adalah âˆšn (gambar pertama menampilkan rujukan 1, âˆš2,
âˆš3, ..., âˆš17). Titik 0 dihubungkan dengan titik-titik kompleks sehingga terbentuk 16 segitiga siku-siku
berpusat di asal. Versi vektor (gstep) menghasilkan titik yang sama tanpa bilangan kompleks.


9.6 Kekonvergenan


Terkadang kita ingin melakukan iterasi sampai konvergen. Apabila iterasi tidak konvergen setelah ditunggu
lama, tekan [ESC].


\>iterate("cos(x)",1) // iterasi x(n+1)=cos(x(n)), dengan x(0)=1.

\>hasil := iterate("cos(x)",~1,2~) //iterasi pada interval awal (1, 2)

\>h=expand(hasil,100), cos(h) << h


0.739085133216


~0.739085133211,0.7390851332133~


~0.73908513309,0.73908513333~


1


Penjelasan hasil: Iterasi xâ‚™â‚Šâ‚ = cos xâ‚™ konvergen ke penyelesaian x = cos x yaitu x â‰ˆ 0,739085133216 (titik
tetap fungsi cosinus). Iterasi interval menghasilkan interval sangat sempit yang memuat akar; "cos(h) &lt;&lt; h"
bernilai 1 (benar) yang menunjukkan cos(h) berada di dalam h, yakni h memuat akar.


\>function f(x) := (x+2/x)/2

\>iterate("f",2), sqrt(2)

\>iterate("f",2,5)

\>niterate("f",~1,2~,5)

\>function s(x) := ieval("(x+2/x)/2",x,10)

\>iterate("s",~1,2~)


1.41421356237


1.41421356237


[2, 1.5, 1.41667, 1.41422, 1.41421, 1.41421]


[ ~1,2~, ~1,2~, ~1,2~, ~1,2~, ~1,2~, ~1,2~ ]


~1.41421356236,1.41421356239~


Penjelasan hasil: f(x) = (x + 2/x)/2 adalah iterasi Newton untuk xÂ² = 2 (metode Babilonia); konvergen
kuadratik ke âˆš2 = 1,41421356237 hanya dalam 5 iterasi. Iterasi interval langsung ke interval awal tidak
menyempit karena aritmetika interval terlalu longgar; dengan ieval (membagi interval menjadi 10 bagian)
diperoleh interval sempit ~1,41421356236; 1,41421356239~ yang memuat âˆš2.


\>function g(x) := [(x[1]+x[2])/2;sqrt(x[1]\*x[2])]

\>iterate("g",[1;5])

\>iterate("g",[1;5],4)

\>iterate("g",[~1~;~5~],4)


2.60401


2.60401


1 3 2.61803 2.60403 2.60401


5 2.23607 2.59002 2.60399 2.60401


Interval 2 x 5 matrix ...


Penjelasan hasil: Iterasi $(a,b) \rightarrow \left( (a + b)/2,\sqrt{}(ab) \right)$(rata-rata aritmetika dan
geometri) konvergen sangat cepat ke rata-rata aritmetika-geometri (AGM) dari 1 dan 5, yaitu 2,60401 (empat
iterasi sudah mencapai 5 angka). Iterasi pada interval tetap stabil tetapi tidak mengungkap bahwa limitnya
berada pada nilai tertentu.


\>iterate("sqrt(x)",2,10)

\>steffenson("sqrt(x)",2,10)


[2, 1.41421, 1.18921, 1.09051, 1.04427, 1.0219, 1.01089, 1.00543, 1.00271, 1.00135, 1.00068]


[1.04888, 1.00028, 1, 1]


Penjelasan hasil: Iterasi xâ‚™â‚Šâ‚ = âˆšxâ‚™ konvergen ke 1 tetapi sangat lambat (galatnya hanya separuh pada tiap
langkah; setelah 10 langkah masih 1,00068). Percepatan Steffensen mempercepat: hanya 3 langkah sudah
menghasilkan 1.


9.7 Iterasi dengan loop


\>x=2; repeat x=(x+2/x)/2; until x^2~=2; end; x,

\>v=[1]; for i=2 to 8; v=v|(v[i-1]\*i); end; v,

\>v=ones(1,100); for i=2 to cols(v); v[i]=v[i-1]\*i; end; ...  
\>   plot2d(v,logplot=1); textbox(latex(&log(n)),x=0.5):

\>A =[0.5,0.2;0.7,0.1]; b=[2;2]; ...  
\>   x=[1;1]; repeat xnew=A.x-b; until all(xnew~=x); x=xnew; end; ...  
\>   x,


1.41421356237


[1, 2, 6, 24, 120, 720, 5040, 40320]


-7.09677


-7.74194
Penjelasan hasil: Loop repeat ... until menghitung âˆš2 dengan iterasi Newton sampai xÂ² â‰ˆ 2. Tanda "|"
menggabungkan hasil sehingga vektor berisi faktorial 1!, ..., 8! (40320). Plot v dengan logplot=1 (sumbu-y
logaritmik) memperlihatkan 100!â€„â‰ˆâ€„9,â€†3â€…Ã—â€…10Â¹âµâ·yang tumbuh superlinear pada skala log. Iterasi terakhir
menyelesaikan sistem xâ€„=â€„Axâ€…âˆ’â€…bdengan titik tetap xâ€„=â€„(âˆ’7,09677;âˆ’7,74194),â€†yaitu(Iâˆ’A)xâ€„=â€„â€…âˆ’â€…b.


9.8 Iterasi di dalam fungsi


\>function map hiter(f$,x0) ...  
\>  
$x=x0;


$maxiter=0;


$repeat


$ xnew=f$(x);


$ maxiter=maxiter+1;


$ until xnew~=x;


$ x=xnew;


$end;


$return maxiter;


$endfunction


\>hiter("(x+2/x)/2",2)

\>x=1.5:0.1:10; hasil=hiter("(x+2/x)/2",x); ...  
\>    plot2d(x,hasil):

\>hasil[1:10]

\>x[nonzeros(differences(hasil))]


5


[4, 5, 5, 5, 5, 5, 6, 6, 6, 6]


[1.5, 2, 3.4, 6.6]
Penjelasan hasil: hiter menghitung banyak iterasi sampai konvergen. Mulai dari 2, diperlukan 5 iterasi. Karena
memakai "map", nilai awal dapat berupa vektor: grafik tangga menunjukkan banyak iterasi naik dari 4 sampai 8
bila nilai awal makin besar. Banyak iterasi bertambah tepat di nilai awal 1,5, 2, 3,4, dan 6,6.


\>p &= x^3-1; newton &= x-p/diff(p,x); $newton

\>function iterasi(f$,x,n=10) ...  
\>  
$loop 1 to n; x=f$(x); end;


$return x;


$endfunction


\>r=1.5; x=linspace(-r,r,501); Z=x+I\*x'; W=iterasi(newton,Z);

\>z=&solve(p)()

\>C=rgb(max(abs(W-z[1]),1),max(abs(W-z[2]),1),max(abs(W-z[3]),1)); ...  
\>    plot2d(none,-r,r,-r,r); plotrgb(C):


newton = x âˆ’ (xÂ³ âˆ’ 1)/(3xÂ²)


[ -0.5+0.866025i, -0.5-0.866025i, 1+0i ]
Penjelasan hasil: Metode Newton pada polinom kompleks p(z)â€„=â€„zÂ³â€…âˆ’â€…1: iterasizâ€„â†â€„zâ€…âˆ’â€…(zÂ³âˆ’1)/(3zÂ²)dari tiap
titik awal pada grid 501 x 501 di bidang kompleks, 10 kali. Tiga akar adalah akar pangkat tiga dari 1: 1 dan
âˆ’0,5 Â± 0,866i. Gambar mewarnai tiap titik awal menurut akar tujuan (merah, hijau, biru): batas daerahnya
berbentuk fraktal Newton.


9.9 Iterasi simbolik


\>&powerdisp:true // untuk menampilkan deret pangkat mulai dari suku berpangkat terkecil

\>deret &= makelist(taylor(exp(x),x,0,k),k,1,3); $deret // barisan deret Taylor untuk e^x

\>plot2d("exp(x)",0,3); // plot fungsi aslinya, e^x

\>plot2d(mxm2str("deret"),\>add,color=4:6): // plot ketiga deret taylor hampiran

\>$deret[3]

\>plot2d(["exp(x)",&deret[1],&deret[2],&deret[3]],0,3,color=1:4):


deret = [1 + x, 1 + x + xÂ²/2, 1 + x + xÂ²/2 + xÂ³/6]


1 + x + xÂ²/2 + xÂ³/6
Penjelasan hasil: makelist menghasilkan barisan ekspresi simbolik: deret Taylor e^(x) berderajat 1, 2, 3.
mxm2str mengubahnya menjadi vektor string yang dapat digambar. Pada [0, 3], tiga polinom (Tâ‚ = 1 + x, Tâ‚‚, Tâ‚ƒ)
semakin mendekati e^x (kurva hitam): di xâ€„=â€„3,â€†eÂ³â€„â‰ˆâ€„20,â€†09 sedangkan Tâ‚ = 4, Tâ‚‚ = 8,5, Tâ‚ƒ = 13. Semakin tinggi
derajatnya, semakin dekat.


\>$sum(sin(k\*x)/k,k,1,5)

\>plot2d(&sum(sin((2\*k+1)\*x)/(2\*k+1),k,0,20),0,2pi):

\>x=linspace(0,2pi,1000); k=1:100; y=sum(sin(k\*x')/k)'; plot2d(x,y):


sin x + sin(2x)/2 + sin(3x)/3 + sin(4x)/4 + sin(5x)/5
Penjelasan hasil: Jumlah Î£sin((2k+1)x)/(2k+1)dengan k = 0 sampai 20 menghampiri gelombang persegi (square
wave) bernilai Â± Ï€/4 â‰ˆ 0,785, dengan "overshoot" di sekitar loncatan (fenomena Gibbs). Jumlah Î£sin(kx)/k (k =
1 sampai 100) menghampiri gelombang gigi gergaji (Ï€ âˆ’ x)/2 pada (0, 2Ï€). Keduanya adalah deret Fourier.


9.10 Tabel fungsi dan deret simbolik


\>mxmtable("diffat(x^x,x=1,n)","n",1,8,frac=1);


1


2


3


8


10


54


-42


944
Penjelasan hasil: mxmtable menampilkan dan menggambar barisan turunan ke-n dari x^(x)di x = 1 untuk n = 1,
..., 8: 1, 2, 3, 8, 10, 54, âˆ’42, 944. Turunan pertama x^x (ln x + 1) di x = 1 adalah 1; turunan kedua 2, dan
seterusnya. Nilai bergerak tak beraturan sehingga grafiknya berupa titik-titik tersebar.


\>$'sum(k, k, 1, n) = factor(ev(sum(k, k, 1, n),simpsum=true)) // simpsum: menghitung deret secara simbolik

\>$'sum(1/(3^k+k), k, 0, inf) = factor(ev(sum(1/(3^k+k), k, 0, inf),simpsum=true))

\>$'sum(1/x^2, x, 1, inf)= ev(sum(1/x^2, x, 1, inf),simpsum=true)

\>$'sum((-1)^(k-1)/k, k, 1, inf) = factor(ev(sum((-1)^(x-1)/x, x, 1, inf),simpsum=true))

\>$'sum((-1)^k/(2\*k-1), k, 1, inf) = factor(ev(sum((-1)^k/(2\*k-1), k, 1, inf),simpsum=true))

\>$ev(sum(1/n!, n, 0, inf),simpsum=true)


Î£_{k=1}^{n} k = n(n + 1)/2


Î£_{k=0}^{âˆž} 1/(3^k + k) = (tidak dihitung; hasil sama dengan masukan)


Î£_{x=1}^{âˆž} 1/xÂ² = Ï€Â²/6


Î£ (âˆ’1)^{kâˆ’1}/k = (gagal; hasil tidak dihitung)


Î£ (âˆ’1)^k/(2kâˆ’1) = (gagal; tidak dihitung)


Î£_{n=0}^{âˆž} 1/n! = (gagal; seharusnya e)


Penjelasan hasil: Maxima berhasil menghitung deret aritmetika (rumus Gauss n(n+1)/2) dan deret-p dengan p = 2
(Euler: Ï€Â²/6). Untuk beberapa deret ia gagal (hasil tidak dihitung): Î£ 1/(3^k + k), deret harmonik berganti
tanda Î£(âˆ’1)^(kâ€…âˆ’â€…1)/k(nilai sebenarnya ln2), deret Leibniz Î£(âˆ’1)^(k)/(2kâˆ’1) (nilai sebenarnya âˆ’Ï€/4), dan Î£
1/n! (nilai sebenarnya e). Hasil yang benar tersebut dapat dihampiri secara numerik dengan menjumlahkan banyak
suku.


\>&assume(abs(x)<1); $'sum(a\*x^k, k, 0, inf)=ev(sum(a\*x^k, k, 0, inf),simpsum=true), &forget(abs(x)<1);

\>$'sum(x^k/k!,k,0,inf)=ev(sum(x^k/k!,k,0,inf),simpsum=true)

\>$limit(sum(x^k/k!,k,0,n),n,inf)

\>function d(n) &= sum(1/(k^2-k),k,2,n); $'d(n)=d(n)

\>$d(10)=ev(d(10),simpsum=true)

\>$d(100)=ev(d(100),simpsum=true)


a Î£ x^k = a/(1 âˆ’ x) (dengan asumsi |x| &lt; 1)


Î£ x^k/k! = (tidak dihitung)


lim_{nâ†’âˆž} Î£_{k=0}^{n} x^k/k! = (tidak dihitung)


d(n) = Î£_{k=2}^{n} 1/(kÂ² âˆ’ k)


d(10) = 9/10


d(100) = 99/100


Penjelasan hasil: Deret geometri tak hingga aâ€…â‹…â€…Î£xáµâ€„=â€„a/(1âˆ’x)hanya berlaku bila |x| &lt; 1 sehingga perlu asumsi.
Deret e^x = Î£ x^k/k! tidak dihitung Maxima. Deret teleskopik Î£_(kâ€„=â€„2)^(n)1/(kÂ²âˆ’k)â€„=â€„Î£(1/(kâˆ’1)âˆ’1/k)â€„=â€„1â€…âˆ’â€…1/n,
sehingga d(10) = 9/10, d(100) = 99/100 dan limitnya 1 (untuk nâ€„â†’â€„âˆž).


9.11 Latihan barisan dan deret


Soal S1: barisan yang konvergen ke e


% latex: Hitung beberapa suku barisan $a_n=\left(1+\tfrac1n\right)^n$ dan tentukan limitnya.


\>n=[1,10,100,1000,10^6]; (1+1/n)^n


[2, 2.59374, 2.70481, 2.71692, 2.71828]


Penjelasan hasil: Suku-sukunya naik dan mendekati e â‰ˆ 2,7182818 (barisan naik dan terbatas atas oleh 3,
sehingga konvergen). Pada n = 10â¶ hasilnya 2,71828 sampai lima angka.


Soal S2: deret geometri


% latex: Tentukan jumlah $\sum_{k=0}^{\infty}\left(\tfrac12\right)^k$ dan gambarlah jumlah parsialnya.


\>cumsum(0.5^(0:14))

\>$'sum((1/2)^k,k,0,inf)=ev(sum((1/2)^k,k,0,inf),simpsum=true)


[1, 1.5, 1.75, 1.875, 1.9375, ... , 1.99994]


Î£ (1/2)^k = 2
Penjelasan hasil: Rasiorâ€„=â€„1/2,â€†|r|â€„&lt;â€„1, sehingga jumlah deret = 1/(1âˆ’1/2)â€„=â€„2. Jumlah parsial Sâ‚™â€„=â€„2â€…âˆ’â€…(1/2)â¿
mendekati 2 dari bawah (1; 1,5; 1,75; 1,875; ...), seperti tampak pada grafik yang mendatar di 2.


Soal S3: deret harmonik divergen


% latex: Tunjukkan bahwa deret harmonik $\sum 1/k$ divergen: hitung $H_n$ untuk $n=1000$.


\>H=cumsum(1/(1:1000)); H[1000]

\>log(1000)+0.5772156649


7.48547086055


7.48547086055


Penjelasan hasil: Jumlah parsial Hâ‚â‚€â‚€â‚€ = 7,4855 dan H_n â‰ˆ ln n + Î³ (Î³ â‰ˆ 0,5772, konstanta Eulerâ€“Mascheroni).
Karena lnnâ€„â†’â€„âˆž,H_n tak terbatas (divergen), meskipun suku 1/k â†’ 0. Grafik H_n naik lambat tanpa batas.
(Catatan: ln 1000 + Î³ = 7,4855; nilai yang tampak sama karena galat O(1/2n) = 0,0005.)
Soal S4: deret Taylor sin x


% latex: $\sin x=x-\tfrac{x^3}{6}+\tfrac{x^5}{120}-\tfrac{x^7}{5040}+\cdots$. Gambarlah pendekatan Taylor orde
1, 3, 5, 7.


\>$taylor(sin(x),x,0,7)

\>plot2d(["sin(x)","x","x-x^3/6","x-x^3/6+x^5/120","x-x^3/6+x^5/120-x^7/5040"],-2\*pi,2\*pi,-2,2):


sin x â‰ˆ x âˆ’ xÂ³/6 + xâµ/120 âˆ’ xâ·/5040
Penjelasan hasil: Polinom Taylor hanya cocok dengan sin x di sekitar x = 0. Semakin tinggi derajatnya, semakin
lebar selang yang berimpit: Tâ‚‡ hampir berimpit dengan sin x sampai |x| â‰ˆ 3,5, sedangkan Tâ‚ = x hanya cocok
untuk |x| kecil. Di luar selang itu polinom menyimpang ke â€…Â±â€…âˆž.


% latex: Cari akar $x^3-x-2=0$ dengan iterasi Newton $x_{n+1}=x_n-\dfrac{x_n^3-x_n-2}{3x_n^2-1}$, $x_0=1{,}5$.


\>function nw(x) := x-(x^3-x-2)/(3\*x^2-1)

\>iterate("nw",1.5,5)

\>solve("x^3-x-2",1.5)


[1.5, 1.52174, 1.52138, 1.52138, 1.52138, 1.52138]


1.52137970680


Penjelasan hasil: Iterasi Newton konvergen cepat (kuadratik): 1,5 â†’ 1,52174 â†’ 1,521380 â†’ 1,5213797068 (sudah
stabil pada 10 angka setelah 3 langkah). Akarnya x â‰ˆ 1,5213797068, sama dengan hasil solve.


10. Deret Taylor


Deret Taylor suatu fungsi f yang diferensiabel sampai tak hingga di sekitar x = a adalah


f(x)â€„=â€„Î£_(kâ€„=â€„0)^(âˆž)f^((k))(a)(xâˆ’a)^(k)/k!


Jika a = 0 deretnya disebut deret Maclaurin. Contoh yang penting: e^(x)â€„=â€„Î£x^(k)/k!, sinxâ€„=â€„Î£(âˆ’1)^(k)x^(2kâ€…+â€…1
)/(2k+1)!,â€†cosxâ€„=â€„Î£(âˆ’1)^(k)x^(2k)/(2k)!,â€†ln(1+x)â€„=â€„Î£(âˆ’1)^(kâ€…âˆ’â€…1)x^(k)/k(|x|&lt;1),â€†1/(1âˆ’x)â€„=â€„Î£x^(k)(|x|&lt;1).


\>$'e^x =taylor(exp(x),x,0,10) // deret Taylor e^x di sekitar x=0, sampai suku ke-11

\>$'log(x)=taylor(log(x),x,1,10)// deret log(x) di sekitar x=1


e^x = 1 + x + xÂ²/2 + xÂ³/6 + xâ´/24 + xâµ/120 + xâ¶/720 + xâ·/5040 + xâ¸/40320 + xâ¹/362880 + xÂ¹â°/3628800


log x = âˆ’1 âˆ’ (xâˆ’1)Â²/2 + (xâˆ’1)Â³/3 âˆ’ (xâˆ’1)â´/4 + ... âˆ’ (xâˆ’1)^{10}/10 + x


Penjelasan hasil: Koefisien e^(x) adalah 1/k! (turunan e^(x) di 0 selalu 1). Untuk ln x di sekitar x = 1:
lnxâ€„=â€„(xâˆ’1)â€…âˆ’â€…(xâˆ’1)Â²/2â€…+â€…(xâˆ’1)Â³/3â€…âˆ’â€….... Keluaran Maxima menuliskan suku-sukunya sebagai âˆ’1 âˆ’ (xâˆ’1)Â²/2 + ... +
x, yaitu suku (x âˆ’ 1) diperluas menjadi x âˆ’ 1 dan konstanta âˆ’1 dipisah; jumlah (âˆ’1)â€…+â€…xâ€„=â€„xâ€…âˆ’â€…1adalah suku
linear. Radius kekonvergenan deret lnx di sekitar 1 adalah 1 (0 &lt; x â‰¤ 2).


11. Ringkasan


Fungsi didefinisikan dengan â€„:â€„=,&amp;=,&amp;&amp;=,atau sebagai program (kata "map" agar menerima vektor); komposisi
f(g(x)) langsung dapat ditulis. Limit, turunan, integral, dan deret eksak dikerjakan Maxima (limit, diff,
integrate, taylor, sum); integral numerik dengan integrate("f",a,b) atau romberg. Banyak limit bentuk 0/0
diselesaikan dengan faktorisasi atau limit khusus (sinx/x,(1+1/x)^(x),(e^(h)âˆ’1)/h).Maxima kadang memerlukan
asumsi (&amp;assume) atau trik penyederhanaan. Aplikasi integral tentu: luas di antara kurva, volume benda putar
Vâ€„=â€„Ï€âˆ«fÂ²,panjang kurva $S = \int\sqrt{}(1 + f'Â²)dx$atau $\int\sqrt{}(x'Â² + y'Â²)dt$, dan kurvatur Îº. Barisan
dan iterasi (iterate, sequence, loop) memungkinkan eksplorasi kekonvergenan, titik tetap, metode Newton, dan
fraktal.


