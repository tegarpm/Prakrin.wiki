![](https://lh3.googleusercontent.com/-L79eojdaS6Y/YCpswzCwl4I/AAAAAAAAAw0/FyoQVpNCNlEkqHyiynD3VjilsAiiwB3iACLcBGAsYHQ/image.png)

**VLOOKUP**

Fungsi VLOOKUP digunakan untuk menampilkan data dari sebuah tabel yang disusun dalam format vertikal. Bentuk penulisan fungsinya :
>=VLOOKUP(lookup_value, tabel_array, col_index_num) atau bisa juga dibaca =VLOOKUP(Nilai Kunci, letak table, nomor kolom).

**HLOOKUP**

Fungsi HLOOKUP digunakan untuk menampilkan data dari sebuah tabel yang disusun dalam format horizontal. Bentuk penulisan fungsinya : 
>=HLOOKUP(lookup_value, tabel_array, row_index_num) atau bisa juga dibaca =HLOOKUP(nilai kunci, letak table, nomor baris).

### Contoh Soal V/HLOOKUP :
![](https://1.bp.blogspot.com/-tvsXPYdcaqk/YCpxOyha41I/AAAAAAAAAxc/Hn9j44gUBb8CvFCYbqFqg9nRaUjDXHtzACLcBGAsYHQ/w579-h277/latihan%2B1%2Bno%2B1.1.png)

**1. Menghitung Gaji Pokok**

Untuk menghitung gaji pokok gunakan fungsi vlookup di sel D5. Setelah mengisi formula disel D5, copy formula atau drag hingga sel D9. Bentuk penulisan fungsinya sama dengan yang telah dijelaskan sebelumnya, yaitu, 
=VLOOKUP(lookup_value, table_array, col_index_num).

* lookup_value, diisi dengan nilai sebagai dasar (nilai kunci) pembacaan tabel data. 
* Table_array merupakan range data yang disusun tegak atau vertikal yang berfungsi sebagai tabel bantu yang akan dibaca. 
* Col_index_num, nomor urut kolom untuk pembacaan tabel yang dimulai dari kolom paling kiri.

Contoh Rumus Penulisan Untuk Sel D5 : 
>=VLOOKUP(B5;B14:E16;2) 

Kemudian Copy Hingga Sel D9

![](https://1.bp.blogspot.com/-tBIHoGRgyyA/YCpzr4UyOFI/AAAAAAAAAxo/X9V-1ba3Uec6nFQ7EOnsWIoPzhB9IqfigCLcBGAsYHQ/w465-h247/latihan%2B1%2Bno%2B2.png)

**2. Menghitung Tunjangan**

Untuk menghitung tunjangan gunakan fungsi VLOOKUP di sel E5. Setelah mengisi formula di sel E5, copy formula atau drag hingga sel E9. Seperti gambar di bawah ini :

Contoh Rumus Penulisan Untuk Sel E5 : 
>=VLOOKUP(B5;B14:E16;3) 

Kemudian Copy Hingga Sel E9

![](https://1.bp.blogspot.com/-ulwb6MX0lm4/YCp7mNB5lZI/AAAAAAAAAyM/NYmQo76cfgAPf3lInuwvv7C8h3ZJww4yACLcBGAsYHQ/w473-h251/latihan%2B1%2Bno%2B3.png)

**3. Menghitung Transportasi**

Gunakan fungsi VLOOKUP di sel F5. Setelah mengisi formula di sel F5, copy formula atau drag hingga sel F9. Lihat gambar di bawah ini, untuk hasilnya :

Rumus Penulisan Untuk Sel F5 : 
>=VLOOKUP(B5;B14:E16;4) 

Kemudian Copy Hingga Sel F9

![](https://1.bp.blogspot.com/-Hvjd_W2bxGQ/YCp7n_FmODI/AAAAAAAAAyU/QvYJ3wYd-4sHc1dzaNZMQyPMiItm0QCkACLcBGAsYHQ/w476-h254/latihan%2B1%2Bno%2B4.1.png)

**4. Menghitung Total Gaji**

Untuk menghitung total gaji gunakan fungsi SUM di sel G5, penulisan rumusnya =SUM(D5:F5). Setelah mengisi formula di sel G5, copy formula atau drag hingga sel G9.

Contoh Rumus Penulisan Untuk Sel G5 : 
>=SUM(D5:F5) atau =D5+E5+F5 
kemudian copy hingga sel G9

![](https://1.bp.blogspot.com/-Zf1MwYdSyj0/YCp7oDJ2zlI/AAAAAAAAAyY/oHJ6RTNUR9MrJXFkHTIncgjzcgtZmyslQCLcBGAsYHQ/w481-h256/latihan%2B1%2Bno%2B5.png)

**5. Menghitung Pajak**

Untuk menghitung pajak gunakan fungsi HLOOKUP di sel H5, copy formula atau drag hingga sel H9. Seperti gambar di bawah ini.

Contoh Rumus Penulisan Untuk Sel H5 : 
>=HLOOKUP(B5;G13:I14;2)*D5 

Kemudian Copy Hingga Sel H9

![](https://1.bp.blogspot.com/-8wSjunhlHSA/YCp7pGPGf7I/AAAAAAAAAyc/1BRvi9tdmzMecj3OMCHhMGvrhJ4w-u_JgCLcBGAsYHQ/w480-h246/latihan%2B1%2Bno%2B6.png)

**6. Menghitung Gaji Bersih**

Gunakan fungi SUM di sel i5 seperti ini =sum(G5-H5), copy formula atau drag hingga sel I9.

Contoh Rumus Penulisan Untuk Sel I5 : 
>=SUM(G5-H5) atau dengan =G5-H5 

Kemudian Copy Hingga Sel I9 (Ingat Untuk Mengganti Tanda ":" Menjadi "-")

![](https://1.bp.blogspot.com/-eA7NdTy_Cjk/YCp7pvSoHLI/AAAAAAAAAyg/yqpgwvruOWEyS-awyBkiizVNTnNLyYYiACLcBGAsYHQ/w480-h253/latihan%2B1%2Bno%2B7.png)

**7. Menghitung Total**

Untuk perhitungan terakhir adalah menghitung total masing masing bagian yang telah dikerjakan sebelumnya, dengan menggunakan fungsi SUM pada sel D10.

Contoh Rumus Penulisan Untuk sel D10 : 
>=SUM(D5:D9), [sel E10] =SUM(E5:E9), [sel F10] =SUM(F5:F9), [sel G10] =SUM(G5-G9), [sel H10] =SUM(H5:H9), [sel i10] =SUM(I5:I9)

![](https://1.bp.blogspot.com/-mGTbSWScwTE/YCp7pr6IdFI/AAAAAAAAAyk/qxP1YPJGCe8BgoqGeimIeDhASbfOcBG0wCLcBGAsYHQ/w480-h255/latihan%2B1%2Bno%2B8.png)

**Inilah Hasil Akhirnya**

![](https://1.bp.blogspot.com/-nfoKAjNn4mY/YCp7qcociyI/AAAAAAAAAyo/uiW6VUVBYqwxiVAPtyO2c2PIC7QIIzSSQCLcBGAsYHQ/w478-h229/latihan%2B1%2Bno%2B9%2Bhasil.png)

### Create Chart

1. Select Dari Sel **B3** Hingga **I10**
2. Menuju **"Insert"**
3. Lalu Pilih **"Recommended Charts"**

![](https://1.bp.blogspot.com/-qGw4BMAFMfE/YCp7jWtVJII/AAAAAAAAAx8/fWumQ1wRs_4uXfoVR3v1VBUh1RO0xq2nwCLcBGAsYHQ/w477-h319/latihan%2B1%2Bno%2B10%2Bchart.png)

4. Pilihlah Chart Sesuai Keinginan Kalian 

![](https://1.bp.blogspot.com/-n9d_oCHNY4E/YCp7keVWrdI/AAAAAAAAAyA/U1_ql36mSiUty5q-nb8ewP1Y_oNzY_AcACLcBGAsYHQ/w408-h386/latihan%2B1%2Bno%2B11%2Bchart.png)

**Inilah Hasil Akhir Untuk V/HLOOKUP & Create Chart**

![](https://1.bp.blogspot.com/-xcRWp0qKA1c/YCp7kRB4dVI/AAAAAAAAAyE/mbJyzIBpG9IQl7kIRWAeFJ09F7n_-sM8QCLcBGAsYHQ/w656-h203/latihan%2B1%2Bno%2B12%2Bchart.png)






















