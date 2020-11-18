Membuat user, group, dan folder, caranya ialah sebagai berikut:


1. Pertama kita buat dahulu user baru dengan menggunakan perintah **useradd**.

![](https://1.bp.blogspot.com/--nTfTdhTx_Q/X6Ow6UhdEsI/AAAAAAAABBs/gg3uHS5BvGwcP-0zJlauHQnn57xkQ8jwgCLcBGAsYHQ/s402/Screenshot_21.png)


2. Kemudian buat group dengan menggunakan perintah **groupadd**.

![](https://1.bp.blogspot.com/-cvxzAJfzQ7U/X6OxDua2YII/AAAAAAAABBw/d5bLJLGGWm4jKPNiz47d2Pwg4wXNUsEfwCLcBGAsYHQ/s16000/Screenshot_22.png)


3. Lalu masukkan perintah **mkdir** untuk membuat folder/directory.
 
![](https://1.bp.blogspot.com/-clx1DEhhrpM/X6Oxayg2twI/AAAAAAAABB4/FNuddEEXyrMkgSVphj93adD4RiGr-8y7QCLcBGAsYHQ/s16000/Screenshot_23.png)


4. Selanjutnya daftarkan folder tersebut sebagai home direktori dari user yang telah dibuat dengan menggunakan perintah **usermod -a name user -d nama folder -G nama group**.

![](https://1.bp.blogspot.com/-FY7mtCdY1II/X6OxznxPs0I/AAAAAAAABCE/sNsO22CgZgQ2iDLdEBc90NxI911skqkoACLcBGAsYHQ/s16000/Screenshot_24.png)


5. Langkah terakhir untuk melihat daftar group dan user nya gunakan perintah **cat /etc/group**.

![](https://1.bp.blogspot.com/-ncxQ4JKHNHM/X6Ox9xLTERI/AAAAAAAABCI/XbdQCHXNfnQQtGcmS7WNthP1i82tzal5ACLcBGAsYHQ/s16000/Screenshot_25.png)


Seperti inilah hasil dari konfigurasii diatas.
 
![](https://1.bp.blogspot.com/-g6wsCdRcJ2Q/X6OyHxT9k7I/AAAAAAAABCQ/1wNPw8nxqtwwOARbLPEt8psP1d2vFxmxQCLcBGAsYHQ/s16000/Screenshot_2.png)


Seperti ini hasil nya setelah saya membuat 10 user, 10 group dan 10 folder.

![](https://1.bp.blogspot.com/-eeTwhYwfKnE/X6OyXDMjctI/AAAAAAAABCY/9GqnQXkPp2MfkHpwalPnY66e-HjYWcpowCLcBGAsYHQ/s16000/Screenshot_26.png)


Selanjutnya kita akan membuat file di dalam folder, caranya sebagai berikut:


1. Masuklah ke folder yang telah kita buat sebelumnya dengan perintah **cd namafolder/**.

![](https://1.bp.blogspot.com/-RaOi5EsQc9g/X7UiQJv_zhI/AAAAAAAABOw/f8RlmNxxse0s8kGRMhgmw2uffdMylEd3wCLcBGAsYHQ/s16000/Screenshot_13.png)


2. Masukkan perintah **touch namafile.txt** untuk membuat filenya, buatlah file sesuai yang kalian inginkan.

![](https://1.bp.blogspot.com/-RAuVbMA3LNs/X7UiQDIKv_I/AAAAAAAABOo/bkhyaolasF4jbJEurmT69__DqUY6BtFaQCLcBGAsYHQ/s16000/Screenshot_14.png)


3. Untuk mengecek file yang telah kita buat gunakan perintah **ls**.

![](https://1.bp.blogspot.com/-Z-YWauMkVzs/X7UiQFDTa6I/AAAAAAAABOs/LQkKPTImmykT8hVmKeG4DDdYtzm3udVcACLcBGAsYHQ/s16000/Screenshot_15.png)


4. Atau bisa juga mengeceknya dengan perintah **ls -lah** untuk lebih detail nya lagi.

![](https://1.bp.blogspot.com/-HsygNI5FS5k/X7UiayJEEfI/AAAAAAAABO0/70sXRPvDvMo1mGU9FSOdzrAF8YimjI8WQCLcBGAsYHQ/s16000/Screenshot_16.png)

