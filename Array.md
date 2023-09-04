# Array
***


## Pengertian
Array merupakan struktur data untuk menyimpan sekumpulan data dalam satu tempat. Setiap data dalam array memiliki sebuah indeks yang dimulai dari 0. Array digunakan untuk menyimpan data-data yang diinputkan ke dalam memori komputer, jadi array bisa digunakan untuk menyimpan sejumlah data dengan tipe data yang sama. Sebagai contoh ketika ingin menyimpan data bilangan bulat dari 1 sampai 100, apabila tidak menggunakan array data tersebut akan disimpan ke dalam 100 nama variabel yang berbeda, akan tetapi jika menggunakan array data tersebut akan disimpan ke dalam 1 nama variabel array.

## Tahap Membuat array
1. Mendeklarasikan Variabel Array
2. Membuat Array beserta Ukurannya
3. Memberikan Nilai pada Setiap Elemen Array

Pembuatan ketiga langkah tersebut bisa dikombinasikan dalam satu statement atau bisa dipisah.

## Implementasi dalam Bahasa C

### Code 1
````
#include <stdio.h>

int main()
{
    int Array[5] = {1, 2, 3, 4, 5}; // inisialisai array dengan tipe data integer yang dapat menampung 5 elemen

    printf("Nilai elemen pertama = %d", Array[0]); // mencetak nilai array indeks pertama
    printf("\nNilai elemen kedua = %d", Array[1]); // mencetak nilai array indeks kedua

    printf("\nSeluruh data array :"); // menceteka seluruh elemen array.
    for (int i = 0; i < 5; i++)
    {
        printf(" %d ", Array[i]);
    }

    Array[0] = 10; // merubah nilai array indeks pertama menjadi 10
    Array[1] = 20; // merubah nilai array indeks kedua menjadi 20

    printf("\n\nNilai elemen pertama setelah diubah = %d", Array[0]); // mencetak nilai array indeks pertama
    printf("\nNilai elemen kedua setelah diubah = %d", Array[1]);     // mencetak nilai array indeks kedua

    // menceteka seluruh elemen array stelah diubah
    printf("\nSeluruh data array setelah diubah :");
    for (int i = 0; i < 5; i++)
    {
        printf(" %d ", Array[i]);
    }
}
````

**OUTPUT**

````
Nilai elemen pertama = 1
Nilai elemen kedua = 2
Seluruh data array : 1  2  3  4  5 

Nilai elemen pertama setelah diubah = 10
Nilai elemen kedua setelah diubah = 20
Seluruh data array setelah diubah : 10  20  3  4  5 
````

### Code 2

````
#include <stdio.h>
#include <string.h>

int main()
{
    char string[3][20] = {"Halo", "Selamat", "Pagi"}; // inisialisai array dengan panjang 3 elemen dan 20 karakter

    int panjang_array = sizeof(string) / sizeof(string[0]); // menghitung jumlah elemen array

    // mencetak keseluruhan data array
    for (int i = 0; i < panjang_array; i++)
    {
        printf("%s ", string[i]);
    }

    strcpy(string[2], "Siang"); //  mengubah data array indeks 2

    printf("\n");
    
    // mencetak keseluruhan data array setelah diubah
    for (int i = 0; i < panjang_array; i++)
    {
        printf("%s ", string[i]);
    }
    
}
````

**OUTPUT**

````
Halo Selamat Pagi 
Halo Selamat Siang 
````

## Array Multi Dimensi
Array multi dimensi adalah array yang memiliki lebih dari satu dimensi / array dalam array.

![image](https://github.com/hammamkarim/Dasar-Pemrograman/assets/114963944/9259cea6-d272-4ee0-91b9-13e07fee62d0)

### Code 3

````
# include <stdio.h>

int main ()
{
    // inisilisasi array 2 dimensi 3 baris 3 kolom
    int arr[3][3] = 
    {
        {1, 2, 3},
        {4, 5, 6},
        {7, 8, 9}
    };

    printf("Seluruh data array 2 dimensi :\n");

    for (int i = 0; i < 3; i++)
    {
        for (int j = 0; j < 3; j++)
        {
            printf("%d\t", arr[i][j]);
        }
        printf("\n");
    }
    
}
````

**OUTPUT**

````
Seluruh data array 2 dimensi :
1       2       3
4       5       6
7       8       9
````

### Code 4
````
# include <stdio.h>
# include <string.h>

int main()
{
    // inisialisasi array, panajng baris = 3, panjang kolom = 3, max 50 karakter
    char mahasiswa[3][3][50] = {
        {"Agus", "12345", "INFORMATIKA"},
        {"Eko", "6789", "Sistem Informasi"},
        {"Bambang", "54321", "Teknik ELektro"}
    };
    
    // menghitung jumlah baris dan kolom array 2 dimensi
    int panjang_baris = sizeof(mahasiswa) / sizeof(mahasiswa[0]); // menghitung panjang baris
    int panjang_kolom = sizeof(mahasiswa[0]) / sizeof(mahasiswa[0][0]); // menghitung panjang kolom

    // menccetak arraay
    printf("Data Mahasiswa :\n");
    for (int i = 0; i < panjang_baris; i++) // for untuk baris
    {
        for (int j = 0; j < panjang_kolom; j++) // for untuk kolom
        {
            printf("%s\t\t", mahasiswa[i][j]); // mencetak seluruh aadata array
        }
        printf("\n"); // enter
    }
    
}
````

**OUTPUT**

````
Agus            12345           INFORMATIKA
Eko             6789            Sistem Informasi
Bambang         54321           Teknik ELektro
````
