1. Login lah pada debian kalian masing-masing dan pastikan apakah jaringan telah tersambung atau belum dengan menggunakan perintah **ping google.com**.

![](https://1.bp.blogspot.com/-Zp_Mwf_kjxs/X7ttVhtdqZI/AAAAAAAABQ4/LCFTRGEAKFsj6iC2yUu9Tt3qrC9A8pxWwCLcBGAsYHQ/s16000/Screenshot_1.png)


2. Kemudian install packet apache web server dengan menggunakan perintah **apt install apache2 -y**.

![](https://1.bp.blogspot.com/-cW_u3vtbkaU/X7ttVneVnXI/AAAAAAAABQw/1-2f64fZyM0on-HaqXVrNgh846dq8tr0wCLcBGAsYHQ/s16000/Screenshot_2.png)


- Tunggu hingga proses instalasi selesai.

![](https://1.bp.blogspot.com/-hn6V6QRsXuY/X7ttVqZh4uI/AAAAAAAABQ0/mCP_RPsBnzsdgzxNLrQGM1HqYfMxFym6ACLcBGAsYHQ/s16000/Screenshot_3.png)

![](https://1.bp.blogspot.com/-w8dJqIaOi1I/X7tte-mU3kI/AAAAAAAABRA/pgFfTMgGoOggaej050IMnQcEm54BeLv6QCLcBGAsYHQ/s16000/Screenshot_4.png)


3. Setelah instalasi selesai kita masukkan perintah **systemctl status apache2** untuk mengecek status apakah sudah siap atau belum untuk melakukan koneksi.

![](https://1.bp.blogspot.com/-w-6FTyCz5Kc/X7tte6XrDtI/AAAAAAAABQ8/lAJ9mgyT_Y8LTaJKG9nmXJN2IyU7pwWjACLcBGAsYHQ/s16000/Screenshot_5.png)


4. Kemudian **bukalah browser** lalu ketik **alamat IP server kalian**, untuk memverifikasi bahwa semuanya berfungsi dengan benar. dan lihat hasilnya seperti pada gambar dibawah kita akan dibawa ke halaman awal default apache.

![](https://1.bp.blogspot.com/-09GBHEO3PHU/X7tt2MB8bsI/AAAAAAAABRs/-QqpKPV6CgAy8Mh9dTI-8r6qOYVg_VFmQCLcBGAsYHQ/s16000/Screenshot_8.png)


5. Setelah itu masuk kedalam folder apache dengan perintah **cd /etc/apacche2**, dan masukkan perintah **ls -lah** untuk menampilkan seluruh file yang berada pada folder tersebut.

![](https://1.bp.blogspot.com/-HzvbDYQL9pU/X7tt1ymIc9I/AAAAAAAABRk/54dhs7NJLpwAFBEY3nH6ygdW7iB89dmCwCLcBGAsYHQ/s16000/Screenshot_11.png)


6. Masuk juga kedalam folder yang lain nya dengan perintah **cd sites-available** dan gunakan perintah **ls -lah** untuk menampilkan seluruh file yang ada di dalam nya.

![](https://1.bp.blogspot.com/-FnfwojPmf-4/X7tuDO5eQkI/AAAAAAAABR4/qqWrUGNUcosg6T1VcIf2BUb64nLufnX1ACLcBGAsYHQ/s16000/Screenshot_12.png)


7. Lalu masukkan perintah **less 000-default.conf** untuk menampilkan konten file atau output dari suatau perintah dalam halaman 000-default conf.

![](https://1.bp.blogspot.com/-VjWvmLowIJg/X7tuDMzCPRI/AAAAAAAABR8/a16BZ-Qxnr4DSy8qW_zpQ-Ovn0uoltz6QCLcBGAsYHQ/s16000/Screenshot_13.png)


8. Dan masukkan perintah **less default-ssl.conf** untuk menampilkan konten file atau output dari suatu perintah dalam halaman default-ssl.conf.

![](https://1.bp.blogspot.com/-Rd-ba6DHiUk/X7tuC9oAXQI/AAAAAAAABR0/7Pmo6gvGgucJ-SifsPIse-s9ykHu1KTeACLcBGAsYHQ/s16000/Screenshot_14.png)


- Dan seperti ini lah keluaran nya.

![](https://1.bp.blogspot.com/-sFj7f5xq6oQ/X7tuUEsCPbI/AAAAAAAABSM/L9agK5ihDdALA7Sn4TGfsM_lNivmLJDxgCLcBGAsYHQ/s16000/Screenshot_15.png)


9. Kita keluar dari folder sites-available dengan perintah **cd ..** dan masukkan perintah **ls -lah** untuk menampilkan seluruh file.

![](https://1.bp.blogspot.com/-38gc8U7NXDI/X7tuULTaqlI/AAAAAAAABSU/SCOgd9xlcToJh3Eu_rHIEOwNAaMBP2YxQCLcBGAsYHQ/s16000/Screenshot_16.png)


10. Masuklah kedalam folder sites-enabled dengan menggunakan perintah **cd sites-enabled** dan gunakan perintah **ls -lah** untuk menampilkan seluruh file yang terdapat dalam folder tersebut.

![](https://1.bp.blogspot.com/-4Sbu8xbaCPc/X7tuUCCAqnI/AAAAAAAABSQ/gpWriTofF7Qrb1z583XXo14L8tn3GeaggCLcBGAsYHQ/s16000/Screenshot_17.png)


11. Lihat isi file 000-default.conf dengan perintah **cat 000-default.conf**.

![](https://1.bp.blogspot.com/-dDd9APtYDGE/X7tujfQ1QTI/AAAAAAAABSc/v1TBhqOb8XU-q_b2c-VDQLVh1GLSG_6OQCLcBGAsYHQ/s16000/Screenshot_18.png)