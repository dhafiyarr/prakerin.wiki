### Pengertian Fungsi SUMIF

Fungsi SUMIF digunakan untuk melakukan penjumlahan bersyarat pada Microsoft excel. Fungsi ini termasuk dalam kelompok fungsi math & Trig (Mathematics and Trigonometri). Rumus ini digunakan sebagai rumus penjumlahan dengan sebuah kriteria atau untuk menjumlahkan nilai sebuah range yang memenuhi syarat tertentu.

### Cara Menggunakan Fungsi SUMIF

**Berikut penulisan rumus SUMIF pada Excel**

> **=SUMIF(Range;Kriteria;[Sum_range])**


**Keterangan:**

* **Range**: Merupakan rentang sel yang akan di evaluasi menurut kriteria. Sel disetiap rentang harus merupakan angka, atau nama, array, atau refrensi yang berisi angka. Rentang yang dipilih dapat berisi tanggal dalam format Excel standar.

* **Kriteria**: Merupakan kriteria yang akan diterapkan pada argumen Range. Kriteria ini akan menentukan sel mana saja yang akan dijumlahkan. Kriteria dapat berupa angka, ekspresi logika, refrensi sel, teks, atau fungsi yang menentukan sel mana pada argument Range yang akan ditambahkan.

* **Sum_range**: Argumen ini bersifat opsional, jika range data yang akan dijumlahkan berbeda dengan range data dimana kriteria diterapkan maka range data yang akan dijumlahkan tersebut ditulis pada bagian ini. Jika argumen ini diisi maka range data inilah yang akan dijumlahkan. Jika argumen Sum_range ini dihilangkan atau tidak diisi, Excel akan menjumlahkan sel yang ditentukan di argumen range (sel yang sama di mana kriteria diterapkan).


### Contoh

![](https://1.bp.blogspot.com/-eeYUkg1uTFU/YDpgvioWX3I/AAAAAAAABhQ/us83QULPpn4u1vHwR41nKL2pc4cdJQl3ACLcBGAsYHQ/s660/Screenshot_6.png)


**Berikut Penjelasannya:**

1. **=SUMIF(K2:K8;100)** Rumus tersebut digunakan untuk menjumlahkan setiap sel yang bernilai 100 pada range K2:K8.

2. **=SUMIF(K2:K8;">"&100)** Rumus tersebut digunakan untuk menjumlahkan setiap sel yang bernilai lebih dari 100 pada range K2:K8. Angka yang lebih dari 100 pada range K2:K8 adalah 200+300+200 maka hasilnya akan 700.

3. **=SUMIF(K2:K8;"<"&100)** Rumus tersebut digunakan untuk menjumlahkan setiap sel yang bernilai kurang dari 100 pada range K2:K8. Angka yang kurang dari 100 yaitu 50 dan 50 lalu ditambah, maka hasilnya sama dengan 100.
