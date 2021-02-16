## VLOOKUP
Fungsi VLOOKUP digunakan untuk menampilkan data dari sebuah tabel yang disusun dalam format vertikal. Bentuk penulisan fungsinya yaitu:

**=VLOOKUP(lookup_value, tabel_array, col_index_num)** atau bisa juga dibaca

**= VLOOKUP(nilai kunci, letak table, nomor kolom)**.

## HLOOKUP
Fungsi HLOOKUP digunakan untuk menampilkan data dari sebuah tabel yang disusun dalam format horizontal. Bentuk penulisan fungsinya yaitu:

**=HLOOKUP (lookup_value, tabel_array, row_index_num)** atau bisa juga dibaca

**=HLOOKUP (nilai kunci, letak table, nomor baris)**.


**Contoh soal VLOOKUP dan HLOOKUP**

![](https://1.bp.blogspot.com/-bazqBGKX9H8/YCp7kR-Zf8I/AAAAAAAABYc/wn1Jo1z0pkwONlNqhUSmx31iHR2TasSkQCLcBGAsYHQ/s863/Screenshot_13.png)


**1. Menghitung Gaji Pokok**

Untuk menghitung gaji pokok gunakan fungsi vlookup di sel D5. Setelah mengisi formula disel D5, copy formula atau drag hingga sel D9. Bentuk penulisan fungsinya sama dengan yang telah dijelaskan sebelumnya, yaitu =VLOOKUP (lookup_value, table_array, col_index_num).

Perlu diketahui:

* lookup_value, diisi dengan nilai sebagai dasar (nilai kunci) pembacaan tabel data.

*  Table_array, merupakan range data yang disusun tegak atau vertikal yang berfungsi sebagai tabel bantu yang akan dibaca.

*  Col_index_num, nomor urut kolom untuk pembacaan tabel yang dimulai dari kolom paling kiri.

Berikut contoh perhitungan dan rumus yang digunakan dalam menghitung gaji pokok, seperti pada tabel dibawah ini:

![](https://1.bp.blogspot.com/--vzigTcoM4c/YCqAet-4rCI/AAAAAAAABYo/y4TLZgACovwkz_qM0LtKC3USV8iQb_5gwCLcBGAsYHQ/s857/Screenshot_1.png)


**2. Menghitung Tunjangan**

Untuk menghitung tunjangan gunakan fungsi VLOOKUP di sel E5. Setelah mengisi formula di sel E5, copy formula atau drag hingga sel E9.

Berikut contoh perhitungan dan rumus yang digunakan dalam menghitung tunjangan, seperti pada tabel dibawah ini:

![](https://1.bp.blogspot.com/-rIM3gNCx2D8/YCqB9EuKsAI/AAAAAAAABY0/Whc_3dxgJSgGc6HUoZv9umM3LX7UanvcgCLcBGAsYHQ/s855/Screenshot_2.png)


**3. Menghitung Transportasi**

Gunakan fungsi VLOOKUP di sel F5. Setelah mengisi formula di sel F5, copy formula atau drag hingga sel F9.

Berikut contoh perhitungan dan rumus yang digunakan dalam menghitung biaya transportasi, seperti pada tabel dibawah ini:

![](https://1.bp.blogspot.com/-FPLDKt5diQ8/YCqEYOEDjgI/AAAAAAAABZA/07WzJDaqrmMiqcgLquyD0dyN19NtZ2RFwCLcBGAsYHQ/s853/Screenshot_3.png)


**4. Menghitung Total Gaji**

Untuk menghitung gaji gunakan fungsi SUM di sel G5, penulisan rumusnya =SUM(D5:F5). Setelah mengisi formula di sel G5, copy formula atau drag hingga sel G9. Atau bisa juga dengan langsung menjumlahkannya di sel G5 menjadi seperti ini: =D5+E5+F5, kemudian copy ke bawah.

Berikut contoh perhitungan dan rumus yang digunakan dalam menghitung total gaji, seperti pada tabel dibawah ini:

![](https://1.bp.blogspot.com/-9YFQ3fJcLys/YCqHJTZzc3I/AAAAAAAABZM/0BhrlMvyp880cM8bc948DS5a0Uq7FuO_QCLcBGAsYHQ/s857/Screenshot_4.png)


**5. Menghitung Pajak**

Untuk menghitung pajak gunakan fungsi HLOOKUP di sel H5, copy formula atau drag hingga sel H9.

Berikut contoh perhitungan dan rumus yang digunakan dalam menghitung pajak seperti pada tabel dibawah ini:

![](https://1.bp.blogspot.com/-ImZrDZkO5b0/YCqH6n0XZCI/AAAAAAAABZU/ov1snvRV8q0zULU-QI94dOVvbCH2f0EcACLcBGAsYHQ/s874/Screenshot_5.png)


**6. Menghitung Gaji Bersih**

Gunakan fungsi SUM di sel I5 seperti ini =sum(G5-H5), copy formula atau drag hingga sel I9. Atau bisa juga menggunakan perintah =G5-H5, kemudian copy atau drag ke bawah sampai sel I9.

Berikut contoh perhitungan dan rumus yang digunakan dalam menghitung gaji bersih, seperti pada tabel dibawah ini:

![](https://1.bp.blogspot.com/-QPCrAWxzG-M/YCqJWsN292I/AAAAAAAABZg/K-2GSneVRdQSLtKPknNezXr3bPE2Oa2BQCLcBGAsYHQ/s859/Screenshot_6.png)


**7. Menghitung Total Dari Keseluruhan Bagian**

Untuk menghitung total masing-masing bagian yang telah dikerjakan sebelumnya, gunakan fungsi SUM pada sel D10.

Berikut contoh perhitungan dan rumus yang digunakan untuk menghitung total keseluruhan masing-masing bagian yang telah dikerjakan sebelumnya, seperti pada tabel dibawah ini:

![](https://1.bp.blogspot.com/-qZu5qk1Nqtw/YCqKYuIWXGI/AAAAAAAABZs/6MW0-Kv4GOcAWvnKB-VfT6zaLR2Hs1HqACLcBGAsYHQ/s858/Screenshot_7.png)


**Berikut merupakan hasil perhitungan dari keseluruhannya.**

![](https://1.bp.blogspot.com/-hw_3Mc2t-6Q/YCqKtHg5gHI/AAAAAAAABZ0/77VI0YCnmiY_lqX-ahalmG7ZxYhHjsQWQCLcBGAsYHQ/s860/Screenshot_8.png)


## Create Chart

1.Pertama-tama **drag** terlebih dahulu **dari sel B3 hingga I10**, Setelah itu **buka tools insert**, kemudian **pilih icon Recomended Chart**.

![](https://1.bp.blogspot.com/-LSnp-uQQ6So/YCqMbqUnZFI/AAAAAAAABaA/7hx76caXesoMOmmsq9vR3Ppu69U9y7IkgCLcBGAsYHQ/s888/Screenshot_9.png)


2. **Pilihlah chart** yang ingin kalian gunakan, jika sudah **klik ok**.

![](https://1.bp.blogspot.com/-DD2K5eKHyrg/YCqNBOdb0sI/AAAAAAAABaI/bOQxtCIk774FvpNH8wAqQRLxYTdU2o1RACLcBGAsYHQ/s629/Screenshot_10.png)


3. Jika ingin **mengganti design pada chart** sesuai dengan yang kalian inginkan, kalian bisa memilihnya pada **tools design**.

![](https://1.bp.blogspot.com/-2e_6ttwR18s/YCqNjh3LE8I/AAAAAAAABaU/gXQdGTLZywcy69uOUaiG3jrUIvV8BHClwCLcBGAsYHQ/s910/Screenshot_11.png)


4. Seperti inilah hasilnya.

![](https://1.bp.blogspot.com/-myE44yCtxSI/YCqNxq0RO8I/AAAAAAAABaY/srJED8YULOkcvfpZek95PX3X8DnBpLPzACLcBGAsYHQ/s1346/Screenshot_12.png)










