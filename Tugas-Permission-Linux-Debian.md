1. Buatlah user dengan divisi nya masing - masing dan 5 file laporan disetiap folder nya, dengan permission yang tepat, sesuai user dan group nya masing - masing, dengan chmod, chown dan (user, group, other atau UGO).

Divisi 1 Group : Manager Bisnis Development Folder : Produk User : 5

Divisi 2 Group : Pantry Folder : Driver User : 3

Lets Start...

**Divisi 1**
1. Membuat user terlebih dahulu menggunakan Command/Perintah : "useradd".

![](https://1.bp.blogspot.com/-e6V13IY7TTA/X7TRrfCn4rI/AAAAAAAAAkc/YCixTyWDYesGsku4WZcXiM6ODIiFY7KZQCLcBGAsYHQ/s381/permission%2B1.png)

2. Membuat folder/direktory menggunakan Command/Perintah : "mkdir".

3. Lalu membuat group dengan Command/Perintah : "groupadd".

4. Setelah itu, daftarkan folder tersebut sebagai home direktory dari user yang telah dibuat dengan Command/Perintah : "usermod -a nama user -d nama folder -G nama group".

![](https://1.bp.blogspot.com/-CsJLZX9PA_0/X7TRvYFfUOI/AAAAAAAAAlM/-CMB8Y3JB_MoQX--m0avJogPsGS1tzzTQCLcBGAsYHQ/s722/permission%2B2.png)

5. Selanjutnya melihat daftar group dan user menggunakan Command/Perintah : "cat /etc/group".

![](https://1.bp.blogspot.com/-UkV_mX_R51E/X7TRvoBHppI/AAAAAAAAAlQ/AONuOU3PKDwyyAyoKaUSJOWQxJ0M6TuiACLcBGAsYHQ/s392/permission%2B3.png)

![](https://1.bp.blogspot.com/-1F9_iSyncSI/X7TRwetSZhI/AAAAAAAAAlU/BlaJx6mPtIEoOsYFDliMi5W3GyH7nNhfACLcBGAsYHQ/s473/permission%2B4.png)

6. Setelah itu, membuat 5 file dalam folder tersebut dengan menggunakan Command/Perintah : "touch".

7. Lalu lihat hasilnya dengan Command/Perintah : "ls".

![](https://1.bp.blogspot.com/-f-IA1TRCHbo/X7TRwR79vXI/AAAAAAAAAlY/vuu0f2RTR1Quhsq7kPs3x9EjUOidgOTkQCLcBGAsYHQ/s535/permission%2B5.png)

8. Lalu ubah permission file sebelumnya menggunakan Command/Perintah "chmod u+w namafile".

9. Kemudian check dengan menggunakan Command/Perintah : "ls -lah".

![](https://1.bp.blogspot.com/--kMEQPddqW0/X7TRwtm6JYI/AAAAAAAAAlc/Je-Mdql61rcOZpuHXpGgnMpKzANWUyC6QCLcBGAsYHQ/s566/permission%2B6.png)

10. Lalu mengubah kepemilikan file/folder ke user lain dengan Command/Perintah : "chown" dan check dengan Command/Perintah : "ls -lah".

![](https://1.bp.blogspot.com/-TVkuRwQHXXo/X7TRxOvN4gI/AAAAAAAAAlg/1ZqkUNbIhzIe2_cBjXH_wZK_lW6wURaJgCLcBGAsYHQ/s647/permission%2B7.png)

11. Melakukan pengecheckan user

* Masukkan Command/Perintah : su nama user.
* Lalu masukkan nano namafile (nano : command line text editor).

![](https://1.bp.blogspot.com/-48q-8iFISUk/X7TRxTkWuVI/AAAAAAAAAlk/9QhSumfXOT4z9wonfYVNNe7qpqZPwulKQCLcBGAsYHQ/s559/permission%2B8.png)

12. Jika terdapat kata unwritable, berarti user dua tidak memiliki akses untuk menulis, kecuali user root memberi akses kepada user dua untuk menulis.

![](https://1.bp.blogspot.com/-Q5NER1Ca4FI/X7TRxvO6R0I/AAAAAAAAAlo/hG9SDR1efW8ESS3HGQiKPQlunKT1VhexgCLcBGAsYHQ/s801/permission%2B9.png)

-------------------------------------------------------------------------------------------------------------------------------------------------------

**Divisi 2**
1. Membuat user terlebih dahulu menggunakan Command/Perintah : "useradd".

![](https://1.bp.blogspot.com/-f2UX1LIzRDY/X7TRrW5H5qI/AAAAAAAAAkg/uATZd7VXBBotxzas3W7ZFIVKqLwmNHaVwCLcBGAsYHQ/s366/permission%2B10.png)

2. Membuat folder/direktory menggunakan Command/Perintah : "mkdir".

3. Lalu membuat group dengan Command/Perintah : "groupadd".

4. Setelah itu, daftarkan folder tersebut sebagai home direktory dari user yang telah dibuat dengan Command/Perintah : "usermod -a nama user -d nama folder -G nama group".

![](https://1.bp.blogspot.com/-MRa3n1q4Ntg/X7TRsVZzTKI/AAAAAAAAAko/5wKbZK_5h8IX1_bu80YPIEKmHMWM-bocwCLcBGAsYHQ/s551/permission%2B11.png)

5. Selanjutnya melihat daftar group dan user menggunakan Command/Perintah : "cat /etc/group".

![](https://1.bp.blogspot.com/--q96FFU1Rjg/X7TRtJ_RNvI/AAAAAAAAAks/FAiCluXNSSU825Bfcwx83sNPywxa-hTOgCLcBGAsYHQ/s393/permission%2B12.png)

![](https://1.bp.blogspot.com/-WTNIVl99gZY/X7TRtDCP_5I/AAAAAAAAAkw/zbSPnrXI57wSbLAviaP6hyq3mj2Kuse2ACLcBGAsYHQ/s268/permission%2B13.png)

6. Setelah itu, membuat 5 file dalam folder tersebut dengan menggunakan Command/Perintah : "touch".

7. Lalu lihat hasilnya dengan Command/Perintah : "ls".

![](https://1.bp.blogspot.com/-AgmuFsVqzh0/X7TRtYHUC_I/AAAAAAAAAk0/6P8KLwEgL0YfaqXTAxq1jrlUCGtvqtw0QCLcBGAsYHQ/s533/permission%2B14.png)

8. Lalu ubah permission file sebelumnya menggunakan Command/Perintah "chmod ugo+rwx namafile".

9. Kemudian check dengan menggunakan Command/Perintah : "ls -lah".

![](https://1.bp.blogspot.com/-1VWHluKemyk/X7TRuOYgB7I/AAAAAAAAAk4/vafMkGySchg1Wv8z9m6ziMhNPEm7JE_fwCLcBGAsYHQ/s603/permission%2B15.png)

10. Lalu mengubah kepemilikan file/folder ke user lain dengan Command/Perintah : "chown" dan check dengan Command/Perintah : "ls -lah".

![](https://1.bp.blogspot.com/-cb2ofXopuuY/X7TRudKeRfI/AAAAAAAAAlA/fmrgUKFpcy4Ps14Zh_iXgVya-ZB_k2wiQCLcBGAsYHQ/s630/permission%2B16.png)

11. Melakukan pengecheckan user

* Masukkan Command/Perintah : su nama user.
* Lalu masukkan nano namafile (nano : command line text editor).

![](https://1.bp.blogspot.com/-2kaQBJWBRuo/X7TRubyvxEI/AAAAAAAAAk8/GjJxioIIPrwjiGNHaJdUyifL-w-0y3M-QCLcBGAsYHQ/s555/permission%2B17.png)

12. Jika terdapat tulisan "directory is not writable", berarti user eki tidak memiliki akses untuk menulis dan hanya user yang telah terdaftar saja yang bisa menulis.

![](https://1.bp.blogspot.com/-Vt1lxwhsSP8/X7TRu8dDGWI/AAAAAAAAAlE/6RAI6d1TS-40ewo4AvLg69RZm_hBEfgVgCLcBGAsYHQ/s802/permission%2B18.png)

13. Masukkan Command/Perintah : "chgrp" namagroup namafile untuk mengubah kepemilikan group terhadap file atau direktory.

![](https://1.bp.blogspot.com/-Pfn0U1rNGMg/X7TRvBCJqzI/AAAAAAAAAlI/CtxDJW23M1gaR-Vo5U2c2L6l3nFgwNTtgCLcBGAsYHQ/s588/permission%2B19.png)






















