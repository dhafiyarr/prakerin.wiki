1. Pertama kita buat dahulu user baru dengan menggunakan perintah **useradd **


![](https://1.bp.blogspot.com/--nTfTdhTx_Q/X6Ow6UhdEsI/AAAAAAAABBs/gg3uHS5BvGwcP-0zJlauHQnn57xkQ8jwgCLcBGAsYHQ/s402/Screenshot_21.png)


2. Kemudian buat group dengan menggunakan perintah groupadd
 
![](https://1.bp.blogspot.com/-cvxzAJfzQ7U/X6OxDua2YII/AAAAAAAABBw/d5bLJLGGWm4jKPNiz47d2Pwg4wXNUsEfwCLcBGAsYHQ/s320/Screenshot_22.png)

3. Lalu masukkan perintah mkdir untuk membuat folder/directory
 
![](https://1.bp.blogspot.com/-clx1DEhhrpM/X6Oxayg2twI/AAAAAAAABB4/FNuddEEXyrMkgSVphj93adD4RiGr-8y7QCLcBGAsYHQ/s320/Screenshot_23.png)

4. Selanjutnya daftarkan folder tersebut sebagai home direktori dari user yang telah dibuat dengan menggunakan perintah usermod -a name user -d nama folder -G nama group

![](https://1.bp.blogspot.com/-FY7mtCdY1II/X6OxznxPs0I/AAAAAAAABCE/sNsO22CgZgQ2iDLdEBc90NxI911skqkoACLcBGAsYHQ/s320/Screenshot_24.png)

5. Langkah terakhir untuk melihat daftar group dan user nya gunakan perintah cat /etc/group

  ************![](https://1.bp.blogspot.com/-ncxQ4JKHNHM/X6Ox9xLTERI/AAAAAAAABCI/XbdQCHXNfnQQtGcmS7WNthP1i82tzal5ACLcBGAsYHQ/s320/Screenshot_25.png)

Seperti inilah hasil dari konfigurasii diatas
 
  ![](https://1.bp.blogspot.com/-g6wsCdRcJ2Q/X6OyHxT9k7I/AAAAAAAABCQ/1wNPw8nxqtwwOARbLPEt8psP1d2vFxmxQCLcBGAsYHQ/s320/Screenshot_2.png)

Seperti ini hasil nya setelah saya membuat 10 user, 10 group dan 10 folder
 
  ![](https://1.bp.blogspot.com/-eeTwhYwfKnE/X6OyXDMjctI/AAAAAAAABCY/9GqnQXkPp2MfkHpwalPnY66e-HjYWcpowCLcBGAsYHQ/s320/Screenshot_26.png)
