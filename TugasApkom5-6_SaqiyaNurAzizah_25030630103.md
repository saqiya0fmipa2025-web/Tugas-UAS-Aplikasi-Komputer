# TugasApkom5-6_SaqiyaNurAzizah_25030630103
Nama : Saqiya Nur Azizah


NIM : 25030630103


Kelas : Matematika F


Penggunaan Software EMT untuk Plot 2D


* 
  Grafik fungsi pada bidang Cartesius


Misalkan f adalah fungsi dengan daerah asal (domain) D. Grafik fungsi f adalah himpunan semua titik pada
bidang Cartesius yang berbentuk (x, f(x)) dengan x anggota D:


G_fÂ =Â {Â (x,Â y)Â :Â yÂ =Â f(x),Â xÂ âˆˆÂ D_fÂ } %Â latex:Â G_fâ€„=â€„â€…âˆ–â€…{(x,y)â€…âˆ–â€…midÂ yâ€„=â€„f(x),â€†âˆ–Â xâ€…âˆ–â€…inÂ D_fâ€…âˆ–â€…}


Dalam komputasi, grafik digambar dengan memilih banyak nilai x pada selang [a, b], menghitung y = f(x), lalu
menghubungkan titik-titik (x, y) dengan ruas garis. Semakin rapat titik yang dipilih, semakin halus kurvanya.
EMT secara bawaan memakai evaluasi adaptif, yaitu menambah titik pada bagian kurva yang melengkung tajam.


Hal-hal yang perlu diperhatikan sebelum menggambar grafik: (1) menentukan domain dan titik di mana fungsi
tidak terdefinisi, (2) menentukan selang x dan y yang informatif, (3) mencari titik potong dengan sumbu, titik
ekstrem, dan asimtot, (4) memilih rasio aspek yang sesuai agar bentuk kurva tidak terdistorsi.


1.  Plot Dasar


Ada dua jenis koordinat pada EMT. Koordinat layar selalu berkisar dari 0 sampai 1024 pada setiap sumbu, baik
layarnya persegi maupun tidak. Koordinat plot diatur dengan setplot(). Pemetaan antara kedua koordinat
bergantung pada jendela plot yang aktif; misalnya shrinkwindow() bawaan menyisakan ruang untuk label sumbu dan
judul plot.


Pada contoh berikut digambar 100 ruas garis acak dengan warna acak.


\>clg; // hapus layar

\>window(0,0,1024,1024); // gunakan seluruh jendela

\>setplot(0,1,0,1); // atur koordinat plot

\>hold on; // mulai mode menimpa (overwrite)

\>n=100; X=random(n,2); Y=random(n,2); // titik acak

\>colors=rgb(random(n),random(n),random(n)); // warna acak

\>loop 1 to n; color(colors[#]); plot(X[#],Y[#]); end; // gambar

\>hold off; // akhiri mode menimpa

\>insimg; // sisipkan gambar ke notebook


Penjelasan hasil: Hasilnya berupa 100 ruas garis dengan warna berbeda di dalam persegi satuan [0,1] x [0,1].
Setiap garis menghubungkan dua titik acak, sehingga posisinya berbeda setiap perintah dijalankan. Perintah
hold on diperlukan karena plot() biasanya menghapus jendela plot sebelum menggambar; dengan hold on, 100 garis
tampil sekaligus.


Untuk menghapus semua pengaturan, gunakan reset(). Untuk menampilkan gambar di notebook, akhiri perintah
plot2d() dengan titik dua (:). Cara lain adalah mengakhirinya dengan titik koma (;) lalu memakai insimg().


1.1 Plot di dalam plot (inset)


Plot kecil dapat dibuat di dalam plot lain dengan mendefinisikan jendela plot yang lebih kecil. Jendela ini
tidak menyediakan ruang untuk label sumbu di luarnya, sehingga perlu ditambahkan margin. Jendela penuh
disimpan lebih dahulu lalu dipulihkan, dan plot utama ditahan (hold on) selama inset digambar.


\>plot2d("x^3-x");

\>xw=200; yw=100; ww=300; hw=300;

\>ow=window();

\>window(xw,yw,xw+ww,yw+hw);

\>hold on;

\>barclear(xw-50,yw-10,ww+60,ww+60);

\>plot2d("x^4-x",grid=6):

\>hold off;

\>window(ow);


Penjelasan hasil: Grafik besar adalah y = x^3 - x, kubik yang memotong sumbu-x di x = -1, 0, 1. Di pojok kiri
atas muncul inset berisi y = x^4 - x pada kotak kecil. barclear() menghapus latar di bawah inset agar garis
kisi plot utama tidak mengganggu.


Plot dengan beberapa gambar sekaligus dapat dibuat dengan cara yang sama memakai fungsi figure().


1.2 Aspek plot


Jendela plot bawaan berbentuk persegi. Rasio panjang terhadap lebar dapat diubah dengan aspect(). Jangan lupa
mengembalikannya setelah selesai. Pengaturan ini juga dapat diubah lewat menu "Set Aspect". Fungsi reset()
memulihkan semua pengaturan bawaan termasuk aspek.


\>aspect(2); // rasio panjang dan lebar 2:1

\>plot2d(["sin(x)","cos(x)"],0,2pi):

\>aspect();

\>reset;


Penjelasan hasil: Grafik sin(x) dan cos(x) pada [0, 2Ï€] tampil memanjang dengan perbandingan lebar : tinggi =
2 : 1. Kedua kurva berpotongan di x = Ï€/4 dan x = 5Ï€/4 (nilai y = Â±âˆš2/2), dan keduanya berperiode 2Ï€.


2.  Plot 2D di Euler


EMT Math Toolbox dapat menggambar plot 2D untuk data maupun fungsi dengan satu fungsi utama, yaitu plot2d.
Plot juga dapat dibuat di Maxima menggunakan Gnuplot atau di Python menggunakan Matplotlib. Euler dapat
menggambar:


ekspresi, fungsi, variabel, atau kurva parametrikvektor nilai x-y,awan titik pada bidang,kurva implisit dengan
level atau daerah level,fungsi kompleks. Gaya plot meliputi berbagai gaya garis dan titik, plot batang (bar),
dan plot berarsir.


3.  Plot Ekspresi atau Variabel


Sebuah ekspresi dalam variabel "x" (misalnya "4*x^2") atau nama sebuah fungsi (misalnya "f") menghasilkan
grafik fungsi tersebut. Contoh paling dasar memakai rentang bawaan x dari -2 sampai 2 dan memilih rentang y
secara otomatis. Jika perintah diakhiri titik dua (:), plot disisipkan di jendela teks; jika tidak, tekan TAB
untuk melihat plot yang tertutup.


\>plot2d("x^2"):

\>aspect(1.5); plot2d("x^3-x"):

\>a:=5.6; plot2d("exp(-a\*x^2)/a"); insimg(30); // gambar setinggi 30 baris


Penjelasan hasil: y = x^2 adalah parabola terbuka ke atas dengan titik puncak (0,0). y = x^3 - x memiliki
maksimum lokal di x = -1/âˆš3 â‰ˆ -0,577 dan minimum lokal di x = 1/âˆš3 â‰ˆ 0,577 (dari turunan 3x^2 - 1 = 0). Fungsi
exp(-a x^2)/a berbentuk lonceng simetris dengan nilai maksimum 1/a = 1/5,6 â‰ˆ 0,179 di x = 0, sesuai skala
sumbu-y pada gambar.


3.1 Mengatur rentang plot


Rentang plot diatur dengan parameter berikut:


a,b : rentang x (bawaan -2,2)


c,d : rentang y (bawaan: menyesuaikan nilai fungsi)


r : jari-jari di sekitar pusat plot


cx,cy : koordinat pusat plot (bawaan 0,0)


\>plot2d("x^3-x",-1,2):

\>plot2d("sin(x)",-2\*pi,2\*pi): // sin(x) pada selang [-2pi, 2pi]

\>plot2d("cos(x)","sin(3\*x)",xmin=0,xmax=2pi): // kurva parametrik


Penjelasan hasil: Pada selang [-1,2] nilai y bertambah dari 0 hingga 6 di x = 2 (karena 2^3 - 2 = 6). Grafik
sin(x) pada [-2Ï€, 2Ï€] memperlihatkan dua periode penuh. Pasangan cos(x), sin(3x) membentuk kurva parametrik x
= cos t, y = sin 3t, yaitu kurva Lissajous 1:3 berbentuk angka delapan yang melebar, terkurung dalam persegi
[-1,1] x [-1,1].


Alternatif titik dua adalah insimg(baris), yang menyisipkan plot setinggi sejumlah baris teks. Pada pengaturan
opsi, plot dapat ditampilkan di jendela terpisah yang ukurannya bisa diubah atau di jendela notebook. Tekan
tombol TAB bila plot tersembunyi.


2.  Beberapa plot dalam satu jendela: figure()


\>reset;

\>figure(2,2); ...  
\>   for n=1 to 4; figure(n); plot2d("x^"+n); end; ...  
\>   figure(0):


Penjelasan hasil: Jendela dibagi 2 x 2 dan masing-masing berisi grafik y = x, x^2, x^3, dan x^4. Pangkat
ganjil (x, x^3) menghasilkan fungsi ganjil, simetris terhadap titik asal; pangkat genap (x^2, x^4)
menghasilkan fungsi genap, simetris terhadap sumbu-y. figure(0) mengembalikan jendela ke satu gambar.


3.  Gaya kisi (grid)


Pada plot2d() tersedia gaya alternatif dengan parameter grid=k. Gaya grid=0 tidak menampilkan kisi maupun
bingkai.


\>figure(3,3); ...  
\>   for k=1:9; figure(k); plot2d("x^3-x",-2,1,grid=k); end; ...  
\>   figure(0):


Penjelasan hasil: Sembilan panel memperlihatkan fungsi yang sama dengan sembilan gaya kisi: dari hanya sumbu
(grid=1), kisi biasa (grid=2), sumbu dengan label di dalam (grid=3), hanya label (grid=4), sampai tanda skala
di bingkai (grid=6). Bentuk kurva tidak berubah, hanya hiasan sumbunya.


Jika argumen plot2d() berupa ekspresi diikuti empat bilangan, keempat bilangan itu adalah rentang x dan y plot
(a, b, c, d). Parameter a, b, c, d juga dapat ditulis sebagai a=..., b=..., dan seterusnya. Contoh berikut
mengubah gaya kisi, menambah label, dan memakai label vertikal pada sumbu-y.


\>aspect(1.5); plot2d("sin(x)",0,2pi,-1.2,1.2,grid=3,xl="x",yl="sin(x)"):

\>plot2d("sin(x)+cos(2\*x)",0,4pi):


Penjelasan hasil: Grafik pertama menampilkan satu periode sin(x) dengan rentang y [-1,2; 1,2] dan label sumbu.
Grafik kedua adalah jumlah dua gelombang dengan periode 2Ï€ dan Ï€; karena periode kelipatan, jumlahnya
berperiode 2Ï€ sehingga pada [0, 4Ï€] terlihat dua pengulangan pola.


Gambar yang dihasilkan disimpan di folder yang sama dengan notebook, bawaannya pada subfolder "images", dan
juga dipakai saat ekspor HTML. Gambar dapat ditandai dan disalin dengan Ctrl-C, atau diekspor lewat menu File.


Fungsi atau ekspresi pada plot2d dievaluasi secara adaptif. Untuk kecepatan lebih tinggi, matikan mode adaptif
dengan &lt;adaptive dan tentukan jumlah subselang dengan n=...; ini jarang diperlukan.


\>plot2d("sign(x)\*exp(-x^2)",-1,1,<adaptive,n=10000):

\>plot2d("x^x",r=1.2,cx=1,cy=1):


Penjelasan hasil: sign(x)*exp(-x^2) bersifat tak kontinu di x = 0: nilainya melompat dari sekitar -1 ke +1.
Pada plot terlihat garis tegak di x = 0. Fungsi x^x tidak terdefinisi untuk x â‰¤ 0; plot2d menangkap galat
tersebut dan mulai menggambar saat fungsi terdefinisi. Hal ini berlaku untuk semua fungsi yang mengembalikan
NAN di luar daerah definisinya. Titik minimum x^x berada di x = 1/e â‰ˆ 0,368 dengan nilai â‰ˆ 0,692.


\>plot2d("log(x)",-0.1,2):

\>plot2d("x^3-x",\>square):

\>plot2d(''integrate("sin(x)\*exp(-x^2)",0,x)'',0,2): // plot integral

\>plot2d("gamma(x)",1,10,yl="y-values",smaller=6,<vertical):


Penjelasan hasil: log(x) hanya digambar untuk x &gt; 0 dan menurun menuju -âˆž ketika x mendekati 0 (asimtot tegak
x = 0), memotong sumbu-x di x = 1. Opsi &gt;square membuat rentang y dipilih otomatis sehingga jendela plot
berbentuk persegi. Integral âˆ«0^x sin(t)e^(-tÂ²) dt naik dan melandai ke sekitar 0,42, karena integran positif
pada [0,2] dan mengecil. Fungsi gamma tumbuh sangat cepat: Î“(10) = 9! = 362880, sesuai skala sumbu-y.


Bila memerlukan ruang lebih untuk label sumbu-y, panggil shrinkwindow() dengan parameter smaller, atau beri
nilai positif pada "smaller" di plot2d().


4.  Ekspresi simbolik


Ekspresi simbolik dapat dipakai karena disimpan sebagai string ekspresi biasa. Tanda &amp;= mendefinisikan
ekspresi simbolik (diproses Maxima).


\>x=linspace(0,2pi,1000); plot2d(sin(5x),cos(7x)):

\>a:=5.6; expr &= exp(-a\*x^2)/a; // definisikan ekspresi

\>plot2d(expr,-2,2): // plot dari -2 sampai 2

\>plot2d(expr,r=1,thickness=2): // plot dalam persegi di sekitar (0,0)

\>plot2d(&diff(expr,x),\>add,style="--",color=red): // tambahkan plot turunan

\>plot2d(&diff(expr,x,2),a=-2,b=2,c=-2,d=1): // plot dalam persegi panjang

\>plot2d(&diff(expr,x),a=-2,b=2,\>square): // jaga agar tetap persegi


Penjelasan hasil: sin(5x) terhadap cos(7x) menghasilkan kurva Lissajous 5:7 yang rapat dan memenuhi persegi
[-1,1]^2. Turunan pertama expr = -2x e^(-axÂ²) (garis putus-putus merah) bernilai nol di x = 0, positif untuk x
&lt; 0 dan negatif untuk x &gt; 0, mencerminkan kemiringan lonceng. Turunan kedua (2axÂ² ... ) bernilai minimum -2 di
x = 0 (puncak lonceng cekung ke bawah) dan memiliki dua puncak positif di sekitar x = Â±0,5 yang menandai titik
belok lonceng.


\>plot2d("x^2",0,1,steps=1,color=red,n=10):

\>plot2d("x^2",\>add,steps=2,color=blue,n=10):


Penjelasan hasil: Parameter steps menggambar fungsi sebagai fungsi tangga dengan n = 10 anak tangga. steps=1
(merah) memakai nilai di ujung kiri selang, steps=2 (biru) memakai ujung kanan. Karena x^2 naik pada [0,1],
anak tangga merah selalu di bawah kurva dan biru di atas kurva. Inilah ilustrasi jumlah Riemann bawah dan atas
untuk âˆ«0^1 xÂ² dx = 1/3.


Fungsi dengan Satu Parameter


Fungsi plot2d() adalah fungsi paling penting untuk plot bidang. Fungsi ini dibuat dalam bahasa Euler di file
"plot.e" yang dimuat saat program mulai. Seperti biasa di EMT, untuk fungsi yang memakai fungsi atau ekspresi
lain, parameter tambahan (selain x) yang bukan variabel global dapat diteruskan ke fungsi dengan parameter
titik koma atau dengan koleksi panggilan (call collection).


\>function f(x,a) := x^2/a+a\*x^2-x; // definisikan fungsi

\>a=0.3; plot2d("f",0,1;a): // plot dengan a=0.3

\>plot2d("f",0,1;0.4): // plot dengan a=0.4

\>plot2d({{"f",0.2}},0,1): // plot dengan a=0.2

\>plot2d({{"f(x,b)",b=0.1}},0,1): // plot dengan b=0.1

\>function f(x) := x^3-x; ...  
\>   plot2d("",r=1):


Penjelasan hasil: Keempat kurva pertama adalah parabola yÂ =Â (1/aÂ +Â a)xÂ²Â âˆ’Â x dengan nilai a berbeda. Semakin
kecil a, koefisien xÂ²Â (1/aÂ +Â a) semakin besar sehingga parabola semakin sempit, dan nilai y pada xÂ =Â 1 makin
tinggi (aÂ =Â 0,3Â â†’Â Â±2,63;Â aÂ =Â 0,1Â â†’Â Â±10,1Â âˆ’Â 1Â =Â 9,1). Plot terakhir menggambar ulang $x\hat{}3\  - \ x$ di
sekitar titik asal dengan jari-jari 1.


Ringkasan jenis fungsi yang diterima: ekspresi atau ekspresi simbolik dalam x; fungsi atau fungsi simbolik
dengan nama berupa string "f"; fungsi simbolik cukup dengan namanya f.


\>function f(x) &= diff(x^x,x)

\>plot2d(f,0,2):

\>expr &= sin(x)\*exp(-x)

\>plot2d(expr,0,3pi):

\>function f(x) &= x^x;

\>plot2d(f,r=1,cx=1,cy=1,color=blue,thickness=2);

\>plot2d(&diff(f(x),x),\>add,color=red,style="-.-"):


Penjelasan hasil: Turunan x^x adalah $x\hat{}x\ (\ln\ x\  + \ 1).$ Grafiknya menurun tajam ke -âˆž saat x
mendekati 0, memotong nol di x = 1/e, dan naik cepat. Fungsi e^(-x) sin(x) berupa osilasi teredam: puncak
pertama sekitarÂ 0,â€†32Â diÂ xÂ â‰ˆÂ Ï€/4, lalu amplitudonya mengecil secara eksponensial. Pada gambar terakhir, kurva
biru x^x dan turunannya (merah) berpotongan di x = 1 karena f(1)Â =Â fâ€²(1)Â =Â 1.


3.1 Gaya garis dan warna


style="...": pilih dari "-", "--", "-.", ".", ".-.", "-.-".


color: warna (lihat di bawah).


thickness: ketebalan garis, bawaan 1.


Warna dapat dipilih dari warna bawaan atau sebagai warna RGB:


0..15: indeks warna bawaan,


konstanta warna: white, black, red, green, blue, cyan, olive, lightgray, gray, darkgray, orange, lightgreen,
turquoise, lightblue, lightorange, yellow,


rgb(red,green,blue): parameter berupa bilangan real di [0,1].


\>plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):

\>aspect(2); columnsplot(ones(1,16),lab=0:15,grid=0,color=0:15):

\>columnsplot(ones(1,16),grid=0,color=rgb(0,0,linspace(0,1,15))):


Penjelasan hasil: Kurva lonceng e^(-xÂ²) tampil tebal, merah, dan putus-putus. Deretan 16 batang memperlihatkan
seluruh warna bawaan EMT (indeks 0 sampai 15). Deretan kedua memakai rgb(0,0,t) dengan t naik dari 0 ke 1,
sehingga batang berubah dari hitam ke biru murni secara halus.


4.  Menggambar Beberapa Kurva pada Bidang Koordinat yang Sama


Beberapa fungsi dapat digambar dalam satu jendela dengan beberapa cara. Cara pertama adalah memakai &gt;add pada
pemanggilan plot2d berikutnya (selain yang pertama). Cara kedua memakai matriks nilai x dan y berukuran sama.
Cara ketiga memakai vektor ekspresi (string). Cara keempat memakai bahasa matriks Euler dengan vektor
parameter berbentuk vektor kolom.


\>aspect(); plot2d("cos(x)",r=2,grid=6); plot2d("x",style=".",\>add):

\>aspect(1.5); plot2d("sin(x)",0,2pi); plot2d("cos(x)",color=blue,style="--",\>add):

\>plot2d("sin(x)",0,pi); plot2d(2,sin(2),\>points,\>add):


Penjelasan hasil: Pada gambar pertama kurva cos(x) dan garis y = x berpotongan di sekitar x â‰ˆ 0,739. Gambar
kedua menunjukkan sin(x) dan cos(x) pada satu periode; cos(x) tampak sebagai sin(x) yang digeser Ï€/2 ke kiri.
Gambar ketiga menambahkan satu titik (2, sin 2) â‰ˆ (2; 0,909) pada kurva sinus memakai &gt;points.


4.1 Titik potong dan kotak label


\>plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5, ...  
\>    color=[black,blue],style=["-","."], ...  
\>    grid=1);

\>x0=solve("cos(x)-x",1); ...  
\>    plot2d(x0,x0,\>points,\>add,title="Intersection Demo"); ...  
\>    label("cos(x) = x",x0,x0,pos="cl",offset=20):


Penjelasan hasil: solve("cos(x)-x",1) mencari akar persamaan cos x = x dengan tebakan awal 1, hasilnya x0 â‰ˆ
0,7391. Titik potong ditandai kotak kecil pada koordinat (x0, x0) dan diberi label "cos(x) = x" di sebelah
kiri tengah (pos="cl").


Berikut demonstrasi fungsi sinc(x) = sin(x)/x dan ekspansi Taylor orde ke-8 dan ke-16, dihitung dengan Maxima
lewat ekspresi simbolik. Plot kedua dan ketiga memakai &gt;add sehingga memakai rentang plot sebelumnya, dan
kotak label ditambahkan untuk menjelaskan fungsi.


$$sin(x)/x\  \approx \ 1\  - \ xÂ²/6\  + \ xâ´/120\  - \ \ldots\ \ \ \ \ \ \%\ latex:\ \backslash
frac\{\backslash sin\ x\}\{ x\}\backslash approx\ 1 - \backslash frac\{ x\hat{}2\}\{ 6\} + \backslash frac\{
x\hat{}4\}\{ 120\}$$


\>$taylor(sin(x)/x,x,0,4)

\>plot2d("sinc(x)",0,4pi,color=green,thickness=2); ...  
\>    plot2d(&taylor(sin(x)/x,x,0,8),\>add,color=blue,style="--"); ...  
\>    plot2d(&taylor(sin(x)/x,x,0,16),\>add,color=red,style="-.-"); ...  
\>    labelbox(["sinc","T8","T16"],styles=["-","--","-.-"], ...  
\>    colors=[black,blue,red]):


Penjelasan hasil: Polinom Taylor hanya cocok dengan sinc(x) di sekitar x = 0. T8 (biru) menyimpang dari kurva
hijau mulai sekitar x â‰ˆ 4, sedangkan T16 (merah) bertahan lebih jauh, sampai kira-kira x â‰ˆ 7. Makin tinggi
orde polinom, makin lebar selang yang ditirunya.


4.2 Polinom Bernstein


$$B\_ i(x)\  = \ C(n,i)\ x\hat{}i\ (1 - x)\hat{}(n - i)\ \ \ \ \ \ \%\ latex:\ B\_ i(x) = \backslash binom\{
n\}\{ i\} x\hat{}i(1 - x)\hat{}\{ n - i\}$$


\>plot2d("(1-x)^10",0,1); // fungsi pertama

\>for i=1 to 10; plot2d("bin(10,i)\*x^i\*(1-x)^(10-i)",\>add); end;

\>insimg;


Penjelasan hasil: Sebelas polinom Bernstein berderajat 10 digambar pada [0,1]. Masing-masing berbentuk lonceng
dengan puncak di x = i/10, dan jumlah seluruhnya selalu sama dengan 1 (sifat partisi satuan). Polinom ini
adalah dasar kurva BÃ©zier.


\>x=linspace(0,1,500);

\>n=10; k=(0:n)'; // n vektor baris, k vektor kolom

\>y=bin(n,k)\*x^k\*(1-x)^(n-k); // y menjadi matriks

\>plot2d(x,y):

\>x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10):

\>plot2d(["sin(x)","cos(x)"],0,2pi,color=4:5):

\>plot2d(["sin(x)","cos(x)"],0,2pi): // vektor ekspresi


Penjelasan hasil: Dengan matriks y, setiap baris digambar sebagai satu kurva sehingga hasilnya sama dengan
gambar di atas. Pada plot kedua tampak sepuluh kurva x^k (k = 1,...,10) yang semuanya melalui (0,0) dan (1,1);
makin besar k makin cepat kurva "menempel" ke sumbu-x. Parameter color dapat berupa vektor sehingga tiap baris
punya warna sendiri.


\>v &= makelist(binomial(10,i)\*x^i\*(1-x)^(10-i),i,0,10) // buat daftar

\>mxm2str(v) // ubah vektor simbolik jadi vektor string

\>plot2d(mxm2str(v),0,1): // plot fungsi-fungsinya

\>n=(1:10)'; plot2d("x^n",0,1,color=1:10):


Penjelasan hasil: makelist() dari Maxima membuat daftar 11 suku binomial dan mxm2str() mengubahnya menjadi
vektor string yang bisa dikonsumsi plot2d. Hasil gambarnya identik dengan polinom Bernstein sebelumnya.
Ekspresi "x^n" dengan n vektor kolom otomatis menghasilkan satu kurva per baris.


Ekspresi dan fungsi satu baris dapat melihat variabel global. Jika tidak bisa memakai variabel global, gunakan
fungsi dengan parameter tambahan dan teruskan sebagai parameter titik koma. Letakkan semua parameter bernilai
(assigned) di akhir perintah plot2d.


\>function f(x,a) := 1/a\*exp(-x^2/a); ...  
\>   plot2d("f",-10,10;5,thickness=2,title="a=5"):

\>plot2d({{"f",1}},-10,10); ...  
\>   for a=2:10; plot2d({{"f",a}},\>add); end:

\>x=-10:0.01:10; a=(1:10)'; plot2d(x,f(x,a),color=getspectral(a/10)):


Penjelasan hasil: Fungsi $f(x,a)\  = \ (1/a)\ e\hat{}( - xÂ²/a$) adalah lonceng dengan tinggi 1/a dan lebar
sebanding dengan âˆša. Untuk a = 1 tinggi 1; untuk a = 10 tinggi 0,1 tetapi jauh lebih lebar. Cara koleksi
panggilan $\{\{"f",a\}\}$ adalah cara yang dianjurkan untuk meneruskan argumen. Versi matriks menghasilkan
gambar yang sama dengan sepuluh warna spektral (getspectral).


5.  Label Teks


Hiasan sederhana pada plot dapat berupa: judul dengan title="...", label sumbu-x dan sumbu-y dengan xl="..."
dan yl="...", serta label teks dengan label("...",x,y). Perintah label menggambar teks pada koordinat plot
(x,y) dan dapat menerima argumen posisi.


\>plot2d("x^3-x",-1,2,title="y=x^3-x",yl="y",xl="x"):

\>expr := "log(x)/x"; ...  
\>    plot2d(expr,0.5,5,title="y="+expr,xl="x",yl="y"); ...  
\>    label("(1,0)",1,0); label("Max",E,expr(E),pos="lc"):


Penjelasan hasil: Fungsi ln(x)/x memotong sumbu-x di (1,0). Dengan fâ€²(x)Â =Â (1Â âˆ’Â lnÂ x)/xÂ²Â =Â 0Â diperoleh x = e,
sehingga titik maksimum berada di (e, 1/e) â‰ˆ (2,718; 0,368). Label "Max" diletakkan di titik itu dengan
pos="lc" (lower center).


\>function f(x) &= x^2\*exp(-x^2); ...  
\>   plot2d(&f(x),a=-3,b=3,c=-1,d=1); ...  
\>   plot2d(&diff(f(x),x),\>add,color=blue,style="--"); ...  
\>   labelbox(["function","derivative"],styles=["-","--"], ...  
\>    colors=[black,blue],w=0.4):


Penjelasan hasil: Kotak label (labelbox) menjelaskan gaya tiap kurva: garis hitam penuh untuk fungsi dan garis
biru putus-putus untuk turunannya. Fungsi xÂ²e^(-xÂ²) bernilai nol di x = 0 dan mencapai maksimum di x = Â±1.
Turunannya bernilai nol tepat di titik-titik maksimum tersebut dan di x = 0, hal yang tampak dari persilangan
kurva biru dengan sumbu-x.


Kotak label berlabuh di pojok kanan atas secara bawaan, tetapi &gt;left menempatkannya di kiri atas. Posisi dapat
dipindahkan sesuka hati; angka-angkanya adalah pecahan ukuran jendela grafik. Untuk plot titik, kotak label
juga bisa dipakai dengan parameter &gt;points.


\>n=10; plot2d(0:n,bin(n,0:n),\>addpoints); ...  
\>   labelbox("Binomials",styles="[]",\>points,x=0.1,y=0.1, ...  
\>   tcolor=black,\>left):

\>statplot(1:10,random(2,10),color=[red,blue]):


Penjelasan hasil: Koefisien binomial C(10,k) membentuk pola lonceng simetris dengan puncak 252 di k = 5,
titik-titiknya ditandai persegi kecil dan dihubungkan garis. statplot menggambar dua barisan acak dengan warna
merah dan biru, sehingga bentuknya berbeda setiap dijalankan.


\>function f(x) &= exp(-x)\*sin(2\*pi\*x); ...  
\>   plot2d("f(x)",0,2pi); ...  
\>   textbox(latex("\\text{Example of a damped oscillation}\\ f(x)=e^{-x}sin(2\\pi x)"),w=0.85):

\>plot2d("x^3-x",title=u"x &rarr; x&sup3; - x"):

\>plot2d("sinc(x)",0,2pi,xl="x",yl=u"x &rarr; sinc(x)",\>vertical):


Penjelasan hasil: textbox() menampilkan kotak teks (bisa berupa rumus LaTeX) di dalam plot; lebarnya bawaan
mengikuti baris teks terpanjang, tetapi dapat diatur dengan w. Osilasi teredam e^(-x) sin(2Ï€x) memiliki
periode 1 dan amplitudo menyusut secara eksponensial. Teks Unicode (misalnya panah → dan pangkat tiga
³) bisa dipakai pada judul dan label; opsi &gt;vertical memutar label sumbu-y.


6.  LaTeX pada Plot


Rumus LaTeX dapat dipakai pada plot jika sistem LaTeX terpasang. Disarankan MiKTeX; lokasi program "latex" dan
"dvipng" harus ada di path sistem atau diatur di menu opsi. Pemrosesan LaTeX lambat. Untuk plot animasi,
panggil latex() sekali sebelum loop dan pakai hasilnya (berupa gambar dalam matriks RGB).


\>plot2d("exp(-x)\*sin(x)/x",a=0,b=2pi,c=0,d=1,grid=6,color=blue, ...  
\>    title=latex("\\text{Function $\\Phi$}"), ...  
\>    xl=latex("\\phi"),yl=latex("\\Phi(\\phi)")); ...  
\>   textbox( ...  
\>    latex("\\Phi(\\phi) = e^{-\\phi} \\frac{\\sin(\\phi)}{\\phi}"),x=0.8,y=0.5); ...  
\>   label(latex("\\Phi",color=blue),1,0.4):


Penjelasan hasil: Judul, label sumbu, kotak teks, dan label titik semuanya berupa gambar rumus LaTeX. Kurva
biru e^(-Ï†) sin(Ï†)/Ï† mulai dari nilai mendekati 1 di Ï† â†’ 0 (karena sin Ï†/Ï† â†’ 1) lalu meluruh cepat mendekati
0. Sering kita menginginkan jarak non-konformal dan label teks pada sumbu-x. Gunakan xaxis() dan yaxis(), atau
cara termudah: buat plot kosong berbingkai dengan grid=4, lalu tambahkan kisi dengan ygrid() dan xgrid().
Label sumbu-x diberikan dengan xtick().


\>plot2d("sinc(x)",0,2pi,grid=4,<ticks); ...  
\>   ygrid(-2:0.5:2,grid=6); ...  
\>   xgrid([0:2]\*pi,<ticks,grid=6); ...  
\>   xtick([0,pi,2pi],["0","\\pi","2\\pi"],\>latex):


Penjelasan hasil: Sumbu-x hanya diberi tiga tanda: 0, Ï€, dan 2Ï€, dengan simbol LaTeX. Kurva sinc turun dari 1,
memotong sumbu-x tepat di x = Ï€, mencapai minimum (â‰ˆ -0,217) di sekitar x â‰ˆ 4,49, lalu naik kembali menuju 0
di 2Ï€.


Fungsi dengan percabangan juga dapat digambar. Parameter "map" membantu agar fungsi dapat dipakai untuk
vektor.


$$f(x)\  = \ xÂ³\ jika\ x\  &gt; \ 0;\ \ f(x)\  = \ xÂ²\ jika\ x\  \leq \ 0\ \ \ \ \ \ \%\ latex:\ f(x) =
\backslash begin\{ cases\} x\hat{}3\ \&amp;\ x &gt; 0\backslash\backslash\ x\hat{}2\ \&amp;\ x\backslash le\ 0\backslash
end\{ cases\}$$


\>function map f(x) ...  
\>  
$if x&gt;0 then return x^4


$else return x^2


$endif


$endfunction


\>plot2d("f",-1,1,xl="x",yl="f(x)",grid=6); ...  
\>   plot2d([-1,0,1],f([-1,0,1]),\>points,\>add); ...  
\>   label(latex("x^3"),0.72,f(0.72)); ...  
\>   label(latex("x^2"),-0.52,f(-0.52),pos="ll"); ...  
\>   textbox(latex("f(x)=\\begin{cases} x^3 & x\>0 \\\\ x^2 & x \\le 0\\end{cases}"),x=0.7,y=0.2):


Penjelasan hasil: Catatan: pada notebook, kode fungsi mengembalikan $x\hat{}4\ $untuk xÂ &gt;Â 0, sedangkan label
dan kotak teks menuliskan $x\hat{}3.\ $Gambar PDF menunjukkan tepi kanan mencapaiÂ yÂ =Â 1Â diÂ xÂ =Â 1, yang berlaku
untuk $x\hat{}3\ $maupun $x\hat{}4$. Kedua versi sah, tetapi agar konsisten sebaiknya satu bentuk dipilih
(misalnya, ganti $x\hat{}4$ menjadi $x\hat{}3$ pada kode, atau ganti label menjadi x^4). Pada cabang x â‰¤ 0
grafik berupa parabola xÂ², dan tiga titik penting (-1,1), (0,0), (1,1) ditandai kotak kecil.


7.  Interaksi Pengguna


Saat menggambar fungsi atau ekspresi, parameter &gt;user memungkinkan pengguna memperbesar dan menggeser plot
dengan tombol panah atau mouse. Pengguna dapat memperbesar dengan + atau -, menggeser plot dengan tombol
panah, memilih jendela plot dengan mouse, mengembalikan tampilan dengan spasi, dan keluar dengan Enter. Pada
plot data, &gt;user hanya menunggu penekanan tombol.


\>plot2d({{"x^3-a\*x",a=1}},\>user,title="Press any key!"):

\>plot2d("exp(x)\*sin(x)",user=true, ...  
\>    title="+/- or cursor keys (return to exit)"):


Penjelasan hasil: Kedua perintah membuka plot interaktif. Gambar yang tersisip di notebook hanya menampilkan
keadaan terakhir (misalnya hasil zoom pada fungsi e^x sin x), sehingga hasil sebenarnya baru terlihat saat
dijalankan di EMT.


Berikut cara interaksi yang lebih lanjut. Fungsi mousedrag() menunggu peristiwa mouse atau papan ketik;
dragpoints() memakainya untuk menggeser titik pada plot. Contoh ini menginterpolasi 5 titik dengan polinom.


\>function plotf(xp,yp,select) ...  
\>  
$ d=interp(xp,yp);


$ plot2d("interpval(xp,d,x)";d,xp,r=2);


$ plot2d(xp,yp,&gt;points,&gt;add);


$ if select&gt;0 then


$ plot2d(xp[select],yp[select],color=red,&gt;points,&gt;add);


$ endif;


$ title("Drag one point, or press space or return!");


$endfunction


\>t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):


Penjelasan hasil: Lima titik pada xÂ =Â â€…âˆ’â€…1;Â â€…âˆ’â€…0,â€†5;Â 0;Â 0,â€†5;Â 1 diinterpolasi dengan polinom berderajat 4.
Saat salah satu titik digeser dengan mouse, kurva dihitung ulang sehingga selalu melewati kelima titik. Titik
terpilih berwarna merah. Kurva dapat berosilasi liar di luar titik data (fenomena Runge).


\>function plotf([a,b]) := plot2d("exp(a\*x)\*cos(2pi\*b\*x)",0,2pi;a,b);

\>dragvalues("plotf",["a","b"],[-1,2],[[-2,2];[1,10]], ...  
\>    heading="Drag these values:",hcolor=black):

\>function plotf(n) ...  
\>  
$plot2d("cos(x)",0,2pi,&gt;square,grid=6);


$plot2d(&amp;"taylor(cos(x),x,0,@n)",color=blue,&gt;add);


$textbox("Taylor polynomial of degree "+n,0.1,0.02,style="t",&gt;left);


$endfunction


\>nd=dragvalues("plotf","degree",2,[0,20],20,y=0.8, ...  
\>    heading="Drag the value:"); ...  
\>   plotf(nd):


Penjelasan hasil: dragvalues() menampilkan penggeser (slider) untuk mengubah parameter a dan b pada fungsi
$e\hat{}(ax)\ cos(2\pi bx);\ $untuk a = -1 dan b = 2 diperoleh osilasi teredam dengan 2 gelombang per satuan
x. Pada contoh kedua, derajat polinom Taylor n dibatasi bilangan bulat 0 sampai 20. Untuk n = 2 (polinom 1 âˆ’
xÂ²/2) kurva biru hanya cocok dengan cos(x) di dekat x = 0 lalu turun tajam; semakin besar n, kecocokan semakin
lebar.


\>function dragtest ...  
\>  
$ plot2d(none,r=1,title="Drag with the mouse, or press any key!");


$ start=0;


$ repeat


$ {flag,m,time}=mousedrag();


$ if flag==0 then return; endif;


$ if flag==2 then


$ hold on; mark(m[1],m[2]); hold off;


$ endif;


$ end


$endfunction


\>dragtest // lihat hasilnya dan cobalah lakukan!


Penjelasan hasil: Fungsi ini memungkinkan pengguna menggambar bebas di jendela plot; setiap gerakan mouse
meninggalkan penanda titik. Perintah berhenti saat tombol ditekan.


8.  Gaya Plot 2D


Secara bawaan EMT menghitung tanda sumbu otomatis dan menambahkan label pada tiap tanda. Hal ini dapat diubah
dengan parameter grid. Gaya sumbu dan label dapat dimodifikasi, serta label dan judul dapat ditambahkan
manual. Untuk mengembalikan gaya bawaan gunakan reset().


---

grid        Keterangan


---

0           tanpa kisi, bingkai, atau sumbu


1           sumbu x-y


2           tanda skala bawaan


3           sumbu x-y dengan label di dalam


4           tanpa tanda skala, hanya label


5           bawaan, tetapi tanpa margin


6           hanya sumbu


7           hanya sumbu, tanda skala pada sumbu


8           hanya sumbu, tanda skala lebih halus


9           bawaan, tanda skala kecil di dalam


10          tanpa tanda skala, hanya sumbu


---

Catatan: urutan keterangan di atas mengikuti komentar pada notebook (figure 1 sampai 11), sedangkan rujukan
fungsi di akhir notebook menuliskan nomor gaya dengan keterangan yang sedikit berbeda untuk nilai 4 sampai 6
(4 = tanpa kisi, 5 = kisi penuh termasuk margin, 6 = tanda skala di bingkai). Cobalah semua nilai di EMT untuk
memastikan tampilannya pada versi yang Anda pakai.


\>aspect();

\>figure(3,4); ...  
\>    figure(1); plot2d("x^3-x",grid=0); ... // tanpa kisi, bingkai, atau sumbu

\> figure(2); plot2d("x^3-x",grid=1); ... // sumbu x-y

\> figure(3); plot2d("x^3-x",grid=2); ... // tanda skala bawaan

\> figure(4); plot2d("x^3-x",grid=3); ... // sumbu x-y, label di dalam

\> figure(5); plot2d("x^3-x",grid=4); ... // tanpa tanda skala, hanya label

\> figure(6); plot2d("x^3-x",grid=5); ... // bawaan, tanpa margin

\> figure(7); plot2d("x^3-x",grid=6); ... // hanya sumbu

\> figure(8); plot2d("x^3-x",grid=7); ... // hanya sumbu, tanda di sumbu

\> figure(9); plot2d("x^3-x",grid=8); ... // hanya sumbu, tanda lebih halus

\> figure(10); plot2d("x^3-x",grid=9); ... // bawaan, tanda kecil di dalam

\> figure(11); plot2d("x^3-x",grid=10); ...// tanpa tanda, hanya sumbu

\> figure(0):


Penjelasan hasil: Sebelas panel dalam kisi 3 x 4 menunjukkan kurva y = xÂ³ - x yang sama dengan sebelas gaya
sumbu berbeda. Panel pertama hanya garis kurva tanpa apa pun; panel lain menambah bingkai, kisi putus-putus,
sumbu koordinat melalui titik asal, atau tanda skala kecil.


Parameter &lt;frame mematikan bingkai, dan framecolor=blue mewarnai bingkai biru. Untuk tanda skala buatan
sendiri, gunakan grid=0 lalu tambahkan segalanya kemudian.


\>aspect(1.5);

\>plot2d("x^3-x",grid=0); // plot

\>frame; xgrid([-1,0,1]); ygrid(0): // tambahkan bingkai dan kisi

\>plot2d("exp(x)",-1,1);

\>textcolor(black); // warna teks hitam

\>title(latex("y=e^x")); // judul di atas plot

\>xlabel(latex("x")); // "x" pada sumbu-x

\>ylabel(latex("y"),\>vertical); // "y" vertikal pada sumbu-y

\>label(latex("(0,1)"),0,1,color=blue): // label sebuah titik


Penjelasan hasil: Plot pertama tanpa kisi otomatis, lalu kisi dan bingkai ditambah manual: garis tegak di x =
-1, 0, 1 dan garis mendatar di y = 0. Plot kedua menampilkan y = e^x pada [-1,1] dengan titik (0,1) diberi
label biru; nilai e^x naik dari e^(-1) â‰ˆ 0,368 sampai e â‰ˆ 2,718.


Sumbu dapat digambar terpisah dengan xaxis() dan yaxis(). Teks di plot diatur dengan label(); misalnya "lc"
berarti lower center, yaitu posisi label relatif terhadap koordinat plot.


\>plot2d("x^3-x",<grid,<frame);

\>xaxis(0,xx=-2:1,style="-\>"); yaxis(0,yy=-5:5,style="-\>"):

\>function f(x) &= x^3-x

\>plot2d(f,-1,1,\>square);

\>x0=fmin(f,0,1); // hitung titik minimum

\>label("Rel. Min.",x0,f(x0),pos="lc"): // beri label di titik itu

\>plot2d(&f(x),-1,1,-2,2); // fungsi

\>plot2d(&diff(f(x),x),\>add,style="--",color=red); // turunan

\>labelbox(["f","f'"],["-","--"],[black,red]): // kotak label

\>plot2d(["exp(x)","1+x"],color=[black,blue],style=["-","-.-"]):


Penjelasan hasil: Sumbu koordinat tergambar berupa panah melalui titik asal. fmin(f,0,1) menghasilkan $x0\  =
\ 1/\sqrt{}3\  \approx \ 0,577$ sebagai titik minimum relatif f(x)Â =Â xÂ³Â âˆ’Â x pada [0,1] dengan nilai â‰ˆ -0,385.
Turunan fâ€²(x)Â =Â 3xÂ²Â âˆ’Â 1 (merah putus-putus) memotong sumbu-x tepat di x = Â±0,577. Pada plot terakhir garis y =
1 + x menyinggung e^x di (0,1), yaitu garis singgung di titik itu; e^x selalu berada di atas garis tersebut.


\>gridstyle("-\>",color=gray,textcolor=gray,framecolor=gray); ...  
\>    plot2d("x^3-x",grid=1); ...  
\>    settitle("y=x^3-x",color=black); ...  
\>    label("x",2,0,pos="bc",color=gray); ...  
\>    label("y",0,6,pos="cl",color=gray); ...  
\>    reset():


Penjelasan hasil: gridstyle mengubah seluruh tampilan sumbu menjadi abu-abu berpanah; settitle memberi judul
hitam $"y = x\hat{}3 - x";$ label "x" dan "y" ditulis di ujung sumbu. Perintah reset() mengembalikan gaya
bawaan untuk plot berikutnya.


Untuk kendali lebih jauh, sumbu-x dan sumbu-y dapat dibuat manual. Perintah fullwindow() memperluas jendela
plot karena ruang untuk label di luar jendela tidak diperlukan lagi. Gunakan shrinkwindow() atau reset() untuk
mengembalikannya.


\>fullwindow; ...  
\>    gridstyle(color=darkgray,textcolor=darkgray); ...  
\>    plot2d(["2^x","1","2^(-x)"],a=-2,b=2,c=0,d=4,<grid,color=4:6,<frame); ...  
\>    xaxis(0,-2:1,style="-\>"); xaxis(0,2,"x",<axis); ...  
\>    yaxis(0,4,"y",style="-\>"); ...  
\>    yaxis(-2,1:4,\>left); ...  
\>    yaxis(2,2^(-2:2),style=".",<left); ...  
\>    labelbox(["2^x","1","2^-x"],colors=4:6,x=0.8,y=0.2); ...  
\>    reset:


Penjelasan hasil: Tiga $kurva\ y\  = \ 2\hat{}x$ (naik), y = 1 (konstan), dan $y\  = \ 2\hat{}( - x)$ (turun)
berpotongan di satu titik $(0,1).\ 2\hat{}x$ dan $2\hat{}( - x)$ saling mencerminkan terhadap sumbu-y. Sumbu
dibuat manual: sumbu-y di x = 0 dan x = -2, serta sumbu di x = 2 dengan tanda skala di nilai $2\hat{}( -
2:2).$


\>aspect(1.5);

\>plot2d(["sin(x)","cos(x)"],0,2pi,color=[red,green],<grid,<frame); ...  
\>    xaxis(-1.1,(0:2)\*pi,xt=["0",u"&pi;",u"2&pi;"],style="-",\>ticks,\>zero); ...  
\>    xgrid((0:0.5:2)\*pi,<ticks); ...  
\>    yaxis(-0.1\*pi,-1:0.2:1,style="-",\>zero,\>grid); ...  
\>    labelbox(["sin","cos"],colors=[red,green],x=0.5,y=0.2,\>left); ...  
\>    xlabel(u"&phi;"); ylabel(u"f(&phi;)"):


Penjelasan hasil: Sumbu dipindahkan ke luar area plot (di y = -1,1 dan x = -0,1Ï€). Label sumbu-x memakai
simbol Unicode 0, Ï€, dan 2Ï€. Kurva merah sin Ï† dan hijau cos Ï† digambar pada [0, 2Ï€].


9.  Plot Data 2D


Jika x dan y adalah vektor data, nilai-nilainya dipakai sebagai koordinat x dan y suatu kurva. Pada kasus ini
a, b, c, d atau jari-jari r dapat ditentukan; jika tidak, jendela plot menyesuaikan data secara otomatis.
&gt;square menjaga rasio persegi. Memplot ekspresi sebenarnya hanyalah singkatan dari plot data. Untuk plot titik
gunakan &gt;points, dan untuk gabungan garis dan titik gunakan &gt;addpoints. Vektor baris dipakai untuk satu
fungsi, dan matriks x dan y digambar baris demi baris.


\>x=-10:0.1:10; y=exp(-x^2)\*x; plot2d(x,y):


Penjelasan hasil: Kurva $y\  = \ x\ e\hat{}( - xÂ²)$ berbentuk S terbalik: fungsi ganjil dengan minimum di $x\
= \  - 1/\sqrt{}2$ dan maksimum di $x\  = \ 1/\sqrt{}2\ (nilai\  \pm 0,429)$. Nilainya sangat dekat 0 untuk
|x| &gt; 3.


Data juga dapat digambar sebagai titik dengan points=true. Gaya titik: "[]", "&lt;&gt;", "o", ".", "..", "+", "*",
"[]#", "&lt;&gt;#", "o#", "..#", "#", "|". Jika warna berupa vektor warna, tiap titik memperoleh warna berbeda.
Parameter &gt;addpoints menambahkan titik pada ruas garis plot data.


\>xdata=[1,1.5,2.5,3,4]; ydata=[3,3.1,2.8,2.9,2.7]; // data

\>plot2d(xdata,ydata,a=0.5,b=4.5,c=2.5,d=3.5,style="."); // garis

\>plot2d(xdata,ydata,\>points,\>add,style="o"): // tambahkan titik

\>p=polyfit(xdata,ydata,1); // dapatkan garis regresi

\>plot2d("polyval(p,x)",\>add,color=red): // tambahkan plot garis


Penjelasan hasil: Lima titik data dihubungkan garis titik-titik dan ditandai lingkaran kecil. Garis regresi
linear (merah) memiliki kemiringan negatif kecil (sekitar -0,1), sehingga data cenderung menurun dari kiri ke
kanan. polyfit(xdata,ydata,1) mengembalikan koefisien polinom derajat 1 hasil kuadrat terkecil.


10. Menggambar Daerah yang Dibatasi Kurva


Plot data sebenarnya adalah poligon. Kita juga dapat menggambar kurva atau kurva berarsir. Parameter:
filled=true mengisi plot; style="..." pilih dari "#", "/", "\", "\/"; fillcolor menentukan warna isian (lihat
daftar warna di atas). Warna isian ditentukan argumen "fillcolor", dan &lt;outline opsional mencegah penggambaran
batas untuk semua gaya kecuali gaya bawaan.


\>t=linspace(0,2pi,1000); // parameter kurva

\>x=sin(t)\*exp(t/pi); y=cos(t)\*exp(t/pi); // x(t) dan y(t)

\>figure(1,2); aspect(16/9)

\>figure(1); plot2d(x,y,r=10); // plot kurva

\>figure(2); plot2d(x,y,r=10,\>filled,style="/",fillcolor=red); // isi kurva

\>figure(0):


Penjelasan hasil: Kurva berbentuk spiral logaritmik yang dimulai di (0,1) dan melingkar searah jarum jam
dengan jari-jari membesar sampai eÂ² â‰ˆ 7,39. Panel kanan mengisi daerah yang dibatasi kurva dengan arsir merah.


Contoh berikut menggambar elips terisi dan dua segi enam terisi dengan kurva tertutup 6 titik dengan gaya
isian berbeda, serta segi tujuh dengan 7 titik pada lingkaran satuan.


\>x=linspace(0,2pi,1000); plot2d(sin(x),cos(x)\*0.5,r=1,\>filled,style="/"):

\>t=linspace(0,2pi,6); ...  
\>   plot2d(cos(t),sin(t),\>filled,style="/",fillcolor=red,r=1.2):

\>t=linspace(0,2pi,6); plot2d(cos(t),sin(t),\>filled,style="#"):

\>t=linspace(0,2pi,7); ...  
\>    plot2d(cos(t),sin(t),r=1,\>filled,style="/",fillcolor=red):


Penjelasan hasil: Persamaan x = sin t, y = 0,5 cos t menghasilkan elips dengan semi-sumbu 1 (horizontal) dan
0,5 (vertikal). Titik-titik pada lingkaran satuan yang dihubungkan dengan garis lurus membentuk poligon; pada
gambar PDF tampak segi enam untuk contoh pertama dan segi tujuh untuk contoh terakhir, masing-masing dengan
arsir atau warna isian yang berbeda.


Catatan untuk diperiksa di EMT: linspace(0,2Ï€,n) menghasilkan n titik termasuk kedua ujung (t = 0 dan t = 2Ï€),
dan kedua ujung itu berimpit pada lingkaran. Secara matematis, n titik menghasilkan poligon dengan n-1 sisi
yang berbeda. Hitung sendiri jumlah titik sudut yang tampak pada gambar Anda dan bandingkan dengan jumlah
titik yang Anda berikan.


Berikut himpunan nilai maksimum empat kondisi linear yang kurang dari atau sama dengan 3, yaitu A[k].v â‰¤ 3
untuk semua baris A. Agar sudutnya rapi, dipakai n yang cukup besar.


\>A=[2,1;1,2;-1,0;0,-1];

\>function f(x,y) := max([x,y].A');

\>plot2d("f",r=4,level=[0;3],color=green,n=111):


Penjelasan hasil: Daerah hijau adalah himpunan penyelesaian sistem pertidaksamaan
2xÂ +Â yÂ â‰¤Â 3,Â xÂ +Â 2yÂ â‰¤Â 3,Â â€…âˆ’â€…xÂ â‰¤Â 3,Â danÂ â€…âˆ’â€…yÂ â‰¤Â 3Â (xÂ â‰¥Â âˆ’3Â danÂ yÂ â‰¥Â âˆ’3). Hasilnya segi empat dengan titik sudut
(-3,-3), (3,-3), (1,1), dan (-3,3). Ini contoh daerah layak dalam program linear.


\>t=linspace(0,2pi,1000); x=cos(3\*t); y=sin(4\*t);

\>plot2d(x,y,<grid,<frame,\>filled):


Penjelasan hasil: Kurva Lissajous x = cos 3t, y = sin 4t memotong dirinya sendiri banyak kali. Dengan aturan
lilitan (winding rule) pengisian menghasilkan pola papan catur: daerah dengan bilangan lilitan ganjil diisi,
daerah lainnya dibiarkan kosong.


Vektor interval dapat digambar terhadap nilai x sebagai daerah berarsir di antara batas bawah dan batas atas
interval. Ini berguna untuk menggambar galat komputasi, tetapi juga galat statistik.


\>t=0:0.1:1; ...  
\>    plot2d(t,interval(t-random(size(t)),t+random(size(t))),style="|"); ...  
\>    plot2d(t,t,add=true):

\>t=-1:0.01:1; x=~t-0.01,t+0.01~; y=x^3-x;

\>plot2d(t,y):


Penjelasan hasil: Pada contoh pertama garis y = t dilingkupi pita acak dengan lebar berbeda tiap titik. Contoh
kedua memperlihatkan pita sangat sempit di sekitar xÂ³ - x: lebar pita merepresentasikan ketidakpastian akibat
galat x sebesar Â±0,01 (aritmetika interval).


Daerah nilai fungsi tertentu dapat diisi; untuk itu level harus berupa matriks 2 x n: baris pertama batas
bawah dan baris kedua batas atas.


\>expr := "2\*x^2+x\*y+3\*y^4+y"; // definisikan ekspresi f(x,y)

\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1

\>plot2d("(x^2+y^2)^2-x^2+y^2",r=1.2,level=[-1;0],style="/"):

\>plot2d("cos(x)","sin(x)^3",xmin=0,xmax=2pi,\>filled,style="/"):


Penjelasan hasil: Daerah 0Â â‰¤Â f(x,y)Â â‰¤Â 1 berupa cincin tidak beraturan (berlubang di tengah) yang diarsir garis
mendatar. Pertidaksamaan â€…âˆ’â€…1Â â‰¤Â (xÂ²+yÂ²)Â²Â âˆ’Â xÂ²Â +Â yÂ²Â â‰¤Â 0 menghasilkan daerah berbentuk mirip kacamata atau
simbol tak hingga. Kurva parametrik (cos t, sinÂ³ t) berbentuk mata/lensa dan diisi arsir hijau miring.


11. Grafik Fungsi Parametrik


11.1 Landasan teori


Kurva parametrik pada bidang dinyatakan oleh pasangan fungsi x = x(t) dan y = y(t) untuk t pada suatu selang
[Î±, Î²]. Nilai x tidak harus terurut; titik (x,y) hanya menggambarkan kurva. Jika x terurut, kurva adalah
grafik fungsi. Contoh klasik: lingkaran x = r cos t, y = r sin t; elips x = a cos t, y = b sin t; serta kurva
kutub r = r(Î¸) dengan x = r(Î¸) cos Î¸ dan y = r(Î¸) sin Î¸.


Pada contoh pertama digambar spiral:


Î³(t)Â =Â tÂ â‹…Â (cos(2Ï€t),Â sin(2Ï€t)),Â 0Â â‰¤Â tÂ â‰¤Â 1Â Â Â Â Â Â %Â latex:Â â€…âˆ–â€…gamma(t)â€„=â€„tâ€…âˆ–â€…cdot(âˆ–cos(2âˆ–piÂ t),âˆ–sin(2âˆ–piÂ t))


Kita perlu memakai banyak titik agar tampak halus, atau memakai fungsi adaptive() untuk mengevaluasi ekspresi.


\>t=linspace(0,1,1000); ...  
\>   plot2d(t\*cos(2\*pi\*t),t\*sin(2\*pi\*t),r=1):

\>plot2d("x\*cos(2\*pi\*x)","x\*sin(2\*pi\*x)",xmin=0,xmax=1,r=1): // dua ekspresi

\>t=linspace(0,1,1000); r=exp(-t); x=r\*cos(2pi\*t); y=r\*sin(2pi\*t);

\>plot2d(x,y,r=1):


Penjelasan hasil: Spiral Archimedes: jarak ke titik asal sama dengan t sehingga jari-jari bertambah linear
dari 0 ke 1 dalam satu putaran penuh. Dua cara penulisan (data dan dua ekspresi) menghasilkan gambar yang
sama. Spiral terakhir memakai r = e^(-t); jari-jarinya mengecil dari 1 ke e^(-1) â‰ˆ 0,37 sehingga kurva
berputar ke dalam (spiral logaritmik).


Contoh berikutnya, kurva kutub:


Î³(t)Â =Â (r(t)Â cosÂ t,Â r(t)Â sinÂ t),Â Â Â r(t)Â =Â 1Â +Â sin(3t)/2Â Â Â Â Â Â %Â latex:Â r(t)â€„=â€„1â€…+â€…â€…âˆ–â€…dfrac{â€…âˆ–â€…sin(3t)}{2}


\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5):


Penjelasan hasil: Karena r berubah antara 0,5 dan 1,5 dengan frekuensi 3, bentuknya seperti daun semanggi
bertiga yang diarsir merah. Jumlah kelopak (3) ditentukan oleh bilangan 3 pada sin(3t).


12. Menggambar Grafik Bilangan Kompleks


Larik bilangan kompleks juga dapat digambar; titik-titik grid dihubungkan. Jika jumlah garis grid ditentukan
(atau vektor 1x2 jumlah garis) pada argumen cgrid, hanya garis grid itu yang terlihat. Matriks bilangan
kompleks otomatis digambar sebagai grid pada bidang kompleks. Contoh berikut menggambar citra cakram satuan di
bawah fungsi eksponensial; parameter cgrid menyembunyikan sebagian kurva grid.


\>aspect(); r=linspace(0,1,50); a=linspace(0,2pi,80)'; z=r\*exp(I\*a);...  
\>   plot2d(z,a=-1.25,b=1.25,c=-1.25,d=1.25,cgrid=10):

\>aspect(1.25); r=linspace(0,1,50); a=linspace(0,2pi,200)'; z=r\*exp(I\*a);

\>plot2d(exp(z),cgrid=[40,10]):

\>r=linspace(0,1,10); a=linspace(0,2pi,40)'; z=r\*exp(I\*a);

\>plot2d(exp(z),\>points,\>add):


Penjelasan hasil: Gambar pertama adalah cakram satuan dalam koordinat kutub: lingkaran sepusat (|z| = konstan)
dan jari-jari (arg z = konstan). Gambar kedua adalah citra cakram di bawah w = e^z; lingkaran sepusat menjadi
kurva tertutup yang bergeser ke kanan di sekitar 1, dengan nilai Re(w) dari e^(-1) â‰ˆ 0,37 sampai e â‰ˆ 2,72.
Gambar ketiga menambahkan titik simpul grid.


Vektor bilangan kompleks otomatis digambar sebagai kurva pada bidang kompleks dengan bagian real dan imajiner.


$$\gamma(t)\  = \ e\hat{}(it)\  + \ e\hat{}(4it)\ \ \ \ \ \ \%\ latex:\ \backslash gamma(t) = e\hat{}\{ it\} +
e\hat{}\{ 4it\}$$


\>t=linspace(0,2pi,1000); ...  
\>   plot2d(exp(I\*t)+exp(4\*I\*t),r=2):


Penjelasan hasil: Jumlah dua putaran: satu putaran lambat (frekuensi 1) dan satu cepat (frekuensi 4)
menghasilkan kurva roda-dalam-roda (epitrokoid) dengan jarak maksimum dari titik asal 2 dan beberapa lengkung
kecil di dalam. Teks asli notebook menyebut "lingkaran satuan e^(it)", padahal kurva yang digambar adalah
jumlah dua eksponensial.


13. Plot Statistik


Ada banyak fungsi yang dikhususkan untuk plot statistik. Salah satu yang sering dipakai adalah plot kolom.
Jumlah kumulatif nilai berdistribusi normal 0-1 menghasilkan jalan acak (random walk). Dengan dua baris
dihasilkan jalan acak dua dimensi.


\>plot2d(cumsum(randnormal(1,1000))):

\>X=cumsum(randnormal(2,1000)); plot2d(X[1],X[2]):

\>columnsplot(cumsum(random(10)),style="/",color=blue):

\>months=["Jan","Feb","Mar","Apr","May","Jun", ...  
\>    "Jul","Aug","Sep","Oct","Nov","Dec"];

\>values=[10,12,12,18,22,28,30,26,22,18,12,8];

\>columnsplot(values,lab=months,color=red,style="-");

\>title("Temperature"):


Penjelasan hasil: Jalan acak berfluktuasi tanpa kecenderungan tetap; sebarannya tumbuh sebanding âˆšn. Jalan
acak 2D membentuk jejak zig-zag yang menyebar tak beraturan. Plot kolom kumulatif selalu naik karena
random(10) bernilai positif. Diagram batang suhu memperlihatkan puncak 30 pada bulan Juli dan terendah 8 pada
Desember.


\>k=0:10;

\>plot2d(k,bin(10,k),\>bar):

\>plot2d(k,bin(10,k)); plot2d(k,bin(10,k),\>points,\>add):

\>plot2d(normal(1000),normal(1000),\>points,grid=6,style=".."):

\>plot2d(normal(1,1000),\>distribution,style="O"):

\>plot2d("qnormal",0,5;2.5,0.5,\>filled):


Penjelasan hasil: Histogram koefisien binomial berbentuk lonceng dengan tinggi maksimum 252 di k = 5. Awan
titik dari dua sampel normal baku berbentuk gumpalan bulat dengan kepadatan terbesar di (0,0). Plot distribusi
menggambar frekuensi relatif sampel normal. Terakhir, kerapatan normal N(2,5; 0,5) berpuncak di x = 2,5 dengan
tinggi 1/(0,5âˆš(2Ï€)) â‰ˆ 0,80, diarsir hijau.


Untuk menggambar distribusi statistik eksperimental dapat dipakai distribution=n pada plot2d. Atau, hitung
distribusi dari data lalu gambar hasilnya dengan &gt;bar atau plot kolom.


\>w=randexponential(1,1000); // distribusi eksponensial

\>plot2d(w,\>distribution): // atau distribution=n dengan n interval

\>w=normal(1000); // distribusi normal 0-1

\>{x,y}=histo(w,10,v=[-6,-4,-2,-1,0,1,2,4,6]); // batas interval v

\>plot2d(x,y,\>bar):

\>statplot(1:10,cumsum(random(10)),"b"):

\>n=10; i=0:n; ...  
\>   plot2d(i,bin(n,i)/2^n,a=0,b=10,c=0,d=0.3); ...  
\>   plot2d(i,bin(n,i)/2^n,points=true,style="ow",add=true,color=blue):


Penjelasan hasil: Histogram eksponensial menurun dari kiri ke kanan (kerapatan maksimum sekitar 1 di x = 0).
histo() dengan batas interval yang tidak sama lebar menghasilkan batang dengan lebar berbeda sehingga
bentuknya tidak persis lonceng. Peluang binomial C(10,i)/2^10 ditandai lingkaran biru dan puncaknya 0,246 di i
= 5.


Data juga dapat digambar sebagai batang. Pada kasus ini x harus terurut dan satu elemen lebih panjang dari y.
Batang membentang dari x[i] ke x[i+1] dengan nilai y[i]. Jika x berukuran sama dengan y, x diperpanjang satu
elemen dengan jarak terakhir.


\>n=10; k=bin(n,0:n); ...  
\>   plot2d(-0.5:n+0.5,k,bar=true,fillcolor=lightgray):

\>plot2d(normal(10000),distribution=50):

\>k=0:10; m=bin(10,k); x=(0:11)-0.5; plot2d(x,m,\>bar):

\>columnsplot(m,k):

\>plot2d(random(600)\*6,histogram=6):

\>plot2d(normal(1,1000),distribution=10,style="\\/"):

\>plot2d(intrandom(1,1000,10),distribution=10,even=true):

\>columnsplot(getmultiplicities(1:6,intrandom(1,6000,6))):

\>plot2d(normal(1,1000),\>distribution); ...  
\>    plot2d("qnormal(x)",color=red,thickness=2,\>add):

\>M=normal(5,1000); boxplot(quartiles(M)):


Penjelasan hasil: Data untuk plot batang (bar=1) dan histogram (histogram=1) dapat diberikan eksplisit pada xv
dan yv, atau dihitung dari distribusi empiris xv dengan &gt;distribution (atau distribution=n). Histogram
dihitung otomatis dengan &gt;histogram; jika &gt;even ditentukan, nilai dihitung pada interval bilangan bulat.
Histogram dengan 50 interval dari 10000 sampel normal tampak mendekati lonceng. Histogram 600 bilangan acak
seragam pada [0,6] cukup rata, dengan sekitar 100 sampel per interval. Pengocokan dadu 6000 kali menghasilkan
frekuensi tiap sisi sekitar 1000. Kurva merah kerapatan normal pas dengan histogram sampel. Boxplot lima kolom
menunjukkan kuartil: median di sekitar 0, kotak sekitar Â±0,67 (kuartil 1 dan 3 normal baku), dan pencilan
berada di luar 1,5 kali rentang antarkuartil.


14. Fungsi Implisit


14.1 Landasan teori


Kurva implisit adalah himpunan titik (x,y) yang memenuhi persamaan f(x,y) = c. Contoh: lingkaran xÂ²Â +Â yÂ²Â =Â rÂ²,
elips xÂ²/aÂ²Â +Â yÂ²/bÂ²Â =Â 1,Â hiperbola xÂ²Â âˆ’Â yÂ²Â =Â 1. Tidak semua kurva implisit dapat dituliskan sebagai y = g(x)
yang tunggal. EMT menggambarnya sebagai garis kontur (level) dari fungsi dua variabel.


Plot implisit menampilkan garis level yang menyelesaikan f(x,y) = level, di mana level dapat berupa nilai
tunggal atau vektor nilai. Jika level="auto", akan ada nc garis level yang tersebar merata antara minimum dan
maksimum fungsi. Warna gelap atau terang dapat ditambahkan dengan &gt;hue untuk menunjukkan nilai fungsi. Untuk
fungsi implisit, xv harus berupa fungsi atau ekspresi dalam parameter x dan y, atau matriks nilai. Parameter n
menentukan kehalusan plot.


\>aspect(1.5);

\>plot2d("x^2+y^2-x\*y-x",r=1.5,level=0,contourcolor=red):

\>expr := "2\*x^2+x\*y+3\*y^4+y"; // definisikan ekspresi f(x,y)

\>plot2d(expr,level=0): // solusi f(x,y)=0

\>plot2d(expr,level=0:0.5:20,\>hue,contourcolor=white,n=200): // bagus

\>plot2d(expr,level=0:0.5:20,\>hue,\>spectral,n=200,grid=4): // lebih bagus


Penjelasan hasil: Persamaan xÂ²Â +Â yÂ²Â âˆ’Â xyÂ âˆ’Â xÂ =Â 0 adalah kuadrat tak-degenerat, sehingga kurvanya berupa elips
miring yang melalui (0,0) dan (1,0)... (diskriminan BÂ²Â âˆ’Â 4ACÂ =Â 1Â âˆ’Â 4Â &lt;Â 0 sehingga elips). Kurva
2xÂ²Â +Â xyÂ +Â 3yâ´Â +Â yÂ =Â 0 adalah loop tertutup kecil di sekitar titik asal. Dengan banyak level dan &gt;hue tampak
kontur konsentris seperti peta topografi: warna gelap berarti nilai fungsi kecil. Fungsi ini punya satu titik
minimum global di sekitar (0,15; -0,4).


Hal ini juga bekerja untuk plot data, tetapi rentang label sumbu harus ditentukan.


\>x=-2:0.05:1; y=x'; z=expr(x,y);

\>plot2d(z,level=0,a=-1,b=2,c=-2,d=1,\>hue):

\>plot2d("x^3-y^2",\>contour,\>hue,\>spectral):

\>plot2d("x^3-y^2",level=0,contourwidth=3,\>add,contourcolor=red):

\>z=z+normal(size(z))\*0.2;

\>plot2d(z,level=0.5,a=-1,b=2,c=-2,d=1):

\>plot2d(expr,level=[0:0.2:5;0.05:0.2:5.05],color=lightgray):


Penjelasan hasil: xÂ³Â âˆ’Â yÂ²Â =Â 0Â (yÂ²Â =Â xÂ³) adalah kurva kubik semi-kubikal Neil dengan titik sungut (cusp) di
titik asal; diperlihatkan dengan garis merah tebal. Setelah data diberi derau acak, garis level z = 0,5
menjadi bergerigi dan terputus-putus, menunjukkan pengaruh derau pada kontur.


\>plot2d("x^2+y^3+x\*y",level=1,r=4,n=100):

\>plot2d("x^2+2\*y^2-x\*y",level=0:0.1:10,n=100,contourcolor=white,\>hue):

\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1

\>plot2d("x^4+y^4",r=1.5,level=[0;1],color=blue,style="/"):

\>plot2d("x^2+y^3+x\*y",level=[0,2,4;1,3,5],style="/",r=2,n=100):

\>plot2d("x^2+y^3+x\*y",level=-10:20,r=2,style="-",dl=0.1,n=100):

\>plot2d("sin(x)\*cos(y)",r=pi,\>hue,\>levels,n=100):


Penjelasan hasil: Kurva xÂ² + yÂ³ + xy = 1 memotong sumbu-x di x = Â±1 dan membentuk lengkung berbentuk
gelombang. Elips xÂ² + 2yÂ² âˆ’ xy = c membentuk elips sepusat yang makin besar seiring c. Daerah xâ´ + yâ´ â‰¤ 1
adalah "superelips", mirip persegi dengan sudut membulat. Plot sin(x)cos(y) pada [-Ï€, Ï€]Â² membentuk pola sel-
sel bergantian terang-gelap, dengan nilai Â±1 di pusat tiap sel. Parameter dl melebarkan tiap level menjadi
interval [level, level+dl].


Wilayah a â‰¤ f(x,y) â‰¤ b dapat ditandai dengan menambahkan level dua baris.


\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>    style="#",color=red,<outline, ...  
\>    level=[-2;0],n=100):

\>plot2d("x^3-x\*y+x^2\*y^2",r=6,level=1,n=100):


Penjelasan hasil: Pertidaksamaan (xÂ²Â +Â yÂ²Â âˆ’Â 1)Â³Â âˆ’Â xÂ²yÂ³Â â‰¤Â 0 menghasilkan bentuk hati yang terisi merah penuh.
Kurva xÂ³Â âˆ’Â xyÂ +Â xÂ²yÂ²Â =Â 1 memiliki dua cabang dengan asimtot sekitar sumbu-y.


Fungsi buatan sendiri juga dapat dibuat bila plot2d hampir (tetapi belum) dapat melakukannya, misalnya plot
bintang (starplot) dan plot impuls logaritmik.


\>function starplot1 (v, style="/", color=green, lab=none) ...  
\>  
$ if !holding() then clg; endif;


$ w=window(); window(0,0,1024,1024);


$ h=holding(1);


$ r=max(abs(v))*1.2;


$ setplot(-r,r,-r,r);


$ n=cols(v); t=linspace(0,2pi,n);


$ v=v|v[1]; c=v*cos(t); s=v*sin(t);


$ cl=barcolor(color); st=barstyle(style);


$ loop 1 to n


$ polygon([0,c[#],c[#+1]],[0,s[#],s[#+1]],1);


$ if lab!=none then


$ rlab=v[#]+r*0.1;


$ {col,row}=toscreen(cos(t[#])*rlab,sin(t[#])*rlab);


$ ctext(""+lab[#],col,row-textheight()/2);


$ endif;


$ end;


$ barcolor(cl); barstyle(st);


$ holding(h);


$ window(w);


$endfunction


\>reset; starplot1(normal(1,10)+5,color=red,lab=1:10):


Penjelasan hasil: Plot bintang membagi lingkaran menjadi 10 sektor; panjang jari-jari tiap sektor sebanding
dengan nilai data (sekitar 5 Â± simpangan acak). Tidak ada kisi atau skala karena seluruh jendela dipakai untuk
gambar.


\>function logimpulseplot1 (x,y) ...  
\>  
$ {x0,y0}=makeimpulse(x,log(y)/log(10));


$ plot2d(x0,y0,&gt;bar,grid=0);


$ h=holding(1);


$ frame();


$ xgrid(ticks(x));


$ p=plot();


$ for i=-10 to 10;


$ if i&lt;=p[4] and i&gt;=p[3] then


$ ygrid(i,yt="10^"+i);


$ endif;


$ end;


$ holding(h);


$endfunction


\>aspect(1.5); x=1:10; y=-log(random(size(x)))\*200; ...  
\>   logimpulseplot1(x,y):


Penjelasan hasil: Sepuluh nilai acak berdistribusi eksponensial (rata-rata 200) digambar sebagai batang impuls
pada skala logaritmik: sumbu-y berlabel 10^0, 10^1, 10^2, 10^3. Batang menggambarkan log10(y). Sebagian besar
nilai berkisar antara 10 dan 1000.


\>function animliss (n,m) ...  
\>  
$t=linspace(0,2pi,500);


$f=0;


$c=framecolor(0);


$l=linewidth(2);


$setplot(-1,1,-1,1);


$repeat


$ clg;


$ plot(sin(n*t),cos(m*t+f));


$ wait(0);


$ if testkey() then break; endif;


$ f=f+0.02;


$end;


$framecolor(c);


$linewidth(l);


$endfunction


\>animliss(2,3); // lihat hasilnya, jika sudah puas, tekan ENTER


Penjelasan hasil: Animasi kurva Lissajous xÂ =Â sinÂ 2t,Â yÂ =Â cos(3tÂ +Â f): fase f bertambah 0,02 setiap bingkai
sehingga kurva berputar dan berubah bentuk secara terus-menerus. wait(0) memaksa gambar ditampilkan di tiap
bingkai.


15. Plot Logaritmik


EMT memakai parameter "logplot" untuk skala logaritmik. Plot dapat memakai skala logaritmik pada y dengan
logplot=1, pada x dan y dengan logplot=2, atau pada x dengan logplot=3.


---

logplot              Keterangan


---

1                    sumbu-y logaritmik


2                    sumbu-x dan sumbu-y logaritmik


3                    sumbu-x logaritmik


---

15.1 Landasan teori


Pada skala logaritmik jarak antartanda skala sebanding dengan log nilai, bukan nilai itu sendiri. Akibatnya:
fungsi eksponensial y = aÂ·b^x menjadi garis lurus pada skala semi-log (logplot=1) karena log y = log a + x log
b; fungsi pangkat y = aÂ·x^k menjadi garis lurus pada skala log-log (logplot=2) dengan kemiringan k, karena log
y = log a + k log x.


\>plot2d("exp(x^3-x)\*x^2",1,5,logplot=1):

\>plot2d("exp(x+sin(x))",0,100,logplot=1):

\>plot2d("exp(x+sin(x))",10,100,logplot=2):

\>plot2d("gamma(x)",1,10,logplot=1):

\>plot2d("log(x\*(2+sin(x/100)))",10,1000,logplot=3):

\>x=10^(1:20); y=x^2-x;

\>plot2d(x,y,logplot=2):


Penjelasan hasil: Kurva $e\hat{}(xÂ³ - x)xÂ²$ naik sampai sekitar 10^50 pada x = 5; pada skala log kurvanya
tampak landai dan mulus (sementara pada skala linear hampir seluruhnya menempel pada sumbu-x). $e\hat{}(x +
\sin\ x)$ pada skala semi-log tampak hampir lurus dengan gelombang kecil karena logÂ yÂ =Â xÂ +Â sinÂ x. Î“(x) pada
skala log naik dari 10^0 sampai kira-kira $10\hat{}5,6\ (\Gamma(10)\  = \ 362880)$. Pada data yÂ =Â xÂ²Â âˆ’Â xÂ untuk
x = 10^k, skala log-log menghasilkan garis lurus dengan kemiringan 2, sesuai pangkat xÂ².


16. Rujukan Lengkap Fungsi plot2d()


Sintaks: plot2d (xv, yv, btest, a, b, c, d, xmin, xmax, r, n, logplot, grid, frame, framecolor, square, color,
thickness, style, auto, add, user, delta, points, addpoints, pointstyle, bar, histogram, distribution, even,
steps, own, adaptive, hue, level, contour, nc, filled, fillcolor, outline, title, xl, yl, maps, contourcolor,
contourwidth, ticks, margin, clipping, cx, cy, insimg, spectral, cgrid, vertical, smaller, dl, niveau,
levels).


Fungsi serbaguna untuk plot di bidang (plot 2D). Fungsi ini dapat menggambar fungsi satu variabel, plot data,
kurva di bidang, plot batang, grid bilangan kompleks, dan plot implisit fungsi dua variabel.


---

---

---

Parameter                    Keterangan


---

---

---

x, y                         persamaan, fungsi, atau vektor data


a, b, c, d                   area plot (bawaan a=-2, b=2)


r                            jika r diatur, a=cx-r, b=cx+r, c=cy-r, d=cy+r; r dapat berupa vektor [rx,ry] atau
[rx1,rx2,ry1,ry2]


xmin, xmax                   rentang parameter untuk kurva


auto                         tentukan rentang y otomatis (bawaan)


square                       jika true, usahakan rentang x-y persegi


n                            jumlah interval (bawaan adaptif)


grid                         gaya kisi: 0 sampai 10 (lihat tabel Bab 10)


frame                        0 = tanpa bingkai


framecolor                   warna bingkai dan kisi


margin                       bilangan antara 0 dan 0,4 untuk margin di sekitar plot


color                        warna kurva; vektor warna dipakai untuk tiap baris matriks plot


thickness                    ketebalan garis (boleh kurang dari 1 untuk garis sangat tipis)


style                        gaya garis, penanda, dan isian. Titik:
"[]","&lt;&gt;",".","..","...","*","+","|","-","o","[]#","&lt;&gt;#","o#","[]w","&lt;&gt;w","ow". Garis:
"-","--","-.",".",".-.","-.-","-&gt;". Isian/batang: "#","#O","O","/","\","\/","+","|","-","t"


points                       gambar titik tunggal, bukan ruas garis


addpoints                    jika true, gambar ruas garis dan titik


add                          tambahkan plot ke plot yang ada


user                         aktifkan interaksi pengguna untuk fungsi


delta                        ukuran langkah untuk interaksi pengguna


bar                          plot batang (x batas interval, y nilai interval)


histogram                    frekuensi x pada n subinterval


distribution=n               distribusi x dengan n subinterval


even                         pakai nilai bulat untuk histogram otomatis


steps                        gambar fungsi sebagai fungsi tangga (steps=1,2)


adaptive                     plot adaptif (n adalah jumlah langkah minimal)


level                        garis level fungsi implisit dua variabel; matriks 2 x n menggambar daerah antara
batas bawah dan atas


outline                      gambar batas daerah level


hue                          tambahkan warna rona pada plot level untuk menunjukkan nilai fungsi


contour                      pakai plot level dengan level otomatis


nc                           jumlah garis level otomatis


title                        judul plot (bawaan ""); dapat berupa string Unicode atau gambar rumus LaTeX


xl, yl                       label sumbu-x dan sumbu-y


smaller                      jika &gt; 0, tersedia ruang lebih di kiri untuk label


vertical                     mengaktifkan label vertikal; 1 hanya teks vertikal, 2 juga label angka vertikal
pada sumbu-y


filled                       isi plot kurva


fillcolor                    warna isian untuk batang dan kurva terisi


logplot                      1 = log pada y, 2 = log pada xy, 3 = log pada x


own                          string yang menunjuk rutin plot buatan sendiri; dengan &gt;user diperoleh interaksi
yang sama


maps                         petakan ekspresi (0 lebih cepat); fungsi selalu dipetakan


contourcolor, contourwidth   warna dan lebar garis kontur


clipping                     menyalakan/mematikan pemotongan (bawaan aktif)


cgrid                        jumlah garis grid untuk grid kompleks; sebaiknya pembagi dari ukuran matriks
dikurangi 1; dapat berupa vektor [cx,cy]


---

---

---

Fungsi ini dapat menggambar: ekspresi, koleksi panggilan atau fungsi satu variabel; kurva parametrik; data x
terhadap data y; fungsi implisit; plot batang; grid kompleks; dan poligon.


Jika fungsi atau ekspresi untuk xv diberikan, plot2d() menghitung nilai pada rentang tertentu. Ekspresi harus
dalam variabel x, dan rentangnya ditentukan pada parameter a dan b, kecuali rentang bawaan [-2,2] dipakai.
Rentang y dihitung otomatis kecuali c dan d ditentukan, atau jari-jari r yang menghasilkan rentang [-r,r]
untuk x dan y. Plot fungsi secara bawaan memakai evaluasi adaptif; untuk mempercepat plot fungsi rumit,
matikan dengan &lt;adaptive dan, jika perlu, kurangi n. Secara bawaan plot2d() juga memakai pemetaan (menghitung
elemen demi elemen); jika ekspresi atau fungsi Anda dapat menangani vektor x, matikan dengan &lt;maps agar lebih
cepat. Plot adaptif selalu dihitung elemen demi elemen.


Jika fungsi atau ekspresi diberikan baik untuk xv maupun yv, plot2d() menghitung kurva dengan nilai xv sebagai
koordinat-x dan yv sebagai koordinat-y. Pada kasus ini rentang parameter harus ditentukan dengan xmin dan
xmax. Ekspresi dalam string harus selalu ekspresi dalam variabel parameter x.


17. Latihan: Penyelesaian Soal Menggambar Kurva dengan EMT


Gambar pada bagian ini dibuat dengan Python (Matplotlib) sebagai pembanding hasil yang diharapkan; tampilan
EMT akan serupa tetapi gaya kisi dan warnanya berbeda. Silakan ganti dengan tangkapan layar EMT Anda sendiri.


Bagian ini berisi contoh soal dari materi Aljabar, Kalkulus, dan Trigonometri beserta penyelesaiannya dengan
EMT. Setiap soal ditulis dalam format LaTeX pada baris komentar (diawali tanda %), kemudian disertai kode dan
penjelasan hasil. Perhitungan analitis disertakan agar hasil grafik dapat diperiksa.


Soal 1 (Aljabar: fungsi kuadrat)


% latex: Gambarlah grafik $f(x)=x^2-4x+3$. Tentukan titik potong dengan


% latex: sumbu koordinat, sumbu simetri, dan titik puncaknya.


Teori: grafik f(x) = axÂ² + bx + c adalah parabola. Sumbu simetri x = -b/(2a); titik puncak (-b/(2a), -D/(4a))
dengan D = bÂ² - 4ac; akar dicari dari f(x) = 0. Di sini a = 1, b = -4, c = 3, D = 4.


Hitungan: akar x = 1 dan x = 3; sumbu simetri x = 2; puncak (2, -1); titik potong sumbu-y (0, 3).


\>plot2d("x^2-4\*x+3",-1,5,title="y=x^2-4x+3",xl="x",yl="y"); ...  
\>   plot2d([1,3,2,0],[0,0,-1,3],\>points,\>add); ...  
\>   label("(1,0)",1,0,pos="lc"); label("(3,0)",3,0,pos="lc"); ...  
\>   label("Puncak (2,-1)",2,-1,pos="cl"); label("(0,3)",0,3,pos="cl"); ...  
\>   xgrid(2,<ticks): // garis bantu sumbu simetri x=2


Penjelasan hasil: Parabola terbuka ke atas (a &gt; 0) dengan titik rendah (2, -1). Kurva memotong sumbu-x di
(1,0) dan (3,0), dan sumbu-y di (0,3). Empat titik penting ditandai kotak dan diberi label. Grafik simetris
terhadap garis tegak x = 2; jarak kedua akar ke sumbu simetri sama (masing-masing 1).


Soal 2 (Aljabar/Kalkulus: fungsi kubik dan titik ekstrem)


% latex: Gambarlah grafik $f(x)=x^3-3x$ pada $[-2.5,2.5]$ beserta turunannya


% latex: $f'(x)=3x^2-3$. Tentukan titik maksimum dan minimum lokal.


Hitungan: f'(x) = 0 menghasilkan x = Â±1. f(-1) = 2 (maksimum lokal), f(1) = -2 (minimum lokal). Akar f: x = 0,
Â±âˆš3 â‰ˆ Â±1,732.


\>function f(x) &= x^3-3\*x;

\>plot2d(&f(x),-2.5,2.5,-4,4,title="f(x)=x^3-3x"); ...  
\>   plot2d(&diff(f(x),x),\>add,color=red,style="--"); ...  
\>   plot2d([-1,1],[2,-2],\>points,\>add); ...  
\>   label("maks lokal (-1,2)",-1,2,pos="cl"); ...  
\>   label("min lokal (1,-2)",1,-2,pos="cr"); ...  
\>   labelbox(["f","f'"],styles=["-","--"],colors=[black,red]):


Penjelasan hasil: Kurva hitam berbentuk huruf S dengan satu bukit di (-1,2) dan satu lembah di (1,-2). Kurva
turunan (merah, parabola) memotong sumbu-x tepat di x = -1 dan x = 1: di titik itulah garis singgung mendatar.
Turunan positif pada |x| &gt; 1 (fungsi naik) dan negatif pada (-1,1) (fungsi turun).


Soal 3 (Trigonometri: amplitudo, periode, dan pergeseran fase)


% latex: Gambarlah pada satu bidang grafik $y=\sin x$, $y=2\sin x$,


% latex: $y=\sin 2x$, dan $y=\sin\left(x-\frac{\pi}{3}\right)$ untuk $0\le x\le 2\pi$.


Teori: untuk y = A sin(Bx âˆ’ C): amplitudo |A|, periode 2Ï€/|B|, pergeseran fase C/B (ke kanan bila positif).


\>aspect(1.5); ...  
\>   plot2d("sin(x)",0,2pi,-2.2,2.2,title="Variasi fungsi sinus"); ...  
\>   plot2d("2\*sin(x)",\>add,color=red,style="--"); ...  
\>   plot2d("sin(2\*x)",\>add,color=blue,style="-."); ...  
\>   plot2d("sin(x-pi/3)",\>add,color=green,style="."); ...  
\>   labelbox(["sin x","2 sin x","sin 2x","sin(x-pi/3)"], ...  
\>    styles=["-","--","-.","."],colors=[black,red,blue,green],\>left):


Penjelasan hasil: Kurva y = 2 sin x memiliki bentuk sama dengan sin x tetapi amplitudo 2 (puncak Â±2). y = sin
2x berperiode Ï€ sehingga pada [0, 2Ï€] tampak dua gelombang penuh. y = sin(x âˆ’ Ï€/3) identik dengan sin x yang
digeser Ï€/3 â‰ˆ 1,047 ke kanan, sehingga memotong sumbu-x di xÂ =Â Ï€/3Â dan puncaknya di xÂ =Â 5Ï€/6.


Soal 4 (Aljabar: fungsi eksponensial dan logaritma sebagai fungsi invers)


% latex: Gambarlah $y=2^x$, $y=\log_2 x$, dan garis $y=x$. Tunjukkan bahwa


% latex: kedua kurva saling mencerminkan terhadap garis $y=x$.


Teori: fungsi f dan inversnya fâ»Â¹ memenuhi f(fâ»Â¹(x)) = x. Grafik fâ»Â¹ adalah pencerminan grafik f terhadap
garis y = x. Di EMT, log2 x ditulis log(x)/log(2).


\>aspect(); ...  
\>   plot2d("2^x",-3,4,-3,4,\>square,title="Fungsi invers"); ...  
\>   plot2d("log(x)/log(2)",\>add,color=red); ...  
\>   plot2d("x",\>add,style="--",color=gray); ...  
\>   labelbox(["2^x","log2(x)","y=x"],styles=["-","-","--"],colors=[black,red,gray],\>left):


Penjelasan hasil: Kurva 2^x (hitam) melewati (0,1) dan (1,2); kurva log2 x (merah) melewati (1,0) dan (2,1).
Kedua kurva tampak simetris terhadap garis putus-putus y = x: titik (a,b) pada kurva pertama bersesuaian
dengan titik (b,a) pada kurva kedua. Asimtot 2^x adalah y = 0, sedangkan asimtot log2 x adalah x = 0. Opsi
&gt;square menjaga skala x dan y sama agar pencerminan terlihat benar.


Soal 5 (Kalkulus: daerah di antara dua kurva dan luasnya)


% latex: Gambarlah daerah yang dibatasi oleh $y=x$ dan $y=x^2$. Hitung luasnya:


% latex: $L=\int_0^1 (x-x^2)\,dx$.


Hitungan: kedua kurva berpotongan di x = 0 dan xÂ =Â 1.Â LÂ =Â [xÂ²/2Â âˆ’Â xÂ³/3] dari 0 sampai 1 = 1/2 âˆ’ 1/3 = 1/6 â‰ˆ
0,1667.


\>x=linspace(0,1,200); ...  
\>   xs=x|flipx(x); ys=x^2|flipx(x); // batas bawah x^2, batas atas x (dibalik)

\>plot2d(xs,ys,\>filled,style="/",fillcolor=lightgray,r=1.2,cx=0.5,cy=0.5); ...  
\>   plot2d("x^2",0,1,\>add,color=blue); plot2d("x",\>add,color=red); ...  
\>   label("y=x",0.8,0.8,pos="ul"); label("y=x^2",0.8,0.64,pos="lr"):

\>integrate("x-x^2",0,1)


Penjelasan hasil: Daerah berbentuk lensa tipis di antara garis lurus y = x (atas) dan parabola y = xÂ² (bawah)
pada 0 â‰¤ x â‰¤ 1, diarsir abu-abu. Perintah integrate menghasilkan 0,166667â€¦, yaitu 1/6. Catatan: bila flipx
tidak dikenali pada versi EMT Anda, buat vektor terbalik dengan x[cols(x):-1:1] atau gunakan plot2d dengan
level (fungsi implisit) sebagai alternatif.


Soal 6 (Geometri analitik/parametrik: elips)


% latex: Gambarlah elips $\$\backslash frac\{ x\hat{}2\}\{ 9\} + \backslash frac\{ y\hat{}2\}\{ 4\} = 1\$\
$dengan persamaan parametrik


%Â latex:Â $xâ€„=â€„3â€…âˆ–â€…cosÂ t,â€†âˆ–Â yâ€„=â€„2â€…âˆ–â€…sinÂ t,â€†âˆ–Â 0â€…âˆ–â€…leÂ tâ€…âˆ–â€…leÂ 2â€…âˆ–â€…pi$.


Hitungan: sumbu mayor 2a = 6 (horizontal), sumbu minor $2b\  = \ 4.\ c\  = \ \sqrt{}(aÂ² - bÂ²)\  = \ \sqrt{}5\
\approx \ 2,236$, sehingga fokus di (Â±âˆš5, 0). LuasÂ =Â Ï€abÂ =Â 6Ï€Â â‰ˆÂ 18,â€†85.


\>t=linspace(0,2pi,500); ...  
\>   plot2d(3\*cos(t),2\*sin(t),r=4,title="Elips x^2/9+y^2/4=1"); ...  
\>   plot2d([sqrt(5),-sqrt(5)],[0,0],\>points,\>add,style="o#"); ...  
\>   label("F1",sqrt(5),0,pos="lc"); label("F2",-sqrt(5),0,pos="lc"):

\>plot2d("x^2/9+y^2/4",r=4,level=1,color=red,\>add,thickness=2): // bentuk implisit


Penjelasan hasil: Elips berpusat di titik asal dengan titik puncak (Â±3,0) dan (0,Â±2). Dua fokus ditandai titik
di (Â±2,236; 0). Kurva merah dari bentuk implisit menimpa kurva parametrik dengan tepat, membuktikan bahwa
kedua representasi menggambarkan kurva yang sama.


Soal 7 (Kalkulus: koordinat kutub, kardioid)


% latex: Gambarlah kardioid $râ€„=â€„1â€…+â€…â€…âˆ–â€…cosâ€…âˆ–â€…theta$ dan hitung luasnya


% latex: $\$ L = \backslash frac\{ 1\}\{ 2\}\backslash int\_ 0\hat{}\{ 2\backslash pi\}(1 + \backslash
cos\backslash theta)\hat{}2\backslash,d\backslash theta = \backslash frac\{ 3\backslash pi\}\{ 2\}\$.$


Hitungan: (1Â +Â cosÂ Î¸)Â²Â =Â 1Â +Â 2cosÂ Î¸Â +Â cosÂ²Â Î¸; integral 0 sampai 2Ï€ menghasilkan 2Ï€Â +Â 0Â +Â Ï€Â =Â 3Ï€,Â sehingga
LÂ =Â 3Ï€/2Â â‰ˆÂ 4,â€†712.


\>t=linspace(0,2pi,500); r=1+cos(t); ...  
\>   plot2d(r\*cos(t),r\*sin(t),\>filled,style="/",fillcolor=red,r=2.2,cx=0.5, ...  
\>    title="Kardioid r=1+cos(t)"):

\>0.5\*integrate("(1+cos(x))^2",0,2pi)


Penjelasan hasil: Kurva berbentuk hati dengan lancipnya di titik asal dan titik terjauh (2,0) di sisi kanan.
Nilai integral numerik mendekati 4,7124, sama dengan 3Ï€/2. Sumbu-x adalah sumbu simetri kurva.


Soal 8 (Aljabar: irisan kerucut, hiperbola dan lingkaran)


% latex: Gambarlah lingkaran $\$ x\hat{}2 + y\hat{}2 = 4\$$ dan hiperbola $\$ x\hat{}2 - y\hat{}2 = 1\$$ pada
satu bidang.


% latex: Tentukan titik potongnya.


Hitungan: dari xÂ²Â +Â yÂ²Â =Â 4 danÂ xÂ²Â âˆ’Â yÂ²Â =Â 1 dijumlahkan: $2xÂ²\  = \ 5,\ x\  = \  \pm \sqrt{}(5/2)\  \approx \
\pm 1,581;\ yÂ²\  = \ 4\  - \ 5/2\  = \ 3/2,\ y\  = \  \pm \sqrt{}(3/2)\  \approx \  \pm 1,225$. Jadi ada 4
titik potong.


\>aspect(); ...  
\>   plot2d("x^2+y^2",r=3,level=4,color=blue,title="Lingkaran dan hiperbola"); ...  
\>   plot2d("x^2-y^2",level=1,\>add,color=red); ...  
\>   plot2d(sqrt(5/2)\*[1,1,-1,-1],sqrt(3/2)\*[1,-1,1,-1],\>points,\>add):


Penjelasan hasil: Lingkaran biru berjari-jari 2 dan hiperbola merah dengan dua cabang (membuka ke kanan dan ke
kiri) berpotongan di empat titik (Â±1,581; Â±1,225) yang ditandai kotak kecil. Puncak hiperbola di (Â±1,0) berada
di dalam lingkaran, sementara cabangnya meluas ke luar lingkaran.


Soal 9 (Statistika: regresi linear)


% latex: Data $(x_i,y_i)$:Â $(1;2{,}1)$,Â $(2;3{,}9)$,Â $(3;6{,}2)$,Â $(4;7{,}8)$,Â $(5;10{,}1)$.


% latex: Tentukan garis regresi $y=ax+b$ dan gambarlah bersama data.


Hitungan: $x\bar{}\  = \ 3,\ È³\  = \ 6,02,\ \Sigma(x - x\bar{})(y - È³)\  = \ 19,9,\ \Sigma(x - x\bar{})Â²\  = \
10$, sehingga aÂ =Â 1,â€†99 dan bÂ =Â 6,â€†02Â âˆ’Â 1,â€†99â€…â‹…â€…3Â =Â 0,â€†05. Jadi yÂ â‰ˆÂ 1,â€†99xÂ +Â 0,â€†05.


\>xd=1:5; yd=[2.1,3.9,6.2,7.8,10.1]; ...  
\>   plot2d(xd,yd,\>points,style="o#",a=0,b=6,c=0,d=12,title="Regresi linear"); ...  
\>   p=polyfit(xd,yd,1) // p[1]=b, p[2]=a

\>plot2d("polyval(p,x)",\>add,color=red); ...  
\>   labelbox(["data","y=1,99x+0,05"],styles=["o#","-"],colors=[black,red],\>points):


Penjelasan hasil: Kelima titik data hampir berada pada garis lurus naik. Garis merah hasil polyfit memiliki
kemiringan â‰ˆ 1,99 dan memotong sumbu-y di â‰ˆ 0,05. Titik-titik tersebar rapat di sekitar garis sehingga
korelasinya tinggi (mendekati 1).


Soal 10 (Bilangan kompleks: transformasi Joukowski)


% latex: Gambarlah citra lingkaran $|z|â€„=â€„1{,}2$ di bawah pemetaanÂ $wâ€„=â€„zâ€…+â€…â€…âˆ–â€…frac{1}{z}$.


Hitungan: dengan $z\  = \ 1,2\ e\hat{}(it),\ w\  = \ 1,2e\hat{}(it)\  + \ (1/1,2)e\hat{}( - it)\  = \ (1,2\  +
\ 0,8333)cos\ t\  + \ i(1,2\  - \ 0,8333)\ sin\ t$. Ini elips dengan semi-sumbu 2,0333 (horizontal) dan 0,3667
(vertikal).


\>t=linspace(0,2pi,500); z=1.2\*exp(I\*t); ...  
\>   plot2d(z+1/z,r=2.5,title="Citra z+1/z"); ...  
\>   plot2d(z,\>add,style="--",color=blue):


Penjelasan hasil: Lingkaran z (biru putus-putus) dipetakan menjadi elips pipih yang panjang horizontal Â±2,03
dan tinggi vertikal Â±0,37. Jika jari-jari lingkaran 1, hasilnya segmen garis [-2,2] pada sumbu real (profil
pelat datar); jari-jari yang lebih besar dari 1 menghasilkan elips seperti pada soal ini.


Soal 11 (Kalkulus: pendekatan Taylor dari e^x)


% latex: Bandingkan $e^x$ dengan polinom Taylor $T_n(x)=\sum_{k=0}^n \frac{x^k}{k!}$ untuk $n=1,2,3$.


\>plot2d("exp(x)",-3,3,-1,10,thickness=2,title="Pendekatan Taylor e^x"); ...  
\>   plot2d(&taylor(exp(x),x,0,1),\>add,color=red,style="--"); ...  
\>   plot2d(&taylor(exp(x),x,0,2),\>add,color=blue,style="-."); ...  
\>   plot2d(&taylor(exp(x),x,0,3),\>add,color=green,style="."); ...  
\>   labelbox(["exp","T1","T2","T3"],styles=["-","--","-.","."], ...  
\>    colors=[black,red,blue,green],\>left):


Penjelasan hasil: Di sekitar x = 0 keempat kurva berimpit. Semakin tinggi derajat polinom, semakin lebar
selang yang dekat dengan e^x. T1Â =Â 1Â +Â x berupa garis singgung di (0,1) dan selalu di bawah e^x; T2 dan T3
menyimpang lebih jauh dari titik pusat. Pada x negatif besar polinom ganjil bernilai sangat negatif, padahal
e^x selalu positif.


Soal 12 (Aljabar: skala semi-log untuk pertumbuhan eksponensial)


% latex: Sebuah populasi bakteri bertambah menurut $\$ N(t) = 100\backslash cdot\ 2\hat{}\{ t\}\$$ (t dalam
jam).


% latex: Gambarlah $N(t)$ pada skala linear dan skala semi-log untuk $0\le t\le 20$.


Hitungan:Â log10Â NÂ =Â 2Â +Â tÂ log10Â 2Â â‰ˆÂ 2Â +Â 0,â€†301Â t. Pada skala semi-log grafik berupa garis lurus dengan
kemiringan 0,301 dekade per jam; setelah 20 jam $N\  = \ 100\  \cdot \ 2\hat{}20\  \approx \ 1,05\  \times \
10\hat{}8.$


\>figure(1,2); ...  
\>   figure(1); plot2d("100\*2^x",0,20,title="Skala linear"); ...  
\>   figure(2); plot2d("100\*2^x",0,20,logplot=1,title="Skala semi-log"); ...  
\>   figure(0):


Penjelasan hasil: Pada skala linear kurva sangat melengkung dan hampir datar lalu menanjak tajam di akhir.
Pada skala semi-log kurva berubah menjadi garis lurus dari $10\hat{}2\ (t\  = \ 0)$ sampai sekitar $10\hat{}8\
(t\  = \ 20).$ Garis lurus pada skala semi-log merupakan ciri khas pertumbuhan eksponensial.


