#  Control FLow atau alur kendali (Loop  atau Pengulangan)
***

Secara umum baris kode yang telah dibuat pada sebuah program dibaca dari baris yang paling atas sampai baris yang paling bawah. Dengan menggunakan **control flow / alur kendali**kita bisa mengatur proses pembacaan alur kode yang telah dibuat sehingga dimungkinkan untuk tidak selalu dijalankan secara berurutan dari atas ke bawah. Terdapat 2 jenis alur kendali yaitu **loop / pengulangan** dan **conditional / percabangan**. 

## Loop
Loop merubahakan sebuah proses yang dilakukan secara berulang-ulang. Proses loop berguna ketika ingin membuat sebuah perintah yang perlu dijalankan secara berulang ulang, hal ini sangat bertmanfaat karena kita tidak perlu menulis sejumlah sintaks secara berulang-ulang. Looping perlu diterapkan kedalam pemrograman karena loop dapat meningkatkan efisiensi dalam program yang telah dibuat sebab baris program menjadi lebih sedikit.

### Cara Menggunakan Loop

**- For**

For digunakan ketika sudah mengetahui berapa kali perulangan harus dijalankan. Inisialisasi variabel kontrol loop dan memperbarui nilainya secara otomatis dengan setiap iterasi. Loop sangat cocok digunakan untuk situasi ketika ingin mengulangi suatu tugas dengan jumlah iterasi yang jelas.

````
// program mencetak hello world 10 kali dalam bahasa C

#include <stdio.h>
int main()
{
int i;
for (i = 1; i <= 10; i++) // didalam for ada 3 buah aturan, i = 1;(kondisi awal), i <= 10; (kapan loop berhenti), i++ (increament)
{
// selama nilai i <= 10 lakukan apapun yang ada di dalam kurung kurawal
printf("hello word %d-kali \n", i); 
}
return 0;
}
````


**- While**

While digunakan ketika ingin menjalankan perulangan selama kondisi tertentu bernilai benar. Perlu menginisialisasi variabel kontrol sebelum loop, dan diharuskan untuk mengupdate variabel tersebut dalam blok kode loop. Cara ini lebih flexibel karena perulangan akan berhenti jika kodsi bernilai salah. Stop condition akan di cek sebelum melakukan proses loop.

````
// mencetak hello world 10 kali

#include <stdio.h>
int main()
{
int i = 1; // nilai inisilisasi disimpan di luar while
while (i <= 10) // sela i < 10 jalankan perintah
{
printf("hello world %d-kali \n", i);
i++; // proses increament berada di akhir dari while
}
return 0;
}
````
