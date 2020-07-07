
Pada tugas ini di tugaskan untuk membuat Form Login dengan menggunakan Codeigniter 4 dan PHP versi 7. Pertama download terlebih dahulu Framework CI4. Setelah selesai download Framework CI4, silahkan di cek versi PHP yang ada pada laptop. Karena untuk Framework CI4 itu memerlukan versi php 7.2 keatas. Untuk memastikannya kita cek menggunakan cmd dengan perintah sebagai berikut : 

<img width="365" alt="1 ge" src="https://user-images.githubusercontent.com/62318676/86528070-ec95c480-bece-11ea-88a3-27b618cd80f8.PNG">


Setelah mengetahui versi php dalam laptop, kemudian extrak file Framework yang sudah di download tadi. Lalu copy ke dalam folder htdoc yang berada di dalam folder Xampp seperti berikut ini :

![3](https://user-images.githubusercontent.com/62318676/86754683-46cb8c80-c06b-11ea-90f5-427e87f4e21d.png)

Kemudian mengetes framework menggunakan perintah  localhost/SistemLogin/ untuk melihat tampilan awal dalam framework CI4. Kemudian pilih folder public hingga muncul tampilan Seperti berikut ini :

![2 2](https://user-images.githubusercontent.com/62318676/86754222-eccac700-c06a-11ea-9cc7-edda9bfaae94.png)

Setelah itu masih di folder Config, pilih database.php . Lalu akan muncul tampilan seperti berikut ini, nah disini kita isi beberapa data 
1. username = ‘root’ 
2. database = ’sistem_login’ > nama database 
Seperti berikut ini :

![3](https://user-images.githubusercontent.com/62318676/86780346-dd597700-c086-11ea-9684-ec09f510101f.png)



Selanjutnya kita mempersiapkan database. Kita buat database dengan nama sistem_login Kemudian kita buat juga tabel dengan nama user.

Input variabel apa saja yang diperlukan nanti dalam proses pembuatan login form. 
1. firstname, 
2. lastname, 
3. email(primarykey), 
4.password, 
5. date_created, 
6. date_update 
lalu isi seperti berikut ini :

![DATABASE](https://user-images.githubusercontent.com/62318676/86779203-7d160580-c085-11ea-922a-8783dd7555b2.png)

Buka teks editor, disini saya menggunakan visual studio code. Kemudian buka folder SistemLogin tadi hingga muncul di bagian kiri folder SistemLogin seperti berikut ini :

<img width="77" alt="1" src="https://user-images.githubusercontent.com/62318676/86779797-2826bf00-c086-11ea-9eda-538f370642d8.PNG">

Klik folder SistemLogin kemudian pilih folder app, pilih lagi folder Config. Lalu buka App.php hingga muncul seperti berikut ini. Jika sudah pilih line 24, kemudian ubah yang ada di (“”). Scroll kebawah kemudian di line 36 hapus index.html . Jadi nanti isinya kosong menjadi seperti yang ada di gambar berikut ini :


![2](https://user-images.githubusercontent.com/62318676/86780116-93709100-c086-11ea-94d9-ff05a6d36a6c.png)

Setelah itu masih di folder Config, pilih database.php . Lalu akan muncul tampilan seperti berikut ini, nah disini kita isi beberapa data 
1. username = ‘root’ 
2. database=’sistem_login’ 
Seperti berikut ini :

![3](https://user-images.githubusercontent.com/62318676/86780346-dd597700-c086-11ea-9684-ec09f510101f.png)

Kemudian pilih file yang bernama env. Lalu rename file tersebut menjadi { .env } seperti contoh di gambar berikut ini :

![4](https://user-images.githubusercontent.com/62318676/86781085-a768c280-c087-11ea-86af-65bb699b4a6f.png)

![4 1](https://user-images.githubusercontent.com/62318676/86781077-a46dd200-c087-11ea-9164-2fc07ac96296.png)

![4 2](https://user-images.githubusercontent.com/62318676/86781080-a6379580-c087-11ea-8484-19865d1b7507.png)

Pada line 17 kita mengubah data menjadi => CI_ENVIRONMENT = development 

Kita buat folder baru di dalam folder public. Folder baru tersebut diberi nama => template  dimana di fodler ini nantinya akan berisi template login form.

![5](https://user-images.githubusercontent.com/62318676/86781712-6a510000-c088-11ea-9f89-97855e4f9601.png)

Setelah selesai membuat folder template, download template login form bebas ( disini saya menggunakan stisla ). Kemudian pindahkan seluruh file ke dalam folder (template), seperti berikut ini :

![5 1](https://user-images.githubusercontent.com/62318676/86781728-6d4bf080-c088-11ea-8241-7847bfe3f7dc.png)

Kemudian pilih folder Views buatlah folder dengan nama => template  yang dimana disini akan berisi beberapa file. Setelah itu kita buat file didalam folder tersebut 
1. content.php
2. footer.php
3. header.php 
4. wrapper.php 
Seperti contoh berikut ini :

![6](https://user-images.githubusercontent.com/62318676/86782282-14c92300-c089-11ea-8527-d51dd206b057.png)

![6 1](https://user-images.githubusercontent.com/62318676/86782291-1692e680-c089-11ea-9997-a62f7ab830a0.png)

content.php
![6 2](https://user-images.githubusercontent.com/62318676/86782301-185caa00-c089-11ea-8460-3efff77673e5.png)

header.php
![6 3](https://user-images.githubusercontent.com/62318676/86782311-198dd700-c089-11ea-99bf-b88e72e559b9.png)

footer.php
![6 4](https://user-images.githubusercontent.com/62318676/86782316-1abf0400-c089-11ea-9bd2-cf18ca35f85c.png)

wrapper.php
![6 5](https://user-images.githubusercontent.com/62318676/86782318-1b579a80-c089-11ea-804b-ae088e526a46.png)

Kemudian masih di dalam folder Views, kita membuat 2 file baru yaitu login.php dan register.php . Dimana code dalam file ini nantinya akan kita panggil menjadi tampilan awal login form dan register.

Login
![7](https://user-images.githubusercontent.com/62318676/86782563-696c9e00-c089-11ea-816b-8ab14e082c93.png)

Register
![7 1](https://user-images.githubusercontent.com/62318676/86782569-6b366180-c089-11ea-8fd0-ccbb28e245ae.png)

Buka folder public/template/pages kemudian pilih => auth-login.html  

![8](https://user-images.githubusercontent.com/62318676/86783599-ba30c680-c08a-11ea-9008-f65ebf479dec.png)

![9](https://user-images.githubusercontent.com/62318676/86783813-f95f1780-c08a-11ea-9c9c-5f5fed71e35a.png)

![9 1](https://user-images.githubusercontent.com/62318676/86783822-fb28db00-c08a-11ea-8d38-950f824fd6b5.png)

Copy semua data yang ada di => auth-login.html, kemudian paste di app/Config/Views login.php . Seperti berikut ini, lalu copy dari line 1 – 18.

![10](https://user-images.githubusercontent.com/62318676/86784266-82764e80-c08b-11ea-851f-3eb0a7d45b24.png)

Kemudian buka file header.php , paste code seperti berikut ini :

![10 1](https://user-images.githubusercontent.com/62318676/86784279-84401200-c08b-11ea-8f4e-b31bf4b43c21.png)

Lalu Copy dari line 76 - 92, buka file footer dan paste codenya ke dalam file footer.php. Seperti berikut ini :

![11](https://user-images.githubusercontent.com/62318676/86784659-f9abe280-c08b-11ea-8596-e5e1fff1d29b.png)

![11 1](https://user-images.githubusercontent.com/62318676/86784667-fb75a600-c08b-11ea-8481-d0f76988f59d.png)

Selanjutnya buka folder Controllers kemudian buat file => User.php fungsi file ini yaitu sebagai controllers .

![12](https://user-images.githubusercontent.com/62318676/86784937-4bed0380-c08c-11ea-8c4c-565b7bc880ae.png)

![12 1](https://user-images.githubusercontent.com/62318676/86784923-47c0e600-c08c-11ea-9a67-a555a5f538ea.png)

Lalu pindah ke folder Views/templates/content.php . Isi code seperti berikut ini di dalam file content.php :

![13](https://user-images.githubusercontent.com/62318676/86785452-d6cdfe00-c08c-11ea-9bd6-71d9028aef7d.png)

Kemudian pindah ke file => wrapper.php , tambahkanlah code seperti berikut ini :

![14](https://user-images.githubusercontent.com/62318676/86785458-d9305800-c08c-11ea-8823-b3fa15bce532.png)

Sekarang kembali lagi kedalam folder Controllers/User.php => fungsi code disini merupakan untuk mengatur data yang akan tampil, tambahkanlah code seperti berikut ini :

![15](https://user-images.githubusercontent.com/62318676/86785859-7095ab00-c08d-11ea-8f09-404ce11e709a.png)

![15 1](https://user-images.githubusercontent.com/62318676/86786092-c8ccad00-c08d-11ea-85e4-b179b96e1099.png)

Kemudian buka folder Config dan pilih file Router.php. Ubah file pada line ke 19 dan 33 { dari Home menjadi User } disini penggantian Controllers dilakukan karena fungsi tampil sudah dibuat didalam file User.php

![16](https://user-images.githubusercontent.com/62318676/86787930-cec38d80-c08f-11ea-827a-db9a6f033f22.png)

Output :
![17](https://user-images.githubusercontent.com/62318676/86789017-07b03200-c091-11ea-9f91-684e6de5960c.png)

Kemudian buka file header.php, buat link_url untuk menyesuaikan file yang berada di folder lain seperti pada line 14 dan 15  => base_url('template') ?> maksudnya link url buat menyamakan data yang berada di folder template agar sesuai dengan css ataupun js nya.

![18](https://user-images.githubusercontent.com/62318676/86789241-480fb000-c091-11ea-8c7c-978cd3ef50e0.png)

link_url untuk menyesuaikan file yang berada di folder lain seperti pada line 12 dan 13 yang diblok biru. => base_url('template') ?> maksudnya link url buat menyamakan data yang berada di folder template agar sesuai dengan css ataupun js nya.

![19](https://user-images.githubusercontent.com/62318676/86789553-a2a90c00-c091-11ea-9641-4c0a58272e8f.png)

![20](https://user-images.githubusercontent.com/62318676/86789725-cf5d2380-c091-11ea-8494-2f315dc46238.png)

Setelah selesai, kita mencoba mengakses localhost:8080 untuk melihat hasil dari codingan login form. Seperti berikut ini tampilannya :

![21](https://user-images.githubusercontent.com/62318676/86790206-56120080-c092-11ea-8288-e205b93fc960.png)

Kemudian kita akan membuat menu register, pertama pilih file => auth-register.html  yang berada di folder Public/pages. Kemudian salin seluruh code dan paste ke dalam file => register  dalam folder app/Views

Setelah data di copy, kita akan menghapus bagian header dan footer. Karena bagian header dan footer tadi sudah dibuat pada file header.php dan footer.php

![22](https://user-images.githubusercontent.com/62318676/86790690-e3edeb80-c092-11ea-8ffa-ce2f1d54ddcd.png)

![22 1](https://user-images.githubusercontent.com/62318676/86790710-e94b3600-c092-11ea-8fef-e6e11d8e5948.png)

![22 2](https://user-images.githubusercontent.com/62318676/86790725-ec462680-c092-11ea-9af5-db7c767acd44.png)


Buka folder Controllers kemudian tambahkan code berikut pada file User.php. Penambahan method ini berfungsi agar dapat menampilkan menu register

![26](https://user-images.githubusercontent.com/62318676/86791328-9faf1b00-c093-11ea-8ba5-54232c9ba976.png)

Setelah selesai kita coba mengaksenya dengan localhost/praktik/public/user/register .php , nanti akan muncul tampilan seperti berikut ini. Jika tampilannya tidak sesuai bisa diatur sesuai dengan keinginan kita di folder app/config/Views/register.php .

![26 1](https://user-images.githubusercontent.com/62318676/86791337-a178de80-c093-11ea-9761-c548bfa2b66f.png)

**Selanjutnya buat fungsi register**

![27](https://user-images.githubusercontent.com/62318676/86793194-6bd4f500-c095-11ea-9256-698125d1411e.png)

Kemudian membuat file baru => M_User

![28 1](https://user-images.githubusercontent.com/62318676/86793367-958e1c00-c095-11ea-9c66-3aa170f564ce.png)

![28 2](https://user-images.githubusercontent.com/62318676/86793386-99ba3980-c095-11ea-9e2e-c98e90cd4218.png)

![28 3](https://user-images.githubusercontent.com/62318676/86793390-9aeb6680-c095-11ea-9b59-1cd797bf6c15.png)


Kemudian mencoba mengisi resigtrasi :

![31](https://user-images.githubusercontent.com/62318676/86795104-6d072180-c097-11ea-9038-92e6f4cd09c6.png)

![31 1](https://user-images.githubusercontent.com/62318676/86795114-6f697b80-c097-11ea-9d44-3b23bc4628fd.png)

kemudian memberikan alert :

![32](https://user-images.githubusercontent.com/62318676/86795444-c53e2380-c097-11ea-9a81-93f6748edc3f.png)

![32 1](https://user-images.githubusercontent.com/62318676/86795437-c2dbc980-c097-11ea-9fd5-ff5f1d92b11b.png)

**Kelanjutnya buat validasi loginnya**

<img width="960" alt="29" src="https://user-images.githubusercontent.com/62318676/86794224-7479fb00-c096-11ea-9f2c-aa77522cc42f.PNG">

kemudian buat konekksi.php di dalam folder 

<img width="960" alt="30" src="https://user-images.githubusercontent.com/62318676/86794546-d89cbf00-c096-11ea-8d5c-fb252409cc33.PNG">

<img width="960" alt="30 1" src="https://user-images.githubusercontent.com/62318676/86794539-d6d2fb80-c096-11ea-975b-4d24635b4cf3.PNG">


