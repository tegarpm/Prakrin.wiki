**"CHMOD"**

Apa itu "CHMOD"? CHMOD merupakan singkatan dari Change Mode (mengubah mode) perintah ini digunakan untuk mengubah file dan folder, ada tiga jenis hak akses yang biasanya dipakai pada chmod beserta simbol yaitu: r = read/membaca w = write/menulis x = execute/mengeksekusi.

Dan RWX memiliki nilai loh! yaitu 7 (R+W+X = 7), r-- = 4, -w- = 2, --x = 1, Untuk list number permissionnya adalah : 

0 = ---

1 = --x

2 = -w-

3 = -wx

4 = r--

5 = r-x

6 = rw-

7 = rwx

Sekarang kita akan melakukan edit permission dengan "CHMOD"

Ingat! buatlah beberapa file terlebih dahulu di folder yang sudah dibuat.
1. Contoh saya akan membuat permission untuk beberapa file dengan format -rw-r-xr-x (655) lalu masukkan Command/Perintah : 
> chmod 655 namafile.txt

Untuk mengecek sudah berubah atau belum, gunakan Command/Perintah "ls -lah" setelah chmod
![](https://1.bp.blogspot.com/-wzT2qksRV7k/X61q9uv5xUI/AAAAAAAAAhg/BPU1vIrh3OscdJLVHsDDnV5efd-h1Zs_QCLcBGAsYHQ/s626/chmod%2Bchown1.png)

2. Selanjutnya saya akan membuat permission untuk beberapa file lagi dengan format -r-xr---wx (543) lalu masukkan Command/Perintah : 
> chmod 543 namafile.txt

Untuk mengecek sudah berubah atau belum, gunakan Command/Perintah "ls -lah" setelah chmod
![](https://1.bp.blogspot.com/-I6UixyGotKo/X61q-u315_I/AAAAAAAAAhs/PIZeoABFjLQj_XtlfrU1MCbb9x5To2I0QCLcBGAsYHQ/s613/chmod%2Bchown2.png)

3. Selanjutnya saya akan membuat permission untuk beberapa file lagi dengan format -rw-r-xr-- (654) lalu masukkan Command/Perintah : 
> chmod 654 namafile.txt

Untuk mengecek sudah berubah atau belum, gunakan Command/Perintah "ls -lah" setelah chmod
![](https://1.bp.blogspot.com/-XQpxx9XhI-g/X61rAVwwYhI/AAAAAAAAAhw/dC4z7hjFbz4V-oOOEnA-ezyUExp6ZktfwCLcBGAsYHQ/s629/chmod%2Bchown3.png)

4. Selanjutnya saya akan membuat permission untuk beberapa file lagi dengan format -rw------- (600) lalu masukkan Command/Perintah : 
> chmod 600 namafile.txt

Untuk mengecek sudah berubah atau belum, gunakan Command/Perintah "ls -lah" setelah chmod
![](https://1.bp.blogspot.com/-cVZGL3LX6tk/X61rBC8H1fI/AAAAAAAAAh4/z9V0fKRhVk0DNPeBtR6dO-goYl2_U32uACLcBGAsYHQ/s644/chmod%2Bchown4.png)

5. Selanjutnya saya akan membuat permission untuk beberapa file lagi dengan format -r-xr-x-r-x (555) lalu masukkan Command/Perintah : 
> chmod 555 namafile.txt

Untuk mengecek sudah berubah atau belum, gunakan Command/Perintah "ls -lah" setelah chmod
![](https://1.bp.blogspot.com/-ziPTABQ2j9s/X61rBDqZjqI/AAAAAAAAAh0/7XRS4ULVH8glu54HERx_7eK7P1xj4iHYQCLcBGAsYHQ/s629/chmod%2Bchown5.png)

6. Selanjutnya saya akan membuat permission untuk beberapa file lagi dengan format -r-xr-xr-- (554) lalu masukkan Command/Perintah : 
> chmod 554 namafile.txt

Untuk mengecek sudah berubah atau belum, gunakan Command/Perintah "ls -lah" setelah chmod
![](https://1.bp.blogspot.com/-TMA8jr_gjhY/X61rBe__ptI/AAAAAAAAAh8/kUMScR7p-Zo-j8FpWj42h8EbNEx_jRGHwCLcBGAsYHQ/s669/chmod%2Bchown6.png)

7. Selanjutnya saya akan membuat permission untuk beberapa file lagi dengan format -rwxrwxrwx (777) lalu masukkan Command/Perintah : 
> chmod 777 namafile.txt

Untuk mengecek sudah berubah atau belum, gunakan Command/Perintah "ls -lah" setelah chmod
![](https://1.bp.blogspot.com/-I-Vciljs4Ho/X61rB_9hNRI/AAAAAAAAAiA/1dQWx8p2wS8ko2hwDz_WuWIah6u50Gu4ACLcBGAsYHQ/s620/chmod%2Bchown7.png)

8. Selanjutnya saya akan membuat permission untuk beberapa file lagi dengan format -r-x-wx-wx (533) lalu masukkan Command/Perintah : 
> chmod 533 namafile.txt

Untuk mengecek sudah berubah atau belum, gunakan Command/Perintah "ls -lah" setelah chmod
![](https://1.bp.blogspot.com/-Er0yfm2ctjc/X61rCDK9AyI/AAAAAAAAAiE/Z64KurxePhwyf6tBmYnlgENLwjyDkrq8wCLcBGAsYHQ/s645/chmod%2Bchown8.png)

9. Selanjutnya saya akan membuat permission untuk beberapa file lagi dengan format -r-x---r-- (504) lalu masukkan Command/Perintah : 
> chmod 504 namafile.txt

Untuk mengecek sudah berubah atau belum, gunakan Command/Perintah "ls -lah" setelah chmod
![](https://1.bp.blogspot.com/-02X9TTGMMYQ/X61rClp5L4I/AAAAAAAAAiI/WO3lbTK8-R8g4QkZKc8jHTQokArxrLDAQCLcBGAsYHQ/s629/chmod%2Bchown9.png)

10. Selanjutnya saya akan membuat permission untuk beberapa file lagi dengan format -rw-r-x--x (651) lalu masukkan Command/Perintah : 
> chmod 651 namafile.txt

Untuk mengecek sudah berubah atau belum, gunakan Command/Perintah "ls -lah" setelah chmod
![](https://1.bp.blogspot.com/-I0FapJRVso8/X61q-ZrcJUI/AAAAAAAAAho/bJxwP2zpGto5QHL8PXy752Nw4whNvq3kwCLcBGAsYHQ/s646/chmod%2Bchown10.png)


**"CHOWN"**

Apa itu "CHOWN"? CHOWN Adalah perintah di linux yang bisa mengubah kepemilikan suatu file atau folder ke user lain. Saat kita memiliki file (contoh : laporan_siomay.txt, laporan_siomayy.txt, laporan_siomayyy.txt) dan kita ingin membuat owner dan grup file ini menjadi sesuai dengan yang kalian inginkan, lalu untuk memisahkan nya dengan menggunakan simbol titik dua ( : ).

1. Sebagai contoh silahkan masuk ke folder yang sudah dibuatkan file sebelumnya lalu masukan Command/Perintah : 
> cd namafolder

Untuk "CHOWN" masukkan Command/Perintah : 

> chown -R namauserlain:namauserlain /home/useraslidebian/namafolder

Contoh : 
> chown -R khalid:khalid /home/tegar01/tukang_siomay

Untuk mengecek sudah berubah atau belum masukkan juga Command/Perintah "ls -lah" setelah chown

![](https://1.bp.blogspot.com/-ry3IHn-L9kY/X616G29UykI/AAAAAAAAAio/2Tfx7VyMpV87x-J54UeMOr8A-zRbdnJQwCLcBGAsYHQ/s552/chown1.png)

![](https://1.bp.blogspot.com/-EnZkH39RktY/X616G-WqpaI/AAAAAAAAAik/PiRo62pAcw4UTejyAl5gYd7dmX2YZb2NwCLcBGAsYHQ/s791/chown2.png)

2. Kemudian masukkan Command/Perintah : 
> su namauserlain

Contoh : 
> su riyan 

3. Setelah "su" kita masuk ke GNU nano dengan Command/Perintah : 
> nano namafile.txt 

Contoh : 
> nano laporan_siomay.txt

![](https://1.bp.blogspot.com/-j_wHrPwwGlA/X619Epmb3qI/AAAAAAAAAi4/FOVkldb9VIA-sIwwpTRl899Y5dlfp1LQACLcBGAsYHQ/s456/chown3.png)

4. Saat masuk GNU nano tulislah kata-kata bebas terserah kalian

![](https://1.bp.blogspot.com/-cQPEOpUmy1o/X61-Q9TtpII/AAAAAAAAAjE/JaLyW8KOCnI983uxH5tN23R-uisudIxKgCLcBGAsYHQ/s802/chown4.png)

Setelah dilihat-lihat kok "Error Writing Permission Denied" ya? mengapa bisa terjadi? Hal itu dikarenakan format -rw-r-xr-x (655) yang artinya pemilik bisa membaca dan menulis, tetapi kelompok dan orang lain hanya bisa membaca dan mengeksekusi tapi tidak bisa menulis.

Contoh kedua : 
Untuk langkah-langkahnya sama seperti contoh sebelumnya tetapi kita hanya mengubah user, folder, dan filenya.

1. Sebagai contoh silahkan masuk ke folder yang sudah dibuatkan file sebelumnya lalu masukan Command/Perintah : 
> cd namafolder

Untuk "CHOWN" masukkan Command/Perintah : 

> chown -R namauserlain:namauserlain /home/useraslidebian/namafolder

Contoh : 
> chown -R tegar:tegar /home/tegar01/tukang_pancong

Untuk mengecek sudah berubah atau belum masukkan juga Command/Perintah "ls -lah" setelah chown

![](https://1.bp.blogspot.com/-iHoBZgfFL3Y/X62FSZVuyHI/AAAAAAAAAjQ/JduSmfyMvnsBbqYBUQFihqvYcLhdXNGLACLcBGAsYHQ/s801/chown5.png)

2. Kemudian masukkan Command/Perintah : 
> su namauserlain

Contoh : 
> su khalid

3. Setelah "su" kita masuk ke GNU nano dengan Command/Perintah : 
> nano namafile.txt 

Contoh : 
> nano laporan_pancong.txt

![](https://1.bp.blogspot.com/-A2exa1cNPyI/X62Gl7PL7DI/AAAAAAAAAjc/ed96RoBXVGQ51xe5ddauOXqD-UlLlL5cACLcBGAsYHQ/s474/chown6.png)

4. Saat masuk GNU nano tulislah kata-kata bebas terserah kalian
![](https://1.bp.blogspot.com/-t06Sj5ILbVI/X637kgYHfVI/AAAAAAAAAkA/LH6x_FauV_Inpph-9Yq_ZstP6iMw7cRzgCLcBGAsYHQ/s800/chown8.png)

Setelah dilihat-lihat kok "Error Reading Permission Denied" ya? mengapa bisa terjadi? Hal itu dikarenakan format -rw-r-x--x (651) yang artinya pemilik bisa membaca dan menulis, kelompok bisa membaca dan mengeksekusi, tetapi orang lain hanya bisa mengeksekusi, tentu orang lain tidak bisa membaca dan menulis.

4. Ingat! untuk pengecekkan file yang tadi digunakan saat masuk GNU nano bisa dengan Command/Perintah : 
> cat namafile.txt

Dan ternyata tetap "Permission Denied"

![](https://1.bp.blogspot.com/-mCeetHp1kPc/X62JU6fyLqI/AAAAAAAAAjo/FZflOwIw0iYRrc9iyjeCGhSfz_tQHjM-QCLcBGAsYHQ/s359/chown7.png)
























