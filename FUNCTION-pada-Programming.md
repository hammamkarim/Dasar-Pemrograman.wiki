# FUNCTION pada Programming

## Pengertian
Fungsi adalah suatu sub-program (program terbisah) dari main program yang berfungsi untuk memproses sebagian tugas dari main program. Dengan digunakannya fungsi dalam suatu pemrograman, akan memungkinkan program yang telah dibuat menjadi lebih terstruktur dan dapat mempersingkat waktu yang dibutuhkan dalam pengembangan perangkat lunak. Adapun beberapa keunggulan fungsi antara lain yaitu, fungsi dapat
membuat program yang rumit menjadi lebih sederhana, tidak perlu menulis kode yang sama berulang kali, dapat menggunakan kode yang telah dibuat dalam berbagai program yang berbeda, memecah program besar menjadi lebih kecil (memecah menjadi beberapa tahap), dan meningkatkan kemampuan pelacakan kesalahan. 

## Jenis Fungsi

### Built - In Function
Fungsi yang disediakan oleh bahasa pemrograman dan bisa langsung untuk digunakan tanpa harus dideklarasikan terlebih dahulu. Contoh : printf (bahasa C), alert (JavaScript), dll.

### User - Defined Function
Fungsi yang tidak tersedia pada bahasa pemrograman, sehingga perlu dibuat sediri oleh seorang programmer.

##  Contoh Cara Membuat Function dalam Bahasa C

### Code 1

````
# include <stdio.h>

// pendefinisian fungsi
tipeDataKembalian namaFuncton() 
{
    // program function
    // program function
    return nilai; // mengembalikan nilai dari fungsi
}

int main ()
{
    // jalankan function
    namaFuncton(); // memanggil function

    return 0; 
}
````
**Noted**
1. tipeDataKembalian berisi tipe data dari nilai yang akan dikembalikan.
2. Jika suatu fungsi tidak mengembalikan nilai, tipe data kembalian bisa diisi menjadi void, fungsi yang tidak mengembalikan nilai disebut prosedur.
3. Tanda kurung setelah namaFuncton berisi argumen / parameter

### Code 2

````
# include <stdio.h>

// pendefinisian fungsi
void hitung_luas_segitiga (int alas, int tinggi)
{
    float luas = (alas * tinggi) / 2.0;
    printf ("Luas segitiga adalah %.2f\n", luas);
}

int main()
{
    hitung_luas_segitiga(5,7); // memanggil fungsi dengan parameter 5 dan 7

    return 0;
}
````

**Noted**
1. Terkadang hasil sebuah fungsi perlu disimpan dalam sebuah variabel untuk kemudian diproses lebih lanjut, oleh karena itu kita pelu menambah perintah return di dalam function agar function tersebut bisa mengembalikan nilai.

### Code 3

````
tipeDataKembalian namaFunction (tipe_data parameter1, tipe_data parameter2) 
{
    // program function
    // program function
    return nilai; // mengembalikan nilai dari fungsi
}

int main ()
{
    // jalankan function
    namaFunction(argumen1, argumen2); // memanggil function

    return 0; 
}
````

**Noted**

1. **Parameter** adalah sebutan untuk nilai inputan fungsi pada saat fungsi itu didefinisikan
2. **Argumen** adalah sebutan untuk nilai inputan fungsi pada saat fungsi itu dipanggil

