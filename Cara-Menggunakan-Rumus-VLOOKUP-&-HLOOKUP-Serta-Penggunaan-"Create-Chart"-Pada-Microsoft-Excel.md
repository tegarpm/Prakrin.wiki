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
>=VLOOKUP(B5;B15:E17;2) kemudian copy hingga sel D9

![](https://1.bp.blogspot.com/-tBIHoGRgyyA/YCpzr4UyOFI/AAAAAAAAAxo/X9V-1ba3Uec6nFQ7EOnsWIoPzhB9IqfigCLcBGAsYHQ/w465-h247/latihan%2B1%2Bno%2B2.png)

**2. Menghitung Tunjangan**

Untuk menghitung tunjangan gunakan fungsi VLOOKUP di sel E5. Setelah mengisi formula di sel E5, copy formula atau drag hingga sel E9. Seperti gambar di bawah ini :

Contoh Rumus Penulisan Untuk Sel E5 : 
>=VLOOKUP(B5;B15:E17;3) kemudian copy hingga sel E9

![](https://1.bp.blogspot.com/-ulwb6MX0lm4/YCp7mNB5lZI/AAAAAAAAAyM/NYmQo76cfgAPf3lInuwvv7C8h3ZJww4yACLcBGAsYHQ/w473-h251/latihan%2B1%2Bno%2B3.png)

**3. Menghitung Transportasi**

Gunakan fungsi VLOOKUP di sel F5. Setelah mengisi formula di sel F5, copy formula atau drag hingga sel F9. Lihat gambar di bawah ini, untuk hasilnya :

Rumus Penulisan Untuk Sel F5 : 
>=VLOOKUP(B5;B15:E17;4) kemudian copy hingga sel F9

![](https://1.bp.blogspot.com/-Hvjd_W2bxGQ/YCp7n_FmODI/AAAAAAAAAyU/QvYJ3wYd-4sHc1dzaNZMQyPMiItm0QCkACLcBGAsYHQ/w476-h254/latihan%2B1%2Bno%2B4.1.png)

**4. Menghitung Total Gaji**

Untuk menghitung total gaji gunakan fungsi SUM di sel G5, penulisan rumusnya =SUM(D5:F5). Setelah mengisi formula di sel G5, copy formula atau drag hingga sel G9.

Contoh Rumus Penulisan Untuk Sel G5 : 
>=SUM(D5:F5) atau =D5+E5+F5 kemudian copy hingga sel G9

![](https://1.bp.blogspot.com/-Zf1MwYdSyj0/YCp7oDJ2zlI/AAAAAAAAAyY/oHJ6RTNUR9MrJXFkHTIncgjzcgtZmyslQCLcBGAsYHQ/w481-h256/latihan%2B1%2Bno%2B5.png)

**5. Menghitung Pajak**
Untuk menghitung pajak gunakan fungsi HLOOKUP di sel H5, copy formula atau drag hingga sel H9. Seperti gambar di bawah ini.

Contoh Rumus Penulisan Untuk Sel H5 : 
>=HLOOKUP(B5;G14:I15;2)*D5 kemudian copy hingga sel H9

![](https://1.bp.blogspot.com/-8wSjunhlHSA/YCp7pGPGf7I/AAAAAAAAAyc/1BRvi9tdmzMecj3OMCHhMGvrhJ4w-u_JgCLcBGAsYHQ/w480-h246/latihan%2B1%2Bno%2B6.png)

















