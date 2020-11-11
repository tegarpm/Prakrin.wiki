1. Buka PuTTY Terlebih Dahulu Lalu Hubungkan Dengan IP Yang Sudah Terdaftar Saat Menginstall Linux Debiannya, Lalu Login Dan Masukan Command/Perintah :
> nano /etc/apt/sources.list
     
   Dan Hasilnya Akan Seperti Ini.

![](https://1.bp.blogspot.com/-cageh9ihoRI/X6utaUomVEI/AAAAAAAAAfo/rIgNvnqXAm415Ssq0SvHrryRQG7xLs8RgCLcBGAsYHQ/s963/git%2Blinux1.png)

2. Terlihat Di Gambar Atas Karena PuTTY Configuration Saya Masih Kosong (Tanpa Repository), Jadi Kita Harus Mencari Repository Lokal Dari Web Terlebih Dahulu, Disini Saya Menggunakan Repository kebo.vlsm, Karena Yang kambing.ui Sudah Expired, Ok Jangan Lupa Juga Untuk Menambahkan Tanda Pagar Yang Sudah Saya Tandai.

![](https://1.bp.blogspot.com/-hmQz0t0uzeA/X6utapZO8dI/AAAAAAAAAfs/crMigDMXaLoiCvWPEmJsshAYk4A-mfHQACLcBGAsYHQ/s964/git%2Blinux2.png)

3. Setelah Memasukkan Repository Lokal, Masukkan Perintah > apt-get update <
Untuk Paket Update.

![](https://1.bp.blogspot.com/-SVMnAJkw_WA/X6utagwjxsI/AAAAAAAAAfw/guvD8E2bJ2oS2Nm0IBh4d1A9gGta1hb7gCLcBGAsYHQ/s964/git%2Blinux3.png)

4. Selesai MengUpdate Paket Selanjutnya Install GIT Pada Linux Debiannya Dengan Command/Perintah > apt-get install git < Lalu Ketik Y Untuk "Yes"

![](https://1.bp.blogspot.com/-GwQR7OBPgQk/X6uta8CiX3I/AAAAAAAAAf0/EYZtgG1Rk9gAw04WAqTmar7lzqq4jErlgCLcBGAsYHQ/s743/git%2Blinux4.png)

5. Yap Penginstallan GIT Selesai, Untuk Mengecek Versi GIT Kita Harus Memasukkan Command/Perintah : 
> git --version

![](https://1.bp.blogspot.com/-ylxxATYE3As/X6utbD1-1NI/AAAAAAAAAf4/VZFlksSHSi8MP1YY8nhOJHwhF6W1DlR8gCLcBGAsYHQ/s385/git%2Blinux5.png)
 
Yap Ternyata Versi GIT Kita Adalah (2.11.0)