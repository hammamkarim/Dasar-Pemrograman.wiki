# Variabel dan Tipe Data dalam Pemrograman
***

## Variabel
Variabel adalah simbol yang digunakan untuk menyimpan suatu nilai / data sehingga nilai tersebut dapat diakses, dimanipulasi, dan digunakan dalam program.

### Vairabel dalam bahasa C
Dalam bahasa C syntax penulisan variabelnya adalah : `jenisTipedata namaVariabel`

````
int berat; // Variabel bernama berat dengan tipe data integer
int tinggi = 178; // Variabel bernama tinggi dengan tipe data integer dan bernilai 178
berat = 75; // assigment / pengisian sebuah variabel

printf("berat badan saya adalah %i kg dan tinggi %i cm", berat, tinggi); // mencetak variabel ke layar
````

**- Aturan Penamaan Variabel dalam Bahasa C**
1. Nama variabel tidak boleh didahului dengan simbol/angka
2. Nama variabel tidak boleh menggunakan kata kunci yang sudah ada pada bahasa C (if, int, void, dll).
3. Huruf besar dan huruf kecil berbeda.
4. Tidak boleh menggunakan spasi dalam penulisan nama variabel.

### Variabel dalam Bahasa PHP
Format penulisan variabel dalam bahasa PHP adalah `$namaVariabel`

````
$nama_depan;
$umur;
$alamat;

$nama = "Agus";
$umur = 20;
$x = false; // bernilai boolean

echo $nama; // mencetaak nilai yang ada di dalam variabel nama
````

Dalam bahasa PHP tipe data tidak perlu didefinisikan dan untuk aturan penulisan variabelnya kurang lebih sama dengan bahasa C.

## Tipe Data
Tipe Data adalah jenis nilai yang akan disimpan ke dalam variabel. Setiap nilai yang digunakan dalam pemrograman memiliki tipe data tertentu yang menentukan jenis operasi yang dapat dilakukan terhadap nilai tersebut.

### Jenis Tipe Data

**- Tipe Data Dasar / Primitive**

Adalah tipe data yang disediakan oleh bahasa pemrograman untuk merepresentasikan nilai dasar atau sederhana, seperti bilangan bulat, bilangan desimal, karakter, atau nilai kebenaran (boolean). Tipe data dasar ini merupakan fondasi dari tipe data yang lebih kompleks atau tipe data struktural dalam bahasa pemrograman. Mereka digunakan untuk mendefinisikan variabel dan menyimpan nilai dasar. 

contoh : int (integer {bilangan bulat}), float (bilangan pecahan), char (karakter {a,b,c}), string (kumpulan karakter/kalimat {halo, apa kabar ?}), boolean (nilai kebenaran true/false).

**- Tipe Dara Bentukan / Majemuk**

Adalah tipe data yang digunakan untuk mengelompokkan beberapa nilai dasar / tipe data dasar ke dalam satu unit yang lebih besar. Tipe data ini memungkinkan untuk membuat struktur data yang kompleks dan beragam yang mencakup berbagai jenis data. Contohnya adalah array, array adalah tipe data yang didalamnya kita bisa menyimpan banyak nilai  sekaligus. urutan masing masing data/nilai dalam array dinamakan indeks.

Array dalam bahasa C :
`int angka [] = {1, 2, 3, 4, 5};`

Array dalam bahasa PHP :
`$hewan ["kucing", "kambing", "sapi"];`

array dalam bahasa C isinya harus nilai dengan tipe data yang sama, sedangkan di PHP boleh berbeda untuk tipe datanya. 





