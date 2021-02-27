## Rumus Left, Mid, dan right

Rumus Excel Left, Mid, dan Right adalah fungsi teks yang paling sering digunakan untuk melakukan manipulasi data string(teks). Ketiga rumus tersebut termasuk kedalam fungsi teks (teks function) pada Microsoft Excel.

Secara sederhana kegunaan dari ketiga fungsi text excel ini adalah sebagai berikut:

* **Left**: Rumus Excel untuk mengambil karakter/kata dari arah kiri.

* **Right**: Rumus Excel untuk mengambil karakter/kata dari arah kanan.

* **Mid**: Rumus Excel untuk mengambil karakter/kata dari sebelah kiri pada posisi tertentu atau tengah-tengah sebuah teks.


### Rumus Excel Left

Fungsi Left pada excel digunakan untuk mengambil sejumlah karakter pertama atau beberapa karakter teks dari kiri, berdasarkan jumlah karakter yang ditentukan.

Contoh penulisan rumus left pada excel

> **=LEFT(Teks;JumlahKarakter)**

Keterangan:

* **Left**: Nama fungsi Excel.

* **Teks**: Merupakan teks baik yang diketik langsung, refrensi sel, maupun teks hasil sebuah rumus excel yang ingin kita ambil sebagian karakternya dari sebelah kiri.

* **Jumlah Karakter**: Jumlah karakter yang ingin kita ambil dari sebelah kiri.


Contoh Rumus Left Excel

![](https://1.bp.blogspot.com/-DFi8zD0Nh9o/YDkks4oU61I/AAAAAAAABgo/glYnAKf0Z8U8zK46l1iczx1pImWVFRS1QCLcBGAsYHQ/s486/Screenshot_1.png)


Perhatikan hal-hal berikut:

1. Saat menggunakan fungsi left untuk mengambil sejumlah karakter teks pastikan argumen jumlah karakter bernilai lebih besar dari pada nol (bernilai positif). Jika tidak maka akan menghasilkan pesan kesalahan (#VALUE!). perhatikan contoh nomer 1, 2, dan 3.

2. Jika jumlah karakter jenis dikosongkan, maka diamsusmsikan sebagai 1 (satu). Lihat contoh nomer 4.

3. Jika jumlah karakter lebih besar dari pada panjang teks, maka fungsi Left akan mengambil semua teks. Lihat contoh nomor 5.


### Rumus Excel Right

Fungsi Right mengambil beberapa karakter teks dari arah kanan ke kiri atau bisa juga di artikan fungsi excel yang digunakan untuk mengambil bagian kanan dari data teks sebanyak karakter tertentu.

Berikut cara penulisan fungsi Right pada excel

> **=RIGHT(Teks;JumlahKarakter)**

Keterangan:

* **Right**: Nama fungsi excel.
* **Teks**: Merupakan teks yang akan diambil sebagian karakternya dari sebelah kanan.
* **Jumlah Karakter**: Jumlah karakter yang akan diambil dari arah kanan ke kiri.

Contoh rumus Right pada Excel

![](https://1.bp.blogspot.com/-MeHCSVXK-pE/YDkpm9E6F9I/AAAAAAAABgw/Mcy1jBugz0M4XmY3ohexbRrRgPCewKVqQCLcBGAsYHQ/s498/Screenshot_2.png)


Beberapa hal yang harus diperhatikan saat menggunakan rumus Right pada Excel:

1. Argumen jumlah karakter pada fungsi Right harus lebih besar atau sama dengan nol.

2. Jika bernilai nol maka akan menghasilkan teks kosong (contoh 3). Apabila bernilai negatif (kurang dari nol) maka akan menghasilkan pesan kesalahan (#VALUE!) (contoh 2).

3. Argumen jumlah karakter bisa juga tidak diisi (dikosongkan), jika demikian maka fungsi Right hanya akan mengambil satu karakter dari kanan (Contoh 4).

4. Apabila jumlah karakter lebih besar dari panjang teks, fungsi Right akan mengambil semua teks (Contoh 5).


### Rumus Excel Mid

Fungsi Mid excel akan mengambil sejumlah karakter tertentu dari sebuah teks, dimulai dari posisi yang ditentukan, serta dengan jumlah karakter yang ditentukan juga. Dengan kata lain bahwa fungsi Mid bisa kita gunakan untuk mengambil sebagian kata dalam teks dari arah kiri ke kanan seperti fungsi Left, namun awal pengambilan karakter atau kata tersebut bisa kita tentukan sendiri.

Contoh penulisan rumus Mid excel

> **=MID(Teks;AwalKarakter;JumlahKarakter)**

Keterangan:

* **Mid**: Nama fungsi Excel.
* **Teks**: Teks yang kita ambil sebagian kata atau karakternya.
* **Awal Karakter**: Posisi karakter pertama yang ingin kita ambil, jika ingin mengambil dari karakter pertama sebuah teks maka awal karakter ini kita bisa isi dengan nilai angka 1.
* Jumlah Karakter: Banyak karakter teks yang akan kita ambil sebagian kata atau hurufnya, dimulai dari awal karakter.

Contoh Rumus Mid Excel

![](https://1.bp.blogspot.com/-H2kLY_sovNc/YDmjqBTUo7I/AAAAAAAABhA/1_BV460BdOQeq2kbwPQL2X6egQbNthQVwCLcBGAsYHQ/s378/Screenshot_4.png)


Saat menggunakan rumus Mid di excel, ada beberapa hal yang perlu diperhatikan, yaitu:

1. Jika awal karakter lebih besar daripada panjang teks, maka MID mengembalikan (teks kosong). Perhatikan contoh no 3.

2. Jika awal karakter lebih kecil dari panjang teks, namun awal karakter ditambah jumlah karakter melebihi panjang teks, maka MID mengembalikan karakter hingga ujung teks. Lihat contoh no 4.

3. Jika awal karakter lebih kecil dari 1, maka MID mengembalikan nilai kesalahan (#VALUE!). Lihat contoh no 5.

4. Jika jumlah karakter negatif, maka MID mengembalikkan nilai kesalahan (#VALUE!). Lihat contoh nomor 6.