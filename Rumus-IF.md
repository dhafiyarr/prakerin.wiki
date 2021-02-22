## Rumus IF

Fungsi IF atau Rumus IF adalah salah satu fungsi excel dalam kategori atau kelompok logical yang sering digunakan untuk melakukan uji logika tertentu pada rumus microsoft excel.

Rumus Excel IF akan menghasilkan sebuah nilai tertentu jika kondisi yang kita tentukan untuk di evaluasi terpenuhi (TRUE) dan akan menghasilkan nilai lainnya apabila uji logika atau kondisi itu tidak terpenuhi (FALSE).

## IF Bertingkat

Rumus IF bertingkat adalah rumus dengan menggunaakan IF Excel sebagai argument dari rumus IF lainnya.

Contoh penggunaan rumus IF bertingkat:

* Jika rata-rata nilai siswa lebih dari 89, maka keterangan predikat A.
* Jika rata-rata nilai siswa lebih dari 79, maka keterangan predikat B.
* Jika rata-rata nilai siswa lebih dari 69, maka keterangan predikat C.
* Jika rata-rata nilai siswa lebih dari 59, maka keterangan predikat D.
* Jika rata-rata nilai siswa kurang dari 59, maka keterangan predikat E.

![](https://1.bp.blogspot.com/-wl-6VlwHNQ0/YDN6H4LWkdI/AAAAAAAABcI/vxDhDCRYnmckZ08MsoO8V4258xDgVHH8ACLcBGAsYHQ/s1336/Screenshot_1.png)


Masukkanlah rumus **=if(J5>=0;IF<J5<=59,"E";IF(J5<=69;"D";IF(J5<=79;"C";IF(J5<=89;"B";IF(J5<=100;"A"))))))**, jika sudah lakukan drag dari sel k5 hingga k15.

Berikut contoh perhitungan dan bentuk penulisan rumus nya, seperti pada tabel dibawah ini:

![](https://1.bp.blogspot.com/-ZnrZoaolnTM/YDN6ujAPm_I/AAAAAAAABcQ/_BjkkO2EfP8cg57WrcRoXM5v8N0LAjHLgCLcBGAsYHQ/s1335/Screenshot_2.png)


Berikut hasilnya.

![](https://1.bp.blogspot.com/-GT4qk77b4MY/YDN9MiqCuLI/AAAAAAAABcc/tEpRJVqYSLoRgP0Mmr5AUWOJhmyjpjzSQCLcBGAsYHQ/s1339/Screenshot_3.png)


## IF Ganda / Multi

Rumus IF ganda/multi adalah jenis rumus logika IF yang terdiri dari 2 atau lebih IF dalam penulisan rumus.

Note:

1. Penggunaan rumus excel IF ganda harus ditutup dengan tanda kurung.
2. Tanda kurung harus disesuaikan dengan jumlah IF yang ditulis dalam rumus.
3. Penggunaan rumus IF ganda bisa dioperasikan sampai 8 IF (8 syarat 9 pilihan).
4. Jika data yang dimasukkan berupa teks maka harus ditulis diantara tanda kutip.


Contoh penggunaan rumus IF ganda:

- Jika rata-rata nilai siswa lebih dari 79, maka keterangan predikat baik.
- Jika rata-rata nilai siswa lebih dari 70, maka keterangan predikat cukup.
- jika rata-rata nilai siswa kurang dari 70, maka keterangan predikat kurang.

![](https://1.bp.blogspot.com/-2sUdA9JHsvU/YDN-dcI6bQI/AAAAAAAABco/3fo_j15R9HYL65GpxlefU8l_dG7BberHgCLcBGAsYHQ/s1332/Screenshot_4.png)


Masukkan rumus **=IF(J5>79;"BAIK";IF(J5>=70;"CUKUP";"KURANG"))**, Jika sudah lakukan drag dari sel L5 hingga L15.

Berikut contoh perhitungan dan bentuk penulisan rumus nya, seperti pada tabel dibawah ini:

![](https://1.bp.blogspot.com/-NDxT7_TpTtc/YDN-ub9XJGI/AAAAAAAABcw/eyKiW81ftvUDxQcvWUdZjZF2JVOKMilVQCLcBGAsYHQ/s1326/Screenshot_5.png)


Berikut hasilnya.

![](https://1.bp.blogspot.com/-iX4QuaWMeYQ/YDN_YZdPiUI/AAAAAAAABc8/VhdSyWNEwfkXq0KQXnfiXOuRbCFUI_UCwCLcBGAsYHQ/s1328/Screenshot_7.png)

