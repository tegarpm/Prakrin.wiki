**Lets Start!**

1. Untuk pilihan adapter 1 dan 2 saya menggunakan "Bridge Adapter"

![](https://1.bp.blogspot.com/--c3Tn_pAcqg/X8CRHaqCbaI/AAAAAAAAApg/csvL4hBdFiga2jk-_j7NvmwS5KTT3ZQCwCLcBGAsYHQ/s1358/1.png) 

2. Login dan melakukan install lynx dengan Command/Perintah : 
> apt install lynx

![](https://1.bp.blogspot.com/-ZeXGU5dABvY/X8CSaDv1m2I/AAAAAAAAArc/dEgu1_VsFyQL8zmgFYlB8WN61M5TDlwBgCLcBGAsYHQ/s647/Screenshot_1.png)

3. Selanjutnya membuat folder dengan Command/Perintah "mkdir -p /var/www/namafolder/public_html", contoh : 
> mkdir -p /var/www/tpm.com/public_html <-- * Ini folder baru

> mkdir -p /var/www/tgrpm.com/public_html

Maaf nama folder salah screenshot

![](https://1.bp.blogspot.com/-BD1EI1Qi9Vs/X8CRKcxIzII/AAAAAAAAAqA/OuIkaQN-avEuWEkSQrVp05jqtgtY6C7pgCLcBGAsYHQ/s605/3.png)

4. Lalu ubah hak akses /var/www/ menjadi "chmod -R 755" : 
> chmod -R 755 /var/www

![](https://1.bp.blogspot.com/-kaRdrwDxN9Y/X8CRK6hTAlI/AAAAAAAAAqE/8vtytcCGqGkqUhNUDtDREc4nFyjuMwmbgCLcBGAsYHQ/s452/4.png)

5. Selanjutnya masuk ke folder yang sudah kita buat tadi dengan Command/Perintah "cd /var/www/namafolder/html_public", contoh : 
> cd var/www/tpm.com/public_html

![](https://1.bp.blogspot.com/-smlK9F4AtRs/X8CRK0XX4WI/AAAAAAAAAqI/dNek2XHW4WAy_y1EwMEfZ8nX3QCwVUCrACLcBGAsYHQ/s530/5.png)

6. Selanjutnya membuat file di folder tersebut dengan Command/Perintah : 
> touch index.html

![](https://1.bp.blogspot.com/-b7nHFG2wgOM/X8CRLP0dUBI/AAAAAAAAAqM/IwQmKrE67dsBerfXVlY-kWjUiYFlciBlACLcBGAsYHQ/s530/6.png)

7. Setelah membuat filenya masuklah kedalam file tersebut dengan Command/Perintah "nano" : 
> nano index.html

![](https://1.bp.blogspot.com/-Q3HvB1Uvr6s/X8CRLqXAXcI/AAAAAAAAAqQ/ZAhMtKqIDmIVr4xPfJUhYIQKGuO4s4dHwCLcBGAsYHQ/s521/7.png)

8. Setelah masuk, gunakan tag html untuk membuat teks dengan "(<)h1(>) teks (<)/h1(>)" dan meng-savenya, contoh : 
> (<)h1(>) Yahawin (<)/h1(>)

![](https://1.bp.blogspot.com/-eaz3jr60FgI/X8CRNmI1oDI/AAAAAAAAAq0/O8Nlj14C1rMsVzh4HIfqsCejBmIJ4anWACLcBGAsYHQ/s796/yahawin%2Bindex.png)

9. Selanjutnya berganti folder, pertama tama kita keluar dengan Command/Perintah "cd .." : 
> cd ..

![](https://1.bp.blogspot.com/-OgtjoXKxAuA/X8CRL7DZ4dI/AAAAAAAAAqU/wkU5YJlOPCYDmQWxnTUoxUxPLdZpDUl0gCLcBGAsYHQ/s436/8.png)

10. Setelah keluar kita masuk ke folder lain yang sudah dibuat tadi dengan "cd", contoh : 
> cd tgrpm.com

![](https://1.bp.blogspot.com/-R92Jo-xyD1g/X8CRMJTDfGI/AAAAAAAAAqY/gwowjIvcD2M5zmefwNQ7RQwGOIF9GaSywCLcBGAsYHQ/s429/9.png)

11. Lalu masuk kedalam file yang sudah dibuat sebelumnya dengan Command/Perintah : 
> nano index.html

![](https://1.bp.blogspot.com/-b_-pJBxwEa8/X8Cchp5bRoI/AAAAAAAAAro/E7i0BlNuq2kd1g8bvgThClk0zt3HIkFIgCLcBGAsYHQ/s539/new.png)

12. Setelah masuk, gunakan tag html untuk membuat teks dengan "(<)h1(>) teks (<)/h1(>)" dan meng-savenya, contoh : 
> (<)h1(>) Yahalose (<)/h1(>)

![](https://1.bp.blogspot.com/-4n8Dwf7Xa6Y/X8CRHXnVrKI/AAAAAAAAApc/h_pTFmeEAD8c7Ogggezfa5X9bZay_7MhwCLcBGAsYHQ/s801/10.png)

13. Selanjutnya masuk kedalam folder dengan Command/Perintah "cd" : 
> cd /etc/apache2

> cd sites-available

Untuk index.html itu salah penempatan ya! 

![](https://1.bp.blogspot.com/-9vEsgxuwiG8/X8Cm3K4pzCI/AAAAAAAAAr0/cxvuGvGy-4MWKJqP1Ua2mRjkzsqsIONewCLcBGAsYHQ/s612/11.png)

14. Setelah itu menyalin file 000-default.conf ke file kita dengan Command/Perintah "cp 000-default.conf namafile", contoh : 
> cp 000-default.conf tpm.com.conf

> cp 000-default.conf tgrpm.com.conf

![](https://1.bp.blogspot.com/-lMHnWrdWmKA/X8CoD5sfqJI/AAAAAAAAAsM/0ZzhxUHJGKoKQIUmIKYHAz2n8F3brg-QwCLcBGAsYHQ/s672/12.png)

15. Sebelum masuk ke "nano namafile" saya melakukan "ifconfig" terlebih dahulu untuk mengecek ip addressnya.
> ifconfig

![](https://1.bp.blogspot.com/-tAmK8-Amtig/X8CoJBeDiBI/AAAAAAAAAtE/PeLY0g8X_Kkr8Cn5gPYy6pAWwQJmVlpzwCLcBGAsYHQ/s976/ifconfig.png)

16. Setelah mengecek ip address barulah kita masuk ke file yang di copy tadi dengan Command/Perintah "nano namafile".
> nano tpm.com.conf

![](https://1.bp.blogspot.com/-EZzAxeQBHx4/X8CoE4SzOuI/AAAAAAAAAsQ/yuzSOkmRiTIg069xq81LU7WdaI5Dgc6_gCLcBGAsYHQ/s542/13.png)

17. Ok kita sudah masuk dan melakukan apa yang seperti saya buat dan meng-savenya, untuk sebelah kiri port 80 masukkan yang didapat dari "ifconfig" tadi enp0s3.
![](https://1.bp.blogspot.com/-eFa4gpqLPeY/X8CrcJLLnhI/AAAAAAAAAuM/zaUQcabP0wYWtSpDFi9VETZ5Tm_LLb7-ACLcBGAsYHQ/s802/tpm%2Bnano.png)

18. Selanjutnya mengcopy file tadi ke file yang berbeda dengan "cp", contoh 
> cp tpm.com.conf tgrpm.com.conf 

![](https://1.bp.blogspot.com/-f6cLf0IjPp0/X8CoEzufcjI/AAAAAAAAAsY/rBTfN7K2eNEmTqk_c7Pmps24-BSNysxAACLcBGAsYHQ/s643/15.png)

19. Setelah mengcopy kita masuk ke file yang kita copy tadi dengan Command/Perintah "nano" : 
> nano tgrpm.com.conf 

Saat masuk ubah seperti apa yang saya buat dan meng-savenya, untuk sebelah kiri port 80 masukkan yang didapat dari "ifconfig" tadi enp0s8.

![](https://1.bp.blogspot.com/-sDenkU3UoR0/X8CrVZzBZfI/AAAAAAAAAuI/mj0xEUISkVgGwL1lTQhWTKHfsEuAn2JyQCLcBGAsYHQ/s802/tgrpm%2Bnano.png)

20. Sebelum "a2ensite" saya ingin melihat terlebih dahulu apakah port 80 sudah berjalan atau belum dengan Command/Perintah : 
> netstat -tlpn

![](https://1.bp.blogspot.com/-KTd_WZnVyjI/X8CoJpEgRHI/AAAAAAAAAtM/QRb8-Pd_j40Vb1Y1wKwcTeXELzDZmk5agCLcBGAsYHQ/s1242/netstat%2B-tlpn.png)

21. Ok, selanjutnya masukkan Command/Perintah "a2ensite namafile.conf", contoh : 
> a2ensite tpm.com.conf

> a2ensite tgrpm.com.conf 

![](https://1.bp.blogspot.com/-9oj1dP9lmNc/X8CoE2cemqI/AAAAAAAAAsU/P9w7Nm6qk_Q07rbCshepGDFx3cJhEh33wCLcBGAsYHQ/s585/17.png)

22. Selanjutnya memasukkan ip address dan nama domainnya seperti yang saya buat dengan Command/Perintah : 
> nano /etc/hosts

![](https://1.bp.blogspot.com/-nluvnfFiqZI/X8CoJdzguyI/AAAAAAAAAtI/-_WE_685D50K5u82g5T1gVnsEtf1vI5sQCLcBGAsYHQ/s1280/nano%2Betc%2Bhosts.png)

23. Lalu muat ulang apache2 dengan Command/Perintah : 
> systemctl reload apache2

![](https://1.bp.blogspot.com/-SalRKdWJtRI/X8CoGDHk_nI/AAAAAAAAAsg/mwYrJf89TjEGA9uubSomwoLmasDfeCqaQCLcBGAsYHQ/s598/19.png)

### Pengetesan dengan Lynx

1. Masuklah kedalam lynx kalian dengan Command/Perintah "lynx namadomain", contoh : 
> lynx tpm.com 

Untuk keluar tekan "q" lalu "y"

![](https://1.bp.blogspot.com/-m0Dx2RA-iHQ/X8C0NOgWLCI/AAAAAAAAAuc/dbrJOTOh0Z865UeJ7GMdpn5FmHDZqyakgCLcBGAsYHQ/s505/lynx%2Btpm.png)

![](https://1.bp.blogspot.com/-CRiAO2puSZ0/X8CoLFGfIQI/AAAAAAAAAtk/wQNrqK_DrKcH0eqsz-Hts0LfhC76XtYmgCLcBGAsYHQ/s1281/yahawin.png)

2. Masuk kedalam lynx lain Command/Perintah "lynx namadomain", contoh : 
> lynx tgrpm.com

Untuk keluar tekan "q" lalu "y"

![](https://1.bp.blogspot.com/-Uf3XnthiEqc/X8C0NCeEleI/AAAAAAAAAug/1FqyUToKTTkeH98REKPxKWDxD5ltw0iZgCLcBGAsYHQ/s517/lynx%2Btgrpm.png)

![](https://1.bp.blogspot.com/--iZ1YMTz_A8/X8CoKxWLAgI/AAAAAAAAAtc/_iflEhDGRHgoXAZLkZhrH1kLgdETGwViQCLcBGAsYHQ/s1280/yahalose.png)

### Pengetesan Dengan Ip Address 
1. Ke Browser dan masukkan ip address yang digunakan untuk domain name tadi : 
> 192.168.43.15

![](https://1.bp.blogspot.com/-NIj1wT7Wg9E/X8CoKdczXVI/AAAAAAAAAtY/If2vs4YnLdsSFiGWAYEGg1iO9BIUe4eUwCLcBGAsYHQ/s1919/tes%2Bip.png)

2. Ke Browser dan masukkan ip address lain yang digunakan untuk domain name tadi : 
> 192.168.43.39 

![](https://1.bp.blogspot.com/-4jaJ2eZ07wA/X8CoKANEcyI/AAAAAAAAAtU/7lwz5tWqazEKuRo0R7EHK3AbIa_ApYIeACLcBGAsYHQ/s1919/tes%2Bip%2B2.png)











