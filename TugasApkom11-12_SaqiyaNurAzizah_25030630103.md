# TugasApkom11-12_SaqiyaNurAzizah_25030630103
Nama : Saqiya Nur Azizah


NIM : 25030630103


Kelas : Matematika F


Visualisasi dan perhitungan Geometri dengan EMT


Pendahuluan


Euler Math Toolbox (EMT) menyediakan fungsi untuk visualisasi dan perhitungan geometri, baik secara numerik
maupun simbolik (menggunakan Maxima). Semua fungsi geometri disimpan dalam file program geometry.e, sehingga
file tersebut harus dipanggil terlebih dahulu dengan perintah berikut.


\>load geometry


Catatan penggunaan: perintah EMT diketik di baris yang diawali tanda "&gt;". Tekan ENTER pada tiap perintah
secara berurutan dari atas. Tanda "//" menandai komentar, tanda "&amp;=" menandai perhitungan simbolik (Maxima),
dan "$" di depan perintah menampilkan hasil dalam bentuk rumus.


1.  Fungsi-Fungsi Geometri pada EMT


1.1 Tabel Fungsi untuk menggambar objek geometri


---

Fungsi                      Kegunaan


---

setPlotRange(x1,x2,y1,y2)   Menentukan rentang x dan y pada bidang koordinat


setPlotRange(r)             Pusat bidang koordinat (0,0); batas sumbu-x dan sumbu-y adalah -r sampai r


plotPoint(P,"P")            Menggambar titik P dan memberi label "P"


plotSegment(A,B,"AB",d)     Menggambar ruas garis AB dengan label "AB" sejauh d


plotLine(g,"g",d)           Menggambar garis g dengan label "g" sejauh d


plotCircle(c,"c",v,d)       Menggambar lingkaran c dengan label "c"


plotLabel(label,P,V,d)      Menuliskan label pada posisi P


---

1.2 Tabel Fungsi geometri analitik (numerik maupun simbolik)


---

Fungsi                                   Kegunaan


---

turn(v,phi), turnLeft(v), turnRight(v)   Memutar vektor v sejauh phi / ke kiri / ke kanan


normalize(v)                             Vektor satuan searah v


crossProduct(v,w)                        Hasil kali silang vektor v dan w


lineThrough(A,B)                         Garis melalui A dan B, hasilnya [a,b,c] untuk ax+by=c


lineWithDirection(A,v)                   Garis melalui A searah vektor v


getLineDirection(g), getNormal(g)        Vektor arah dan vektor normal garis g


getPointOnLine(g)                        Sebuah titik pada garis g


perpendicular(A,g)                       Garis melalui A tegak lurus garis g


parallel(A,g)                            Garis melalui A sejajar garis g


lineIntersection(g,h)                    Titik potong garis g dan h


projectToLine(A,g)                       Proyeksi titik A pada garis g


distance(A,B), quadrance(A,B)            Jarak dan kuadrat jarak titik A dan B


areaTriangle(A,B,C)                      Luas segitiga ABC


computeAngle(A,B,C)                      Besar sudut ABC (titik sudut di B)


angleBisector(A,B,C)                     Garis bagi sudut ABC


circleWithCenter(A,r)                    Lingkaran dengan pusat A dan jari-jari r


getCircleCenter(c), getCircleRadius(c)   Pusat dan jari-jari lingkaran c


circleThrough(A,B,C)                     Lingkaran melalui A, B, C


middlePerpendicular(A,B)                 Garis sumbu ruas garis AB


lineCircleIntersections(g,c)             Titik potong garis g dan lingkaran c


circleCircleIntersections(c1,c2)         Titik potong lingkaran c1 dan c2


planeThrough(A,B,C)                      Bidang melalui titik A, B, C


---

1.3 Fungsi khusus geometri simbolik


---

---

Fungsi                     Kegunaan


---

---

getLineEquation(g,x,y)     Persamaan garis g dalam x dan y


getHesseForm(g,x,y,A)      Bentuk Hesse garis g, dengan titik A pada sisi positif garis


quad(A,B)                  Kuadrat jarak AB


spread(a,b,c)              Spread segitiga dengan quadrance sisi a,b,c, yaitu sin(alpha)^2 untuk sudut yang
menghadap sisi a


crosslaw(a,b,c,sa)         Persamaan 3 quadrance dan 1 spread pada segitiga


triplespread(sa,sb,sc)     Persamaan 3 spread yang membentuk suatu segitiga


doublespread(sa)           Spread sudut rangkap 2*phi, dengan sa=sin(phi)^2


---

---

2.  Contoh 1 : Luas, Lingkaran Luar, dan Lingkaran Dalam Segitiga


Garis dalam EMT dinyatakan sebagai vektor [a,â€†b,â€†c] yang mewakili persamaan axÂ +Â byÂ =Â c.Â  Luas segitiga dapat
dihitung dengan rumus setengah alas kali tinggi, $L\  = \ \frac{1}{2}\ x\ AD\ x\ BC$, dengan AD adalah garis
tinggi dari A ke sisi BC, atau dengan rumus determinan. Lingkaran luar segitiga adalah lingkaran yang melalui
ketiga titik sudut; pusatnya adalah titik potong garis-garis sumbu sisi. Lingkaran dalam adalah lingkaran yang
menyinggung ketiga sisi; pusatnya adalah titik potong garis-garis bagi sudut, dan jari-jarinya sama dengan
jarak pusat tersebut ke salah satu sisi.


Perintah EMT :


\>load geometry

\>setPlotRange(-0.5,2.5,-0.5,2.5);

\>A=[1,0]; plotPoint(A,"A");

\>B=[0,1]; plotPoint(B,"B");

\>C=[2,2]; plotPoint(C,"C");

\>plotSegment(A,B,"c"); plotSegment(B,C,"a"); plotSegment(A,C,"b");

\>lineThrough(B,C)


[-1, 2, 2]


Penjelasan hasil : Hasil [â€…âˆ’â€…1,Â 2,Â 2] berarti garis BC mempunyai persamaan â€…âˆ’â€…xÂ +Â 2yÂ =Â 2. Selanjutnya dihitung
garis tinggi dari A dan kaki garis tingginya (titik D).
Perintah EMT :


\>h=perpendicular(A,lineThrough(B,C));

\>D=lineIntersection(h,lineThrough(B,C));

\>plotPoint(D,value=1);

\>aspect(1); plotSegment(A,D):

\>norm(A-D)\*norm(B-C)/2


1.5


\>areaTriangle(A,B,C)


1.5


\>distance(A,D)\*distance(B,C)/2


1.5


\>degprint(computeAngle(B,C,A))


36Â°52'11.63''


Penjelasan hasil : Ketiga cara menghitung luas memberi hasil sama, yaitu 1,5 satuan luas, sehingga rumus
determinan (areaTriangle) konsisten dengan rumus alas kali tinggi. Sudut di titik C adalah 36Â°52'11,63".
Perintah EMT :


\>c=circleThrough(A,B,C);

\>R=getCircleRadius(c);

\>O=getCircleCenter(c);

\>plotPoint(O,"O");

\>plotCircle(c,"Lingkaran luar segitiga ABC"):

\>O, R


[1.16666666667, 1.16666666667]


1.17851130198


Penjelasan hasil : Pusat lingkaran luar adalah O(7/6, 7/6) dengan jari-jari R = 1,17851130198 (nilai eksaknya
5/(3 akar 2)).


Perintah EMT :


\>l=angleBisector(A,C,B);

\>g=angleBisector(C,A,B);

\>P=lineIntersection(l,g)


[0.860379610028, 0.860379610028]


\>color(5); plotLine(l); plotLine(g); color(1);

\>plotPoint(P,"P");

\>r=norm(P-projectToLine(P,lineThrough(A,B)))


0.509653732104


\>plotCircle(circleWithCenter(P,r),"Lingkaran dalam segitiga ABC"):


Penjelasan hasil : Titik potong dua garis bagi sudut adalah P(0,8604; 0,8604) yang merupakan pusat lingkaran
dalam, dan jari-jarinya r = 0,5097.
Latihan


1.  Titik singgung lingkaran dalam dengan sisi-sisi segitiga


Titik singgung adalah proyeksi pusat lingkaran dalam P pada masing-masing sisi, sebab jari-jari ke titik
singgung tegak lurus sisi.


\>T1=projectToLine(P,lineThrough(B,C)) // titik singgung pada BC

\>T2=projectToLine(P,lineThrough(A,C)) // titik singgung pada AC

\>T3=projectToLine(P,lineThrough(A,B)) // titik singgung pada AB

\>plotPoint(T1,"T1"); plotPoint(T2,"T2"); plotPoint(T3,"T3");


Nilai pembanding: T1 = (0,6325; 1,3162), T2 = (1,3162; 0,6325), dan T3 = (0,5; 0,5).


2.  Segitiga dengan titik sudut ketiga titik singgung


\>plotSegment(T1,T2,""); plotSegment(T2,T3,""); plotSegment(T1,T3,"");

\>distance(T1,T2), distance(T2,T3), distance(T1,T3)


Nilai pembanding: T1T2 = 0,9670 sedangkan T2T3 = T1T3 = 0,8269. Dua sisi sama panjang, sehingga segitiga
singgung ini adalah segitiga sama kaki. Hal ini sesuai dengan kenyataan bahwa segitiga ABC sendiri sama kaki
(AC = BC = akar 5), sehingga seluruh gambar simetris terhadap garis y = x.


3.  Luas segitiga singgung


\>areaTriangle(T1,T2,T3)


Nilai pembanding: 0,3243 satuan luas (hasil areaTriangle dapat bertanda negatif; ambil nilai mutlaknya).


4.  Garis bagi sudut ketiga juga melalui pusat lingkaran dalam


\>g3=angleBisector(A,B,C); // garis bagi sudut di B

\>norm(P-projectToLine(P,g3)) // jarak P ke garis bagi ketiga


Jika P terletak pada g3, jarak ini bernilai 0 (atau sangat kecil, sekitar 1e-16, karena galat pembulatan). Hal
ini sesuai teorema bahwa ketiga garis bagi sudut segitiga berpotongan di satu titik, yaitu pusat lingkaran
dalam.


5.  Jari-jari lingkaran dalam


\>plotSegment(P,T1,"r"); plotSegment(P,T2,""); plotSegment(P,T3,"");


Ketiga ruas garis ini sama panjang, yaitu r = 0,5097, dan masing-masing tegak lurus sisi yang disinggungnya.


6.  Luas lingkaran luar dan lingkaran dalam


\>pi\*R^2

\>pi\*r^2


Nilai pembanding: luas lingkaran luar = 4,3633 dan luas lingkaran dalam = 0,8160 (perbandingannya $5,347\  = \
\left( \frac{R}{r} \right)^{2}$. Luas segitiga LÂ =Â 1,â€†5 berhubungan dengan jari-jari melalui LÂ =Â rÂ xÂ s (s
setengah keliling) dan $R\  = \ \frac{abc}{4L}$, sehingga $r\  = \ \frac{L}{s}$ dan $R\  = \ \frac{abc}{4L}$.
Selain itu berlaku relasi Euler dÂ²=Â R(RÂ âˆ’Â 2r) dengan d jarak antara pusat lingkaran luar dan pusat lingkaran
dalam: dengan nilai di atas, dÂ²Â =Â 0,â€†18762 dan R(RÂ âˆ’Â 2r)Â =Â 0,â€†18762. Jadi luas kedua lingkaran tidak
berbanding sederhana dengan luas segitiga, tetapi keduanya terkait melalui rumus-rumus tersebut.


3.  Contoh 2 : Geometri Simbolik


Dengan Maxima, EMT dapat menghitung geometri secara eksak dan simbolik. Titik dan garis didefinisikan dengan
tanda "&amp;=", dan hasilnya ditampilkan sebagai rumus dengan awalan "$". Fungsi-fungsi garis dan lingkaran
bekerja seperti fungsi numeriknya, tetapi hasilnya berupa bilangan eksak (pecahan, akar) atau ekspresi dalam
variabel.


Perintah EMT


\>A &= [1,0]; B &= [0,1]; C &= [2,2];

\>c &= lineThrough(B,C)


[- 1, 2, 2]


\>$getLineEquation(c,x,y), $solve(%,y) | expand


[y = x/2 + 1]


\>h &= perpendicular(A,lineThrough(B,C))


[2, 1, 2]


\>Q &= lineIntersection(c,h)


[2/5, 6/5]


\>$distance(A,Q)


3/sqrt(5)


\>cc &= circleThrough(A,B,C); $cc


[7/6, 7/6, 5/(3 sqrt(2))]


\>$computeAngle(A,C,B)


arccos(4/5)


\>P &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A)); $P


[(sqrt(2) sqrt(5)+2)/6, (sqrt(2) sqrt(5)+2)/6]


\>P()


[0.860379610028, 0.860379610028]


Penjelasan hasil : Persamaan garis BC adalah $y\  = \ \frac{x}{2}\  + \ 1$. Garis tinggi dari A memotong BC di
Q(2/5,Â 6/5), dengan $AQ\  = \ \frac{3}{\sqrt{5}}$. Lingkaran luar berpusat di (7/6, 7/6) dengan jari-jari 5/(3
akar 2). Pusat lingkaran dalam adalah ((akar 2 x akar 5 + 2)/6; (akar 2 x akar 5 + 2)/6), yang jika dihitung
secara numerik dengan P() sama dengan hasil perhitungan numerik sebelumnya.


Perintah EMT


\>A &:= [1,0]; c=circleWithCenter(A,4);

\>B &:= [1,2]; C &:= [2,1]; l=lineThrough(B,C);

\>setPlotRange(5); plotCircle(c); plotLine(l);

\>{P1,P2,f}=lineCircleIntersections(l,c);

\>P1, P2, f


[4.64575, -1.64575]


[-0.645751, 3.64575]


2


\>plotPoint(P1); plotPoint(P2):


Penjelasan hasil : Perpotongan garis dengan lingkaran menghasilkan dua titik dan banyaknya titik potong (f =
2). Secara simbolik titik potongnya adalah (akar 7 + 2, 1 - akar 7) dan (2 - akar 7, akar 7 + 1).


Perintah EMT


\>C=A+normalize([-2,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


69Â°17'42.68''


\>C=A+normalize([-4,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


69Â°17'42.68''


Penjelasan hasil : Untuk dua posisi titik C yang berbeda pada lingkaran (di busur yang sama), sudut P1-C-P2
bernilai sama, yaitu 69Â°17'42,68". Ini menunjukkan bahwa sudut keliling yang menghadap busur yang sama adalah
sama besar.


Perintah EMT


\>A=[2,2]; B=[-1,-2];

\>c1=circleWithCenter(A,distance(A,B));

\>c2=circleWithCenter(B,distance(A,B));

\>{P1,P2,f}=circleCircleIntersections(c1,c2);

\>l=lineThrough(P1,P2);

\>setPlotRange(5); plotCircle(c1); plotCircle(c2);

\>plotPoint(A); plotPoint(B); plotSegment(A,B); plotLine(l):

\>A &= [a1,a2]; B &= [b1,b2];

\>c1 &= circleWithCenter(A,distance(A,B));

\>c2 &= circleWithCenter(B,distance(A,B));

\>P &= circleCircleIntersections(c1,c2); P1 &= P[1]; P2 &= P[2];

\>g &= getLineEquation(lineThrough(P1,P2),x,y);

\>$solve(g,y)

\>$solve(getLineEquation(middlePerpendicular(A,B),x,y),y)

\>h &=getLineEquation(lineThrough(A,B),x,y);

\>$solve(h,y)


Penjelasan hasil : Kedua perhitungan pertama menghasilkan persamaan yang sama, yaitu $y\  = \ ( - (2b1\  - \
2a1)x\  + \ b2\hat{}2\  + \ b1\hat{}2\  - \ a2\hat{}2\  - \ a1\hat{}2)/(2b2\  - \ 2a2)$. Jadi garis yang
melalui dua titik potong lingkaran memang garis sumbu AB. Gradien garis sumbu adalah -(b1-a1)/(b2-a2),
sedangkan gradien garis AB adalah (b2-a2)/(b1-a1). Hasil kali kedua gradien adalah -1, yang berarti kedua
garis tegak lurus.


4.  Rumus Heron


Rumus Heron menyatakan bahwa luas segitiga dengan panjang sisi a, b, c adalah L = akar(s(s-a)(s-b)(s-c))
dengan s = (a+b+c)/2, atau dalam bentuk lain L = (1/4) akar((a+b+c)(b+c-a)(a+c-b)(a+b-c)). Untuk
membuktikannya, misalkan C(0,0), B(a,0), A(x,y), b = AC, dan c = AB. Luas segitiga adalah L = (1/2) a y, dan
nilai y diperoleh dari sistem persamaan x^2 + y^2 = b^2 dan (x-a)^2 + y^2 = c^2.


Perintah EMT


\>&assume(a\>0); sol &= solve([x^2+y^2=b^2,(x-a)^2+y^2=c^2],[x,y])

\>ysol &= y with sol[2][2]; $'y=sqrt(factor(ysol^2))

\>function H(a,b,c) &= sqrt(factor((ysol\*a/2)^2)); $'H(a,b,c)=H(a,b,c)

\>$'Luas=H(2,5,6)


Luas = 3 sqrt(39)/4


\>H(3,4,5)


6


Penjelasan hasil : Penyelesaian sistem memberikan x = (-c^2 + b^2 + a^2)/(2a), sedangkan y adalah akar dari
(-c+b+a)(c-b+a)(c+b-a)(c+b+a) dibagi 2a. Dengan L = ay/2 diperoleh rumus Heron. Untuk sisi 2, 5, 6 luasnya 3
akar 39/4, dan untuk segitiga siku-siku 3, 4, 5 luasnya 6 (sesuai rumus setengah alas kali tinggi).


\>aspect(1.5); plot2d(&H(3,4,x),1,7):

\>$solve(diff(H(a,b,c)^2,c)=0,c)


[c=-sqrt(b^2+a^2), c=sqrt(b^2+a^2), c=0]


\>s1 &= subst(d-c,b,sol[2]); $s1

\>function fx(a,c,d) &= rhs(s1[1]); $fx(a,c,d), function fy(a,c,d) &= rhs(s1[2]); $fy(a,c,d)

\>aspect(1); plot2d(&fx(3,x,5),&fy(3,x,5),xmin=1,xmax=4,square=1):

\>$ratsimp((fx(a,c,d)-a/2)^2/u^2+fy(a,c,d)^2/v^2 with [u=d/2,v=sqrt(d^2-a^2)/2])


1


\>eqns &= [diff(H(a,b,d-(a+b))^2,a)=0,diff(H(a,b,d-(a+b))^2,b)=0]; $eqns

\>$solve(eqns,[a,b])


[[a=d/3,b=d/3],[a=0,b=d/2],[a=d/2,b=0],[a=d/2,b=d/2]]


\>h &= middlePerpendicular(A,B); g &= middlePerpendicular(B,C);

\>U &= lineIntersection(h,g);

\>&assume(a\>0,b\>0,c\>0); $distance(U,B) | radcan

\>$c^2/sin(computeAngle(A,B,C))^2 | factor


Penjelasan hasil : Kurva luas segitiga dengan sisi 3, 4, x mencapai maksimum di x = 5 (segitiga siku-siku).
Secara umum, turunan terhadap c bernilai nol di c = akar(a^2 + b^2), yaitu saat sudut antara sisi a dan b
siku-siku. Titik A (dengan sisi b dan c yang jumlahnya tetap d) bergerak pada elips berpusat (a/2, 0) dengan
setengah sumbu u = d/2 dan v = akar(d^2 - a^2)/2; hasil substitusi bernilai 1 sehingga memenuhi persamaan
elips baku. Solusi a = 0 atau b = 0 atau a = b = d/2 berkaitan dengan segitiga yang mengalami degenerasi (luas
minimum). Solusi a = b = c = d/3 adalah segitiga sama sisi, yaitu segitiga dengan luas maksimum untuk keliling
tetap. Hasil yang sama diperoleh dengan metode pengali Lagrange: [a=d/3, b=d/3, c=d/3, la=d^3/108]. Jarak
pusat lingkaran luar ke titik sudut memberi rumus R = abc/(4L). Pengecekan hubungan a/sin(alpha) = 2R
dilakukan dengan mengkuadratkan, karena Maxima hanya dapat memfaktorkan bentuk kuadratnya.


5.  Garis Euler dan Parabola


Garis Euler adalah garis yang ditentukan dari sembarang segitiga yang bukan segitiga sama sisi. Garis ini
melalui titik tinggi (ortosentrum) H, pusat lingkaran luar O, titik berat M, titik Exeter, dan pusat lingkaran
sembilan titik. Titik berat membagi ruas OH dengan perbandingan MH = 2 MO. Parabola adalah tempat kedudukan
titik-titik yang berjarak sama ke sebuah titik tetap (fokus) dan sebuah garis tetap (direktriks).


Perintah EMT


\>A::=[-1,-1]; B::=[2,0]; C::=[1,2];

\>setPlotRange(3); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");

\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""):

\>$areaTriangle(A,B,C)


-7/2


\>c &= lineThrough(A,B)


[- 1, 3, - 2]


\>$getLineEquation(c,x,y)


3 y - x = -2


\>$getHesseForm(c,x,y,C), $at(%,[x=C[1],y=C[2]])


7/sqrt(10)


\>LL &= circleThrough(A,B,C); $getCircleEquation(LL,x,y)


(y-5/14)^2+(x-3/14)^2=325/98


\>O &= getCircleCenter(LL); $O


[3/14, 5/14]


\>plotCircle(LL()); plotPoint(O(),"O"):

\>H &= lineIntersection(perpendicular(A,lineThrough(C,B)),...  
\>    perpendicular(B,lineThrough(A,C))); $H


[11/7, 2/7]


\>el &= lineThrough(H,O); $getLineEquation(el,x,y)


-19 y/14 - x/14 = -1/2


\>plotPoint(H(),"H"); plotLine(el(),"Garis Euler"):

\>M &= (A+B+C)/3; $getLineEquation(el,x,y) with [x=M[1],y=M[2]]


-1/2 = -1/2


\>plotPoint(M(),"M"):

\>$distance(M,H)/distance(M,O)|radcan


2


\>$computeAngle(A,C,B), degprint(%())


60Â°15'18.43''


\>Q &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A))|radcan; $Q

\>r &= distance(Q,projectToLine(Q,lineThrough(A,B)))|ratsimp; $r

\>LD &= circleWithCenter(Q,r);

\>color(5); plotCircle(LD()):

\>p &= getHesseForm(lineThrough(A,B),x,y,C)-distance([x,y],C); $p='0

\>plot2d(p,level=0,add=1,contourcolor=6):

\>akar &= solve(getHesseForm(lineThrough(A,B),x,y,C)^2-distance([x,y],C)^2,y)


[y = -3x - sqrt(70) sqrt(9-2x) + 26, y = -3x + sqrt(70) sqrt(9-2x) + 26]


\>plot2d(&rhs(akar[1]),add=1):

\>function g(x) &= rhs(akar[1]);

\>T &=[-1, g(-1)];

\>dTC &= distance(T,C); $fullratsimp(dTC), $float(%)


2.135605779339061


\>U &= projectToLine(T,lineThrough(A,B));

\>dU2AB &= distance(T,U); $fullratsimp(dU2AB), $float(%)


2.135605779339061


Penjelasan hasil : Luas segitiga adalah 7/2 (tanda negatif menunjukkan orientasi titik searah jarum jam,
sehingga diambil nilai mutlaknya). Garis AB mempunyai persamaan 3y - x = -2, dan jarak titik C ke garis AB
adalah 7/akar 10 (bentuk Hesse dengan C pada sisi positif). Pusat lingkaran luar O(3/14, 5/14), ortosentrum
H(11/7, 2/7), dan garis Euler dengan persamaan -19y/14 - x/14 = -1/2. Titik berat M = (A+B+C)/3 memenuhi
persamaan garis Euler (kedua ruas -1/2), sehingga M terletak pada garis Euler. Perbandingan MH/MO = 2 sesuai
teori. Sudut ACB adalah arccos(4/(akar 5 x akar 13)) atau 60Â°15'18,43". Pusat dan jari-jari lingkaran dalam
dalam bentuk eksak cukup rumit, sehingga lebih praktis dievaluasi secara numerik. Solver Maxima hanya dapat
menyelesaikan persamaan setelah dikuadratkan sehingga muncul solusi palsu; solusi pertama adalah kurva yang
dicari, yaitu parabola yang diputar. Untuk titik T pada kurva (x = -1), jarak T ke C dan jarak T ke garis AB
sama-sama 2,1356, sehingga T memang berjarak sama ke fokus dan direktriks. Pembaca dapat mencoba titik T lain
dengan mengganti nilai x.


6.  Trigonometri Rasional


Trigonometri rasional (N.J. Wildberger, "Divine Proportions") mengganti konsep jarak dan sudut dengan
quadrance dan spread, sehingga banyak perhitungan dapat dilakukan tanpa fungsi trigonometri dan tetap
rasional.


Quadrance: kuadrat jarak antara dua titik. Teorema Pythagoras menjadi a + b = c untuk segitiga siku-siku
dengan quadrance sisi a, b, c.


Spread: ukuran bukaan antara dua garis, yaitu kuadrat sinus sudutnya. Nilainya 0 jika garis sejajar dan 1 jika
tegak lurus. Pada segitiga siku-siku, s_a = sin(alpha)^2 = a/c.


Hukum silang (cross law), pengganti hukum kosinus: (c + b - a)^2 = 4 b c (1 - s_a).


Aturan triple spread: (sc + sb + sa)^2 = 2(sc^2 + sb^2 + sa^2) + 4 sa sb sc, berlaku untuk tiga sudut yang
berjumlah 180Â°.


Hukum spread, pengganti hukum sinus: a/sa = b/sb = c/sc.


Perintah EMT


\>load geometry;

\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg(30);

\>wa := arcsin(3/5); degprint(wa)


36Â°52'11.63''


\>a &= 3^2; b &= 4^2; c &= 5^2; &a+b=c


25 = 25


\>sa &= a/c; $sa


9/25


\>fracprint(sin(wa)^2)


9/25


\>$crosslaw(a,b,c,sa)


1024=1024


\>$crosslaw(a,b,c,x), $solve(%,x)


[x=9/25]


\>$solve(crosslaw(aa,bb,cc,x),x)

\>$spread(a,b,c)


9/25


\>$spread(a,a,4\*a/7)


6/7


\>degprint(arcsin(sqrt(6/7)))


67Â°47'32.44''


Penjelasan hasil : Pada segitiga siku-siku 3-4-5, quadrance sisi-sisinya 9, 16, dan 25 dan memenuhi 9 + 16 =
25. Spread di A adalah 9/25, dan nilai ini sama dengan kuadrat sinus sudut 36Â°52'11,63". Hukum silang
menghasilkan 1024 = 1024 sehingga terpenuhi. Untuk segitiga sama kaki dengan sisi a, a, 4a/7, spread salah
satu sudutnya adalah bilangan rasional 6/7 (sudut sekitar 67Â°47'32,44"), yang tidak mudah diperoleh dengan
trigonometri klasik.


Contoh lain: segitiga A(1,2), B(4,3), C(0,4)


\>A&:=[1,2]; B&:=[4,3]; C&:=[0,4]; ...  
\>   $distance(A,B)


sqrt(10)


\>c &= quad(A,B); $c, b &= quad(A,C); $b, a &= quad(B,C); $a,


10 5 17 (nilai yang dihitung: c=10, b=5, a=17)


\>wb &= computeAngle(A,B,C); $wb, $(wb/pi\*180)()


32.4711922908


\>$crosslaw(a,b,c,x), $solve(%,x)


[x=49/50]


\>sb &= spread(b,a,c); $sb


49/170


\>ha &= c\*sb; $ha


49/17


\>$sqrt(ha)\*sqrt(a)/2


7/2


\>$areaTriangle(B,A,C)


7/2


Penjelasan hasil : Quadrance sisi-sisinya adalah c = 10, b = 5, dan a = 17 (jarak AB = akar 10). Sudut B
dengan cara klasik adalah 32,4712Â°, sedangkan dengan trigonometri rasional spread di B adalah 49/170. Tinggi
ha memiliki quadrance 49/17, sehingga ha = 7/akar 17, dan luas = (1/2) ha x a^(1/2) = 7/2, sama dengan hasil
rumus determinan.


Catatan pada transkrip: pada keluaran aslinya, tampilan quadrance muncul sebagai 17, 5, 17. Nilai yang benar
dihitung dari koordinat adalah c = quad(A,B) = 3^2 + 1^2 = 10, b = quad(A,C) = 1^2 + 2^2 = 5, dan a =
quad(B,C) = 4^2 + 1^2 = 17. Silakan periksa kembali pada saat menjalankan notebook.


Rumus Heron, triple spread, dan garis bagi sudut


\>&remvalue(a,b,c,sb,ha);

\>$spread(b^2,c^2,a^2), $factor(%\*c^2\*a^2/4)

\>&remvalue(sa,sb,sc); $triplespread(sa,sb,sc)

\>$solve(triplespread(x,x,x),x)


[x=3/4, x=0]


\>$triplespread(x,y,1), $solve(%,x)


[x=1-y]


\>$solve(triplespread(a,a,x),x), function doublespread(a) &= factor(rhs(%[1]))


-4 (a-1) a


Spread sudut 60Â° adalah 3/4. Jika dua sudut berjumlah 90Â°, spread keduanya berjumlah 1 (x = 1 - y). Spread
sudut rangkap adalah 4a(1 - a) = -4(a - 1)a, yang dijadikan fungsi doublespread.


\>&remvalue(a,b,c);

\>$triplespread(x,x,a/(a+b)), $solve(%,x), sa2 &= rhs(%[1]); $sa2

\>$sa2 with [a=3^2,b=4^2]


1/10


\>wa2 := arcsin(sqrt(1/10)); degprint(wa2)


18Â°26'5.82''


\>P := [0,tan(wa2)\*4]


[0, 1.33333]


\>computeAngle(C,A,P), computeAngle(P,A,B)


0.321750554397


0.321750554397


\>&factor(ratsimp(b/(1-sa2))); bisa &= %; $bisa

\>sqrt(mxmeval("at(bisa,[a=3^2,b=4^2])")), distance(A,P)


4.21637021356


4.21637021356


Spread setengah sudut di A untuk segitiga 3-4-5 adalah 1/10, atau sudut 18Â°26'5,82". Titik potong garis bagi
dengan sumbu-y adalah P(0; 1,3333). Kedua sudut CAP dan PAB bernilai sama (0,32175 radian), sehingga AP benar-
benar garis bagi. Panjang garis bagi AP adalah 4,2164, sama dengan hasil rumus quadrance garis bagi bisa =
2b(b+a)/(akar(b) akar(b+a) + b + a).


Sudut keliling (chord angle)


\>setPlotRange(1.2); ...  
\>   color(1); plotCircle(circleWithCenter([0,0],1)); ...  
\>   A:=[cos(1),sin(1)]; B:=[cos(2),sin(2)]; C:=[cos(6),sin(6)]; ...  
\>   rabc &= rhs(solve(triplespread(spread(b,r,r),spread(a,r,r),spread(c,r,r)),r)[4]); $rabc

\>function periradius(a,b,c) &= rabc;

\>a:=quadrance(B,C); b:=quadrance(A,C); c:=quadrance(A,B);

\>periradius(a,b,c)


1


\>$spread(b,a,c)\*rabc | ratsimp


b/4


\>$doublespread(b/(4\*r))-spread(b,r,r) | ratsimp


0


Fungsi periradius menghitung kuadrat jari-jari lingkaran luar dari quadrance sisi-sisi segitiga, dan untuk
titik-titik pada lingkaran satuan hasilnya 1. Spread sudut keliling yang menghadap tali busur b adalah b/(4r).
Selisih doublespread(b/(4r)) dan spread di pusat bernilai 0, artinya sudut pusat adalah dua kali sudut
keliling.


7.  Jarak Minimal pada Bidang


Satu titik: fungsi jarak d(M) = MA mempunyai garis tingkat berupa lingkaran berpusat di A, grafiknya adalah
bagian atas kerucut, dan minimum 0 dicapai di A.


Dua titik: MA + MB mempunyai garis tingkat berupa elips dengan fokus A dan B. Nilai minimum AB dicapai di
seluruh ruas garis AB.


Tiga titik: MA + MB + MC mencapai minimum di satu titik. Jika salah satu sudut segitiga ABC lebih dari 120Â°,
minimum berada di titik sudut tersebut. Jika semua sudut kurang dari 120Â°, minimum berada di titik Fermat F di
dalam segitiga, yaitu titik yang melihat setiap sisi dengan sudut 120Â°.


Empat titik atau lebih: minimum umumnya tidak berada di salah satu titik sudut. Untuk persegi, titik
optimalnya adalah pusat persegi.


Perintah EMT


\>&remvalue();

\>A=[-1,-1];

\>function d1(x,y):=sqrt((x-A[1])^2+(y-A[2])^2)

\>fcontour("d1",xmin=-2,xmax=0,ymin=-2,ymax=0,hue=1,...  
\>    title="Jika Anda melihat elips, atur jendela menjadi persegi"):

\>plot3d("d1",xmin=-2,xmax=0,ymin=-2,ymax=0):

\>B=[1,-1];

\>function d2(x,y):=d1(x,y)+sqrt((x-B[1])^2+(y-B[2])^2)

\>fcontour("d2",xmin=-2,xmax=2,ymin=-3,ymax=1,hue=1):

\>plot3d("d2",xmin=-2,xmax=2,ymin=-3,ymax=1):

\>plot2d("abs(x+1)+abs(x-1)",xmin=-3,xmax=3):

\>C=[-4,1];

\>function d3(x,y):=d2(x,y)+sqrt((x-C[1])^2+(y-C[2])^2)

\>plot3d("d3",xmin=-5,xmax=3,ymin=-4,ymax=4);

\>fcontour("d3",xmin=-4,xmax=1,ymin=-2,ymax=2,hue=1,title="Minimum berada di A");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>C=[-0.5,1];

\>fcontour("d3",xmin=-2,xmax=2,ymin=-2,ymax=2,hue=1,title="Titik Fermat");

\>D=[1,1];

\>function d4(x,y):=d3(x,y)+sqrt((x-D[1])^2+(y-D[2])^2)

\>function f(x):=d4(x[1],x[2])

\>neldermin("f",[0.2,0.2])


[0.142858, 0.142857]


\>C=[-1,1]; // ABCD persegi, optimum di pusat


Penjelasan hasil : Pada contoh tiga titik dengan C = (-4,1), sudut di A lebih dari 120Â° sehingga kurva tingkat
menyempit ke titik A. Dengan C = (-0,5; 1), semua sudut kurang dari 120Â° dan minimum terletak di dalam
segitiga (titik Fermat). Pada kasus empat titik A(-1,-1), B(1,-1), C(-0,5; 1), D(1,1), pencarian numerik
dengan neldermin memberikan titik optimal (0,142858; 0,142857) yang mendekati (1/7, 1/7), bukan salah satu
titik sudut. Titik Fermat pertama kali diteliti oleh Pierre de Fermat, tetapi diperkirakan sudah ditemukan
oleh Torricelli beberapa tahun sebelumnya.


8.  Bola Dandelin dengan Povray


Bola Dandelin adalah dua bola yang berada di dalam kerucut dan menyinggung bidang yang memotong kerucut.
Titik-titik singgung bola dengan bidang adalah fokus-fokus elips hasil irisan. Untuk menghitung jari-jari
bola, dicari dua lingkaran yang menyinggung dua garis pembentuk kerucut dan satu garis pembentuk bidang
pemotong. Bagian ini membutuhkan program Povray (pvengine.exe) yang sudah terpasang untuk membuat gambar tiga
dimensi.


Perintah EMT


\>load geometry;

\>g1 &= lineThrough([0,0],[1,a])


[- a, 1, 0]


\>g2 &= lineThrough([0,0],[-1,a])


[- a, - 1, 0]


\>g &= lineThrough([-1,0],[1,1])


[- 1, 2, 1]


\>setPlotRange(-1,1,0,2);

\>color(black); plotLine(g(),"")

\>a:=2; color(blue); plotLine(g1(),""), plotLine(g2(),""):

\>P &= [0,u]

\>d1 &= distance(P,projectToLine(P,g1)); $d1

\>d &= distance(P,projectToLine(P,g)); $d

\>sol &= solve(d1^2=d^2,u); $sol

\>u := sol()


[0.333333, 1]


\>dd := d()


[0.149071, 0.447214]


\>color(red);

\>plotCircle(circleWithCenter([0,u[1]],dd[1]),"");

\>plotCircle(circleWithCenter([0,u[2]],dd[2]),"");

\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"

\>povstart(zoom=11,center=[0,0,0.5],height=10Â°,angle=140Â°);

\>writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));

\>writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));

\>writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));

\>... (perintah selengkapnya ada pada notebook)

\>povend();

\>povanaglyph("scene",zoom=11,center=[0,0,0.5],height=10Â°,angle=140Â°);


Penjelasan hasil : Pusat lingkaran berada pada sumbu-y di titik (0,u). Syarat lingkaran menyinggung garis
kerucut g1 dan garis pemotong g adalah jarak pusat ke kedua garis sama. Persamaan ini memiliki dua solusi,
yaitu u = (-akar 5 akar(a^2+1) + 2a^2 + 2)/(4a^2 - 1) dan u = (akar 5 akar(a^2+1) + 2a^2 + 2)/(4a^2 - 1).
Untuk a = 2 diperoleh pusat pada y = 0,3333 dan y = 1 dengan jari-jari masing-masing 0,1491 dan 0,4472.
Selanjutnya gambar tiga dimensi dibuat dengan Povray: dua bola, kerucut transparan, bidang pemotong, titik-
titik singgung (kuning), serta pita abu-abu tempat bola menyentuh kerucut. Seluruh perintah dikumpulkan dalam
fungsi scene() sehingga dapat dipakai lagi untuk anaglif. Hasil akhirnya adalah gambar dua bola merah di dalam
kerucut dengan bidang biru, dan ruas garis kuning yang menghubungkan titik singgung. Gambar anaglif memerlukan
kacamata merah/cyan.


9.  Geometri Bumi


Perhitungan pada bola memakai fungsi dari file spherical.e. Posisi geografis dinyatakan sebagai vektor dua
koordinat dalam radian (lintang utara, bujur timur; nilai negatif untuk selatan dan barat). Vektor dari satu
posisi ke posisi lain berbentuk [arah, jarak] dalam radian; jarak sebenarnya diperoleh dengan mengalikan
dengan jari-jari bumi. Pada bola, jumlah sudut segitiga melebihi 180Â°, dan kelebihan ini (excess) dikalikan
kuadrat jari-jari memberi luas segitiga. Jalur terpendek antara dua titik adalah busur lingkaran besar, yang
tidak mempunyai arah kompas tetap.


Perintah EMT


\>load "spherical.e";

\>FMIPA=[rad(-7,-46.467),rad(110,23.05)]


[-0.13569, 1.92657]


\>sposprint(FMIPA)


S 7Â°46.467' E 110Â°23.050'


\>Solo=[rad(-7,-34.333),rad(110,49.683)]; Semarang=[rad(-6,-59.05),rad(110,24.533)];

\>br=svector(FMIPA,Solo); degprint(br[1]), br[2]\*rearth(7Â°)-\>km


65Â°20'26.60''


53.8945384608


\>esdist(FMIPA,Semarang)-\>" km"


88.0114026318 km


\>sdegprint(esdir(FMIPA,Solo))


65.34Â°


\>asum=sangle(Solo,FMIPA,Semarang)+sangle(FMIPA,Solo,Semarang)+sangle(FMIPA,Semarang,Solo); degprint(asum)


180Â°0'10.77''


\>(asum-pi)\*rearth(48Â°)^2-\>" km^2"


2123.67056312 km^2


\>esarea(Solo,FMIPA,Semarang)-\>" km^2"


2123.64310526 km^2


\>Tugu=[-7.7833Â°,110.3661Â°]; Monas=[-6.175Â°,106.811944Â°];

\>esdist(Tugu,Monas)-\>" km"


431.565659488 km


\>degprint(esdir(Tugu,Monas))


294Â°17'2.85''


\>dist=esdist(Tugu,Monas); hd=esdir(Tugu,Monas);

\>p=Tugu; loop 1 to 10; p=esadd(p,hd,dist/10); end;

\>sposprint(p), skmprint(esdist(p,Monas))


S 6Â°11.250' E 106Â°48.372'


1.529km


\>p=Tugu; dist=esdist(Tugu,Monas); ...  
\>    loop 1 to 100; p=esadd(p,esdir(p,Monas),dist/100); end;

\>skmprint(esdist(p,Monas))


0.000km


\>load spherical; v=navigate(Tugu,Monas,10); ...  
\>    loop 1 to rows(v); sposprint(v[#]), end;


Penjelasan hasil : Kampus FMIPA UNY berada di 7Â°46,467' LS dan 110Â°23,050' BT. Jarak FMIPA-Solo sekitar 53,89
km dengan arah 65Â°20'26,6" (65,34Â° dengan koreksi bentuk elips bumi), dan jarak FMIPA-Semarang sekitar 88,01
km. Jumlah sudut segitiga FMIPA-Solo-Semarang adalah 180Â°0'10,77", sehingga luasnya sekitar 2123,6 km^2
(esarea memberi 2123,64 km^2, lebih teliti untuk segitiga kecil). Jarak Tugu Jogja ke Monas Jakarta adalah
431,57 km (Google Earth: 429,66 km) dengan arah awal 294Â°17'. Jika arah awal ini dipertahankan sepanjang
perjalanan, posisi akhir meleset 1,529 km dari Monas, karena lingkaran besar tidak mempunyai arah tetap. Jika
arah dikoreksi setiap 1/100 jarak, sisa jarak menjadi 0,000 km. Fungsi navigate menghasilkan urutan posisi GPS
sepanjang lingkaran besar, dan fungsi plotpos, plotposline, dan plot3d dapat dipakai untuk menggambarnya pada
bola bumi, termasuk tampilan anaglif. Dua titik pada lintang yang sama, 30Â°, tidak dihubungkan oleh lingkaran
lintang, tetapi oleh jalur lingkaran besar yang mulai dari P1 dengan arah 79,69Â° (agak ke utara). Arah ini
terus berubah sepanjang perjalanan, dari 79,69Â° hingga 98,33Â°.


10. Latihan Akhir (Solusi)


Segi-n beraturan


Pada segi-n beraturan dengan pusat O dan jari-jari lingkaran luar r, sudut pusat yang menghadap tiap sisi
adalah 360Â°/n. Titik-titik sudutnya berada pada lingkaran luar di sudut kelipatan 360Â°/n. Untuk n ganjil satu
titik sudut dipilih di atas (sudut 90Â°), dan untuk n genap dipilih dua titik di kiri dan kanan sejajar pusat
(mulai dari sudut 0Â°).


\>function titiksegin (O,n,r) ...  
\>  
$ if mod(n,2)==1 then t0=pi/2; else t0=0; endif;


$ t=t0+(0:n-1)*2*pi/n;


$ x=O[1]+r*cos(t); y=O[2]+r*sin(t);


$ return (x|x[1])_(y|y[1]);


$endfunction


\>O=[0,0]; r=3;

\>P=titiksegin(O,5,r); // segi-5 beraturan

\>plot2d(P[1],P[2],r=4,\>square); plotPoint(O,"O");

\>plot2d(P[1],P[2],\>points,\>add);

\>loop 3 to 7; P=titiksegin(O,#,r); plot2d(P[1],P[2],r=4,\>square); wait(1); end;


Penjelasan hasil : Fungsi mengembalikan matriks dua baris (koordinat x dan y); titik pertama diulang di akhir
agar poligon tertutup. Untuk n = 3, 4, 5, 6, 7 dan seterusnya cukup mengganti n. Untuk memeriksa hasilnya,
sisi-sisi segi-n harus sama panjang, yaitu 2 r sin(180Â°/n), misalnya untuk n = 5 dan r = 3 panjangnya 3,5267.


Parabola melalui tiga titik


misalkan parabola y = ax^2 + bx + c. Substitusi tiga titik (x1,y1), (x2,y2), (x3,y3) menghasilkan sistem
persamaan linear tiga persamaan dengan tiga variabel a, b, c yang dapat diselesaikan. Contoh dengan titik
(0,1), (1,0), (2,3).


\>X=[0,1,2]; Y=[1,0,3];

\>M=[X[1]^2,X[1],1; X[2]^2,X[2],1; X[3]^2,X[3],1];

\>abc=M\\Y'

\>a=abc[1]; b=abc[2]; c=abc[3];

\>plot2d("a\*x^2+b\*x+c",-1,3);

\>plot2d(X,Y,\>points,\>add);


Penjelasan hasil : Solusi sistem adalah a = 2, b = -3, c = 1, sehingga parabolanya y = 2x^2 - 3x + 1.
Pemeriksaan: x = 0 memberi y = 1, x = 1 memberi y = 0, dan x = 2 memberi y = 8 - 6 + 1 = 3, sesuai ketiga
titik. Jika ingin hasil simbolik, sistem yang sama dapat diselesaikan dengan solve di Maxima.


Segi-4 garis singgung


segi-4 garis singgung adalah segi-4 yang keempat sisinya menyinggung satu lingkaran (lingkaran dalam). Syarat
perlu dan cukup (teorema Pitot): AB + CD = BC + DA. Alasannya, panjang garis singgung dari suatu titik sudut
ke lingkaran sama untuk kedua sisi di titik sudut tersebut. Jika panjang garis singgung dari A, B, C, D
berturut-turut p, q, r, s, maka AB = p + q, BC = q + r, CD = r + s, DA = s + p, sehingga AB + CD = BC + DA = p
+ q + r + s. Secara geometri, keempat garis bagi sudutnya bertemu di satu titik (pusat lingkaran dalam).
Contoh dengan layang-layang A(-2,0), B(0,-1), C(2,0), D(0,3).


\>A=[-2,0]; B=[0,-1]; C=[2,0]; D=[0,3];

\>setPlotRange(-4,4,-3,5);

\>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); plotPoint(D,"D");

\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,D,""); plotSegment(D,A,"");

\>distance(A,B)+distance(C,D), distance(B,C)+distance(D,A) // syarat Pitot

\>g1=angleBisector(D,A,B); g2=angleBisector(A,B,C);

\>g3=angleBisector(B,C,D); g4=angleBisector(C,D,A);

\>P=lineIntersection(g1,g2) // kandidat pusat lingkaran dalam

\>norm(P-projectToLine(P,g3)), norm(P-projectToLine(P,g4)) // harus 0

\>r=distance(P,projectToLine(P,lineThrough(A,B)))

\>plotPoint(P,"P"); plotCircle(circleWithCenter(P,r),"Lingkaran dalam"):


Penjelasan hasil : Nilai pembanding: AB + CD = akar 5 + akar 13 = 5,8416 dan BC + DA = akar 5 + akar 13 =
5,8416, sehingga syarat Pitot terpenuhi. Pusat lingkaran dalam berada pada sumbu-y di P(0; 0,5311) dengan
jari-jari r = 1,3695. Jika keempat garis bagi sudut tidak bertemu di satu titik, atau jumlah sisi berhadapan
tidak sama, maka segi-4 bukan segi-4 garis singgung dan tidak dapat digambarkan lingkaran dalamnya.


Elips dengan dua titik fokus


elips dengan fokus P dan Q adalah tempat kedudukan titik T dengan TP + TQ = 2a (konstan, lebih besar dari PQ).
Pusatnya titik tengah PQ, c = PQ/2, dan setengah sumbu pendek b = akar(a^2 - c^2). Contoh: P(-2,0), Q(2,0),
dan jumlah jarak 6.


\>P=[-2,0]; Q=[2,0]; s=6;

\>M=(P+Q)/2; c=distance(P,Q)/2; a=s/2; b=sqrt(a^2-c^2);

\>phi=atan2(Q[2]-P[2],Q[1]-P[1]);

\>t=linspace(0,2\*pi,200);

\>x=M[1]+a\*cos(t)\*cos(phi)-b\*sin(t)\*sin(phi);

\>y=M[2]+a\*cos(t)\*sin(phi)+b\*sin(t)\*cos(phi);

\>plot2d(x,y,r=5,\>square); plotPoint(P,"P"); plotPoint(Q,"Q");

\>jumlah=sqrt((x-P[1])^2+(y-P[2])^2)+sqrt((x-Q[1])^2+(y-Q[2])^2);

\>min(jumlah), max(jumlah) // keduanya harus 6


Penjelasan hasil : Dengan a = 3, c = 2, dan b = akar 5 = 2,2361, elips berpersamaan x^2/9 + y^2/5 = 1. Setiap
titik pada kurva memenuhi TP + TQ = 6, sehingga nilai minimum dan maksimum jumlah jarak keduanya 6 (dengan
galat pembulatan). Rotasi dengan sudut phi membuat program berlaku untuk letak fokus sembarang.


Hiperbola dengan dua titik fokus


hiperbola dengan fokus P dan Q adalah tempat kedudukan titik T dengan |TP - TQ| = 2a (konstan, lebih kecil
dari PQ). (Pada soal asli tertulis "ellips" pada kalimat pengingat; yang dimaksud adalah hiperbola.) Dengan c
= PQ/2, setengah sumbu sekawan b = akar(c^2 - a^2). Persamaan bakunya x^2/a^2 - y^2/b^2 = 1, dengan dua
cabang. Contoh: P(-3,0), Q(3,0), dan selisih jarak 4.


\>P=[-3,0]; Q=[3,0]; s=4;

\>M=(P+Q)/2; c=distance(P,Q)/2; a=s/2; b=sqrt(c^2-a^2);

\>phi=atan2(Q[2]-P[2],Q[1]-P[1]);

\>t=linspace(-2,2,200);

\>x1=M[1]+a\*cosh(t)\*cos(phi)-b\*sinh(t)\*sin(phi); // cabang kanan

\>y1=M[2]+a\*cosh(t)\*sin(phi)+b\*sinh(t)\*cos(phi);

\>x2=M[1]-a\*cosh(t)\*cos(phi)-b\*sinh(t)\*sin(phi); // cabang kiri

\>y2=M[2]-a\*cosh(t)\*sin(phi)+b\*sinh(t)\*cos(phi);

\>plot2d(x1,y1,r=8,\>square); plot2d(x2,y2,\>add);

\>plotPoint(P,"P"); plotPoint(Q,"Q");

\>sel=sqrt((x1-P[1])^2+(y1-P[2])^2)-sqrt((x1-Q[1])^2+(y1-Q[2])^2)


Penjelasan hasil : Dengan a = 2, c = 3, dan b = akar 5 = 2,2361, hiperbola berpersamaan x^2/4 - y^2/5 = 1.
Untuk cabang kanan, TP - TQ = 4 untuk setiap titik; untuk cabang kiri selisihnya -4 (nilai mutlaknya tetap 4).
Nilai minimum dan maksimum pemeriksaan harus sama dengan 4 dengan galat pembulatan.


