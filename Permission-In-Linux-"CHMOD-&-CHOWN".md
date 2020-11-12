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

Ingat! buatlah beberapa file terlebih dahulu di folder yang sudah dibuat.
Contoh saya akan membuat permission untuk beberapa file dengan format -rw-r-xr-x lalu masukkan Command/Perintah : 
> chmod 655 namafile.txt

Untuk mengecek sudah berubah atau belum, gunakan Command/Perintah "ls -lah" setelah chmod


