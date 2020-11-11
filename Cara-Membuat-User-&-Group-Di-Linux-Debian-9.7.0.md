1. Menambahkan User Terlebih Dahulu Dengan Menggunakan Perintah “useradd”.
> Contoh : useradd khalid

![](https://1.bp.blogspot.com/-FD0wUK6zkWI/X6qsMjx0PBI/AAAAAAAAAec/rBU3N1v0L8kOGzV3eipTmMaXJBc6z147gCLcBGAsYHQ/s394/debian%2Buser%2B1.png)

2. Membuat Folder Dengan Menggunakan Perintah “mkdir”.
> Contoh : mkdir tukang_siomay

![](https://1.bp.blogspot.com/-GsDv2-Jn-4U/X6qsM3m5_xI/AAAAAAAAAeg/KTKOqd8xeVsDyer9lAhhOd6rHNxqXuyKACLcBGAsYHQ/s431/debian%2Buser%2B2.png)

   Untuk Mengecek Folder Tersebut Sudah Ada Atau Belum Cek Menggunakan Perintah “ls -l”

![](https://1.bp.blogspot.com/-KviSCpCT8Io/X6qsNCUrW8I/AAAAAAAAAek/ygDfXZDiKHgzGnne5EMGZlDkrHkItAskQCLcBGAsYHQ/s443/debian%2Buser%2B3.png)

3. Membuat Group Dengan Perintah “groupadd”.
> Contoh : groupadd gangsono

![](https://1.bp.blogspot.com/-UNBYVtRFy1E/X6qsNtAH02I/AAAAAAAAAeo/f7TLimJstogXMXbxQC1VdFeX7-Si-6PhgCLcBGAsYHQ/s417/debian%2Buser%2B4.png)

4. Jika Step 1 – 3 Sudah Dilakukan/Dibuat Sekarang Kita Akan Menggabungkannya Dengan Perintah “usermod -a namauser -d namafolder -G namagroup”.
> Contoh : usermod -a khalid -d tukang_siomay -G gangsono

![](https://1.bp.blogspot.com/-2oql_fLX_jE/X6qsNhcevoI/AAAAAAAAAes/C12bRgsg_-oPwkp-yNu0x8YM21l4YUGqQCLcBGAsYHQ/s647/debian%2Buser%2B5.png)

   Jika Sudah Kita Akan Mengeceknya Dengan Perintah “cat /etc/group”.

![](https://1.bp.blogspot.com/-_fdzygLT110/X6qsOOXRDGI/AAAAAAAAAew/s0_VvOUsgU8qvS5A9QId_zQrx67QIksZQCLcBGAsYHQ/s389/debian%2Buser%2B6.png)

   Dan Inilah Hasilnya : 

![](https://1.bp.blogspot.com/-fxQwZqZhUHc/X6qsOYm2IzI/AAAAAAAAAe0/qsvmv6HQ2YoW4_TFzDAFpEhbytUFKk11ACLcBGAsYHQ/s356/debian%2Buser%2B7.png)

