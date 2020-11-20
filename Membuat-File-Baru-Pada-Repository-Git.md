1. Pertama buatlah folder terlebih dahulu dengan menggunakan perintah **mkdir namafolder**.

![](https://1.bp.blogspot.com/-XUzLklBCPBs/X7e2bZLsrLI/AAAAAAAABPQ/DGtqLoMZtqslkOutCV1_oBwABps8FgdVgCLcBGAsYHQ/s314/Screenshot_6.png)


2. Setelah itu masuk lah kedalam folder yang telah kalian buat tadi dengan menggunakan perintah **cd namafolder/**.

![](https://1.bp.blogspot.com/-TQ1k39f_YRY/X7e2bWy1vTI/AAAAAAAABPM/C6Jr9yhajAIH3ujc3eEkhAlMdXD63-27gCLcBGAsYHQ/s0/Screenshot_7.png)


3. Kemudian kita akan membuat file dengan perintah **touch namafile**.

![](https://1.bp.blogspot.com/-oXuE6vByvY4/X7e2bbpHNrI/AAAAAAAABPU/1DB7MaLWFSk2diPEQ0wA3td_xyZ8NYRtQCLcBGAsYHQ/s16000/Screenshot_8.png)


4. Gunakan perintah **echo** untuk menampilkan satu atau dua lebih data string kedalam internet.

![](https://1.bp.blogspot.com/-VEuVKhJ92Hs/X7e2kP7qMgI/AAAAAAAABPY/J5ZYwFYwKG47MHdSgCzBfenMo24wESjYACLcBGAsYHQ/s607/Screenshot_9.png)


5. Disini kita akan membuat repository baru dengan menggunakan perintah **git init .**

![](https://1.bp.blogspot.com/-A733H6lB2VI/X7e2kItvjAI/AAAAAAAABPc/wdNtY4mi5DoM2bEE6a6c-vcj0VOINcfmQCLcBGAsYHQ/s16000/Screenshot_10.png)


6. Lalu tambahkan file ke dalam index dengan menggunakan perintah **git add .**

![](https://1.bp.blogspot.com/-DEU5IZmGsb4/X7e2kDHAktI/AAAAAAAABPg/tGo4nwAZVDsmBWaaXtbnBzJn-QPA6xkuACLcBGAsYHQ/s16000/Screenshot_11.png)


7. Kita akan mengatur konfigurasi sesuai dengan keinginan pengguna, seperti menggunakan email, username, algoritma untuk diff, format file, dll.

- Untuk mengatur email bisa menggunakan perintah **git config --global user.email "masukkan email akun github kalian"**

![](https://1.bp.blogspot.com/-PTftAlK4mpg/X7e2setWwjI/AAAAAAAABP4/hv4h4lIAT_Qt-KlSoMBejbGieOsLgQboACLcBGAsYHQ/s779/Screenshot_13.png)


 - Untuk mengatur username bisa menggunakan perintah **git config --global user.name "masukkan username akun github kalian"**

![](https://1.bp.blogspot.com/-zra2NnmgiaQ/X7e2saWzbeI/AAAAAAAABPw/Uw0Fk9c3MFAGgSYyB-7a9ri0K9pMs9f4QCLcBGAsYHQ/s16000/Screenshot_14.png)


8. Kemudian masukkan perintah **git remote add origin beserta link github kalian**, agar user bisa menghubungkan repository local ke remote server.

![](https://1.bp.blogspot.com/-3l5HPFI4pZc/X7e20b3VJJI/AAAAAAAABP8/eJmeQudkUo4o2zmt5xGyljOE4pm_s3-TQCLcBGAsYHQ/s777/Screenshot_15.png)


9. Untuk menampilkan repository yang sedang dikonfigurasi gunakan perintah **git remote -v**.

![](https://1.bp.blogspot.com/-1DMwMcHZ5I0/X7e20cnbQSI/AAAAAAAABQA/yOmsELg4a2Y9erztNVwgWxf7mb4hG9LiACLcBGAsYHQ/s16000/Screenshot_16.png)


10. Untuk melakukan commit pada perubahan ke head, gunakan lah perintah **git commit -m "isi dengan keterangan untuk commit"**. Dapat diingat, bahwa perubahan apapun yang di commit tidak akan langsung ke remote repository.

![](https://1.bp.blogspot.com/-z0c0rPrnYVU/X7e27gF_rGI/AAAAAAAABQE/XnChLoGGI-ks3lOUgf_KJU2eAO7ScTwcgCLcBGAsYHQ/s16000/Screenshot_17.png)


11. Yang terakhir, agar push mengirimkan perubahan kemaster branch dari remote repository yang berhubungan dengan direktori kerja kalian, kita bisa menggunakan perintah **git push origin master**. Lalu kalian akan diminta untuk memasukkan username dan password akun github kalian.

![](https://1.bp.blogspot.com/-xOwgURqITvA/X7e27nP7rjI/AAAAAAAABQI/SnpLAl6eYdcYKnNsG91WCJsODf0YY8zpACLcBGAsYHQ/s16000/Screenshot_18.png)


12. Jika sudah mengkonfigurasi semua perintah diatas, **bukalah akun github pada destkop kalian**, lalu **klik code> branches**, dan bisa dilihat terdapat file yang telah kita buat tadi. Yang berarti kita telah berhasil membuat file baru pada repository git.

![](https://1.bp.blogspot.com/-mN3tgJZPX04/X7e27vc1YEI/AAAAAAAABQM/kgK6Lt6dlyoi2-7tOTYNx4JToVK-_duWACLcBGAsYHQ/s16000/Screenshot_19.png)
