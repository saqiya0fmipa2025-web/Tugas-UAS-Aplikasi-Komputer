# TugasApkom7-8_SaqiyaNurAzizah_25030630103
Nama : Saqiya Nur Azizah


NIM : 25030630103


Kelas : Matematika F


Visualisasi 3D dengan EMT


1.  Menggambar Plot 3D dengan EMT


Plot 3D sebuah fungsi memakai plot3d. Cara termudah adalah menggambar ekspresi dalam x dan y. Parameter r
menentukan rentang plot di sekitar (0,0).


\>aspect(1.5); plot3d("x^2+sin(y)",-5,5,0,6\*pi):


Penjelasan hasil: Permukaan zâ€„=â€„xÂ²â€…+â€…siny adalah parabola dalam arah-x (naik di kedua tepi) yang dilengkungkan
secara bergelombang oleh sin y dalam arah-y. Pada selang xâ€„âˆˆâ€„[â€…âˆ’â€…5,â€†5] dan y âˆˆ [0, 6Ï€] terdapat tiga gelombang
penuh sepanjang sumbu-y. Nilai z berkisar dariâ€…âˆ’â€…1(dix=0,siny=âˆ’1) sampai 26(dix=Â±5,siny=1).Pada gambar PDF
rentangnya Â±Ï€ sehingga nilai maksimum zâ€„â‰ˆâ€„10,â€†87(Ï€Â²+1).


\>plot3d("x^2+x\*sin(y)",-5,5,0,6\*pi):


Penjelasan hasil: Pada zâ€„=â€„xÂ²â€…+â€…xsiny, amplitudo gelombang sebanding dengan x: di xâ€„=â€„0penampangnya parabola
mulus, sedangkan makin jauh dari xâ€„=â€„0 gelombangnya makin besar. Hasilnya menyerupai "talang bergelombang"
(saluran air bergelombang) yang lurus sepanjang sumbu-y.


1.1 Mengubah fungsi menjadi permukaan parametrik


Misalkan u(âˆ’5â‰¤uâ‰¤5) adalah koordinat melintang dan v(0â‰¤vâ‰¤6Ï€) koordinat sepanjang talang. Profil talang adalah
h(u,v)â€„=â€„uÂ²â€…+â€…usinv. Sumbu talang yang tadinya lurus (sepanjang sumbu-y) kita bengkokkan menjadi busur
lingkaran.


a) Melingkar mendatar (di bidang-xy). Dengan jari-jari Râ€„&gt;â€„5(agar tidak menabrak pusat) dan sudut Î¸â€„=â€„v/k:


Xâ€„=â€„(R+u)cosÎ¸,â€†Yâ€„=â€„(R+u)sinÎ¸,â€†Zâ€„=â€„uÂ²â€…+â€…usinv,â€†Î¸â€„=â€„v/k


(b) Melingkar sambil turun (spiral seperti seluncuran): tambahkan penurunan linear terhadap v, yaitu
Zâ€„=â€„uÂ²â€…+â€…usinvâ€…âˆ’â€…câ€…â‹…â€…v.


(c) Melengkung naik/turun di bidang tegak (seperti papan peluncur): sumbu talang berupa busur lingkaran jari-
jari R di bidang-yz dengan sudut Ï†â€„=â€„v/R. Tinggi profil h digeser ke arah pusat busur:


Xâ€„=â€„u,â€†Yâ€„=â€„(Râˆ’Îºh)sinÏ†,â€†Zâ€„=â€„Râ€…âˆ’â€…(Râˆ’Îºh)cosÏ†,â€†hâ€„=â€„uÂ²â€…+â€…usinv


Konstanta Îº (misalnya 0,25) memperkecil tinggi profil agar permukaan tidak saling memotong; kode EMT-nya:


\>u=linspace(-5,5,60); v=linspace(0,6pi,240)'; // u vektor baris, v vektor kolom

\>h=u^2+u\*sin(v); R=10; th=v/6; // profil talang dan sudut

\>plot3d((R+u)\*cos(th),(R+u)\*sin(th),h,\>hue,color=green,scale=1.2): // (a) mendatar

\>plot3d((R+u)\*cos(v/3),(R+u)\*sin(v/3),h-0.3\*v,\>hue,color=green): // (b) spiral turun

\>R=20; ph=v/R; hh=0.25\*h; // (c) busur tegak

\>plot3d(u,(R-hh)\*sin(ph),R-(R-hh)\*cos(ph),\>hue,color=green,angle=-50Â°):


Penjelasan hasil:


Gambar (a), talang yang semula lurus kini membentuk busur setengah lingkaran dengan jari-jari tengah 10;
gelombang tetap muncul sepanjang busur dan sisi dalamnya lebih pendek daripada sisi luarnya.


Gambar (b) lintasan menjadi spiral turun satu putaran: ketinggian berkurang secara linear sehingga talang
tampak seperti seluncuran spiral.


Gambar (c) talang berbentuk lengkung seperti dasar papan peluncur: kedua ujungnya terangkat relatif terhadap
bagian tengah.


2.  Plot Fungsi Dua Variabel


Untuk grafik sebuah fungsi dapat dipakai: ekspresi sederhana dalam x dan y, nama fungsi dua variabel, atau
matriks data. Bawaannya adalah jaring kawat (wire grid) berisi dengan warna berbeda pada kedua sisi. Banyaknya
interval grid bawaan adalah 10, tetapi permukaan dibentuk dari 40x40 persegi panjang secara bawaan. Hal ini
dapat diubah:


n=40, n=[40,40]: jumlah garis grid pada setiap arah (kerapatan permukaan),


grid=10, grid=[10,10]: jumlah garis grid yang digambar pada setiap arah.


Kita pakai n=40 dan grid=10 bawaan.


\>plot3d("x^2+y^2"):


Penjelasan hasil: Paraboloid eliptik zâ€„=â€„xÂ²â€…+â€…yÂ²(paraboloid putar) pada [â€…âˆ’â€…1,â€†1]Â², dengan titik terendah
(0,0,0) dan nilai tertinggi 2 di keempat sudut. Irisan mendatar berupa lingkaran, irisan tegak berupa
parabola.


Interaksi pengguna dimungkinkan dengan parameter &gt;user. Tombol yang dapat ditekan:


* 
  kiri, kanan, atas, bawah : memutar sudut pandang,


* 
  +, âˆ’ : memperbesar atau memperkecil,


* 
  a : membuat anaglif (lihat bawah),


* 
  l : mengatur arah sumber cahaya (lihat bawah),


* 
  spasi : kembali ke pengaturan bawaan,


* 
  return (Enter) : mengakhiri interaksi.


\>plot3d("exp(-x^2+y^2)",\>user, ...  
\>    title="Turn with the vector keys (press return to finish)"):


Penjelasan hasil: Fungsi e^((âˆ’xÂ²+yÂ²))berbentuk pelana: menurun (lonceng) dalam arah-x dan menaik eksponensial
dalam arah-y. Karena &gt;user aktif, gambar dapat diputar dengan tombol panah; gambar di notebook hanya
memperlihatkan keadaan terakhir setelah Enter ditekan.


Rentang plot untuk fungsi dapat diatur dengan:


* 
  a,b (rentang x),


* 
  c,d (rentang y),


* 
  r (persegi simetris di sekitar (0,0)),


* 
  n (jumlah subinterval).


Beberapa parameter lain mengubah skala atau tampilan grafik:


* 
  fscale: mengubah skala nilai fungsi (bawaan &lt;fscale),


* 
  scale: bilangan atau vektor 1x2 untuk menskala arah-x dan arah-y,


* 
  frame: jenis bingkai (bawaan 1).


\>plot3d("exp(-(x^2+y^2)/5)",r=10,n=80,fscale=4,scale=1.2,frame=3,\>user):


Penjelasan hasil: Fungsi Gauss e^((âˆ’(xÂ²+yÂ²)/5)) pada [â€…âˆ’â€…10,â€†10]Â²berbentuk bukit lonceng dengan puncak 1 di
titik asal dan melandai ke 0 di tepi. n=80 membuat permukaan halus; fscale=4 menegakkan puncaknya agar tampak
jelas; frame=3 mengubah gaya bingkai.


Tampilan dapat diubah dengan banyak cara:


* 
  distance: jarak pandang ke plot,


* 
  zoom: nilai pembesaran,


* 
  angle: sudut terhadap sumbu-y negatif (radian),


* 
  height: tinggi pandang (radian).


Nilai bawaan dapat dilihat atau diubah dengan fungsi view(), yang mengembalikan parameter menurut urutan di
atas.


\>view


[5, 2.6, 2, 0.4]


Penjelasan hasil: Hasilnya [5, 2,6, 2, 0,4]: jarak pandang 5, zoom 2,6, sudut 2 radian (â‰ˆ 115Â°), dan tinggi
0,4 radian (â‰ˆ 23Â°).


Jarak yang lebih dekat memerlukan zoom lebih kecil; efeknya seperti lensa sudut lebar. Pada contoh berikut
angle=0 dan height=0 memandang dari sumbu-y negatif, sehingga label sumbu-y disembunyikan.


\>plot3d("x^2+y",distance=3,zoom=1,angle=pi/2,height=0):


Penjelasan hasil: Dengan height=0 kita memandang tepat sejajar bidang-xy, sehingga permukaan zâ€„=â€„xÂ²â€…+â€…y tampak
dari samping sebagai parabola zâ€„=â€„xÂ² (dalam arah-x) yang tidak punya kedalaman terlihat. Sumbu-y tersembunyi
karena searah garis pandang.


Plot selalu memandang ke pusat kubus plot. Pusat dapat dipindah dengan parameter center.


\>plot3d("x^4+y^2",a=0,b=1,c=-1,d=1,angle=-20Â°,height=20Â°, ...  
\>    center=[0.4,0,0],zoom=5):


Penjelasan hasil: Permukaan zâ€„=â€„xâ´â€…+â€…yÂ²dipotong pada 0â€„â‰¤â€„xâ€„â‰¤â€„1 dan â€…âˆ’â€…1â€„â‰¤â€„yâ€„â‰¤â€„1.Dengan center=[0.4,0,0] dan
zoom=5, tampilan diperbesar tepat pada bagian tengah plot.


Plot diskalakan agar muat dalam kubus satuan, sehingga jarak dan zoom tidak perlu diubah tergantung ukuran
plot; label tetap menunjukkan ukuran sebenarnya. Jika dimatikan dengan scale=false, kita harus memastikan plot
masih muat di jendela dengan mengubah jarak, zoom, dan memindah pusat.


\>plot3d("5\*exp(-x^2-y^2)",r=2,<fscale,<scale,distance=13,height=50Â°, ...  
\>    center=[0,0,-2],frame=3):


Penjelasan hasil: Bukit Gauss 5e^((âˆ’xÂ²âˆ’yÂ²))dengan tinggi puncak 5 digambar tanpa penskalaan (&lt;scale, &lt;fscale),
sehingga proporsi asli terjaga: bukit tampak tinggi dan runcing. distance=13 dan center=[0,0,âˆ’2] diperlukan
agar seluruh bukit muat di jendela.


2.1 Plot kutub


Plot kutub juga tersedia: parameter polar=true menggambar plot kutub. Fungsinya tetap berupa fungsi x dan y.
Parameter fscale menskalakan fungsi dengan skala sendiri; jika tidak, fungsi diskalakan agar muat dalam kubus.


\>plot3d("1/(x^2+y^2+1)",r=5,\>polar, ...  
\>   fscale=2,\>hue,n=100,zoom=4,\>contour,color=blue):


Penjelasan hasil: Fungsi 1/(xÂ²+yÂ²+1)hanya bergantung pada jarak ke pusat, sehingga permukaannya simetris
putar: topi lancip dengan puncak 1 di pusat yang menurun ke 0,04 di jarak 5. Garis kontur berupa lingkaran
sepusat. Plot kutub (&gt;polar) memakai jaring kutub sehingga lingkaran tergambar mulus.


\>function f(r) := exp(-r/2)\*cos(r); ...  
\>   plot3d("f(x^2+y^2)",\>polar,scale=[1,1,0.4],r=pi,frame=3,zoom=4):


Penjelasan hasil: Fungsi f(r)â€„=â€„e^((âˆ’r/2))cosrdipanggil dengan argumen râ€„=â€„xÂ²â€…+â€…yÂ²(kuadrat jarak). Hasilnya
permukaan bergelombang melingkar yang meredam menjauhi pusat, dengan puncak di pusat bernilai 1.
scale=[1,1,0.4] memipihkan arah-z sebesar 0,4.


2.2 Benda putar dengan parameter rotate


Parameter rotate memutar sebuah fungsi dalam x terhadap sumbu: rotate=1 memakai sumbu-x, rotate=2 memakai
sumbu-z.


\>plot3d("x^2+1",a=-1,b=1,rotate=true,grid=5):


Penjelasan hasil: Kurva yâ€„=â€„xÂ²â€…+â€…1pada [â€…âˆ’â€…1,â€†1]diputar mengelilingi sumbu-x (rotate=true sama dengan
rotate=1). Karena yâ€„â‰¥â€„1, hasilnya cincin tebal (seperti donat) dengan lubang berjari-jari 1 di sepanjang
sumbu-x. grid=5 membuat jaring tampak jarang.


\>plot3d("x^2+1",a=-1,b=1,rotate=2,grid=5):


Penjelasan hasil: Pada rotate=2 fungsi zâ€„=â€„xÂ²â€…+â€…1Â diputar terhadap sumbu-z sehingga menjadi paraboloid
putarzâ€„=â€„rÂ²â€…+â€…1 dengan puncak terendah (0,0,1) dan membuka ke atas.


\>plot3d("sqrt(25-x^2)",a=0,b=5,rotate=1):


Penjelasan hasil: Kurva $y = \sqrt{}(25 - xÂ²)$pada 0â€„â‰¤â€„xâ€„â‰¤â€„5adalah seperempat lingkaran jari-jari 5. Jika
diputar terhadap sumbu-x, terbentuk setengah bola (belahan bola) berjari-jari 5 dengan volume (2/3)Ï€Â·5Â³ â‰ˆ
261,8. Hal ini sesuai rumus Vâ€„=â€„Ï€âˆ«â‚€âµ(25âˆ’xÂ²)dxâ€„=â€„Ï€(125âˆ’125/3)â€„=â€„250Ï€/3â€„â‰ˆâ€„261,â€†8.


\>plot3d("x\*sin(x)",a=0,b=6pi,rotate=2):


Penjelasan hasil: Kurva zâ€„=â€„xsinxpada [0, 6Ï€] diputar terhadap sumbu-z membentuk permukaan gelombang melingkar
dengan amplitudo yang makin besar (seperti riak di atas air yang membesar ke tepi).


3.  Tiga fungsi sekaligus


Berikut plot dengan tiga fungsi: xâ€„=â€„x,â€†yâ€„=â€„xÂ²â€…+â€…yÂ²,â€†zâ€„=â€„y (ketiganya fungsi dari parameter x dan y). Dengan
tiga ekspresi, plot3d menggambar permukaan parametrik.


\>plot3d("x","x^2+y^2","y",r=2,zoom=3.5,frame=3):


Penjelasan hasil: Pasangan koordinat (X,Y,Z)â€„=â€„(x,xÂ²+yÂ²,y) memetakan bidang-xy ke permukaan di ruang. Karena
Yâ€„=â€„xÂ²â€…+â€…yÂ²danZâ€„=â€„y, permukaan yang terbentuk adalah parabola tegak (Y=XÂ²+ZÂ²),yaitu paraboloid yang sumbunya
sejajar sumbu-Y. Inilah bedanya dengan zâ€„=â€„f(x,y): kita bebas memilih bentuk X, Y, Z.


3.  Plot Kontur


Euler menambahkan garis-garis grid pada plot. Sebagai gantinya dapat dipakai garis tinggi dan rona satu warna
atau rona spektral. Euler dapat menggambar tinggi fungsi dengan arsiran. Pada semua plot 3D, Euler dapat
membuat anaglif merah/sian.


\> hue: mengaktifkan arsiran cahaya sebagai pengganti kawat,

\>contour: menggambar garis kontur otomatis,


level=... (atau levels): vektor nilai untuk garis kontur.


Bawaannya level="auto", yang menghitung beberapa garis tinggi secara otomatis. Seperti terlihat pada plot,
tingkat tersebut sebenarnya berupa rentang tinggi. Gaya bawaan dapat diubah. Untuk plot kontur berikut dipakai
grid halus 100x100 titik, fungsi dan plot diskalakan, dan sudut pandang diubah.


\>plot3d("exp(-x^2-y^2)",r=2,n=100,level="thin", ...  
\>    \>contour,\>spectral,fscale=1,scale=1.1,angle=45Â°,height=20Â°):


Penjelasan hasil: Bukit Gauss e^((âˆ’xÂ²âˆ’yÂ²))berwarna spektral: biru di dataran rendah dan merah di puncak. Garis
kontur tipis ("thin") berupa lingkaran sepusat. Garis tinggi rapat di lereng curam dan renggang di dekat
puncak dan kaki bukit.


\>plot3d("exp(x\*y)",angle=100Â°,\>contour,color=green):


Penjelasan hasil: Fungsi e^((xy)) bernilai 1 sepanjang sumbu-x dan sumbu-y, naik tajam di kuadran I dan III
(xy&gt;0), serta mendekati 0 di kuadran II dan IV. Kurva tinggi adalah hiperbola xy = konstan.


Arsiran bawaan berwarna abu-abu, tetapi tersedia pula rentang warna spektral: &gt;spectral memakai skema spektral
bawaan, dan color=... memakai warna atau skema khusus. Pada plot berikut dipakai skema spektral bawaan dengan
jumlah titik diperbanyak agar tampak sangat halus.


\>plot3d("x^2+y^2",\>spectral,\>contour,n=100):


Penjelasan hasil: Paraboloid putar zâ€„=â€„xÂ²â€…+â€…yÂ² dengan warna spektral dan kontur bawaan. Tinggi diwarnai dari
biru (rendah) ke merah (tinggi), dan garis kontur berupa lingkaran sepusat dengan jarak makin rapat ke arah
tepi karena kemiringan bertambah.


Sebagai ganti garis tinggi otomatis, nilai garis tinggi dapat ditentukan sendiri. Ini menghasilkan garis
tinggi tipis, bukan rentang tinggi.


\>plot3d("x^2-y^2",0,5,0,5,level=-1:0.1:1,color=redgreen):


Penjelasan hasil: Permukaan pelana zâ€„=â€„xÂ²â€…âˆ’â€…yÂ² diberi warna redgreen: merah untuk nilai negatif (y lebih besar
dari x) dan hijau untuk nilai positif. Garis tinggi zâ€„=â€„c berupa hiperbola; pada garis zâ€„=â€„0 (yaitu y = Â±x)
warnanya berganti.


Pada plot berikut dipakai dua pita tinggi yang lebar: dari âˆ’0,1 sampai 1 dan dari 0,9 sampai 1. Ini dimasukkan
sebagai matriks dengan batas level sebagai kolom. Selain itu ditambahkan grid 10 interval pada tiap arah.


\>plot3d("x^2+y^3",level=[-0.1,0.9;0,1], ...  
\>    \>spectral,angle=30Â°,grid=10,contourcolor=gray):


Penjelasan hasil: Dua pita kontur diarsir pada permukaan zâ€„=â€„xÂ²â€…+â€…yÂ³: pitaâ€…âˆ’â€…0,â€†1â€„â‰¤â€„zâ€„â‰¤â€„0dan 0,â€†9â€„â‰¤â€„zâ€„â‰¤â€„1.
Daerah di antara dua nilai z tersebut ditampilkan sebagai garis tebal abu-abu mengikuti permukaan.


Pada contoh berikut kita gambar himpunan penyelesaian dari persamaan


f(x,y)â€„=â€„x^(y)â€…âˆ’â€…y^(x)â€„=â€„0


Dipakai satu garis tipis sebagai garis tinggi.


\>plot3d("x^y-y^x",level=0,a=0,b=6,c=0,d=6,contourcolor=red,n=100):


Penjelasan hasil: Garis merah adalah himpunan (x,y)â€„:â€„x^(y)â€„=â€„y^(x),yang terdiri atas garis yâ€„=â€„x dan sebuah
cabang lengkung yang melalui (2,4) dan (4,2). Permukaan x^(y)â€…âˆ’â€…y^(x) bernilai sangat besar di sudut (puncak
sekitar Â±8887), sehingga permukaannya tampak datar di sekitar nol.


Bidang kontur dapat ditampilkan di bawah plot. Warna dan jaraknya dari plot dapat ditentukan.


\>plot3d("x^2+y^4",\>cp,cpcolor=green,cpdelta=0.2):


Penjelasan hasil: Permukaan zâ€„=â€„xÂ²â€…+â€…yâ´digambar dengan "bidang kontur" (contour plane) di bawahnya: peta
kontur dua dimensi yang diproyeksikan ke bidang di bawah plot. cpdelta=0,2 mengatur jaraknya dari dasar
permukaan. Kontur tampak berbentuk elips yang agak melebar dalam arah-y mendekati kotak.


Berikut beberapa gaya lain. Bingkai selalu dimatikan dan dipakai berbagai skema warna untuk plot dan grid.


\>figure(2,2); ...  
\>   expr="y^3-x^2"; ...  
\>   figure(1); ...  
\>    plot3d(expr,<frame,\>cp,cpcolor=spectral); ...  
\>   figure(2); ...  
\>    plot3d(expr,<frame,\>spectral,grid=10,cp=2); ...  
\>   figure(3); ...  
\>    plot3d(expr,<frame,\>contour,color=gray,nc=5,cp=3,cpcolor=greenred); ...  
\>   figure(4); ...  
\>    plot3d(expr,<frame,\>hue,grid=10,\>transparent,\>cp,cpcolor=gray); ...  
\>   figure(0):


Penjelasan hasil: Permukaan yÂ³â€…âˆ’â€…xÂ² digambar empat kali dalam kisi 2 x 2 dengan empat gaya: bidang kontur
spektral, spektral berjaring dengan bidang kontur gaya 2, kontur abu-abu dengan 5 garis (nc=5) dan bidang
kontur greenred, serta permukaan transparan dengan rona. Bentuk permukaannya sama (kurva kubik dalam y dan
parabola dalam x), hanya hiasan warnanya berbeda.


Terdapat pula skema spektral lain bernomor 1 sampai 9. Kita juga dapat memakai color=nilai, dengan nilai:
spectral (rentang biru sampai merah), white (rentang lebih pudar), yellowblue, purplegreen, blueyellow,
greenred, greenpurple, redgreen.


\>figure(3,3); ...  
\>   for i=1:9; ...  
\>    figure(i); plot3d("x^2+y^2",spectral=i,\>contour,\>cp,<frame,zoom=4); ...  
\>   end; ...  
\>   figure(0):


Penjelasan hasil: Sembilan paraboloid yang sama digambar dengan sembilan skema spektral (spectral=1 sampai 9)
dalam kisi 3 x 3. Hanya pewarnaannya yang berbeda; bentuk dan kontur sama.


Sumber cahaya dapat diubah dengan tombol l dan tombol panah selama interaksi pengguna, atau lewat parameter:
light (arah cahaya) dan amb (cahaya sekitar, antara 0 dan 1). Perhatikan bahwa program tidak membedakan sisi
plot dan tidak membuat bayangan. Untuk bayangan diperlukan Povray.


\>plot3d("-x^2-y^2", ...  
\>    hue=true,light=[0,1,1],amb=0,user=true, ...  
\>    title="Press l and cursor keys (return to exit)"):


Penjelasan hasil: Paraboloid terbalik zâ€„=â€„â€…âˆ’â€…xÂ²â€…âˆ’â€…yÂ²(kubah) disinari dari arah [0,1,1] tanpa cahaya sekitar
(amb=0). Bagian yang menghadap sumber cahaya tampak terang, sedangkan sisi yang membelakangi gelap.


Parameter color mengubah warna permukaan. Warna garis tinggi juga dapat diubah.


\>plot3d("-x^2-y^2",color=rgb(0.2,0.2,0),hue=true,frame=false, ...  
\>    zoom=3,contourcolor=red,level=-2:0.1:1,dl=0.01):


Penjelasan hasil: Kubah zâ€„=â€„â€…âˆ’â€…xÂ²â€…âˆ’â€…yÂ²berwarna gelap kehijauan (rgb(0,2; 0,2; 0)) dengan garis kontur merah
setiap 0,1 dari âˆ’2 sampai 1. dl=0,01 menentukan lebar tiap garis kontur. Garis tampak rapat di tepi karena
kemiringan besar.


Warna 0 memberi efek pelangi khusus.


\>plot3d("x^2/(x^2+y^2+1)",color=0,hue=true,grid=10):


Penjelasan hasil: Fungsi xÂ²/(xÂ²+yÂ²+1)bernilai 0 sepanjang sumbu-y dan mendekati 1 untuk |x| besar tetapi y
kecil; untuk |y| besar nilainya kembali mendekati 0. Efek pelangi (color=0) mewarnai ketinggian dari ungu
sampai merah.


Permukaan juga dapat dibuat transparan.


\>plot3d("x^2+y^2",\>transparent,grid=10,wirecolor=red):


Penjelasan hasil: Paraboloid transparan dengan jaring kawat merah: sisi belakang permukaan ikut terlihat,
sehingga bentuk "mangkuk" tampak jelas.


4.  Plot Implisit


4.1 Landasan teori


Himpunan titik (x, y, z) yang memenuhi f(x,y,z)â€„=â€„0 membentuk permukaan implisit. Contoh: bola
xÂ²â€…+â€…yÂ²â€…+â€…zÂ²â€…âˆ’â€…1â€„=â€„0.Tidak semua permukaan implisit dapat dituliskan sebagai zâ€„=â€„g(x,y) yang tunggal


Fitur plot3d mencakup plot implisit; plot ini menunjukkan himpunan nol suatu fungsi tiga variabel.
Penyelesaian


f(x,y,z)â€„=â€„0


dapat divisualisasikan dalam irisan sejajar bidang-xy, bidang-xz, dan bidang-yz.


implicit=1: irisan sejajar bidang-yz,


implicit=2: irisan sejajar bidang-xz,


implicit=4: irisan sejajar bidang-xy.


Nilai-nilai ini dapat dijumlahkan. Pada contoh berikut digambar himpunan


Mâ€„=â€„(x,y,z)â€„:â€„xÂ²â€…+â€…yÂ³â€…+â€…zyâ€„=â€„1


\>plot3d("x^2+y^3+z\*y-1",r=5,implicit=3):


Penjelasan hasil: implicit=3 (1 + 2) berarti irisan sejajar bidang-yz dan bidang-xz digabung. Permukaan tampak
sebagai kumpulan kurva irisan, dengan bagian tegak yang hampir lurus (karenazâ€„=â€„(1âˆ’xÂ²âˆ’yÂ³)/ymenuju tak hingga
ketika y mendekati 0).


\>c=1; d=1;

\>plot3d("((x^2+y^2-c^2)^2+(z^2-1)^2)\*((y^2+z^2-c^2)^2+(x^2-1)^2)\*((z^2+x^2-c^2)^2+(y^2-1)^2)-d",r=2,<frame,\>implicit,\>user):


Penjelasan hasil: Perintah ini menghasilkan galat pada notebook: "Cannot combine a 41x41 and a 1x81 matrix for
+!" (matriks 41x41 dan 1x81 tidak dapat dijumlahkan


\>plot3d("x^2+y^2+4\*x\*z+z^3",\>implicit,r=2,zoom=2.5):


Penjelasan hasil: Permukaan xÂ²â€…+â€…yÂ²â€…+â€…4xzâ€…+â€…zÂ³â€„=â€„0digambar dengan irisan pada ketiga arah (&gt;implicit tanpa
nilai menggambar irisan pada beberapa arah sekaligus). Bentuk yang tampak mirip dua kerucut yang bertemu,
seperti jam pasir.


5.  Plot Data 3D


Seperti plot2d, plot3d menerima data. Untuk objek 3D kita perlu memberikan matriks nilai x, y, dan z, atau
tiga fungsi atau ekspresi fx(x,y),â€†fy(x,y),â€†fz(x,y).


Î³(t,s)â€„=â€„(x(t,s),y(t,s),z(t,s))


Karena x, y, z berupa matriks, diasumsikan (t, s) menjalani grid persegi. Dengan demikian kita dapat
menggambar citra persegi panjang di ruang. Bahasa matriks Euler dapat dipakai untuk menghasilkan koordinat
secara efektif. Pada contoh berikut dipakai vektor baris t dan vektor kolom s untuk memparameterkan permukaan
bola. Pada gambar kita dapat menandai daerah, dalam kasus ini daerah kutub.


\>t=linspace(0,2pi,180); s=linspace(-pi/2,pi/2,90)'; ...  
\>   x=cos(s)\*cos(t); y=cos(s)\*sin(t); z=sin(s); ...  
\>   plot3d(x,y,z,\>hue, ...  
\>   color=blue,<frame,grid=[10,20], ...  
\>   values=s,contourcolor=red,level=[90Â°-24Â°;90Â°-22Â°], ...  
\>   scale=1.4,height=50Â°):


Penjelasan hasil: Bola satuan: t adalah bujur (0 sampai 2Ï€) dan s adalah lintang (âˆ’Ï€/2 sampai Ï€/2). Pita merah
di dekat kutub utara adalah daerah dengan lintang antara 66Â° dan 68Â° (90Â°âˆ’24Â° sampai 90Â°âˆ’22Â°), ditandai dengan
values=s dan level. Jaring grid=[10,20] menggambarkan 10 garis lintang dan 20 garis bujur.


Berikut contoh grafik sebuah fungsi:


\>t=-1:0.1:1; s=(-1:0.1:1)'; plot3d(t,s,t\*s,grid=10):


Penjelasan hasil: Permukaan z = ts adalah paraboloid hiperbolik (pelana) yang dilihat sebagai grafik fungsi: z
positif di kuadran I dan III dan negatif di kuadran II dan IV, dengan z = 0 sepanjang kedua sumbu.


Namun kita dapat membuat segala jenis permukaan. Berikut permukaan yang sama sebagai fungsi xâ€„=â€„yâ€…â‹…â€…zâ€„:â€„xâ€„=â€„yz


\>plot3d(t\*s,t,s,angle=180Â°,grid=10):


Penjelasan hasil: Dengan menukar peran koordinat (X, Y, Z) = (ts, t, s), permukaan yang sama (pelana) tampak
diputar: kini x merupakan fungsi dari (y, z). Sudut pandang angle=180Â° memperlihatkannya dari sisi sebaliknya.


Pada contoh berikut dibuat tampilan berarsir dari bola yang terdistorsi. Koordinat biasa untuk bola adalah


Î³(t,s)â€„=â€„(costcoss,sintcoss,sins),â€†0â€„â‰¤â€„tâ€„â‰¤â€„2Ï€,â€†â€…âˆ’â€…Ï€/2â€„â‰¤â€„sâ€„â‰¤â€„Ï€/2


(Catatan: pada notebook asli ditulis (cos t cos s, sin t sin s, cos s); rumus di atas adalah bentuk baku yang
sesuai dengan kode.) Kita distorsikan dengan faktor


d(t,s)â€„=â€„1â€…+â€…0,â€†2(cos4t+cos8s)


\>t=linspace(0,2pi,320); s=linspace(-pi/2,pi/2,160)'; ...  
\>   d=1+0.2\*(cos(4\*t)+cos(8\*s)); ...  
\>   plot3d(cos(t)\*cos(s)\*d,sin(t)\*cos(s)\*d,sin(s)\*d,hue=1, ...  
\>    light=[1,0,1],frame=0,zoom=5):


Penjelasan hasil: Jari-jari bola dikalikan faktor d yang berubah antara 0,6 dan 1,4: terbentuk 8 tonjolan di
sekeliling (cos 4t) dan 8 lipatan arah lintang (cos 8s), mirip bola berkerut atau bunga. Pada notebook asli
faktor distorsi tertulis (cos 4t + cos 8s)/4, sedangkan kodenya memakai 0,2 sebagai faktor.


5.1 Awan titik


Tentu saja awan titik juga dimungkinkan. Untuk menggambar data titik di ruang diperlukan tiga vektor
koordinat. Gayanya sama seperti plot2d dengan points=true.


\>n=500; ...  
\>    plot3d(normal(1,n),normal(1,n),normal(1,n),points=true,style="."):


Penjelasan hasil: Lima ratus titik acak berdistribusi normal baku di setiap koordinat membentuk awan berbentuk
gumpalan bola, paling padat di sekitar titik asal. Setiap kali dijalankan, gambarnya berbeda karena data acak.


5.2 Kurva di ruang


Kurva di ruang juga dapat digambar. Titik-titik kurva sebaiknya dihitung terlebih dahulu. Untuk kurva dipakai
urutan koordinat dan parameter wire=true.


\>t=linspace(0,8pi,500); ...  
\>   plot3d(sin(t),cos(t),t/10,\>wire,zoom=3):


Penjelasan hasil: Heliks (sint,cost,t/10): proyeksi pada bidang-xy berupa lingkaran satuan, sedangkan tinggi
bertambah 0,1 tiap radian. Pada 0â€„â‰¤â€„tâ€„â‰¤â€„8Ï€ terdapat 4 putaran penuh dengan tinggi akhir 8Ï€/10â€„â‰ˆâ€„2,â€†51.


\>t=linspace(0,4pi,1000); plot3d(cos(t),sin(t),t/2pi,\>wire, ...  
\>   linewidth=3,wirecolor=blue):


Penjelasan hasil: Heliks biru (cost,sint,t/2Ï€) dengan dua putaran penuh dan kenaikan 1 per putaran (jarak
antarlilitan = 1). linewidth=3 menebalkan garis.


\>X=cumsum(normal(3,100)); ...  
\>    plot3d(X[1],X[2],X[3],\>anaglyph,\>wire):


Penjelasan hasil: Jalan acak (random walk) tiga dimensi: jumlah kumulatif 100 langkah normal di tiap
koordinat. Mode &gt;anaglyph menggambar dua citra bergeser (merah dan sian) sehingga tampak tiga dimensi bila
dilihat dengan kacamata merah/sian.


EMT juga dapat menggambar dalam mode anaglif. Untuk melihat plot seperti itu diperlukan kacamata merah/sian.


\> plot3d("x^2+y^3",\>anaglyph,\>contour,angle=30Â°):


Penjelasan hasil: Permukaan zâ€„=â€„xÂ²â€…+â€…yÂ³dengan kontur dalam mode anaglif. Tepi permukaan tampak berwarna merah
dan sian karena dua citra digambar dari dua titik pandang yang sedikit berbeda.


Skema warna spektral sering dipakai pada plot karena menekankan tinggi fungsi.


\>plot3d("x^2\*y^3-y",\>spectral,\>contour,zoom=3.2):


Penjelasan hasil: Fungsi xÂ²yÂ³â€…âˆ’â€…ypada [âˆ’1,1]Â² berwarna dari biru (rendah) sampai merah (tinggi) dengan kontur.
Nilainya nol di y = 0 dan di yâ€„=â€„â€…Â±â€…1/x (di luar kotak untuk |x| &lt; 1 hanya berlaku pada y = 0).


5.3 Permukaan parametrik


Euler dapat menggambar permukaan parametrik apabila parameternya adalah nilai x, y, z dari citra grid persegi
panjang di ruang. Untuk demonstrasi berikut dibuat parameter u dan v, lalu koordinat ruang dihasilkan darinya.


\>u=linspace(-1,1,10); v=linspace(0,2\*pi,50)'; ...  
\>   X=(3+u\*cos(v/2))\*cos(v); Y=(3+u\*cos(v/2))\*sin(v); Z=u\*sin(v/2); ...  
\>   plot3d(X,Y,Z,\>anaglyph,<frame,\>wire,scale=2.3):


Penjelasan hasil: Ini pita MÃ¶bius: sebuah pita lebar 2 (u âˆˆ [âˆ’1,1]) mengelilingi lingkaran berjari-jari 3,
dengan setengah putaran (v/2) pada pita selama satu putaran penuh. Hasilnya permukaan satu sisi. Tampilan
kawat dengan anaglif memperlihatkan pita yang menyilang dirinya sendiri.


Berikut contoh yang lebih rumit, yang sangat memukau bila dilihat dengan kacamata merah/sian.


\>u:=linspace(-pi,pi,160); v:=linspace(-pi,pi,400)'; ...  
\>   x:=(4\*(1+.25\*sin(3\*v))+cos(u))\*cos(2\*v); ...  
\>   y:=(4\*(1+.25\*sin(3\*v))+cos(u))\*sin(2\*v); ...  
\>    z=sin(u)+2\*cos(3\*v); ...  
\>   plot3d(x,y,z,frame=0,scale=1.5,hue=1,light=[1,0,-1],zoom=2.8,\>anaglyph):


Penjelasan hasil: Tabung berpenampang lingkaran (cos u, sin u) yang sumbunya mengikuti kurva tertutup
(4(1+0,25sin3v)cos2v,...,2cos3v). Karena frekuensi 2 dan 3 tidak sama, tabung berkelok-kelok dan menyilang
dirinya sendiri, menyerupai simpul trefoil yang tebal.


6.  Plot Statistik


Plot batang (bar) juga dimungkinkan. Untuk itu kita harus memberikan:


* 
  x: vektor baris dengan n+1 elemen,


* 
  y: vektor kolom dengan n+1 elemen,


* 
  z: matriks nilai berukuran nxn.


* 
  z boleh lebih besar, tetapi hanya nxn nilai yang dipakai.


Pada contoh, pertama dihitung nilai-nilai, lalu x dan y disesuaikan agar vektor berpusat pada nilai yang
dipakai.


\>x=-1:0.1:1; y=x'; z=x^2+y^2; ...  
\>   xa=(x|1.1)-0.05; ya=(y\_1.1)-0.05; ...  
\>   plot3d(xa,ya,z,bar=true):


Penjelasan hasil: Paraboloid zâ€„=â€„xÂ²â€…+â€…yÂ²digambar sebagai diagram batang 3D: setiap sel grid 0,1 x 0,1 menjadi
kotak dengan tinggi nilai fungsi di pusat selnya. Operator "|" menggabung vektor secara mendatar dan "_"
secara tegak; xa dan ya diperpanjang satu elemen dan digeser 0,05 agar batang berpusat di titik grid.


Plot sebuah permukaan dapat dipecah menjadi dua bagian atau lebih.


\>x=-1:0.1:1; y=x'; z=x+y; d=zeros(size(x)); ...  
\>   plot3d(x,y,z,disconnect=2:2:20):


Penjelasan hasil: Bidang zâ€„=â€„xâ€…+â€…ydigambar terputus pada baris ke-2, 4, 6, ..., 20, sehingga tampak sebagai
pita-pita sejajar yang terpisah, bukan permukaan utuh.


Jika Anda memuat atau membuat matriks data M dari berkas dan perlu menggambarnya dalam 3D, Anda dapat
menskalakan matriks ke [âˆ’1,1] dengan scale(M), atau menskalakannya dengan &gt;zscale. Ini dapat digabung dengan
faktor skala individual yang diterapkan tambahan.


\>i=1:20; j=i'; ...  
\>   plot3d(i\*j^2+100\*normal(20,20),\>zscale,scale=[1,1,1.5],angle=-40Â°,zoom=1.8):


Penjelasan hasil: Matriks 20 x 20 dengan nilai iÂ·jÂ² ditambah derau normal berskala 100 digambar sebagai
permukaan. Karena z membesar cepat dengan j, permukaan menanjak tajam ke satu sudut; derau terlihat sebagai
tonjolan kecil. &gt;zscale menskalakan nilai z otomatis.


\>Z=intrandom(5,100,6); v=zeros(5,6); ...  
\>   loop 1 to 5; v[#]=getmultiplicities(1:6,Z[#]); end; ...  
\>   columnsplot3d(v',scols=1:5,ccols=[1:5]):


Penjelasan hasil: Lima kali pelemparan dadu 100 kali: v[i] menyimpan frekuensi muncul angka 1 sampai 6 pada
percobaan ke-i. columnsplot3d menggambar kolom 3D yang berwarna per percobaan (scols=1:5). Tiap kolom bernilai
sekitar 100/6 â‰ˆ 17 dengan fluktuasi acak.


7.  Permukaan Benda Putar


Bagian ini menunjukkan cara memutar kurva implisit (bentuk hati) mengelilingi sumbu. Pertama digambar kurvanya
di bidang.


\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>   style="#",color=red,<outline, ...  
\>   level=[-2;0],n=100):


Penjelasan hasil: Daerah dengan (xÂ²+yÂ²âˆ’1)Â³â€…âˆ’â€…xÂ²yÂ³â€„â‰¤â€„0adalah hati yang terisi merah, dengan lancip di bawah
(0,âˆ’1) dan dua lengkung atas.


\>ekspresi &= (x^2+y^2-1)^3-x^2\*y^3; $ekspresi


Kita ingin memutar kurva hati itu mengelilingi sumbu-y. Berikut ekspresi yang mendefinisikan hati:


f(x,y)â€„=â€„(xÂ²+yÂ²âˆ’1)Â³â€…âˆ’â€…xÂ²yÂ³


Berikutnya kita misalkan x = r cos a dan y = r sin a (koordinat kutub).


\>function fr(r,a) &= ekspresi with [x=r\*cos(a),y=r\*sin(a)] | trigreduce; $fr(r,a)


(rÂ²âˆ’1)Â³â€…+â€…(sin5aâˆ’sin3aâˆ’2sina)râµ/16


Ini memungkinkan kita mendefinisikan fungsi numerik yang menyelesaikan r jika a diberikan. Dengan fungsi
tersebut kita dapat menggambar hati yang diputar sebagai permukaan parametrik.


\>function map f(a) := bisect("fr",0,2;a); ...  
\>   t=linspace(-pi/2,pi/2,100); r=f(t); ...  
\>   s=linspace(pi,2pi,100)'; ...  
\>   plot3d(r\*cos(t)\*sin(s),r\*cos(t)\*cos(s),r\*sin(t), ...  
\>   \>hue,<frame,color=red,zoom=4,amb=0,max=0.7,grid=12,height=50Â°):


Penjelasan hasil: bisect mencari akar r(a) untuk setiap sudut t pada selang [0,2]; hasilnya jari-jari hati
untuk tiap arah. Dengan s dari Ï€ sampai 2Ï€ (setengah putaran) permukaan putar hanya digambar separuh, sehingga
bagian dalamnya terlihat. Hasilnya adalah "hati 3D" merah yang terpotong.


Berikut plot 3D dari gambar di atas yang diputar terhadap sumbu-z. Kita definisikan fungsi yang menggambarkan
objek tersebut.


\>function f(x,y,z) ...  
\>  
$r=x^2+y^2;


$return (r+z^2-1)^3-r*z^3;


$ endfunction


\>plot3d("f(x,y,z)", ...  
\>   xmin=0,xmax=1.2,ymin=-1.2,ymax=1.2,zmin=-1.2,zmax=1.4, ...  
\>   implicit=1,angle=-30Â°,zoom=2.5,n=[10,100,60],\>anaglyph):


Penjelasan hasil: Fungsi f(x,y,z)â€„=â€„(r+zÂ²âˆ’1)Â³â€…âˆ’â€…rzÂ³dengan râ€„=â€„xÂ²â€…+â€…yÂ² adalah hati yang diputar penuh
mengelilingi sumbu-z. Dengan implicit=1 dan batas x dari 0 sampai 1,2 hanya irisan sejajar bidang-yz pada x â‰¥
0 yang digambar sehingga terlihat potongan separuh hati dengan anaglif merah/sian.


8.  Plot 3D Khusus


Fungsi plot3d sangat berguna tetapi tidak memenuhi semua kebutuhan. Selain rutin-rutin dasar, kita dapat
membuat plot berbingkai dari objek apa pun. Meskipun Euler bukan program 3D, ia dapat menggabungkan beberapa
objek dasar. Berikut visualisasi paraboloid dan bidang singgungnya.


\>function myplot ...  
\>  
$ y=-1:0.01:1; x=(-1:0.01:1)';


$ plot3d(x,y,0.2*(x-0.1)/2,&lt;scale,&lt;frame,&gt;hue, ..


$ hues=0.5,&gt;contour,color=orange);


$ h=holding(1);


$ plot3d(x,y,(x^2+y^2)/2,&lt;scale,&lt;frame,&gt;contour,&gt;hue);


$ holding(h);


$endfunction


Sekarang framedplot() menyediakan bingkai dan mengatur sudut pandang.


\>framedplot("myplot",[-1,1,-1,1,0,1],height=0,angle=-30Â°, ...  
\>    center=[0,0,-0.7],zoom=3):


Penjelasan hasil: Paraboloid zâ€„=â€„(xÂ²+yÂ²)/2digambar bersama bidang oranye 0,1(x âˆ’ 0,1) yang memotongnya.
holding(1) menahan plot pertama (bidang) sementara plot kedua (paraboloid) ditambahkan. Pada gambar tampak
bidang memotong paraboloid dan garis perpotongannya.


Dengan cara yang sama kita dapat menggambar bidang kontur secara manual. Perhatikan bahwa plot3d() mengatur
jendela menjadi fullwindow() secara bawaan, sedangkan plotcontourplane() mengasumsikannya.


\>x=-1:0.02:1.1; y=x'; z=x^2-y^4;

\>function myplot (x,y,z) ...  
\>  
$ zoom(2);


$ wi=fullwindow();


$ plotcontourplane(x,y,z,level="auto",&lt;scale);


$ plot3d(x,y,z,&gt;hue,&lt;scale,&gt;add,color=white,level="thin");


$ window(wi);


$ reset();


$endfunction


\>myplot(x,y,z):


Penjelasan hasil: Permukaan zâ€„=â€„xÂ²â€…âˆ’â€…yâ´berwarna putih dengan garis kontur tipis, dan di bawahnya digambar
bidang kontur (peta garis tinggi) berwarna. Bentuknya seperti pelana: naik dalam arah-x dan turun dalam
arah-y, dengan perubahan lebih tajam pada y karena pangkat empat.


9.  Animasi


Euler dapat memakai bingkai (frame) untuk menghitung animasi lebih dulu. Salah satu fungsi yang memakai teknik
ini adalah rotate. Fungsi ini dapat mengubah sudut pandang dan menggambar ulang plot 3D. Fungsi memanggil
addpage() untuk setiap plot baru, lalu akhirnya menganimasikan plot-plot tersebut. Pelajari kode sumber rotate
untuk detail lebih lanjut.


\>function testplot () := plot3d("x^2+y^3"); ...  
\>   rotate("testplot"); testplot():


Penjelasan hasil: Permukaan zâ€„=â€„xÂ²â€…+â€…yÂ³diputar secara animasi mengelilingi sumbu tegak. Gambar di notebook
adalah satu bingkai dari animasi (dan bingkai terakhir hasil testplot()).


10. Menggambar dengan Povray


Dengan bantuan berkas Euler povray.e, Euler dapat menghasilkan berkas Povray. Hasilnya sangat bagus dilihat.
Anda perlu memasang Povray (32bit atau 64bit) dari http://www.povray.org/, dan menaruh subdirektori "bin"
Povray ke dalam path lingkungan, atau mengisi variabel "defaultpovray" dengan path lengkap yang menunjuk ke
"pvengine.exe".


Antarmuka Povray Euler menghasilkan berkas Povray di direktori home pengguna dan memanggil Povray untuk
memproses berkas tersebut. Nama berkas bawaannya current.pov dan direktori bawaannya eulerhome(), biasanya
c:\Users\NamaPengguna\Euler. Povray menghasilkan berkas PNG yang dapat dimuat Euler ke notebook. Untuk
membersihkan berkas-berkas ini, gunakan povclear().


Fungsi pov3d sejalan dengan plot3d. Ia dapat menghasilkan grafik fungsi f(x,y), atau permukaan dengan
koordinat X,Y,Z dalam matriks, termasuk garis tinggi opsional. Fungsi ini menjalankan ray-tracer secara
otomatis dan memuat hasilnya ke notebook Euler.


Selain pov3d(), ada banyak fungsi yang menghasilkan objek Povray. Fungsi-fungsi ini mengembalikan string
berisi kode Povray untuk objek tersebut. Untuk memakainya, mulai berkas Povray dengan povstart(), lalu pakai
writeln(...) untuk menulis objek ke berkas adegan (scene), dan akhiri dengan povend(). Secara bawaan ray-
tracer akan berjalan dan PNG yang dihasilkan disisipkan ke notebook Euler.


Fungsi objek memiliki parameter "look" yang membutuhkan string berisi kode Povray untuk tekstur dan finishing
objek. Fungsi povlook() dapat dipakai untuk membuat string ini; ia punya parameter warna, transparansi, Phong
shading, dan sebagainya.


Perhatikan bahwa semesta Povray memiliki sistem koordinat lain. Antarmuka ini menerjemahkan semua koordinat ke
sistem Povray, sehingga kita tetap dapat berpikir dalam sistem koordinat Euler dengan sumbu-z mengarah ke atas
dan sumbu x, y, z mengikuti kaidah tangan kanan. Anda perlu memuat berkas povray.


\>load povray;


Pastikan direktori bin Povray ada di path. Jika tidak, ubah variabel berikut agar berisi path ke program
povray.


\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe


Sebagai kesan pertama, kita gambar fungsi sederhana. Perintah berikut menghasilkan berkas povray di direktori
pengguna dan menjalankan Povray untuk melacak sinar berkas tersebut. Jika Anda menjalankan perintah berikut,
GUI Povray akan terbuka, menjalankan berkas, lalu menutup otomatis. Karena alasan keamanan, Anda akan ditanya
apakah mengizinkan berkas exe dijalankan; tekan cancel untuk menghentikan pertanyaan selanjutnya. Anda mungkin
perlu menekan OK pada jendela Povray untuk mengonfirmasi dialog awal.


\>plot3d("x^2+y^2",zoom=2):


Penjelasan hasil: Perintah ini menggambar paraboloid dengan plot3d biasa (bukan Povray) sebagai pembanding;
gambarnya sama dengan gambar paraboloid pada Bab 3 sehingga tidak diulang. Perintah sesudahnya memakai pov3d.


\>pov3d("x^2+y^2",zoom=3);


Penjelasan hasil: Paraboloid zâ€„=â€„xÂ²â€…+â€…yÂ²hasil ray-tracing Povray: permukaan hijau halus dengan pencahayaan
realistis dan tiga sumbu koordinat berpanah. Kualitasnya jauh lebih halus daripada plot3d.


Kita dapat membuat fungsi transparan dan menambahkan finishing lain. Kita juga dapat menambahkan garis tinggi
pada plot fungsi.


\>pov3d("x^2+y^3",axiscolor=red,angle=-45Â°,\>anaglyph, ...  
\>    look=povlook(cyan,0.2),level=-1:0.5:1,zoom=3.8);


Penjelasan hasil: Permukaan zâ€„=â€„xÂ²â€…+â€…yÂ³berwarna biru agak transparan (0,2) dengan garis tinggi abu-abu pada
zâ€„=â€„â€…âˆ’â€…1,â€†â€…âˆ’â€…0,â€†5,â€†0,â€†0,â€†5, 1 dan sumbu merah. Transparansi memungkinkan bagian belakang permukaan terlihat.


Kadang diperlukan mencegah penskalaan fungsi dan menskalakan fungsi secara manual. Kita gambar himpunan titik
di bidang kompleks yang hasil kali jaraknya ke 1 dan âˆ’1 sama dengan 1 (lemniskat Bernoulli).


\>pov3d("((x-1)^2+y^2)\*((x+1)^2+y^2)/40",r=2, ...  
\>    angle=-120Â°,level=1/40,dlevel=0.005,light=[-1,1,1],height=10Â°,n=50, ...  
\>    <fscale,zoom=3.8);


Penjelasan hasil: Permukaan zâ€„=â€„|zÂ²âˆ’1|Â²/40 dengan $\left| (x - 1) + iy \right| \cdot \left| (x + 1) + iy
\right| = \sqrt{}\left( (x - 1)Â² + yÂ² \right) \cdot \sqrt{}\left( (x + 1)Â² + yÂ² \right).$Garis tinggi pada
zâ€„=â€„1/40(dengan lebar dlevel=0,005) memperlihatkan kurva Cassini yang membentuk angka delapan (lemniskat)
karena hasil kali jarak ke dua titik fokus (1 dan âˆ’1) sama dengan 1.


10.1 Menggambar dengan koordinat


Sebagai ganti fungsi, kita dapat menggambar dengan koordinat. Seperti pada plot3d, diperlukan tiga matriks
untuk mendefinisikan objek. Pada contoh berikut kita putar sebuah fungsi mengelilingi sumbu-z.


\>function f(x) := x^3-x+1; ...  
\>   x=-1:0.01:1; t=linspace(0,2pi,50)'; ...  
\>   Z=x; X=cos(t)\*f(x); Y=sin(t)\*f(x); ...  
\>   pov3d(X,Y,Z,angle=40Â°,look=povlook(red,0.1),height=50Â°,axis=0,zoom=4,light=[10,5,15]);


Penjelasan hasil: Radius f(z)â€„=â€„zÂ³â€…âˆ’â€…zâ€…+â€…1sebagai fungsi tinggi z menghasilkan vas: di zâ€„=â€„â€…âˆ’â€…1 dan zâ€„=â€„1jari-
jari 1, menyempit-melebar di antaranya (f minimum â‰ˆ 0,615 di z â‰ˆ 0,577 dan maksimum â‰ˆ 1,385 di z â‰ˆ âˆ’0,577).
Pada PDF hanya 8 sudut dipakai sehingga permukaan tampak bersegi.


Pada contoh berikut kita gambar gelombang teredam yang dihasilkan dengan bahasa matriks Euler. Kita juga
tunjukkan cara menambahkan objek lain ke adegan pov3d. Perhatikan bahwa plot3d menskalakan plot agar muat
dalam kubus satuan.


\>r=linspace(0,1,80); phi=linspace(0,2pi,80)'; ...  
\>   x=r\*cos(phi); y=r\*sin(phi); z=exp(-5\*r)\*cos(8\*pi\*r)/3; ...  
\>   pov3d(x,y,z,zoom=6,axis=0,height=30Â°,add=povsphere([0.5,0,0.25],0.15,povlook(red)), ...  
\>    w=500,h=300);


Penjelasan hasil: Gelombang air teredam zâ€„=â€„e^((âˆ’5r))cosâ€†(8Ï€r)/3dalam koordinat kutub (r, Ï†): riak melingkar
yang mengecil menjauhi pusat. Sebuah bola ditambahkan lewat add=povsphere(pusat, jari-jari, tampilan) sebagai
objek tambahan dalam adegan.


Dengan metode shading lanjutan Povray, sangat sedikit titik pun dapat menghasilkan permukaan yang sangat
mulus. Hanya di batas dan di bayangan trik ini mungkin terlihat. Untuk itu kita perlu menambahkan vektor
normal di setiap titik matriks.


\>Z &= x^2\*y^3


Persamaan permukaannya adalah [x, y, Z]. Kita hitung dua turunan terhadap x dan y, lalu hasil kali silangnya
sebagai normal.


\>dx &= diff([x,y,Z],x); dy &= diff([x,y,Z],y);


Kita definisikan normal sebagai hasil kali silang turunan-turunan itu, dan definisikan fungsi koordinat.


\>N &= crossproduct(dx,dy); NX &= N[1]; NY &= N[2]; NZ &= N[3]; N,


Penjelasan hasil: Vektor normal permukaan zâ€„=â€„xÂ²yÂ³adalah Nâ€„=â€„(âˆ’z_(x),âˆ’z_(y),1)â€„=â€„(âˆ’2xyÂ³,âˆ’3xÂ²yÂ²,1), yaitu hasil
kali silang vektor singgung (1,0,z_x) dan (0,1,z_y). Povray memakainya untuk menghitung pencahayaan yang
halus.


Kita hanya memakai 25 titik.


\>x=-1:0.5:1; y=x';

\>pov3d(x,y,Z(x,y),angle=10Â°, ...  
\>    xv=NX(x,y),yv=NY(x,y),zv=NZ(x,y),<shadow);


Penjelasan hasil: Meskipun hanya 5 x 5 titik, permukaan z = xÂ²yÂ³ tampak mulus karena normal tiap titik ikut
dikirim ke Povray (xv, yv, zv). Tepi permukaan tetap tampak bersegi.


Berikut simpul trefoil buatan A. Busser di Povray. Ada versi yang lebih baik di contoh-contoh. Lihat:
Examples\Trefoil Knot | Trefoil Knot. Untuk tampilan bagus dengan titik tidak terlalu banyak, kita tambahkan
vektor normal. Kita pakai Maxima untuk menghitung normal. Pertama, tiga fungsi untuk koordinat sebagai
ekspresi simbolik.


\>X &= ((4+sin(3\*y))+cos(x))\*cos(2\*y); ...  
\>   Y &= ((4+sin(3\*y))+cos(x))\*sin(2\*y); ...  
\>   Z &= sin(x)+2\*cos(3\*y);


Lalu dua vektor turunan terhadap x dan y.


\>dx &= diff([X,Y,Z],x); dy &= diff([X,Y,Z],y);


Sekarang normal, yaitu hasil kali silang kedua turunan.


\>dn &= crossproduct(dx,dy);


Kita evaluasi semuanya secara numerik.


\>x:=linspace(-%pi,%pi,40); y:=linspace(-%pi,%pi,100)';


Vektor normal adalah evaluasi ekspresi simbolik dn[i] untuk i = 1, 2, 3. Sintaksnya &amp;"ekspresi"(parameter).
Ini merupakan alternatif metode pada contoh sebelumnya, ketika kita mendefinisikan ekspresi simbolik NX, NY,
NZ lebih dulu.


\>pov3d(X(x,y),Y(x,y),Z(x,y),\>anaglyph,axis=0,zoom=5,w=450,h=350, ...  
\>    <shadow,look=povlook(blue), ...  
\>    xv=&"dn[1]"(x,y), yv=&"dn[2]"(x,y), zv=&"dn[3]"(x,y));


Penjelasan hasil: Tabung yang sumbunya berupa kurva simpul (frekuensi 2 dan 3) menghasilkan simpul trefoil
tiga dimensi yang halus. Tabung diparameterkan oleh sudut penampang x dan sudut sepanjang kurva y; normal
dihitung otomatis oleh Maxima.


Kita juga dapat menghasilkan grid 3D.


\>povstart(zoom=4); ...  
\>   x=-1:0.5:1; r=1-(x+1)^2/6; ...  
\>   t=(0Â°:30Â°:360Â°)'; y=r\*cos(t); z=r\*sin(t); ...  
\>   writeln(povgrid(x,y,z,d=0.02,dballs=0.05)); ...  
\>   povend();


Penjelasan hasil: Jaring kawat 3D berbentuk bola lonjong: lingkaran-lingkaran berjari-jari
r(x)â€„=â€„1â€…âˆ’â€…(x+1)Â²/6dipasang tiap 30Â° dan di sepanjang xâ€„=â€„â€…âˆ’â€…1,â€†â€…âˆ’â€…0,â€†5,â€†0,â€†0,â€†5, 1. Tiap titik simpul diberi
bola kecil (dballs=0,05) dan tiap rusuk berupa silinder tipis (d=0,02).


Dengan povgrid(), kurva juga mungkin digambar.


\>povstart(center=[0,0,1],zoom=3.6); ...  
\>   t=linspace(0,2,1000); r=exp(-t); ...  
\>   x=cos(2\*pi\*10\*t)\*r; y=sin(2\*pi\*10\*t)\*r; z=t; ...  
\>   writeln(povgrid(x,y,z,povlook(red))); ...  
\>   writeAxis(0,2,axis=3); ...  
\>   povend();


Penjelasan hasil: Heliks kerucut menyempit: jari-jari e^((âˆ’t))mengecil sedangkan tinggi z = t naik dari 0
sampai 2 dengan 10 putaran. Bentuknya seperti pegas berbentuk kerucut. writeAxis(0,2,axis=3) menambah sumbu-z
dari 0 sampai 2.


11. Objek Povray


Di atas kita memakai pov3d untuk menggambar permukaan. Antarmuka Povray Euler juga dapat menghasilkan objek
Povray. Objek-objek ini disimpan sebagai string di Euler dan perlu ditulis ke berkas Povray. Kita mulai
keluaran dengan povstart().


\>povstart(zoom=4);


Pertama kita definisikan tiga silinder dan menyimpannya dalam string di Euler. Fungsi povx() dan sejenisnya
hanya mengembalikan vektor [1,0,0] yang dapat dipakai sebagai gantinya.


\>c1=povcylinder(-povx,povx,1,povlook(red)); ...  
\>   c2=povcylinder(-povy,povy,1,povlook(yellow)); ...  
\>   c3=povcylinder(-povz,povz,1,povlook(blue)); ...  
\>  
String tersebut berisi kode Povray yang tidak perlu kita pahami pada tahap ini.


\>c2


cylinder { &lt;0,0,-1&gt;, &lt;0,0,1&gt;, 1


texture { pigment { color rgb &lt;0.941176,0.941176,0.392157&gt; } }


finish { ambient 0.2 }


}


Penjelasan hasil: Output berupa teks kode Povray: silinder dari titik &lt;0,0,âˆ’1&gt; ke &lt;0,0,1&gt; berjari-jari 1,
dengan warna kuning dan cahaya sekitar 0,2. Perhatikan bahwa c2 dibuat dari -povy sampai povy (sumbu-y Euler),
tetapi diterjemahkan ke sistem koordinat Povray sehingga tampak sebagai sumbu-z.


Seperti terlihat, kita menambahkan tekstur pada objek dalam tiga warna berbeda. Hal itu dilakukan oleh
povlook(), yang mengembalikan string berisi kode Povray yang relevan. Kita dapat memakai warna bawaan Euler
atau mendefinisikan warna sendiri. Kita juga dapat menambahkan transparansi atau mengubah cahaya sekitar.


\>povlook(rgb(0.1,0.2,0.3),0.1,0.5)


texture { pigment { color rgbf &lt;0.101961,0.2,0.301961,0.1&gt; } }


finish { ambient 0.5 }


Sekarang kita definisikan objek irisan (intersection) dan menuliskan hasilnya ke berkas.


\>writeln(povintersection([c1,c2,c3]));


Irisan tiga silinder sulit divisualisasikan jika Anda belum pernah melihatnya.


\>povend;


Penjelasan hasil: Irisan tiga silinder berjari-jari sama yang sumbunya saling tegak lurus (Steinmetz solid,
dengan sumbu x, y, z) adalah benda cembung dengan 12 permukaan lengkung. Pada gambar tiap warna (merah, biru,
hijau) menandai bagian permukaan yang berasal dari satu silinder. Volume irisan tiga silinder berjari-jari 1
adalah 8(2 âˆ’ âˆš2) â‰ˆ 4,686.


Fungsi-fungsi berikut menghasilkan sebuah fraktal secara rekursif. Fungsi pertama menunjukkan cara Euler
menangani objek Povray sederhana. Fungsi povbox() mengembalikan string yang berisi koordinat kotak, tekstur,
dan finishing.


\>function onebox(x,y,z,d) := povbox([x,y,z],[x+d,y+d,z+d],povlook());

\>function fractal (x,y,z,h,n) ...  
\>  
$ if n==1 then writeln(onebox(x,y,z,h));


$ else


$ h=h/3;


$ fractal(x,y,z,h,n-1);


$ fractal(x+2*h,y,z,h,n-1);


$ fractal(x,y+2*h,z,h,n-1);


$ fractal(x,y,z+2*h,h,n-1);


$ fractal(x+2*h,y+2*h,z,h,n-1);


$ fractal(x+2*h,y,z+2*h,h,n-1);


$ fractal(x,y+2*h,z+2*h,h,n-1);


$ fractal(x+2*h,y+2*h,z+2*h,h,n-1);


$ fractal(x+h,y+h,z+h,h,n-1);


$ endif;


$endfunction


\>povstart(fade=10,<shadow);

\>fractal(-1,-1,-1,2,4);

\>povend();


Penjelasan hasil: Fraktal serupa spons Menger/kubus Sierpinski: tiap kubus dibagi menjadi 3x3x3 dan hanya 9
subkubus (delapan sudut dan satu pusat) yang dipertahankan, secara rekursif sampai kedalaman n=4. Total ada 9â´
= 6561 kubus kecil. Dimensi fraktalnya log 9 / log 3 = 2.


Selisih (difference) memungkinkan kita memotong satu objek dari objek lain. Seperti irisan, ini bagian dari
objek CSG Povray.


\>povstart(light=[5,-5,5],fade=10);


Pada demonstrasi ini kita mendefinisikan objek di Povray, bukan string di Euler. Definisi langsung ditulis ke
berkas. Koordinat kotak -1 berarti [-1,-1,-1].


\>povdefine("mycube",povbox(-1,1));


Kita dapat memakai objek ini pada povobject(), yang mengembalikan string seperti biasa.


\>c1=povobject("mycube",povlook(red));


Kita buat kubus kedua, lalu diputar dan diskalakan sedikit.


\>c2=povobject("mycube",povlook(yellow),translate=[1,1,1], ...  
\>    rotate=xrotate(10Â°)+yrotate(10Â°), scale=1.2);


Kemudian kita ambil selisih kedua objek, dan tambahkan tiga sumbu.


\>writeln(povdifference(c1,c2));

\>writeAxis(-1.2,1.2,axis=1); ...  
\>   writeAxis(-1.2,1.2,axis=2); ...  
\>   writeAxis(-1.2,1.2,axis=4); ...  
\>   povend();


Penjelasan hasil: Kubus merah [âˆ’1,1]Â³ dikurangi kubus kuning yang digeser ke (1,1,1), diperbesar 1,2 kali, dan
diputar sedikit. Hasilnya kubus merah dengan "lubang" sudut berbentuk kubus miring; bagian dalam lubang tampak
kuning-pucat.


11.1 Fungsi implisit di Povray


Povray dapat menggambar himpunan f(x,y,z)=0, seperti parameter implicit di plot3d, tetapi hasilnya jauh lebih
bagus. Sintaks fungsinya sedikit berbeda: Anda tidak dapat memakai keluaran ekspresi Maxima atau Euler.


((xÂ²+yÂ²âˆ’cÂ²)Â²+(zÂ²âˆ’1)Â²)â€…â‹…â€…((yÂ²+zÂ²âˆ’cÂ²)Â²+(xÂ²âˆ’1)Â²)â€…â‹…â€…((zÂ²+xÂ²âˆ’cÂ²)Â²+(yÂ²âˆ’1)Â²)â€„=â€„d


\>povstart(angle=70Â°,height=50Â°,zoom=4);

\>c=0.1; d=0.1; ...  
\>   writeln(povsurface("(pow(pow(x,2)+pow(y,2)-pow(c,2),2)+pow(pow(z,2)-1,2))\*(pow(pow(y,2)+pow(z,2)-pow(c,2),2)+pow(pow(x,2)-1,2))\*(pow(pow(z,2)+pow(x,2)-pow(c,2),2)+pow(pow(y,2)-1,2))-d",povlook(red))); ...  
\>   povend();


Error : Povray error!


Penjelasan hasil: Pada notebook, perintah ini menghasilkan galat "Povray error!". Penyebab yang mungkin:
variabel c dan d tidak dikenal di dalam string ekspresi Povray (variabel Euler tidak otomatis diteruskan;
nilainya harus ditulis langsung di dalam string), atau kurung/pow yang tidak seimbang.


Perbaikannya: ganti c dan d dengan angkanya (0.1) di dalam string.


\>povstart(angle=25Â°,height=10Â°);

\>writeln(povsurface("pow(x,2)+pow(y,2)\*pow(z,2)-1",povlook(blue),povbox(-2,2,"")));

\>povend();


Penjelasan hasil: Permukaan xÂ²â€…+â€…yÂ²zÂ²â€„=â€„1(dibatasi kotak [âˆ’2,2]Â³) digambar berwarna biru. Gambar untuk
perintah ini tidak ada pada PDF (hanya satu gambar implisit dari dua perintah). Bentuknya silinder elips yang
menyempit menuju sumbu-z: pada y atau z besar, x â†’ 0.


\>povstart(angle=70Â°,height=50Â°,zoom=4);

\>writeln(povsurface("pow(x,2)\*y-pow(y,3)-pow(z,2)",povlook(green))); ...  
\>   writeAxes(); ...  
\>   povend();


Penjelasan hasil: Permukaan xÂ²yâ€…âˆ’â€…yÂ³â€…âˆ’â€…zÂ²â€„=â€„0(atau zÂ²â€„=â€„y(xÂ²âˆ’yÂ²)â€„=â€„y(xâˆ’y)(x+y)) hanya ada untuk
y(xâˆ’y)(x+y)â€„â‰¥â€„0, sehingga permukaan terdiri atas tiga cuping yang bertemu di titik asal. Ini terlihat sebagai
tiga "daun" hijau pada gambar. Perhatikan sintaks pow(x,2) khas Povray.


11.2 Objek mesh


Pada contoh ini ditunjukkan cara membuat objek mesh dan menggambarnya dengan informasi tambahan. Kita ingin
memaksimalkan xy dengan syarat xâ€…+â€…yâ€„=â€„1 dan menunjukkan bahwa garis tinggi bersinggungan.


\>povstart(angle=-10Â°,center=[0.5,0.5,0.5],zoom=7);


Objek tidak dapat disimpan dalam string seperti sebelumnya karena terlalu besar. Jadi objek didefinisikan
dalam berkas Povray dengan #declare. Fungsi povtriangle() melakukannya secara otomatis dan dapat menerima
vektor normal seperti pov3d(). Berikut mendefinisikan objek mesh dan langsung menuliskannya ke berkas.


\>x=0:0.02:1; y=x'; z=x\*y; vx=-y; vy=-x; vz=1;

\>mesh=povtriangles(x,y,z,"",vx,vy,vz);


Sekarang kita definisikan dua cakram yang akan diiriskan dengan permukaan.


\>cl=povdisc([0.5,0.5,0],[1,1,0],2); ...  
\>   ll=povdisc([0,0,1/4],[0,0,1],2);


Tuliskan permukaan dikurangi kedua cakram, lalu kedua irisan, dan sebuah titik pada maksimum.


\>writeln(povdifference(mesh,povunion([cl,ll]),povlook(green)));

\>writeln(povintersection([mesh,cl],povlook(red))); ...  
\>   writeln(povintersection([mesh,ll],povlook(gray)));

\>writeln(povpoint([1/2,1/2,1/4],povlook(gray),size=2\*defaultpointsize));

\>writeAxes(0,1,0,1,0,1,d=0.015); ...  
\>   povend();


Penjelasan hasil: Permukaan zâ€„=â€„xypada [0,1]Â². Bidang tegak xâ€…+â€…yâ€„=â€„1 (cakram cl) memotong permukaan menurut
kurva merah zâ€„=â€„x(1âˆ’x), yang bernilai maksimum 1/4 di x = 1/2. Bidang mendatar zâ€„=â€„1/4(cakram ll) memotongnya
menurut kurva abu-abu xy = 1/4. Kedua kurva bersinggungan di titik (1/2, 1/2, 1/4), tempat titik abu-abu
diletakkan: inilah solusi maksimisasi xy dengan syarat xâ€…+â€…yâ€„=â€„1(pengali Lagrange), yaitu xâ€„=â€„yâ€„=â€„1/2 dengan
nilai maksimum 1/4.


11.3 Anaglif di Povray


Untuk menghasilkan anaglif bagi kacamata merah/sian, Povray harus berjalan dua kali dari posisi kamera
berbeda. Ia menghasilkan dua berkas Povray dan dua berkas PNG yang dimuat dengan fungsi loadanaglyph(). Tentu
saja Anda memerlukan kacamata merah/sian untuk melihat contoh berikut dengan benar. Fungsi pov3d() memiliki
sakelar sederhana untuk menghasilkan anaglif.


\>pov3d("-exp(-x^2-y^2)/2",r=2,height=45Â°,\>anaglyph, ...  
\>    center=[0,0,0.5],zoom=3.5);


Penjelasan hasil: Permukaan zâ€„=â€„â€…âˆ’â€…e^((âˆ’xÂ²âˆ’yÂ²))/2berupa lembah (sumur) Gauss dengan dasar âˆ’0,5 di pusat,
digambar sebagai anaglif; tepi tampak berwarna merah dan sian.


Jika Anda membuat adegan berisi objek, taruh pembuatan adegan itu dalam sebuah fungsi dan jalankan dua kali
dengan nilai parameter anaglyph yang berbeda. Fungsi povanaglyph() melakukan semua itu; parameternya seperti
povstart() dan povend() digabung.


\>function myscene ...  
\>  
$ s=povsphere(povc,1);


$ cl=povcylinder(-povz,povz,0.5);


$ clx=povobject(cl,rotate=xrotate(90Â°));


$ cly=povobject(cl,rotate=yrotate(90Â°));


$ c=povbox([-1,-1,0],1);


$ un=povunion([cl,clx,cly,c]);


$ obj=povdifference(s,un,povlook(red));


$ writeln(obj);


$ writeAxes();


$endfunction


\>povanaglyph("myscene",zoom=4.5);


Penjelasan hasil: Bola satuan dikurangi tiga silinder jari-jari 0,5 yang saling tegak lurus (sepanjang sumbu
x, y, z) dan sebuah kotak. Hasilnya kerangka bola berlubang di bagian yang dilubangi silinder dan kotak,
dengan sumbu koordinat melintasinya; ditampilkan dalam anaglif.


11.4 Mendefinisikan objek sendiri


Antarmuka povray Euler memuat banyak objek, tetapi Anda tidak terbatas pada itu. Anda dapat membuat objek
sendiri yang menggabungkan objek lain atau objek yang sepenuhnya baru. Kita contohkan sebuah torus. Perintah
Povray untuk itu adalah "torus", jadi kita mengembalikan string berisi perintah ini dan parameternya.
Perhatikan bahwa torus selalu berpusat di titik asal.


\>function povdonat (r1,r2,look="") ...  
\>  
$ return "torus {"+r1+","+r2+look+"}";


$endfunction


Berikut torus pertama kita.


\>t1=povdonat(0.8,0.2)


torus {0.8,0.2}


Mari pakai objek ini untuk membuat torus kedua yang digeser dan diputar.


\>t2=povobject(t1,rotate=xrotate(90Â°),translate=[0.8,0,0])


object { torus {0.8,0.2}


rotate 90 *x


translate &lt;0.8,0,0&gt;


}


Sekarang kita tempatkan objek-objek ini dalam adegan. Untuk tampilannya dipakai Phong shading.


\>povstart(center=[0.4,0,0],angle=0Â°,zoom=3.8,aspect=1.5); ...  
\>   writeln(povobject(t1,povlook(green,phong=1))); ...  
\>   writeln(povobject(t2,povlook(green,phong=1))); ...  
\>  
Perintah &gt;povend(); memanggil program Povray. Namun jika terjadi galat, ia tidak menampilkan galatnya. Karena
itu pakailah &gt;povend(&lt;exit); bila ada yang tidak berjalan; ini akan membiarkan jendela Povray tetap terbuka.


\>povend(h=320,w=480);


Function povstart not found.


Try list ... to find functions!
Penjelasan hasil: Dua torus hijau mengilap saling mengait seperti dua cincin rantai: torus pertama (jari-jari
besar 0,8, jari-jari tabung 0,2) terletak mendatar, sedangkan torus kedua diputar 90Â° terhadap sumbu-x dan
digeser 0,8 ke sumbu-x sehingga melewati lubang torus pertama. Pada notebook .en muncul pesan "Function
povstart not found" (karena povray belum dimuat dengan &gt;load povray pada sesi tersebut); gambar di atas
berasal dari PDF yang berhasil.


11.5 Contoh program linear


Berikut contoh yang lebih rumit. Kita selesaikan


Axâ€„â‰¤â€„b,â€†xâ€„â‰¥â€„0,â€†câ€…â‹…â€…xâ€„â†’â€„maksimum


dan tunjukkan titik-titik layak serta titik optimum dalam plot 3D.


\>A=[10,8,4;5,6,8;6,3,2;9,5,6];

\>b=[10,10,10,10]';

\>c=[1,1,1];


Pertama periksa apakah contoh ini mempunyai solusi.


\>x=simplex(A,b,c,\>max,\>check)'


[0, 1, 0.5]


Penjelasan hasil: Metode simpleks menemukan optimum di xâ€„=â€„(0,1,0,5)dengan nilai tujuan câ€…â‹…â€…xâ€„=â€„1,â€†5.
Pemeriksaan batas: 10â€…â‹…â€…0â€…+â€…8â€…â‹…â€…1â€…+â€…4â€…â‹…â€…0,â€†5â€„=â€„10â€„â‰¤â€„10(aktif), 5â€…â‹…â€…0â€…+â€…6â€…â‹…â€…1â€…+â€…8â€…â‹…â€…0,â€†5â€„=â€„10â€„â‰¤â€„10 (aktif),
6â€…â‹…â€…0â€…+â€…3â€…â‹…â€…1â€…+â€…2â€…â‹…â€…0,â€†5â€„=â€„4â€„â‰¤â€„10, dan 9â€…â‹…â€…0â€…+â€…5â€…â‹…â€…1â€…+â€…6â€…â‹…â€…0,â€†5â€„=â€„8â€„â‰¤â€„10; jadi dua kendala pertama aktif di
titik optimum.


Berikutnya kita definisikan dua objek. Yang pertama adalah bidang


aâ€…â‹…â€…xâ€„â‰¤â€„b


\>function oneplane (a,b,look="") ...  
\>  
$ return povplane(a,b,look)


$endfunction


Lalu kita definisikan irisan semua setengah-ruang dan sebuah kubus.


\>function adm (A, b, r, look="") ...  
\>  
$ ol=[];


$ loop 1 to rows(A); ol=ol|oneplane(A[#],b[#]); end;


$ ol=ol|povbox([0,0,0],[r,r,r]);


$ return povintersection(ol,look);


$endfunction


Sekarang kita dapat menggambar adegannya. Lingkaran di sekitar titik optimum, panah arah optimum, dan teks
ditambahkan. Teks hanyalah objek 3D; kita perlu menempatkan dan memutarnya sesuai pandangan kita.


\>povstart(angle=120Â°,center=[0.5,0.5,0.5],zoom=3.5); ...  
\>   writeln(adm(A,b,2,povlook(green,0.4))); ...  
\>   writeAxes(0,1.3,0,1.6,0,1.5); ...  
\>   writeln(povintersection([povsphere(x,0.5),povplane(c,c.x')], ...  
\>    povlook(red,0.9)));

\>writeln(povarrow(x,c\*0.5,povlook(red)));

\>writeln(povtext("Linear Problem",[0,0.2,1.3],size=0.05,rotate=5Â°)); ...  
\>   povend();


Penjelasan hasil: Daerah layak (polihedron hijau transparan) adalah irisan empat setengah-ruang Ax â‰¤ b dengan
oktan x â‰¥ 0 dan kubus [0,2]Â³. Cakram merah di sekitar optimum adalah irisan bola berjari-jari 0,5 dengan
bidang câ€…â‹…â€…xâ€„=â€„câ€…â‹…â€…xâ€…*â€…(garistinggifungsitujuan), dan panah merah menunjuk arah gradien c = (1,1,1), arah
fungsi tujuan naik. Titik optimum berada di sudut polihedron yang paling jauh dalam arah c.


11.6 Contoh lain


Beberapa contoh Povray lainnya terdapat dalam berkas Examples berikut:


* 
  Examples/Dandelin Spheres


* 
  Examples/Donat Math


* 
  Examples/Trefoil Knot


* 
  Examples/Optimization by Affine Scaling


12. Latihan: Penyelesaian Soal Menggambar Grafik 3D dengan EMT


Soal 1 (Kalkulus/Aljabar: paraboloid eliptik)


% latex: Gambarlah grafik $z=x^2+y^2$ pada $-2\le x,y\le 2$ beserta kurva tingginya.


Teori: kurva tinggi zâ€„=â€„k berupa lingkaran xÂ²â€…+â€…yÂ²â€„=â€„kdengan jari-jari âˆšk; titik terendah (0,0,0).


\>plot3d("x^2+y^2",r=2,\>spectral,\>contour,\>cp,n=80):


Penjelasan hasil: Permukaan berbentuk mangkuk dengan titik terendah di pusat. Kurva tinggi pada bidang di
bawahnya berupa lingkaran sepusat dengan jari-jari âˆšk; makin ke tepi lingkaran makin rapat karena permukaan
makin curam. Nilai z maksimum di sudut (Â±2,Â±2) adalah 8.


Soal 2 (Kalkulus: paraboloid hiperbolik/pelana)


% latex: Gambarlah $z=x^2-y^2$ dan tentukan jenis titik kritis $(0,0)$.


Teori: f_(x)â€„=â€„2x,â€†f_(y)â€„=â€„â€…âˆ’â€…2y, titik kritis (0,0). Determinan Hessian
Dâ€„=â€„f_(x)xf_(y)yâ€…âˆ’â€…f_(x)yÂ²â€„=â€„2â€…â‹…â€…(âˆ’2)â€…âˆ’â€…0â€„=â€„â€…âˆ’â€…4â€„&lt;â€„0,sehingga (0,0) adalah titik pelana.


\>plot3d("x^2-y^2",r=2,\>hue,\>spectral,\>contour,\>cp):


Penjelasan hasil: Permukaan naik ke arah sumbu-x dan turun ke arah sumbu-y, sehingga membentuk pelana di titik
asal. Kurva tinggi berupa hiperbola (z=k) dan sepasang garis yâ€„=â€„â€…Â±â€…x pada zâ€„=â€„0. Titik (0,0,0) bukan maksimum
ataupun minimum.


Soal 3 (Aljabar: persamaan bola)


% latex: Gambarlah bola $x^2+y^2+z^2=9$ dengan memparameterkan permukaannya.


Teori: bola berjari-jari R dengan pusat di asal:


xâ€„=â€„Rcosscost,â€†yâ€„=â€„Rcosssint,â€†zâ€„=â€„Rsins.Volume4Ï€RÂ³/3â€„=â€„36Ï€â€„â‰ˆâ€„113,â€†1.


\>t=linspace(0,2pi,120); s=linspace(-pi/2,pi/2,60)'; ...  
\>   plot3d(3\*cos(s)\*cos(t),3\*cos(s)\*sin(t),3\*sin(s),\>hue,color=blue,grid=[12,24]):


Penjelasan hasil: Bola berjari-jari 3 dengan jaring 12 garis lintang dan 24 garis bujur. Titik terjauh dari
asal berada pada jarak 3 di setiap arah, sehingga semua sumbu koordinat berkisar âˆ’3 sampai 3.


Soal 4 (Aljabar/Kalkulus: elipsoid)


% latex: Gambarlah elipsoid $\frac{x^2}{4}+\frac{y^2}{9}+z^2=1$ dan hitung volumenya.


Teori: semi-sumbu aâ€„=â€„2,â€†bâ€„=â€„3,â€†câ€„=â€„1; volume Vâ€„=â€„(4/3)Ï€abcâ€„=â€„8Ï€â€„â‰ˆâ€„25,â€†13.


\>t=linspace(0,2pi,120); s=linspace(-pi/2,pi/2,60)'; ...  
\>   plot3d(2\*cos(s)\*cos(t),3\*cos(s)\*sin(t),sin(s),\>hue,color=orange,scale=[1,1,1]):


Penjelasan hasil: Elipsoid memanjang dalam arah-y (semi-sumbu 3), sedang dalam arah-x (2), dan pipih dalam
arah-z (1). Karena plot3d menskalakan plot agar muat dalam kubus satuan, gunakan scale=false atau atur scale
bila ingin proporsi sebenarnya.


Soal 5 (Kalkulus: torus)


% latex: Gambarlah torus dengan jari-jari pusat $R=3$ dan jari-jari tabung $r=1$.


% latex: Hitung volumenya $V=2\pi^2Rr^2$.


Teoriâ€„:â€„xâ€„=â€„(R+rcoss)cost,â€†yâ€„=â€„(R+rcoss)sint,â€†zâ€„=â€„rsins, dengan 0â€„â‰¤â€„s,â€†tâ€„â‰¤â€„2Ï€. Volume
Vâ€„=â€„2Ï€Â²â€…â‹…â€…3â€…â‹…â€…1Â²â€„=â€„6Ï€Â²â€„â‰ˆâ€„59,â€†22(teorema Pappus).


\>s=linspace(0,2pi,60); t=linspace(0,2pi,100)'; ...  
\>   plot3d((3+cos(s))\*cos(t),(3+cos(s))\*sin(t),sin(s),\>hue,color=red,scale=[1,1,1]):


Penjelasan hasil: Donat dengan lubang berjari-jari 2(Râˆ’r)dan jari-jari luar 4(R+r).Penampang tegak berupa dua
lingkaran berjari-jari 1 yang berpusat di (Â±3, 0).


Soal 6 (Trigonometri/Kalkulus: fungsi sinc radial)


% latex: Gambarlah $z=\dfrac{\sin r}{r}$ dengan $r=\sqrt{x^2+y^2}$, $-12\le x,y\le 12$.


Teori: sinr/râ€„â†’â€„1 ketika râ€„â†’â€„0 dan berosilasi menuju 0 dengan amplitudo 1/r; fungsi ini dikenal sebagai "topi
Meksiko" tersamar.


\>plot3d("sinc(sqrt(x^2+y^2))",r=12,n=100,\>hue,\>spectral):


Penjelasan hasil: Puncak tinggi (nilai 1) di pusat, dikelilingi riak melingkar yang amplitudonya meredam
sebagai 1/r. Lembah pertama sekitar r = 4,49 dengan nilai â‰ˆ âˆ’0,217. Nilai minimum global ada pada lembah
pertama tersebut.


Soal 7 (Kalkulus: titik ekstrem fungsi dua variabel)


% latex: Tentukan titik ekstrem $f(x,y)=x\,e^{-x^2-y^2}$ dan gambarlah grafiknya.


Teori: f_(x)â€„=â€„(1âˆ’2xÂ²)e^(âˆ’xÂ²â€…âˆ’â€…yÂ²)â€„=â€„0 menghasilkan $x = \pm 1/\sqrt{}2;f_{y} = - 2xye^{...} = 0$ menghasilkan
yâ€„=â€„0.Maksimum $f\left( 1/\sqrt{}2,0 \right) = e^{- 1/2}/\sqrt{}2 \approx 0,4289$ dan minimum $f\left( -
1/\sqrt{}2,0 \right) \approx - 0,4289$.


\>plot3d("x\*exp(-x^2-y^2)",r=2,n=80,\>hue,\>spectral,\>contour,\>cp):


Penjelasan hasil: Grafik memperlihatkan satu bukit di xâ€„â‰ˆâ€„â€…+â€…0,â€†71(merah) dan satu lembah di
xâ€„â‰ˆâ€„â€…âˆ’â€…0,â€†71(biru), tepat di y = 0, sesuai hitungan. Fungsi ini ganjil dalam x, sehingga kedua ekstrem
berlawanan tanda.


Soal 8 (Kalkulus: benda putar dan volumenya)


% latex: Daerah di bawah $y=\sqrt{x}$ pada $0\le x\le 4$ diputar mengelilingi sumbu-$x$.


% latex: Gambarlah benda putarnya dan hitung $V=\pi\int_0^4 x\,dx$.


Teori$:V = \pi\int â‚€â´\left( \sqrt{}x \right)Â²dx = \pi\lbrack xÂ²/2\rbrack â‚€â´ = 8\pi \approx 25,13.$


\>plot3d("sqrt(x)",a=0,b=4,rotate=1,\>hue,color=green):

\>pi\*integrate("x",0,4)


Penjelasan hasil: Benda berbentuk paraboloid (corong) yang terbuka ke kanan dengan jari-jari 2 di xâ€„=â€„4.
Perintah integrate menghasilkan 8 sehingga Ï€â€…â‹…â€…8â€„=â€„25,â€†1327, sama dengan hasil analitis 8Ï€.


Soal 9 (Kalkulus: kurva ruang dan panjang busur)


% latex: Gambarlah heliks $\mathbf r(t)=(\cos t,\sin t,t/5)$, $0\le t\le 6\pi$ dan hitung panjangnya.


Teori: $\left| r'(t) \right| = \sqrt{}(sinÂ²t + cosÂ²t + 1/25) = \sqrt{}26/5;panjangL = 6\pi \cdot \sqrt{}26/5
\approx 19,22.$


\>t=linspace(0,6pi,500); ...  
\>   plot3d(cos(t),sin(t),t/5,\>wire,zoom=3,wirecolor=blue,linewidth=2):

\>6\*pi\*sqrt(26)/5


Penjelasan hasil: Heliks melingkar tiga putaran penuh pada silinder berjari-jari 1, naik dari zâ€„=â€„0sampai
zâ€„=â€„6Ï€/5â€„â‰ˆâ€„3,â€†77. Hitungan $6\pi\sqrt{}26/5$ menghasilkan sekitar 19,22.


Soal 10 (Kalkulus: bidang singgung)


% latex: Tentukan bidang singgung paraboloid $z=x^2+y^2$ di titik $(1,1,2)$ dan gambarlah keduanya.


Teori: f_(x)â€„=â€„2xâ€„=â€„2,â€†f_(y)â€„=â€„2yâ€„=â€„2di(1,1).Bidang singgung:
zâ€„=â€„2â€…+â€…2(xâˆ’1)â€…+â€…2(yâˆ’1)â€„=â€„2xâ€…+â€…2yâ€…âˆ’â€…2.â€„&gt;â€„functionmyplot...


$ y=-1:0.02:2; x=(-1:0.02:2)';


$ plot3d(x,y,2*x+2*y-2,&lt;scale,&lt;frame,&gt;hue,color=orange);


$ h=holding(1);


$ plot3d(x,y,x^2+y^2,&lt;scale,&lt;frame,&gt;contour,&gt;hue);


$ holding(h);


$endfunction


\>framedplot("myplot",[-1,2,-1,2,-6,8],angle=-30Â°,center=[0,0,-0.5],zoom=3):


Penjelasan hasil: Bidang oranye menyentuh paraboloid hanya di titik (1,1,2) dan selalu berada di bawah
paraboloid di tempat lain, karena paraboloid cembung. Pola kode mengikuti contoh "paraboloid dan bidang
singgungnya" pada Bab 9.


Soal 11 (Trigonometri: permukaan gelombang)


% latex: Gambarlah $z=\sin x\cos y$ pada $[-\pi,\pi]^2$ dan tentukan nilai maksimum dan minimumnya.


Teori: |sinxcosy|â€„â‰¤â€„1, dengan maksimum 1 di (Ï€/2,0) dan (âˆ’Ï€/2,Â±Ï€), minimum âˆ’1 di (âˆ’Ï€/2,0)dan (Ï€/2,Â±Ï€).


\>plot3d("sin(x)\*cos(y)",-pi,pi,-pi,pi,\>hue,\>spectral,\>contour,n=80):


Penjelasan hasil: Permukaan berbentuk "wadah telur": sel-sel bukit dan lembah yang bergantian, dengan puncak
setinggi 1 dan dasar sedalam âˆ’1. Perubahan tanda terjadi sepanjang garis xâ€„=â€„0,â€†â€…Â±â€…Ï€dan yâ€„=â€„â€…Â±â€…Ï€/2.


Soal 12 (Aljabar: kerucut)


% latex: Gambarlah kerucut $z=\sqrt{x^2+y^2}$ untuk $0\le z\le 2$ dan hitung volumenya.


Teori: kerucut dengan jari-jari alas 2 dan tinggi 2; Vâ€„=â€„(1/3)Ï€rÂ²tâ€„=â€„(1/3)Ï€â€…â‹…â€…4â€…â‹…â€…2â€„=â€„8Ï€/3â€„â‰ˆâ€„8,â€†38.


\>plot3d("sqrt(x^2+y^2)",r=2,\>hue,color=blue,n=60):


Penjelasan hasil: Kerucut tegak dengan titik puncak di asal. Irisan z = k berupa lingkaran berjari-jari k, dan
garis-garis pembentuknya membentuk sudut 45Â° terhadap sumbu-z.


13. Ringkasan


plot3d() menggambar fungsi dua variabel, permukaan parametrik, data matriks, kurva ruang (&gt;wire), awan titik,
dan permukaan implisit (implicit). Rentang dan tampilan diatur dengan a,b,c,d / r / n dan distance, zoom,
angle, height, center. Warna dan kontur: &gt;hue, &gt;spectral, &gt;contour, level, &gt;cp (bidang kontur), &gt;transparent,
&gt;anaglyph. Benda putar dibuat dengan rotate=1 (sumbu-x) atau rotate=2 (sumbu-z). Permukaan parametrik dibuat
dengan bahasa matriks: vektor baris untuk satu parameter dan vektor kolom untuk parameter lain. Povray (pov3d,
povstart, povend, povsurface, dan lain-lain) menghasilkan gambar ray-tracing berkualitas tinggi; perlu
memasang Povray.


