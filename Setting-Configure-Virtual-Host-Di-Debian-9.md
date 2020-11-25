# Konfigurasi Virtual Hosts


1. Loginlah terlebih dahulu pada Debian kalian.

![](https://1.bp.blogspot.com/-tRO6djf18TI/X75maVHsefI/AAAAAAAABS4/I-zUgVIbcZ082v1dCHocGjnQvdg9NZrdwCLcBGAsYHQ/s16000/Screenshot_1.png)


2. Kemudian kita install lynx dengan perintah **apt install lynx**. Dan jika ada pertanyaan **Do you want to continue?** kalian bisa pilih **y**.

![](https://1.bp.blogspot.com/-Gpp-xU8ITJg/X75maRRvA2I/AAAAAAAABSw/F1ZynlDlUpQVm9dYK_oNnNYu0Ouzc-I_ACLcBGAsYHQ/s16000/Screenshot_2.png)


- Tunggulah hingga proses instalasi selesai.

![](https://1.bp.blogspot.com/-uw2qVlwurrY/X75maUV0VnI/AAAAAAAABS0/9yFOl6ZRmp4A7JV69wyU6hbmqcFgWDi0wCLcBGAsYHQ/s16000/Screenshot_3.png)


3. Setelah itu buatlah folder dengan perintah **mkdir -p /var/www/namafolder.com/public_html**.

![](https://1.bp.blogspot.com/-NgzisgdUm2Y/X75mlo22UuI/AAAAAAAABTA/0eDlhqYhXzkLy58XSzsXAQBDkRUq5t2VwCLcBGAsYHQ/s16000/Screenshot_4.png)


4. Kita ubah hak akses /var/www menajadi 755 dengan menggunakan perintah **chmod -R 755 /var/www**.

![](https://1.bp.blogspot.com/-RB1G-nw0Gk0/X75mlhNImHI/AAAAAAAABS8/zoMpVfF-kuQ64QFlmyhdsLv9-JBR-R3KwCLcBGAsYHQ/s16000/Screenshot_5.png)


5. Masukkan perintah **cd /var/www/namafolder.com/public_html** untuk masuk kedalam folder yang telah kita buat tadi.

![](https://1.bp.blogspot.com/-fzKgz52WLXo/X75mlhop9pI/AAAAAAAABTE/AdqiyXyWF6EInU6nVqpL5ACzywgM2p6MgCLcBGAsYHQ/s16000/Screenshot_6.png)


6. Lalu buat file dengan perintah **touch namafile.html**.

![](https://1.bp.blogspot.com/-JsZSx_D3GW4/X75mvA5NW7I/AAAAAAAABTU/DGTvp2K5hLcK9oVNWxYqW0_2t8-iPV7hACLcBGAsYHQ/s535/Screenshot_7.png)


7. Masuklah kedalam file tersebut dengan perintah **nano namafile.html**.

![](https://1.bp.blogspot.com/-yZPxfxrIjKU/X75mvGvlxMI/AAAAAAAABTY/JdT-SiGjXJg4J1QhyCRSM6Ub6gZr8_n8ACLcBGAsYHQ/s16000/Screenshot_8.png)


8. Gunakan tag html untuk membuat teks, masukkan perintah **<h>kalimat apa saja yang kalian inginkan</h1>**.

![](https://1.bp.blogspot.com/-IPDzC57fLf0/X75mvKEvnXI/AAAAAAAABTQ/DJzd7AhvFdkawpXyZQFsMvIwdTzq1b5nQCLcBGAsYHQ/s16000/Screenshot_10.png)


9. Keluar lah dari folder dengan perintah **cd ..**

![](https://1.bp.blogspot.com/-MTgit9mCwko/X75m5_A0L_I/AAAAAAAABTo/eoiHTJq9xBgZWb0_BANy1aBBseNuKJAGACLcBGAsYHQ/s16000/Screenshot_11.png)


10. Kita masuk kedalam folder menggunakan perintah **cd namafolder**.

![](https://1.bp.blogspot.com/-RAK20YTf3Y0/X75m58SK-8I/AAAAAAAABTk/HH0EXIcyJncFURiP9Inu9Nz3V6THHgMrACLcBGAsYHQ/s16000/Screenshot_12.png)


11. Bukalah file yang telah kita buat sebelumnya dengan perintah **nano index.html**.

![](https://1.bp.blogspot.com/-HCdaetqb-uo/X75m5wGt40I/AAAAAAAABTs/W2ORWrBB9iA2E52_thCQ5eYaocA-8eS4wCLcBGAsYHQ/s16000/Screenshot_13.png)


12. Gunakan tag html untuk membuat teks, masukkan perintah **<h>kalimat apa saja yang kalian inginkan</h1>**.

![](https://1.bp.blogspot.com/-irykyXzHbWo/X75nFMOl9eI/AAAAAAAABT8/J_YCyqBFO94zDPwrfP3EMj1LYOn71MIEwCLcBGAsYHQ/s16000/Screenshot_14.png)


13. Masuklah kedalam folder dengan perintah **cd /etc/apache2** dan kedalam folder yang lainnya juga dengan perintah **cd sites-available**.

![](https://1.bp.blogspot.com/-3zIukqi9clY/X75nFT0QmvI/AAAAAAAABUA/KkogdCkQsfghLt1Jm4FaBNcao4hwNuL-QCLcBGAsYHQ/s16000/Screenshot_15.png)


14. Setelah itu kita salin file 000-default.conf kefile kita dengan menggunakan perintah **cp 000-default.conf namafile**.

![](https://1.bp.blogspot.com/-i-nVI7zFjeI/X75nFNEJFvI/AAAAAAAABT4/auy8ZiTD-FwB-YTaHy86zooCy1VoHrQdACLcBGAsYHQ/s16000/Screenshot_16.png)


15. Masuklah kedalam folder sites-available dengan perintah **cd /etc/apache2/sites-available**.

![](https://1.bp.blogspot.com/-0uqKgt62NQ4/X75nLwk8fOI/AAAAAAAABUM/bYCSdSFOa8QRDlL9H7gLCVsE3OZmPuYfwCLcBGAsYHQ/s16000/Screenshot_19.png)


16. Lalu buka file yang telah dibuat sebelumnya dengan perintah **nano namafile.conf**.

![](https://1.bp.blogspot.com/-GFD8fWLBGPU/X75nX2XsfSI/AAAAAAAABUo/h2TfLLuW7ewVvp56v5zCAyYFqqlzdsyHQCLcBGAsYHQ/s554/Screenshot_20.png)


17. Edit lah file seperti pada gambar dibawah ini, jika sudah save dengan klik **Ctrl+O > enter > Ctrl+X**.

![](https://1.bp.blogspot.com/-8g06pGZX2KU/X75nX8A0tDI/AAAAAAAABUg/ANz3-2sMTaM59f6Sq3a6F4iCe9RFlAqjgCLcBGAsYHQ/s16000/Screenshot_21.png)


18. Gunakan perintah **cp (file yang ingin dicopy) (file yang dituju)** untuk mengcopy folder 1 ke folder 2.

![](https://1.bp.blogspot.com/-B7BbfsPOy0M/X75nX-FW4lI/AAAAAAAABUk/skYTuONly4gRekg8uG6IZU8wVqb-qgQ7QCLcBGAsYHQ/s631/Screenshot_23.png)


19. Masuk kedalam file yang kedua yang telah kalian buat sebelumnya dengan perintah **nano namafile.conf**.

![](https://1.bp.blogspot.com/-kFNCFYqWbZQ/X75niSllZEI/AAAAAAAABU4/eboT-0DFiE8Bt7twBf5n5J5e7RDU7n_3QCLcBGAsYHQ/s16000/Screenshot_24.png)


20. Edit lah file seperti pada gambar dibawah ini, jika sudah save dengan klik **Ctrl+O > enter > Ctrl+X**.

![](https://1.bp.blogspot.com/-gqJs8bl72wo/X75nieyaCfI/AAAAAAAABU0/LFXYoIVNOngFRoxWfIVV9boYC_1R90AVwCLcBGAsYHQ/s16000/Screenshot_25.png)


21. Kita aktifkan virtual host nya dengan perintah **a2ensite namafile.conf**.

![](https://1.bp.blogspot.com/-j0oEZiAiOxc/X75niSZEH3I/AAAAAAAABU8/CJDKvgEtfAkHUknGH1IzCVJ71baZSGkBACLcBGAsYHQ/s16000/Screenshot_26.png)


22. Buka file /etc/hosts dengan perintah **nano namafile**.

![](https://1.bp.blogspot.com/-pY7CN8tzIeQ/X75ntW3GJRI/AAAAAAAABVM/RO8w7FVaKNwbtCsX7JYxphh2ZLi_5Cl8gCLcBGAsYHQ/s16000/Screenshot_27.png)


23. Lalu masukkan IP address server dan nama domain nya, save lah dengan klik **Ctrl+O > enter > Ctrl+X**.

![](https://1.bp.blogspot.com/-vjORUr34qGg/X75ntVcGrUI/AAAAAAAABVQ/R1jr3hbqCOY5agihdfoq4APN-HReXUDpACLcBGAsYHQ/s16000/Screenshot_31.png)


24. Muat ulang apache2 nya dengan perintah **systemctl reload apache2**.

![](https://1.bp.blogspot.com/-lmXtiLmRCJY/X75n5OEWNXI/AAAAAAAABVo/Ke19mFnTEGEmbzqY1kh8XL7FOBBYN2yOgCLcBGAsYHQ/s16000/Screenshot_33.png)


# Test Dengan Lynx


1. Masuklah kedalam lynx kalian dengan perintah **lynx servername**.

![](https://1.bp.blogspot.com/-L4J-35f0XlY/X75n5F_WeuI/AAAAAAAABVk/39IZL31UFpIFpqf4X68h6ygQvlWz64ocwCLcBGAsYHQ/s16000/Screenshot_34.png)


2. Seperti inilah keluaran nya, jika ingin keluar kalian bisa klik **Q** lalu klik **Y**.


![](https://1.bp.blogspot.com/-H6fgjSljp-0/X75n5LCvq1I/AAAAAAAABVg/_vi6YsHz8HMmLCLKkZ3xcmINbgm8QNeDACLcBGAsYHQ/s16000/Screenshot_35.png)


3. Masuk kedalam lynx kalian dengan menggunakan perintah **lynx servername**.

![](https://1.bp.blogspot.com/-h1vuHjw60_8/X75okpa9eAI/AAAAAAAABV8/kfI6wTvWh-YdZYC8mxzRBK7WBzItK8qsACLcBGAsYHQ/s482/Screenshot_42.png)


4. Seperti inilah keluaran nya, jika ingin keluar kalian bisa klik **Q** lalu klik **Y**.

![](https://1.bp.blogspot.com/-fhcL6faGJEo/X75ok9wPVKI/AAAAAAAABWA/FE-xlLr_4KQgCsmFkL8RjYfy-ofgZiZpgCLcBGAsYHQ/s16000/Screenshot_43.jpeg)