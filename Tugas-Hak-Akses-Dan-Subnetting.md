1. Buatlah user masing-masing sesuai dengan divisinya dan 5 file laporan di setiap foldernya, dengan permission yang tepat, sesuai user dan groupnya masing-masing, dengan chmod, chown, (user, group, other/ugo).


**Divisi 1**

Group: Manajer HRD

Folder: HRD

User: 3



1. Pertama kita buat dahulu user baru dengan menggunakan perintah **useradd**.

![](https://1.bp.blogspot.com/-jT2zSsKtGT8/X7O-aJZ7zuI/AAAAAAAABLo/UtMLGV14re4kZIkbgzQWsolroJfC7c2mACLcBGAsYHQ/s16000/Screenshot_1.png)


2. Kemudian buat group dengan menggunakan perintah **groupadd**.

![](https://1.bp.blogspot.com/-p6e-RjMLDpA/X7O-Zwa48dI/AAAAAAAABLk/xhMU8IpHeo8XAUmE3ccOmRkXyCiKahklACLcBGAsYHQ/s16000/Screenshot_3.png)


3. Lalu masukkan perintah **mkdir** untuk membuat folder/directory.

![](https://1.bp.blogspot.com/-E5F0OT0i1AI/X7PBYfZQ7nI/AAAAAAAABOY/kqa0xvasop0NsCNYPbtDGX8AIhGZIYlOwCLcBGAsYHQ/s16000/Screenshot_2.png)


4. Selanjutnya daftarkan folder tersebut sebagai home direktori dari user yang telah dibuat dengan menggunakan perintah **usermod -a name user -d nama folder -G nama group**.

![](https://1.bp.blogspot.com/-s48WctqyGyM/X7O-iiRPy-I/AAAAAAAABL4/c_kqbr6S7W8NgFg0LwIh-uX1BmyboL1GgCLcBGAsYHQ/s16000/Screenshot_4.png)


5. Langkah terakhir untuk melihat daftar group dan user nya gunakan perintah **cat /etc/group**.

![](https://1.bp.blogspot.com/-6gHqgOzHOrk/X7O-iuZuJYI/AAAAAAAABL0/TjTb-ldVft4AudBvwsdLvxPUwRszxHh8ACLcBGAsYHQ/s16000/Screenshot_5.png)

Seperti inilah keluaran nya.

![](https://1.bp.blogspot.com/-2c6JeP9bbPs/X7O-itE_MPI/AAAAAAAABLw/Ck0JYmODcTEwmBnJzvZBGc3FdMM0dHxQQCLcBGAsYHQ/s16000/Screenshot_6.png)


6. Setelah itu buat 5 file dalam folder yang telah kita buat sebelumnya dengan menggunakan perintah **touch namafile** dan lihat hasilnya dengan perintah **ls** atau bisa juga dengan **ls -lah** untuk lebih detailnya.

![](https://1.bp.blogspot.com/-HBANnmhfZks/X7O-onMZ02I/AAAAAAAABMA/aD34PwkBZhQiRo9-Bek30yIrOfR8YvlFACLcBGAsYHQ/s16000/Screenshot_8.png)


7. Kita ubah permission pada file dengan menggunakan perintah **chmod u+w namafile** dan masukkan perintah **ls -lah** untuk mengeceknya.

![](https://1.bp.blogspot.com/-j5rKZkEP9Mc/X7O-orQ7Y_I/AAAAAAAABME/jwzRx-dASnMw3QEBDLtZOt_LO4qFLyz6QCLcBGAsYHQ/s16000/Screenshot_9.png)


8. Kemudian kita ubah kepemilikan file / folder ke user lain dengan perintah **chown -R ameh:ameh /home/dhafiyah/HRD** dan cek dengan perintah **ls -lah**.

![](https://1.bp.blogspot.com/-ke5L16sJhyQ/X7O-y_KvfwI/AAAAAAAABMM/0aaEWbW4Ll8ruVztA6wECV2S0ojsCCqrwCLcBGAsYHQ/s16000/Screenshot_7.png)


9. Kita lakukan pengecekan hak akses tersebut, dengan cara:
- Masukkan perintah **su nameuser** (user yang dimaksud ialah nama user kalian yang lain)
- Masukkan perintah **nano namafile**
- Lalu klik enter.

![](https://1.bp.blogspot.com/-8YJX9xyBtVg/X7O-5PJsoqI/AAAAAAAABMg/hauGIBBM8Q8E0EcnKt2dinG15lJoKug0gCLcBGAsYHQ/s16000/Screenshot_11.png)


10. Tulislah kalimat apa saja yang ingin kalian tulis pada file tersebut, jika terdapat kalimat **unwritable** seperti pada gambar dibawah, maka user aida tidak memiliki akses untuk menulis, kecuali user root memberikan akses pada user aida untuk menulis.

![](https://1.bp.blogspot.com/-2lieHWYQURA/X7O-5JSXNoI/AAAAAAAABMc/HkIgrd3bwOUM2wAcAr7kdC28ahq6CEQtwCLcBGAsYHQ/s16000/Screenshot_12.png)



**Divisi 2**

Group: Manajer Riset

Folder: RND

User: 5



1. Buat user dengan menggunakan perintah **useradd**.

![](https://1.bp.blogspot.com/-EWtiM7F2lzY/X7O_MgpHaxI/AAAAAAAABM0/d-39tLznd5kW2zmBoZD8QG8esbgwLwI-gCLcBGAsYHQ/s16000/Screenshot_13.png)


2. Kemudian buat group dengan menggunakan perintah **groupadd**.

![](https://1.bp.blogspot.com/-yWh-LSp35e0/X7O_Mt6sJFI/AAAAAAAABM4/m7ZE62lWV0QiQ54x0qqVVj6Q6acNWyssgCLcBGAsYHQ/s16000/Screenshot_14.png)


3. Lalu masukkan perintah **mkdir** untuk membuat folder/directory.

![](https://1.bp.blogspot.com/-1ZZxmYLq2Lk/X7O_MUEfwwI/AAAAAAAABMw/3V-lSyP1cEAkqfj_VBrSEm6NW72lePhUACLcBGAsYHQ/s16000/Screenshot_15.png)


4. Daftarkan folder tersebut sebagai home direktori dari user yang telah dibuat dengan menggunakan perintah **usermod -a name user -d nama folder -G nama group**.

5. untuk melihat daftar group dan user nya gunakan perintah **cat /etc/group**.

![](https://1.bp.blogspot.com/-auks4SgHYIc/X7O_VeiuuHI/AAAAAAAABM8/whOOhD3Zit8Vw2JFs38L89klhZl_J-0kgCLcBGAsYHQ/s16000/Screenshot_16.png)

![](https://1.bp.blogspot.com/-wvmyT7Dh6vs/X7O_VW5YrxI/AAAAAAAABNE/oRd-IFfj20oPpbDFX4__kmMJ2rrIWhLSACLcBGAsYHQ/s16000/Screenshot_17.png)


6. Buatlah 5 file dalam folder yang telah kita buat tadi dengan perintah **touch namafile** dan lihat hasilnya dengan perintah **ls**.

![](https://1.bp.blogspot.com/--leU_66u0Ms/X7PArsEXBxI/AAAAAAAABOM/p2cMiq54RP0mnbeFwpWT0wPS3NB2MDAdACLcBGAsYHQ/s16000/Screenshot_20.png)


7. Kita ubah permission pada file dengan menggunakan perintah **chmod ug+rwx namafile** dan masukkan perintah **ls -lah** untuk mengeceknya.

![](https://1.bp.blogspot.com/-CLkAnCymQaw/X7O_0b_89VI/AAAAAAAABNs/b0b1iZ3ZMxMAibIwjV8WwzpVCCpLATxHQCLcBGAsYHQ/s16000/Screenshot_19.png)


8. Lalu kita ubah kepemilikan file / folder ke user lain dengan perintah **chown -R yuyun:yuyun /home/dhafiyah/HRD** dan kita cek dengan perintah **ls -lah**.

![](https://1.bp.blogspot.com/-lP3K7veaVRc/X7O_fGfBoRI/AAAAAAAABNM/mozcGhsz9fQioxKAzU7QIfRCMsGM-CxfgCLcBGAsYHQ/s16000/Screenshot_65.png)


9. Lakukan pengecekan hak akses tersebut, dengan cara:
- Masukkan perintah **su nameuser**
- Masukkan perintah **nano namafile**
- Lalu klik enter.

![](https://1.bp.blogspot.com/-_fS8_vr1CDk/X7PAC1U52II/AAAAAAAABN0/rZ276dU_6p4tJHbps9Dushy4xsgPnuQ0wCLcBGAsYHQ/s16000/Screenshot_66.png)


10. Tulislah kalimat apa saja yang ingin kalian tulis pada file tersebut, jika terdapat kalimat **unwritable**, maka user della tidak memiliki akses untuk menulis, kecuali user root memberikan akses pada user della untuk menulis.

![](https://1.bp.blogspot.com/-MmG4NGyMvNo/X7PADEK2zHI/AAAAAAAABN4/rb0OXVHQ9x4vXMskr6dJR_QPp20YgGufwCLcBGAsYHQ/s16000/Screenshot_67.png)


11. Kemudian masukkan perintah **chgrp namagroup namafile** untuk merubah kepemilikan group terhadap file. Untuk mengecek nya gunakan perintah **ls -la namafile** atau bisa juga dengan **ls -lah**.

![](https://1.bp.blogspot.com/-bfsfJCHTjdE/X7PAC6m3MOI/AAAAAAAABNw/IHE6Xd-8GYsq1TQ7D3qZF6ATIpZmaPTKACLcBGAsYHQ/s16000/Screenshot_68.png)



2. Tentukan subnet yang di perlukan untuk membangun network untuk 120 orang CIDR / untuk setiap divisi?


Ip Address = **172.168.88.1/25**

Rumus = 2^(32-25) = 2^7 = 128

Range ip host yang aktif = 172.168.88.1 - 172.168.88.126

Host min = 172.168.88.1

Host max = 172.168.88.126

Network = 172.168.88.0

Broadcast = 172.168.88.127

Subnetmask = 255.255.255.128 (256-128)


