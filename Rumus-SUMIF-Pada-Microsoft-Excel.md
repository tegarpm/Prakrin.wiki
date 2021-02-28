![](https://lh3.googleusercontent.com/-L79eojdaS6Y/YCpswzCwl4I/AAAAAAAAAw0/FyoQVpNCNlEkqHyiynD3VjilsAiiwB3iACLcBGAsYHQ/image.png)

### SUMIF

Rumus Fungsi SUMIF Merupakan Gabungan Dari 2 Fungsi Excel Yaitu SUM Dan IF. SUM Berguna Untuk Melakukan Penjumlahan Dan IF Berguna Untuk Menentukan Kondisi TRUE Dan FALSE. Rumus SUMIF Digunakan Untuk Melakukan Penjumlahan Dengan Kriteria Tertentu. Kalian Dapat Menggunakan Rumus SUMIF Untuk Menentukan Nilai Rentang Yang Memenuhi Kriteria Yang Telah Ditentukan.

**Rumus SUMIF**
>=SUMIF(RANGE,CRITERIA,[SUM_RANGE])

* RANGE Merupakan Rentang Sel Yang Akan Kamu Evaluasi Menurut Kriteria. 
* Sel Disetiap Rentang Harus Merupakan Angka, Atau Nama, Array, Atau Referensi Yang Berisi Angka. Rentang Yang Dipilih Dapat Berisi Tanggal Dalam Format Excel Standar. 
* CRITERIA Dalam Bentuk Angka, Ekspresi, Referensi Sel, Teks Atau Fungsi Yang Menentukan Sel Mana Yang Akan Ditambahkan. Kriteria Tes Atau Kriteria Apapun Yang Mencakup Simbol Logika Atau Matematika Harus Disertakan Dalam Tanda Kutip Ganda("..."). Jika Kriteria Adalah Numerik, Maka Tanda Kutip Ganda Tidak Dibutuhkan. 
* SUM_RANGE (OPTIONAL) Merupakan Sel Aktual Yang Ditambahkan, Jika Kamu Ingin Menambahkan Sel Yang Lain Dari Yang Sudah Ditentukan Dalam Argumen Rentang. Jika Argumen SUM_RANGE Dihilangkan, Excel Menambahkan Sel Yang Ditentukan Dalam Argumen Range (Sel Yang Sama Dimana Kriteria Ditetapkan).

**Contoh Penggambaran Rumus SUMIF**

![](https://1.bp.blogspot.com/-fRSSPVbijF0/YDuGhz9fM0I/AAAAAAAAA4k/HNBghrFfD8w-ToaZpTke5nOWDOIvpO_KACLcBGAsYHQ/w648-h131/latihan%2B8%2Bno%2B1.png)

>=SUMIF(C2:C8,100) 

Rumus Tersebut Digunakan Untuk Menjumlahkan Setiap Sel Yang Bernilai 100 Pada Range C2:C8.

>=SUMIF(K2:K8,">"&100) 

Rumus Tersebut Digunakan Untuk Menjumlahkan Setiap Sel Yang Bernilai Lebih Dari 100 Pada Range C2:C8.
Angka Yang Lebih Dari 100 Pada Range C2:C8 adalah 200+300+200 = 700

>=SUMIF(K2:K8,"<"&100) 

Rumus Tersebut Digunakan Untuk Menjumlahkan Setiap Sel Yang Bernilai Kurang Dari 100 Pada Range C2:C8.

