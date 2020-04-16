## **# Aplikasi Buku Alamat**

kita akkan membuat aplikasi buku alamat dengan mengunakan angular, jika ada pertanyaan kenapa angular ?
Angular adalah framework berbasis NodeJS untuk membangun sistem berorientasi klien yang dibuat oleh Google. Aplikasi yang dibuat menggunakan angular dapat di deploy ke berbagai macam perangkat (cross platform). Aplikasi yang dibuat menggunakan Angular dapat di distribusikan melalui website , Aplikasi Ekstensi Chrome, mobile (Android, iOS), dan juga desktop (Linux, Mac, Windows). _(sumber:http://labs.ruang-ekspresi.id/materi/codestory-buku-alamat-angular-codeigniter/#0)_
 
1. buat sekema/flowchart aplikasi yang akan kita buat, sekema aplikasi buku alamat sebagai berikut ini!

![1d8645c628462c1c](https://user-images.githubusercontent.com/62320775/79335681-9e66ca00-7f4c-11ea-9a76-0ce7e17c510e.png)

nantinya aplikasi Buku alamat ini tersimpan dalam perangkat lokal dan dijalankan melalui aplikasi browser seperti (Chrome, Mozila, Safari).agar bisa mengakses aplikasi buku alamat aplikasi tersebut akan berkomunikasi dengan data yang tersedia pada server melalui aplikasi PHP. aplikasi buku alamat akan di bangun menggunakan angular **NodeJs** . angular mendukung sistem operasi linux, windows, Mac OS.  Panduan teknis untuk instalasi Angular dapat disimak melalui website resmi https://angular.io

2. Mulaifolder buku-alamat
untuk membuat project angular gunakan CMD angular untuk membuat folder buku alamat, dengan perintah **ng new buku-alamat**
maka akan muncul pertanyaan **Would you like to add Angular routing? (y/N** tekan Y kemudian **Which stylesheet format would you like to use?** pilih **CSS** untuk membuat pengaturan style desain menggunakan CSS, tunggu hingga proses selesai, proses ini akan menghasilkan folder buku-alamat arahkan teriminal ke dalam folder buku-alamat dengan perintah **cd buku-alamat** kemudian ** ng serve** Tanda proses ini berhasil adalah munculnya informasi **Compiled successfully** 

![ng buku-alamat](https://user-images.githubusercontent.com/62320775/79335285-f5b86a80-7f4b-11ea-9d4b-85ee046a7c86.JPG)

Buka browser Anda dan arahkan ke alamat **localhost:4200.** Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200.

![f5dcf44cc7e7135f](https://user-images.githubusercontent.com/62320775/79337210-4bdadd00-7f4f-11ea-9077-9d546064efdc.png)

 Gambar diatas adalah aplikasi Angular yang berhasil Anda buat. Sekarang kita akan mulai membangun aplikasi Buku Alamat.Sebelum memulai lebih lanjut untuk membuat aplikasi, terlebih dahulu kita pahami struktur file pada Angular. Struktur file pada Angular adalah sebagai berikut:
+ e2e
+ node_modules
+ src
  + app
    - app-routing-module.ts
    - app.component.css
    - app.component.html
    - app.component.spec.ts
    - app.component.ts
    - app.module.ts
  + assets
  + environments
* **app-routing-module.ts** untuk mengatur navigasi.
* **app.component.css** untuk membuat style desain user interface
* **app.component.html** untuk membuat desain user interface.
* **app.component.spec.ts**
* **app.component.ts** untuk menuliskan perintah-perintah program termasuk algoritma.
* **app.module.ts** file utama aplikasi untuk mengatur library-libary yang digunakan termasuk mengatur routing dan component yang digunakan.

3. memasang Template
Secara default Angular tidak menyedikan template yang memungkinkan bagi pengembang untuk membuat desain user interface dengan mudah. Angular hanya menyediakan arsitektur utama. Namun pengembang dapat menggabungkan sistem Angular dengan beberapa framework user interface seperti Material Desain, Bootstrap, Uikit, maupun Onsen. pada aplikasi buku alamat ini kita akan menggunakan framework UI yang dikembangkan oleh google.
Material desain dapat diakses melalui http://material.angular.io. 

![7ea1c5bf8b85fe36](https://user-images.githubusercontent.com/62320775/79337807-6c576700-7f50-11ea-9bfd-f9645126ce82.png)
Untuk mengintegrasikan MD kedalam project Angular tulis perintah berikut ini:** ng add @angular/material** pestikan anda sudah berada di folder project buku-alamat, matikan server dengan **ctrl+C** jika masih berjalan.

**- Menerapkan templete kedalam aplikasi**
1. Memasukkan modul komponen Material Desain kedalam modul app.module.ts yang berguna untuk mengimpor material desain. tulis kode berikut 



2. Memasukkan komponen desain pada app.component.html
kemudian hapus semua text yang ada di dalam app.component.html, dan tulis kode berikut ini.








