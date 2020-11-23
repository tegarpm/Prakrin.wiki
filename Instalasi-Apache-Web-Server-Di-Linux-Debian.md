### Apache
![](https://www.nesabamedia.com/wp-content/uploads/2018/05/kelebihan-dan-kekurangan-apache.png)

Apa itu "Apache"?

Apache adalah salah satu jenis web server yang dapat dijalankan di berbagai sistem operasi, seperti Microsoft Windows, Linux, Unix, Novell Netware serta platform lainnya yang digunakan untuk melayani dan melakukan pengaturan fasilitas web menggunakan sebuah protokol yang dikenal dengan HTTP (Hypertext Transfer Protocol). Nama Apache sendiri dipilih sebagai penghormatan terhadap suku Indian Apache yang menggunakan keterampilan dan strategis yang luar biasa dalam peperangan.

### Kelebihan Apache
1. Apache merupakan jenis web server yang bersifat open source. Maksudnya adalah kode program yang tersedia dalam server tersebut dapat dimodifikasi dan diperbarui sesuai dengan kebutuhan anda. Dengan begitu, para pengembang dari seluruh penjuru dunia dapat memberikan kontribusi terhadap perkembangan dari server Apache.
2. Pada umumnya, setiap software yang bersifat open source, maka kode program dapat diperoleh dengan mudah dan bebas. Dengan begitu, anda dapat mengunduh modul Apache di perangkat Anda tanpa harus memikirkan biaya lisensi.
3. Walaupun menggunakan Apache tidak mengeluarkan biaya apapun bukan berarti Apache tidak dapat bersaing dengan jenis web server lainnya. Justru Apache menjadi web server yang dilengkapi dengan berbagai fitur yang lebih handal dibanding dengan jenis lainnya.
4. Apache menjadi salah satu web server yang dapat digunakan di berbagai sistem operasi, seperti Linux, Unix, Windows NT, MacOS, Microsoft Windows, Unix dan sistem lainnya. Dengan begitu, Anda dapat memodifikasi atau menambah server Apache sesuai dengan kemampuan yang dimiliki sistem operasi anda. Apache juga didukung oleh beberapa bahasa pemrograman, seperti PHP, Perl, Python dan lainnya. Selain itu, Apache dilengkapi dengan SSL (Secure Socket Layer) dan TLS (Transport Layer Security) untuk meningkatkan keamanan situs web.
5. Ketika sebuah bug baru ditemukan, maka para pengembang yang tergabung dalam komunitas pengguna dapat memperbaiki dan membagi solusi tersebut secara gratis di forum atau situs web sosial media.
6. Dengan menggunakan Apache web server ini, anda dapat menjadikan Apache sebagai virtual host di server. Maksudnya, Apache dapat menggunakan alamat IP yang sama untuk menghasilkan host yang berbeda. Lebih singkatnya, Anda dapat menjalankan beberapa situs web menggunakan sebuah server.

### Kekurangan Apache
1. Dengan kemampuan Apache yang membiarkan anda memilih dan menonaktifkan layanan yang anda butuhkan, itu dapat menyebabkan ancaman yang serius jika tidak ditangani.
2. Jika terjadi proses bug, tidak ada kebijakan khusus untuk mengatasinya. Anda hanya dapat menanyakan solusi di forum komunitas pengguna. Jika masalah yang anda hadapi sama dengan masalah yang dihadapi pengguna lain, kemungkinan anda dapat menemukan solusi dari masalah tersebut.

**Lets Start !**

1. Melakukan pengecekan jaringan terlebih dahulu dengan Command/Perintah : 
> ping google.com

![](https://1.bp.blogspot.com/-4n1LhxbAwiI/X7uoXEc9zTI/AAAAAAAAAoI/t6rdT1puVGALzqvOU-zg_Y3FO7TwYh01wCLcBGAsYHQ/s677/ssan%2Binstal%2B1.png)

2. Selanjutnya install packet Apache dengan Command/Perintah : 
> apt install apache2 -y

![](https://1.bp.blogspot.com/-vrCCPzWGTx0/X7uoZI5DRjI/AAAAAAAAAoY/9TiJk1tVuOwz-VMFnurdXZqhglSWBcGyQCLcBGAsYHQ/s756/ssan%2Binstal%2B2.png)

Menunggu proses penginstalan sampai selesai.

![](https://1.bp.blogspot.com/-8yE5ksa7W6U/X7uoZdf7GTI/AAAAAAAAAog/-CrMcXrpU3UaRaZFvMrBKFXdxmoTX7kTQCLcBGAsYHQ/s754/ssan%2Binstal%2B3.png)

3. Setelah proses penginstalan selesai, selanjutnya kita mengecek statusnya sudah berjalan atau belum dengan Command/Perintah : 
> systemctl status apache2

![](https://1.bp.blogspot.com/-hG2WKUEoYhc/X7uoZTZXTJI/AAAAAAAAAoc/OvHARMmHKMEUluCfL5Z9xeUL8FjMfvRzACLcBGAsYHQ/s755/ssan%2Binstal%2B4.png)

4. Selanjutnya untuk memverifikasi apakah semuanya berfungsi dengan benar, buka browser lalu masukkan IP Server kalian dan jika benar akan ada tampilan "Apache2 Debian Default Page".

![](https://1.bp.blogspot.com/-Cdev226Lqb8/X7uoa0XgkyI/AAAAAAAAAos/mLqE1hkpzJIbiy-RocpJm9EYdWhdL7MqQCLcBGAsYHQ/s1613/ssan%2Binstal%2B5.png)

5. Selanjutnya masuk kedalam folder Apache dengan Command/Perintah : 
> cd /etc/apache2

Lalu masukkan Command/Perintah "ls -lah" untuk mengecek isi keseluruhan.

![](https://1.bp.blogspot.com/-u9_KQHKFQLo/X7uoa4NY0SI/AAAAAAAAAoo/PD3tGzsLF8IXaSTM5EVSFFb4rUbeXzciACLcBGAsYHQ/s468/ssan%2Binstal%2B6.png)

6. Masuk kedalam salah satu folder Apache dengan Command/Perintah "cd namafolder", contoh : 
> cd sites-available

Lalu masukkan Command/Perintah "ls -lah" untuk mengecek.

![](https://1.bp.blogspot.com/-B-dl3oRC7xQ/X7uoa3ABwZI/AAAAAAAAAok/lq5cXByNLUI8HH2kk-47e6GuqTopnmQHQCLcBGAsYHQ/s463/ssan%2Binstal%2B7.png)

7. Masukkan Command/Perintah "less 000-default.conf" untuk menampilkan konten file atau output dari sebuah perintah ke halaman.
> less 000-default.conf

![](https://1.bp.blogspot.com/-wHjLFL09Npc/X7uobg3oglI/AAAAAAAAAow/OObU6IxX2mYzvh2eqWP2xv3sLAacDdtCQCLcBGAsYHQ/s659/ssan%2Binstal%2B8.png)

8. Masukkan Command/Perintah "less default-ssl.conf" untuk menampilkan konten file atau output dari sebuah perintah ke halaman.
> less default-ssl.conf

![](https://1.bp.blogspot.com/-rQlveB0vjB8/X7uocAuXyYI/AAAAAAAAAo0/daRQ_w8DxDsPIp6uXu31cJkQglzcXuazgCLcBGAsYHQ/s569/ssan%2Binstal%2B9.png)
![](https://1.bp.blogspot.com/-S1oJBFPlhTw/X7uoXAi5-eI/AAAAAAAAAoM/WSOgao11qBkz2FzA5wL0COCOlXbFFS48wCLcBGAsYHQ/s695/ssan%2Binstal%2B10.png)

9. Kemudian keluar dari folder sites-available dengan Command/Perintah "cd ..", lalu masuk kedalam folder sites-enabled.
> cd ..
> cd sites-enabled

![](https://1.bp.blogspot.com/-yI-c26tBtEs/X7uoXMLBg2I/AAAAAAAAAoE/PhMTmE3DWbEdHTE-Q0XjwQbQ6h3lvTPYwCLcBGAsYHQ/s465/ssan%2Binstal%2B11.png)
![](https://1.bp.blogspot.com/-89JafumrWWo/X7uoYdVV8yI/AAAAAAAAAoQ/xBIrDEgq5us7wxoGHKBqIZLnNesNFEaqgCLcBGAsYHQ/s756/ssan%2Binstal%2B12.png)

10. Masukkan Command/Perintah "cat 000-default.conf" untuk melihat isi file.
> cat 000-default.conf 

![](https://1.bp.blogspot.com/-bZRlyrUnePY/X7uoYkaTmoI/AAAAAAAAAoU/c-reGPQNI6w7ZECK_lijvjFcj-QjcNGNACLcBGAsYHQ/s663/ssan%2Binstal%2B13.png)







