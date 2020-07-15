**#Persiapan**

***

Untuk membuat CRUD dengan Codeigniter dan Modal Bootstrap, inilah yang perlu Anda persiapkan:

    1. Codeigniter 4

    2. JQuery

    3. Bootstrap

Pada tutorial ini saya menggunakan Codeigniter

JQuery v3.4.1 bisa pakai yang online

https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.11.2/css/all.min.css

Bootstrap v4.4.x. bisa pakai yang online

https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css

JQuery dan Bootstrap nanti di gunakan pada view, tida perlu di download karena bisa di copy paste.

**#Instalasi**

***

Pada praktikum sebelumnya kita sudah membuat project form login menggunakan CI 4, maka kita bisa melanjutkan pada folder project tersebut. Database dan lainnya juga mengikuti.Kemudian membuat file Model baru, file Controller baru, dan file View baru seperti berikut :

![1](https://user-images.githubusercontent.com/62318676/87484333-13d35b00-c660-11ea-99fb-0067a80f9fe6.png)

![1 1](https://user-images.githubusercontent.com/62318676/87484317-0f0ea700-c660-11ea-818d-4ee568b0082c.png)

![1 2](https://user-images.githubusercontent.com/62318676/87484324-11710100-c660-11ea-9c44-d4c5c31342e2.png)

<img width="193" alt="1,5" src="https://user-images.githubusercontent.com/62318676/87503414-5ad84500-c68e-11ea-99c8-6c14ce0b994c.png">

<img width="209" alt="1,4" src="https://user-images.githubusercontent.com/62318676/87503413-59a71800-c68e-11ea-80ba-0945d554ae0a.png">


**#File Model**

***

Pada file “User_model.php” pada folder “app/Models”, ketikan kode berikut: 

![2](https://user-images.githubusercontent.com/62318676/87503513-a25ed100-c68e-11ea-96cb-919db60f27fd.png)

$Table : ‘user’  => mengarah ke table database masing-masing

Kemudian membuat function :
1. getUser();
2. saveUser();
3. updateUser();
4. deleteUser();


**# Membuat file Controller**

***

File controllerl bernama “User_login.php” pada folder “app/controller”, kemudian ketikan kode berikut: 

![2 1](https://user-images.githubusercontent.com/62318676/87503514-a38ffe00-c68e-11ea-9f26-b1f9b8302763.png)

![2 3](https://user-images.githubusercontent.com/62318676/87504193-3a10ef00-c690-11ea-8c59-2a466cbc2c96.png)

Pada function index  (‘/user_view’) itu merupakan file view yang akan di tampilkan.

**# Membuat file view**

***


File views bernama “User_login.php” pada folder “app/controller”, kemudian ketikan kode berikut: 

<img width="960" alt="3" src="https://user-images.githubusercontent.com/62318676/87504950-e6070a00-c691-11ea-83cf-21810a636fa2.PNG">

<img width="960" alt="3 1" src="https://user-images.githubusercontent.com/62318676/87504954-e7383700-c691-11ea-9967-07971d00dc41.PNG">

<img width="960" alt="3 2" src="https://user-images.githubusercontent.com/62318676/87504958-e7d0cd80-c691-11ea-834e-ddf153aec633.PNG">

<img width="960" alt="3 4" src="https://user-images.githubusercontent.com/62318676/87504937-e30c1980-c691-11ea-8cab-8ac4ba968e40.PNG">

<img width="960" alt="3 5" src="https://user-images.githubusercontent.com/62318676/87504942-e4d5dd00-c691-11ea-993c-664fee44e9cb.PNG">

<img width="960" alt="3 6" src="https://user-images.githubusercontent.com/62318676/87504947-e56e7380-c691-11ea-92c5-7cd1a995aec7.PNG">


**#Testing **

***


Link : http://localhost/SistemLogin/public/user_login

<img width="960" alt="4" src="https://user-images.githubusercontent.com/62318676/87506160-d5a45e80-c694-11ea-9d34-ce52cf5e3557.PNG">

<img width="960" alt="4 1" src="https://user-images.githubusercontent.com/62318676/87506165-d89f4f00-c694-11ea-867e-6c317532c636.PNG">

<img width="960" alt="4 2" src="https://user-images.githubusercontent.com/62318676/87506169-da691280-c694-11ea-9db0-d9b0a0413b4c.PNG">

<img width="960" alt="4 3" src="https://user-images.githubusercontent.com/62318676/87506174-dc32d600-c694-11ea-810f-3cba7438f2d4.PNG">

<img width="960" alt="4 4" src="https://user-images.githubusercontent.com/62318676/87506175-dd640300-c694-11ea-8667-5f61b9d285d3.PNG">

<img width="960" alt="4 5" src="https://user-images.githubusercontent.com/62318676/87506180-df2dc680-c694-11ea-9cf8-3c364960c099.PNG">

<img width="953" alt="4 6" src="https://user-images.githubusercontent.com/62318676/87506185-e0f78a00-c694-11ea-8648-5cbb9e970aab.PNG">

**#Menghubungkan dengan login**

***


Agar saat kita klik login lalu bisa masuk ke dalam tampilan CRUD maka caranya dengan membuka bagian view login.php lalu ketikkan seperti berikut :

<img width="960" alt="5" src="https://user-images.githubusercontent.com/62318676/87506552-c96cd100-c695-11ea-863a-cb8c7fafa647.PNG">

<img width="960" alt="5 1" src="https://user-images.githubusercontent.com/62318676/87506546-c5d94a00-c695-11ea-930e-28806843fcbe.PNG">

<img width="960" alt="5 2" src="https://user-images.githubusercontent.com/62318676/87506548-c70a7700-c695-11ea-9680-10d745bd9061.PNG">







