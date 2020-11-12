1. CHMOD adalah perintah yang digunakan untuk merubah hak akses atau permission dari suatu file atau folder.

Permission dalam linux bisa digambarkan notasi abjad R, W, X dan bisa digambarkan juga dengan angka:
- 0 = no permission

- 1 = --x = execute

- 2 = -w- = write

- 3 = -wx = write & execute

- 4 = r-- = read

- 5 = r-x = read & execute

- 6 = rw- = read & write

- 7 = rwx = read, write, & execute

Dasar notasi angka diatas adalah:

- r (read) : 4

- w (write): 2

- x (execute): 1

artinya semisal kalian ingin menggunakan hak akses r,w,x maka tinggal tambahkan aja 4+2+1 = 7

sedangkan misalnya kalian ingin akses r,w maka tinggal tambahkan 4+2 = 6



1. mengatur permission laporan_adm1.txt, laporan_adm2.txt, laporan_adm3.txt menjadi -rw-r-xr-x

dengan cara yaitu:

- masuk kedalam folder yang yang terdapat file yang telah dibuat dengan perintah : cd namafolder/

- lalu masukkan perintah chmod 655 laporan_adm1.txt, chmod 655 laporan_adm2.txt, chmod 655 laporan_adm3.txt

- setelah itu masukkan perintah ls -lah untuk mengecek nya.

![](https://1.bp.blogspot.com/-gWAPIn0CSMc/X6zjvIKQ43I/AAAAAAAABJg/XQe7UnjPGywHLRXhor7nX3aesgUaSRT1ACLcBGAsYHQ/s16000/Screenshot_2.png)



2. mengatur permission laporan_ET1.txt, laporan_ET2.txt, laporan_ET3.txt menjadi -r-xr---wx

dengan cara yaitu:

- masuk kedalam folder yang yang terdapat file yang telah dibuat dengan perintah : cd namafolder/

- lalu masukkan perintah chmod 543 laporan_ET1.txt, chmod 543 laporan_ET2.txt, chmod 543 laporan_ET3.txt 

- setelah itu masukkan perintah ls -lah untuk mengecek nya.

![](https://1.bp.blogspot.com/-KvfElb8tjhk/X6zjvCk_6rI/AAAAAAAABJc/SmeSXStxhvwTvgy8zwLKeTUCfSxp6x_TACLcBGAsYHQ/s16000/Screenshot_4.png)



3. mengatur permission laporan_FI1.txt, laporan_FI2.txt, laporan_FI3.txt menjadi -rw-r-xr--

dengan cara yaitu:

- masuk kedalam folder yang yang terdapat file yang telah dibuat dengan perintah : cd namafolder/

- lalu masukkan perintah chmod 654 laporan_FI1.txt, chmod 654 laporan_FI2.txt, chmod 654 laporan_FI3.txt 

- setelah itu masukkan perintah ls -lah untuk mengecek nya.

![](https://1.bp.blogspot.com/-KbG2tmFw4LA/X6zj3LLllrI/AAAAAAAABJk/harB7AzBaRoep6vRJyikxq4ICTQ6WfeAACLcBGAsYHQ/s16000/Screenshot_6.png)


4. mengatur permission laporan_hrd1.txt, laporan_hrd2.txt, laporan_hrd3.txt menjadi -rw-------

dengan cara yaitu:

- masuk kedalam folder yang yang terdapat file yang telah dibuat dengan perintah : cd namafolder/

- lalu masukkan perintah chmod 600 laporan_hrd1.txt, chmod 600 laporan_hrd2.txt, chmod 600 laporan_hrd3.txt 

- setelah itu masukkan perintah ls -lah untuk mengecek nya.

![](https://1.bp.blogspot.com/-3d-Nvidp7Kc/X6zj3IA9imI/AAAAAAAABJo/akd1gqUpjN80dj1W9KYEQu7ElNUd0BE-ACLcBGAsYHQ/s16000/Screenshot_8.png)



5. mengatur permission laporan_KU1.txt, laporan_KU2.txt, laporan_KU3.txt menjadi -r-x------

dengan cara yaitu:

- masuk kedalam folder yang yang terdapat file yang telah dibuat dengan perintah : cd namafolder/

- lalu masukkan perintah chmod 500 laporan_KU1.txt, chmod 500 laporan_KU2.txt, chmod 500 laporan_KU3.txt 

- setelah itu masukkan perintah ls -lah untuk mengecek nya.

![](https://1.bp.blogspot.com/-BLEFhLt01Uo/X6zj_nYS34I/AAAAAAAABJ0/9M_BwGnOSbIRL63LFQTXxTJvbwqwYKDfACLcBGAsYHQ/s16000/Screenshot_10.png)



6. mengatur permission laporan_P1.txt, laporan_P2.txt, laporan_P3.txt menjadi -r-xr-xr--

dengan cara yaitu:

- masuk kedalam folder yang yang terdapat file yang telah dibuat dengan perintah : cd namafolder/

- lalu masukkan perintah chmod 554 laporan_P1.txt, chmod 554 laporan_P2.txt, chmod 554 laporan_P3.txt 

- setelah itu masukkan perintah ls -lah untuk mengecek nya.

![](https://1.bp.blogspot.com/-Hv_SHBtpd0M/X6zj_onsqCI/AAAAAAAABJw/T-SJ_-MkcAMo0eBsDQ5gwEU0WDJ_i-ljwCLcBGAsYHQ/s16000/Screenshot_12.png)



7. mengatur permission laporan_PZ1.txt, laporan_PZ2.txt, laporan_PZ3.txt menjadi -rwxrwxrwx

dengan cara yaitu:

- masuk kedalam folder yang yang terdapat file yang telah dibuat dengan perintah : cd namafolder/

- lalu masukkan perintah chmod 777 laporan_PZ1.txt, chmod 777 laporan_PZ2.txt, chmod 777 laporan_PZ3.txt 

- setelah itu masukkan perintah ls -lah untuk mengecek nya.

![](https://1.bp.blogspot.com/-vuDBilnvgB8/X6zkGVZnWiI/AAAAAAAABJ4/muc-Xh4-LsoRglsMyNcpyA6wGZ1KWFyygCLcBGAsYHQ/s16000/Screenshot_14.png)



8. mengatur permission laporan_PU1.txt, laporan_PU2.txt, laporan_PU3.txt menjadi -r-xr-xr-x

dengan cara yaitu:

- masuk kedalam folder yang yang terdapat file yang telah dibuat dengan perintah : cd namafolder/

- lalu masukkan perintah chmod 555 laporan_PU1.txt, chmod 555 laporan_PU2.txt, chmod 555 laporan_PU3.txt 

- setelah itu masukkan perintah ls -lah untuk mengecek nya.

![](https://1.bp.blogspot.com/-rXlnE5y2ni0/X6zkGsExiCI/AAAAAAAABJ8/hxsrZeJD2a40Zlei0A4AvI-fZUV2-TdhwCLcBGAsYHQ/s16000/Screenshot_16.png)



9. mengatur permission laporan_R1.txt, laporan_R2.txt, laporan_R3.txt menjadi -r-x---r--

dengan cara yaitu:

- masuk kedalam folder yang yang terdapat file yang telah dibuat dengan perintah : cd namafolder/

- lalu masukkan perintah chmod 504 laporan_R1.txt, chmod 504 laporan_R2.txt, chmod 504 laporan_R3.txt 

- setelah itu masukkan perintah ls -lah untuk mengecek nya.

![](https://1.bp.blogspot.com/-uTgmKWdeJq4/X6zkObkDaUI/AAAAAAAABKI/LJGeyj_glYsShysQIj0qzoLfNvhV6yh7gCLcBGAsYHQ/s16000/Screenshot_18.png)



10. mengatur permission laporan_S1.txt, laporan_S2.txt, laporan_R3.txt menjadi -rw-r-x--x

dengan cara yaitu:

- masuk kedalam folder yang yang terdapat file yang telah dibuat dengan perintah : cd namafolder/

- lalu masukkan perintah chmod 651 laporan_S1.txt, chmod 651 laporan_S2.txt, chmod 651 laporan_S3.txt 

- setelah itu masukkan perintah ls -lah untuk mengecek nya.

![](https://1.bp.blogspot.com/-d9_FiYo3aPk/X6zkOef7tCI/AAAAAAAABKE/7IWeFz2Oo2sh4A7r0FsejpNSQ1GAe3-fgCLcBGAsYHQ/s16000/Screenshot_20.png)




2. CHOWN ialah perintah di linux yang bisa mengubah kepemilikan suatu file atau folder ke user lain. Saat kita memiliki file dan kita ingin membuat owner dan grup file ini menjadi sesuai yang kalian inginkan, lalu untuk memisahkan nya dengan menggunakan simbol titik dua :


Contoh 1:

disini saya mempunyai folder manajer_research yang di dalam nya terdapat file laporan_R1.txt, file laporan_R2.txt, dan file laporan_R3.txt.

caranya yaitu :
- Masuk kedalam folder yang terdapat file yang telah kita buat sebelum nya dengan perintah cd namafolder/
-  Lalu masukkan perintah chown -R piul:piul /home/dhafiyah/manajer_research
- Setelah itu masukkan perintah ls -lah untuk mengecek nya.

![](https://1.bp.blogspot.com/-MQ2s7W-lUhk/X6z3ziHjF_I/AAAAAAAABKk/cu9JPxhdQDwf-WQ0HKeESHBTnWnX55WuACLcBGAsYHQ/s16000/Screenshot_49.png)


![](https://1.bp.blogspot.com/-UBBQpWndYuc/X6z3zpSh5CI/AAAAAAAABKo/gogPfVhKCt0Eu-Pc-74ufyXRGKt0S5DMQCLcBGAsYHQ/s16000/Screenshot_50.png)



kita lakukan pengecekan hak akses tersebut, dengan cara:
- Masukkan perintah su nameuser (user yang dimaksud ialah nama user kalian yang lain)
- Masukkan perintah: nano laporan_R1.txt (salah satu file yang terdapat pada folder manajer_research)
- Lalu klik enter

![](https://1.bp.blogspot.com/-maIn8rxOLeI/X6z3zoIAfxI/AAAAAAAABKg/25q9082Mwho7EEnkKzvHVNqZ_oKaUqXHACLcBGAsYHQ/s16000/Screenshot_51.png)


- Tulislah kalimat apa saja yang ingin kalian tulis pada file tersebut
- jika sudah, untuk menyimpan nya klik Ctrl+O > enter > Ctrl+X > Yes.

![](https://1.bp.blogspot.com/-SD0TMC7YHBw/X6z3-i59QoI/AAAAAAAABKs/t-2xYEQSivAhWGE2tWg3TWDE1S7ED-I-gCLcBGAsYHQ/s16000/Screenshot_52.png)


- Masukkan perintah cat namafile untuk menampilkan kalimat yang telah kalian tulis pada file sebelum nya, dan lihat keluaran nya akan menampilkan kalimat yang kalian tulis pada file tadi.

![](https://1.bp.blogspot.com/-a5OP4gzWdB8/X6z3-iCg1jI/AAAAAAAABKw/EPkR5OoKAEcYAjkoE5GMlYj-KtuYQNAxACLcBGAsYHQ/s0/Screenshot_53.png)



Contoh 2:

disini saya mempunyai folder manajer_kerjasama_umum yang di dalam nya terdapat file laporan_KU1.txt, file laporan_KU2.txt, dan file laporan_KU3.txt.

caranya yaitu :
- Masuk kedalam folder yang terdapat file yang telah kita buat sebelum nya dengan perintah cd namafolder/
-  Lalu masukkan perintah chown -R ani:ani /home/dhafiyah/manajer_kerjasama_umum
- Setelah itu masukkan perintah ls -lah untuk mengecek nya.

![](https://1.bp.blogspot.com/-CsGjRS33_QM/X6z4NYdzIQI/AAAAAAAABLA/K52StmO2U_wxuHLD6-GflYpUpeK58uoiQCLcBGAsYHQ/s16000/Screenshot_29.png)


![](https://1.bp.blogspot.com/-3wsbgw6fa_M/X6z4NSJDZOI/AAAAAAAABK4/04UG7yHC21INkkiDVJ1FNuUkop-VIwMJQCLcBGAsYHQ/s16000/Screenshot_30.png)


kita lakukan pengecekan hak akses tersebut, dengan cara:
- Masukkan perintah su nameuser (user yang dimaksud ialah nama user kalian yang lain)
- Masukkan perintah: nano laporan_KU1.txt (salah satu file yang terdapat pada folder kerjasama_umum)
- Lalu klik enter

![](https://1.bp.blogspot.com/-B4rM3EG4Cvo/X6z4Ndq6BaI/AAAAAAAABK8/61o7LAV6pu4ybkZbvA1PDrt_6KCw6_nPACLcBGAsYHQ/s16000/Screenshot_31.png)


- Tulislah kalimat apa saja yang ingin kalian tulis pada file tersebut
- jika terdapat tulisan permission denied seperti gambar dibawah ini berarti izin ditolak
- jika sudah, untuk menyimpan nya klik Ctrl+O > enter > Ctrl+X > Yes.

![](https://1.bp.blogspot.com/-xEAjJBIiYbA/X6z4XYdhzpI/AAAAAAAABLM/wOFHdFMhQikeb7zqBFkaXVh5EsFsqStfQCLcBGAsYHQ/s16000/Screenshot_32.png)


- Masukkan perintah cat namafile dan lihat keluaran nya terdapat tulisan permission denied atau izin ditolak

![](https://1.bp.blogspot.com/-tccGw_iVMJU/X6z4Xfk2aWI/AAAAAAAABLI/rBGzFCfD3Ow0szvvt4qTaQRWjYoelOmIgCLcBGAsYHQ/s16000/Screenshot_33.png)



