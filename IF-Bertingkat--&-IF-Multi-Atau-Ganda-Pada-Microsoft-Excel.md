![](https://lh3.googleusercontent.com/-L79eojdaS6Y/YCpswzCwl4I/AAAAAAAAAw0/FyoQVpNCNlEkqHyiynD3VjilsAiiwB3iACLcBGAsYHQ/image.png)

### IF Bertingkat 
Rumus IF Bertingkat Adalah Menggunakan Fungsi IF Excel Sebagai Argument Dari Rumus IF Lainnya. Pada Bagian "[value_if_true]" Atau "[value_if_false]" Dan Juga Bisa Pada Kedua Bagian Atau Argumen Fungsi IF. Penggunaan Rumus IF Bertingkat Semacam Ini Bisa Bertingkat 2, Bertingkat 3 Dan S  Seterusnya.

>=IF(Logical_test,Value_IF_true,IF(Logical_test,Value_IF_true,IF(Logical_test,Value_IF_true,......Value_IF_False)))

### IF Multi / Ganda
Rumus IF Adalah Salah Satu Dari Fungsi Logika Yang Berfungsi Mencari Nilai Dengan Syarat Dan Pilihan Tertentu. Atau  Menggunakan 2 Syarat 3 Pilihan, Atau Lebih Dari Itu.

>=IF(Logical_Test;Value_If_True;IF(Logical_Test;Value_If_True;Value_If_False))

**Contoh Penggunaan IF Bertingkat & IF Multi / Ganda :**

![](https://1.bp.blogspot.com/-VjgcmbtGwGg/YC--DW-7HPI/AAAAAAAAA0c/bZeA9w8Q-gM7B15tdmsNCXeJ7lZPZ8sZwCLcBGAsYHQ/w666-h168/latihan%2B3%2Bno%2B1.png)

**Menyatakan Predikat - [IF Bertingkat]**

Pada Sel K4, Masukkan Rumus : 

>=IF(J4>=0;IF(J4<=59;"E";IF(J4<=69;"D";IF(J4<=79;"C";IF(J4<=89;"B";IF(J4<=100;"A")

Jika Sudah, Drag Hasilnya Hingga Sel K14.

![](https://1.bp.blogspot.com/-b7WjV_HuAzo/YC--DahSTpI/AAAAAAAAA0Y/rYcXidcPC5sD7Iys8k4dGXZjHdhjJ1i6gCLcBGAsYHQ/w663-h191/latihan%2B3%2Bno%2B2.png)

**Menyatakan Keterangan - [IF Multi / Ganda]**

Pada Sel L4, Masukkan Rumus : 

>=IF(J4>79;"BAIK";IF(J4>=70;"CUKUP";"KURANG))

**Logika :**

* Jika Rata - Rata Nilai Siswa Lebih Dari 79, Maka Keterangannya Baik.
* Jika Rata - Rata Nilai Siswa Lebih Dari 70, Maka Keterangannya Cukup.
* Jika Rata - Rata Nilai Siswa Kurang Dari 70, Maka Keterangannya Kurang.

Jika Sudah, Drag Hasilnya Hingga Sel L14.

![](https://1.bp.blogspot.com/-7vLOJYlwaug/YDNjgBGEKvI/AAAAAAAAA1E/QhaYJ4Hj4QEjwgrROGbLIRzzVzRH9-SngCLcBGAsYHQ/w672-h226/keterangan%2Bbaru%2Bif.png)

### Inilah Hasil Akhirnya

![](https://1.bp.blogspot.com/-OYSJyCeD70E/YC--EWz2Z_I/AAAAAAAAA0o/Xl_BocHBvGIC8jYCOVRZKzCdEzs_EKi-wCLcBGAsYHQ/w665-h166/latihan%2B3%2Bno%2B4.png)




