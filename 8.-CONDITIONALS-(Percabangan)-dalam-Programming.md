# CONDITIONALS (Percabangan) dalam Programming
***

## Pengertian
Percabfangan adalah aliran yang mengontrol kode program berdasarkan pengujian pernyataan bersyarat. Pernyataan bersyarat dapat berupa fungsi, operator matematika, dan operator logika. Percabangan bisa dilakukan dengan menggunakan syntax if, if else, dan switch. Percabangan digunakan untuk membuat program yang hanya akan berjalan jika kondisi terpenuhi. Disisi lain pengkondisian adalah sebuah instruksi dalam pemrograman untuk menjalankan suatu baris program dengan kondisi tertentu

## Contoh Implementasi Percabangan Pada Python

### Code 1

````
if True: # jika kondisi bernilai true program di bawah akan dijalankan
    print("baris program akan dijalankan jika bernilai benar")
if False: # jika kondisi bernilai false program di bawah akan dijalankan
    print("baris program akan dijalankan jika bernilai salah")

# program akan selalu dijalankan karena tidak termasuk kedalam struktur pengkondisian
print("baris program akan selalu dijalankan")
````

**OUTPUT**

````
baris program akan dijalankan jika bernilai benar
baris program akan selalu dijalankan
````

### Code 2

````
if 10 > 5: # pengkondisian program yang hanya akan berjalan jika 10 lebih besar dari 5
    print ("Nilai 10 lebih besar dari 5")

if 15 < 10: # program tidak akan berjalan karena pengkondisian bernilai salah
    print ("Nilai 10 lebih besar dari 15")
````

**OUTPUT**
````
Nilai 10 lebih besar dari 5
````

### Code 3

````
nilai = 40 # inisialisasi variabel nilai dengan value = 40

if nilai > 50 : 
    print ("selamat, anda dinyatakan lulus")
else: # kondisi else akan otomatis berjalan jika kondisi bernilai false
    print ("Nice try")
````

**OUTPUT**

````
Nice try
````

### Code 4

````
nilai = 82

if nilai > 85 : 
    print ("Nilai anda adalah A")
elif nilai <= 85 and nilai > 70 :
    print ("Nilai anda adalah B")
else :
    print ("Anda harus remidial")
````

**OUTPUT**

````
Nilai anda adalah B
````

### Note
Dalam bahasa pemrograman python tidak ada yang namanya pengkondisian switch

