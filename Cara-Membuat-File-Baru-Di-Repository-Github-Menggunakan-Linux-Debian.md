Info Versi Linux : Linux Debian 9.7.0
             
Info Versi GIT : Installation GIT In Linux Debian : 2.11.0



1. Masukkan Command/Perintah "mkdir" untuk membuat folder baru, contoh : 
> mkdir PrakrinTegar

![](https://1.bp.blogspot.com/-kq9IK-M0QHE/X7fmxjOUA6I/AAAAAAAAAmQ/pIP-GWtids8fijRlf89yVJ1tvEdGpWtjQCLcBGAsYHQ/s589/ssan%2B1.png)

2. Selanjutnya masukkan Command/Perintah "cd" untuk masuk kedalam folder yang sudah dibuat tadi, contoh : 
> cd PrakrinTegar

![](https://1.bp.blogspot.com/-LuVqG15gxNQ/X7fmy5XZ2LI/AAAAAAAAAmk/inp9gf6E7hQF7IGC5vGijed9BhGO-0VJwCLcBGAsYHQ/s556/ssan%2B2.png)

3. Selanjutnya membuat file didalam folder tersebut masukkan Command/Perintah "touch", contoh : 
> touch Laporan_Prakrin.txt

![](https://1.bp.blogspot.com/-UUwgue9rcsM/X7fmzI0zdTI/AAAAAAAAAmo/ecQ_TuZcx3oiP4RnHvxuQBvXAawYB1BLACLcBGAsYHQ/s858/ssan%2B3.png)

4. Selanjutnya untuk menampilkan satu atau lebih data string kedalam internet masukkan Command/Perintah "echo", contoh : 
> echo "TestPrakrin" > Laporan_Prakrin.txt

Ingat juga untuk memperhatikan tanda kutip (") 

![](https://1.bp.blogspot.com/-pJ6uuoa4Jx0/X7fmzeqEUEI/AAAAAAAAAms/ADMey3fHNgEjuLs9Fad31QB18BeOO6qVgCLcBGAsYHQ/s1063/ssan%2B4.png)

5. Selanjutnya membuat repository baru dengan Command/Perintah "git init .", contoh : 
> git init .

Ingat juga untuk memperhatikan tanda titik (.)

![](https://1.bp.blogspot.com/-R92GKnbXspw/X7fmzw9h4zI/AAAAAAAAAmw/HEZl-IdTVxoYGSE8YiaW5ENGURQYpRSFQCLcBGAsYHQ/s657/ssan%2B5.png)

6. Selanjutnya menambahkan file kedalam index menggunakan Command/Perintah "git add .", contoh : 
> git add .

Ingat juga untuk memperhatikan tanda titik (.)

![](https://1.bp.blogspot.com/-2KkQlayF07k/X7fmzyMwSmI/AAAAAAAAAm0/PpZBm1i7Q4s4gGz_mRNMyEpV06A5OvL4ACLcBGAsYHQ/s640/ssan%2B6.png)

7. Selanjutnya mengatur konfigurasi sesuai keinginan pengguna, seperti menggunakan email, username, algoritma untuk diff, format file, dll dengan menggunakan Command/Perintah "git config --global user.email/username/format file dll". Contoh : 
> git config --global user.email "tegarputramujian500@gmail.com"

Ingat juga untuk memperhatikan tanda kutip (")

![](https://1.bp.blogspot.com/-D6ZCdoGr4PM/X7fm0h2CY8I/AAAAAAAAAm8/CaZAoA3RCcUJGeUJ1SXd1K3xlBPzSYTqgCLcBGAsYHQ/s1355/ssan%2B8.png)

> git config --global user.name "tegarpm"

Ingat juga untuk memperhatikan tanda kutip (")

![](https://1.bp.blogspot.com/-19gtpNuRbXE/X7fm0tys1CI/AAAAAAAAAnA/GOGE6UocwikZVJZZtPufuIq4u6JwDrQ0ACLcBGAsYHQ/s1053/ssan%2B9.png)

8. Selanjutnya supaya user bisa menghubungkan reposiroty local ke remote server menggunakan Command/Perintah "git remote add origin", contoh : 
> git remote add origin masukkanlinkgithubkaliandaricode

> git remote add origin https://github.com/tegarpm/Prakrin.git

![](https://1.bp.blogspot.com/-ULU5XlZEv1g/X7fmx4IPihI/AAAAAAAAAmY/5DkBp6UNhOoNAeSSfgavH81iP7ekVk_XACLcBGAsYHQ/s1334/ssan%2B10.png)

9. Selanjutnya menampilkan repository yang sedang di konfigurasi dengan Command/Perintah "git remote -v", contoh : 
> git remote -v

![](https://1.bp.blogspot.com/-rbOoyUday18/X7fmxu1f0lI/AAAAAAAAAmU/Hm3ISiS9uDwtQgElbmMgu1KCs3_4baSUQCLcBGAsYHQ/s732/ssan%2B11.png)

10. Selanjutnya menggunakan Command/Perintah "git commit -m "tambahkanketerangannya" ", untuk melakukan commit perubahan ke head. Ingat, bahwa perubahan apapun yang di commit tidak akan langsung ke remote repository. Contoh : 
> git commit -m "testing prakrin"

Ingat juga untuk memperhatikan tanda kutip (")

![](https://1.bp.blogspot.com/-t2fv947nZMU/X7fmyc1DBtI/AAAAAAAAAmc/AMdyQ4na5akWuXqGZEx2vutFHxNrLwObACLcBGAsYHQ/s941/ssan%2B12.png)

11. Selanjutnya supaya push mengirimkan perubahan ke master branch dari remote repository yang berhubungan dengan direktori kerja kalian, gunakan Command/Perintah "git push'. Contoh : 
> git push origin master 

* Masukkan username github
* Masukkan password akun github

![](https://1.bp.blogspot.com/-6pFqTlv4Pgo/X7fmy7sr4sI/AAAAAAAAAmg/n5VRIOCYZA00g-corDOXWtv-pQ3MKKNyACLcBGAsYHQ/s887/ssan%2B13.png)

12. Yap membuat file baru di repository github sudah selesai, selanjutnya bukalah github pada desktop kalian jika pada "Branch" telah terdapat file yang dibuat tadi maka membuat file baru di repository github telah berhasil.

![](https://1.bp.blogspot.com/-gp4z9a4VL7E/X7f1sn8S_RI/AAAAAAAAAnk/oWcHnNi3ZdoJjFUgQLWIPnRBF6MB-U_GQCLcBGAsYHQ/s1896/ssan%2Bgit%2Btegar%2B2.png)

13. Saat pengecekan.

![](https://1.bp.blogspot.com/-qkzxCp47ulA/X7f2jqloTvI/AAAAAAAAAnw/xGTqEb7DlCwrstFEH231_iyvVvUsna72gCLcBGAsYHQ/s1897/ssan%2Bgit%2Btegar%2B3.png)
