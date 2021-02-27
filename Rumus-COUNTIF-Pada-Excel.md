### Pengertian Fungsi COUNTIF Excel

Fungsi Countif adalah fungsi Excel yang digunakan untuk mencacah/menghitung jumlah sel berdasarkan pada syarat/kriteria tunggal. Jadi, rumus countif digunakan untuk menghitung jumlah sel pada sebuah range data yang memenuhi kriteria atau syarat tunggal yang kita tentukan.

Fungsi ini dapat digunakan sebagai rumus Excel untuk menghitung jumlah data yang sama, menghitung jumlah cell yang terisi, menghitung sel yang berisi teks tertentu, atau menghitung jumlah angka namun dengan kriteria tertentu, dan lain-lain.

### Cara Menggunakan Fungsi/Rumus COUNTIF Pada Excel

**Berikut adalah cara penulisan fungsi excel COUNTIF**

> **=COUNTIF(Range;Kriteria)**


**Keterangan:**

* **Range**: Merupakan sekelompok cell yang akan dihitung jumlah data nya.

* **Kriteria**: Dapat berupa angka, ekspresi logika, refrensi sel, atau string teks sebagai syarat atau kondisi sel yang akan dihitung.


### **Contoh:**

![](https://1.bp.blogspot.com/-Q6bN1f87rEQ/YDpWygplPdI/AAAAAAAABhI/tmvn2BQIb2sg3-ngo7UCNlvXX34mozSuACLcBGAsYHQ/s541/Screenshot_3.png)


**Berikut Penjelasannya:**

1. **=COUNTIF(C2:C8;80)** Rumus tersebut digunakan untuk menghitung jumlah cell pada range C2:C8 yang isinya bernilai 80.

2. **=COUNTIF(C2:C8;">80")** Rumus tersebut digunakan untuk menghitung jumlah cell pada range C2:C8 yang isinya bernilai lebih dari 80.

3. **=COUNTIF(C2:C8;"<80")** Rumus tersebut digunakan untuk menghitung jumlah cell pada range C2:C8 yang isinya bernilai kurang dari 80.

**Note:**

Saat menggunakan rumus Countif, kriteria teks atau kriteria apapun yang mencakup simbol ekspresi logika atau matematika harus disertakan dalam tanda kutip ganda ("..."). Jika kriteria adalah numerik, maka tanda kutip ganda tidak diperlukan.