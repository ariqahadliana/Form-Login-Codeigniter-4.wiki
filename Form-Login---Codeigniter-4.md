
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


