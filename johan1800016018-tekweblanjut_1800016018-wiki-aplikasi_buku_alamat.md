**## Aplikasi Buku ALamat**

kita akkan membuat aplikasi buku alamat dengan mengunakan angular, jika ada pertanyaan kenapa angular ?
Angular adalah framework berbasis NodeJS untuk membangun sistem berorientasi klien yang dibuat oleh Google. Aplikasi yang dibuat menggunakan angular dapat di deploy ke berbagai macam perangkat (cross platform). Aplikasi yang dibuat menggunakan Angular dapat di distribusikan melalui website , Aplikasi Ekstensi Chrome, mobile (Android, iOS), dan juga desktop (Linux, Mac, Windows). _(sumber:http://labs.ruang-ekspresi.id/materi/codestory-buku-alamat-angular-codeigniter/#0)_
 
**A. buat sekema/flowchart aplikasi **.

![1d8645c628462c1c](https://user-images.githubusercontent.com/62320775/79335681-9e66ca00-7f4c-11ea-9a76-0ce7e17c510e.png)

nantinya aplikasi Buku alamat ini tersimpan dalam perangkat lokal dan dijalankan melalui aplikasi browser seperti (Chrome, Mozila, Safari).agar bisa mengakses aplikasi buku alamat aplikasi tersebut akan berkomunikasi dengan data yang tersedia pada server melalui aplikasi PHP. aplikasi buku alamat akan di bangun menggunakan angular **NodeJs** . angular mendukung sistem operasi linux, windows, Mac OS.  Panduan teknis untuk instalasi Angular dapat disimak melalui website resmi https://angular.io

**B. Mulaifolder buku-alamat**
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

**C. memasang Template**
Secara default Angular tidak menyedikan template yang memungkinkan bagi pengembang untuk membuat desain user interface dengan mudah. Angular hanya menyediakan arsitektur utama. Namun pengembang dapat menggabungkan sistem Angular dengan beberapa framework user interface seperti Material Desain, Bootstrap, Uikit, maupun Onsen. pada aplikasi buku alamat ini kita akan menggunakan framework UI yang dikembangkan oleh google.
Material desain dapat diakses melalui http://material.angular.io. 

![7ea1c5bf8b85fe36](https://user-images.githubusercontent.com/62320775/79337807-6c576700-7f50-11ea-9bfd-f9645126ce82.png)
Untuk mengintegrasikan MD kedalam project Angular tulis perintah berikut ini:** ng add @angular/material** pestikan anda sudah berada di folder project buku-alamat, matikan server dengan **ctrl+C** jika masih berjalan.

**-###  Menerapkan templete kedalam aplikasi**
**1. Memasukkan modul komponen Material Desain kedalam modul app.module.ts yang berguna untuk mengimpor materia**l desain. tulis kode berikut 

![image](https://user-images.githubusercontent.com/62320775/79475393-ced46400-8031-11ea-9e14-7fde2135cb92.png)

**2. Memasukkan komponen desain pada app.component.html**
kemudian hapus semua text yang ada di dalam app.component.html, dan tulis kode berikut ini.

![image](https://user-images.githubusercontent.com/62320775/79475841-6c2f9800-8032-11ea-99b7-d656a395b112.png)

![image](https://user-images.githubusercontent.com/62320775/79475976-a00abd80-8032-11ea-99d1-54684fae26e9.png)

Gambar di atas adalah hasil setelah melakukan dua langkah penerapan komponen desain.Dua langkah tersebut merupakan posedur umum untuk memasukkan komponen kedalam desain aplikasi yang akan dibuat. Selebihnya Anda dapat memasukkan komponen sesuai dengan kebutuhan dengan melihat referensi di situs resmi Material Desain untuk Angular (http://material.angular.io).

**3.Membuat Desain UI Aplikasi**
Pembuatan desain UI seperti tampilan diatas adalah menggunakan komponen-komponen pada Material Desain. Pada kasus ini kita belum menggunakan skema otentikasi. Artinya, pengguna tidak memerlukan login terlebih dahulu untuk dapat menggunakan aplikasi.

![image](https://user-images.githubusercontent.com/62320775/79476238-ee1fc100-8032-11ea-8151-9b58261b0cd2.png)

Alur aktivitas yang akan kita buat adalah sebagai berikut:

Pengguna menekan tombol Tambah Alamat untuk membuat alamat baru kemudian sistem membuka dialog yang berisi formulir data alamat.
Setiap daftar alamat berisi 3 menu yaitu DETAIL, EDIT, dan DELETE. Menu detail akan membuka dialog detail alamat. Menu Edit akan membuka dialog edit data. Menu delete akan membuka dialog konfirmasi penghapusan data.

**4. Membuat Toolbar**
Modul komponen toolbar sudah dimasukkan pada tahap sebelum ini. Sekarang kita akan tambahkan tombol Buat Alamat yang diletakkan pada sisi kanan Toolbar. Untuk membuatnya ikuti langkah berikut:
- Tambahkan CSS pada file **app.component.css** dengan kode berikut ini

![image](https://user-images.githubusercontent.com/62320775/79476647-71411700-8033-11ea-9b44-6c218cc16926.png)

- Tambahkan modul komponen Button pada app.module.ts

![image](https://user-images.githubusercontent.com/62320775/79476876-bc5b2a00-8033-11ea-8f88-5be255123311.png)

- Tambahkan button pada** app.component.html** didalam Toolbar

![image](https://user-images.githubusercontent.com/62320775/79477137-08a66a00-8034-11ea-8991-a73b31dfb6c2.png)

**5. Membuat Card Dafatar Alamat**
Card daftar alamat digunakan untuk menampilkan data alamat. Komponen yang dugunakan adalah Card, List, Icon, dan Button
- Memasukkan komponen Card, List, dan Icon kedalam **app.module.ts**

![image](https://user-images.githubusercontent.com/62320775/79477444-6935a700-8034-11ea-8143-fcf5a73aa337.png)

- Membuat desain card pada **app.component.html.** Gambar pada matListAvatar mengarah pada folder **src/assets.** Oleh sebab itu Anda perlu menambahkan gambar dengan nama avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat.

![image](https://user-images.githubusercontent.com/62320775/79477686-b1ed6000-8034-11ea-8ead-8284f6f24e70.png)

- Menambahkan CSS pada **app.component.css.** CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.

![image](https://user-images.githubusercontent.com/62320775/79477858-ea8d3980-8034-11ea-9843-7eb4ee104dce.png)

**6.Membuat List Menu**
List menu merupakan komponen Material Desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. Daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE. Untuk lebih detail, lihat referensi pada https://material.angular.io/components/menu/examples.

![image](https://user-images.githubusercontent.com/62320775/79478115-350eb600-8035-11ea-8aba-b7a5d7682e8b.png)

Desain yang akan dibuat adalah seperti pada gambar diatas. Tahap sebelumnya sudah memasukkan MatListModule kedalam app.module.ts. Maka untuk menambahkan menu pada list, kita tambahkan kode HTML pada file app.component.html yang sebelumnya sudah diberikan kode untuk menampilkan Card dan List. Tambahkan kode pada bagian berikut ini:

- Pada **app.module.ts**

![image](https://user-images.githubusercontent.com/62320775/79478277-69827200-8035-11ea-9df8-c16aa5c8dcc0.png)

- Pada **app.component.html**

![image](https://user-images.githubusercontent.com/62320775/79478509-b6664880-8035-11ea-8d48-468c3d7b13d3.png)

**- Membuat Dialog Tambah Alamat**
Aplikasi ini menggunakan MatDialog untuk menambahkan data baru. Tampilan dialog yang akan kita buat adalah seperti pada gambar berikut

![image](https://user-images.githubusercontent.com/62320775/79478743-f62d3000-8035-11ea-9505-6a270b7ab5d0.png)

Untuk menambahkan dialog ikuti langkah berikut:

- Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts

![image](https://user-images.githubusercontent.com/62320775/79478855-1d83fd00-8036-11ea-801e-10597e6f6f99.png)

Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut.

![tambah-alamat](https://user-images.githubusercontent.com/62320775/79479082-6cca2d80-8036-11ea-870e-abf8ffc2c80c.JPG)

Pastikan terminal sudah mengarah pada project Angular. Perintah diatas akan membuat beberapa file secara otomatis seperti tampak pada gambar diatas. kemudian tambah kan kode baru 

- pada a**pp.module.ts**

![image](https://user-images.githubusercontent.com/62320775/79479343-d3e7e200-8036-11ea-806a-8c275bf7b4f7.png)

Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut **EntryComponents **yang ada pada **app.module.ts.**

![image](https://user-images.githubusercontent.com/62320775/79479471-009bf980-8037-11ea-88c9-a27fc5617e52.png)

Membuat desain HTML untuk menambahkan alamat baru. Pada file **tambah-alamat/tambah-alamat.component.html** buatlah kode HTML berikut:

![image](https://user-images.githubusercontent.com/62320775/79479624-3f31b400-8037-11ea-87e7-dacc0d793b52.png)

Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file **app.component.ts.**

![image](https://user-images.githubusercontent.com/62320775/79479729-6a1c0800-8037-11ea-8f19-0345efe0d557.png)

Perintah diatas memanggil halaman **TambahAlamatComponent** yang ditampilkan dalam dialog.

Menambahkan trigger pada tombol **TAMBAH ALAMAT** yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi **buatAlamat()** yang sudah dibuat pada proses sebelum ini. Tambahkan perintah **(click)="tambahAlamat()"** pada file **app.component.html.**

![image](https://user-images.githubusercontent.com/62320775/79479869-96378900-8037-11ea-8e0a-3e6ce665a630.png)

Perintah **(click)="tambahAlamat()** adalah trigger untuk memanggil fungsi tambahAlamat() pada saat tombol **TAMBAH ALAMAT ** ditekan.

7. **Membuat Dialog Detail Alamat**

![image](https://user-images.githubusercontent.com/62320775/79480266-18c04880-8038-11ea-9795-704d15339a26.png)

Dialog detail alamat digunakan untuk menampilkan data alamat secara detail. Proses untuk membuat dialog detail alamat ini sama seperti saat membuat dialog tambah alamat. Perbedaannya hanyalah pada kode HTML pada dialog yang dibuat. Ikuti langkah berikut:

** ng generate component detail-alamat**

Tambahkan kode HTML berikut ini pada **detail-alamat.component.html:**

![image](https://user-images.githubusercontent.com/62320775/79480603-84a2b100-8038-11ea-8435-0206f8a73bb0.png)

Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file **app.module.ts**. (Lihat langkah serupa pada bagian sebelum ini). Tambahkan juga komponen DetailAlamatComponent pada **app.component.ts** dan buat juga fungsi untuk membuka dialog.

![image](https://user-images.githubusercontent.com/62320775/79480723-ae5bd800-8038-11ea-928e-64ea11afabff.png)

Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.

![image](https://user-images.githubusercontent.com/62320775/79480815-d0edf100-8038-11ea-9a18-356c6ba52032.png)

**8. Membuat Dialog Konfirmasi Hapus**

![image](https://user-images.githubusercontent.com/62320775/79480916-f975eb00-8038-11ea-9faa-39cc49011f29.png)

Konfirmasi diperlukan ketika pengguna akan menghapus data. Hal ini dilakukan untuk memastikan bahwa pengguna benar-benar akan menghapus data, bukan disebabkan karena ketidaksengajaan menekan tombol hapus data. Pada kasus ini kita akan membuat konfirmasi menggunaka MatDialog. Ikuti langkah berikut ini.

Pertama, membuat komponen **dialog-konfirmasi** menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.

**ng g c dialog-konfirmasi**

**Kedua, Menambahkan **DialogKonfirmasiComponent** pada atribut entryComponents pada file app.module.ts.Import** komponen **DialogKonfirmasiComponent** pada **app.component.ts **dan tambahkan fungsi untuk menampilkan dialog.

![image](https://user-images.githubusercontent.com/62320775/79481107-43f76780-8039-11ea-90e5-8ca633a057ea.png)

tambahkan kode HTML pada file **dialog-konfirmasi/dialog-konfirmasi.html**

![image](https://user-images.githubusercontent.com/62320775/79481246-6b4e3480-8039-11ea-9e96-0e39666d6ebf.png)

Keempat, menambahkan fungsi **konfirmasi()** pada **dialog-konfirmasi/dialog-konfirmasi.ts** untuk memberikan nilai true saat pengguna menekan tombol **Ya, Hapus!.**

![image](https://user-images.githubusercontent.com/62320775/79481368-9769b580-8039-11ea-9b19-c828625e74aa.png)

Kondisional** if(result == 'true')** pada tahap 4 adalah untuk mengeksekusi jika pengguna menyetujui konfirmasi penghapusan. Jika variabel result bernilai true maka hal itu berarti pengguna menyetujui penghapusan data. Buka console (Ctrl+Shift+i) pada browser untuk memastikan bahwa semua berjalan benar. Jika terdapat output Menghapus data saat tombol YA, Hapus! maka semua benar-benar sudah benar.

**9. Membuat Dialog Edit Data**
Dialog edit data para prinsipnya sama dengan dialog membuat data baru. Oleh sebab itu kita akan memanfaatkan desain UI membuat data baru untuk keperluan edit data. Langkah teknis untuk melakukan hal tersebut akan kita bahas secara spesifik pada bagian edit data. Oleh sebab itu, menu EDIT pada list alamat akan kita kerjakan pada tahap selanjutnya.
kemudian tambahkan fungsi **editAlamat(data)** , masukan kode berikut ini

![image](https://user-images.githubusercontent.com/62320775/79630143-174a6980-8179-11ea-8346-6270e516ca08.png)

**19.  Komunikasi Angular dengan Server**
Angular merupakan framework yang berorientasi pada perangkat klien seperti browser. Aplikasi angular dapat berjalan tanpa server, meskipun dapat juga berjalan pada server. Namun jika aplikasi yang kita buat memerlukan kemampuan untuk penyimpanan data secara online maka data-data tersebut harus tersedia pada server.

Angular menyediakan modul agar aplikasi dapat berkomunikasi dengan server melalui HTTP. Kali ini kita akan membuat koneksi sederhana antara aplikasi Angular dengan server yang akan kita buat menggunakan PHP

**11. Membuat API Dengan KodeIgniter**
Pada tahap ini saya asumsikan Anda sudah memiliki Apache web service. Jika aplikasi tersebut belum terpasang pada perangkat Anda maka Anda dapat menggunakan aplikasi XAMPP yang dapat membantu Anda membuat web service dengan mudah. Bacalah panduan https://www.niagahoster.co.id/blog/cara-instal-xampp/ jika membutuhkan.

API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim. (Lihat skema aplikasi pada bagian awal)

- **Instalasi Codeigniter**
kita akan menggunakan API dari KodeIgniter. hal ini dipilih karena untuk memangkas beberapa proses yang harus dibangun jika menggunakan PHP yang dibangun dari awal. sebelumnya anda harus memiliki XAMPP. kemdudian instal aplikasi kodeIgniter anda dapat mendownloadnya disini https://github.com/faridsurya/restapi_codeigniter3. ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP, ubah nama folder ekstraksi menjadi** rest-api**





























