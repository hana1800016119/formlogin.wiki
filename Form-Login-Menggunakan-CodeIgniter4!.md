Langkah - langkah :

1. Download CodeIgniter4 di **https://codeigniter.com/**
![Screenshot_1](https://user-images.githubusercontent.com/62321033/87049482-3a8c2e80-c227-11ea-9709-b2b76a11cc1e.png)
Kemudian extract file dan simpan di **xampp/htdocs/sistem-login**

2. Kemudian download templates yang ingin digunakan, disini saya menggunakan templates dari stisla **https://getstisla.com**
![Screenshot_2](https://user-images.githubusercontent.com/62321033/87049488-3cee8880-c227-11ea-8632-39f853379be2.png)
Kemudian extract file dan simpan file didalam folder **_xampp/sistem-login/public_** dan  buatlah folder baru dengan nama **template**
![image](https://user-images.githubusercontent.com/62321033/87052626-2cd8a800-c22b-11ea-94ef-a3bcd2720b08.png)

3. Buatlah database di MySql sesuai apa yang ingin anda isi.
![image](https://user-images.githubusercontent.com/62321033/87050278-3dd3ea00-c228-11ea-9c50-f0d3393baf5c.png)

4. Kemudian buka **_app/Config/App.php_** dan ubah URL sesuai dengan url dari file yang anda simpan di **xampp/htdocs/sistem-login**
![image](https://user-images.githubusercontent.com/62321033/87050681-c81c4e00-c228-11ea-999a-2dbbc509f2fa.png)

5. Kemudian buka **_app/Config/Database.php_** agar terhubung dengan database yang telah kita buat dan isi sesuai dengan nama database nya.
![image](https://user-images.githubusercontent.com/62321033/87051108-57c1fc80-c229-11ea-8327-147d05cade1c.png)

6. Rename file _env_ menjadi _.env_ (diawali dengan titik) karena system mengenali file konfigurasi dengan nama _.env_(dotenv).

7. Ubah konfigurasi CI_ENVIRONMENT menjadi seperti berikut.
![image](https://user-images.githubusercontent.com/62321033/87052094-9b693600-c22a-11ea-95ae-d81ced5ad087.png)
Jangan lupa untuk menghapus tanda pagar (#), karena line yang diawali tanda # berarti di comment, sehingga tidak akan terbaca di aplikasi.

8. Kemudian membuat folder baru di**_app/views_** dengan nama template, kemudian membuat 4 file baru untuk `content, footer, wrapper dan header.` 
![image](https://user-images.githubusercontent.com/62321033/87062344-24866a00-c237-11ea-8086-c2d57e20edd0.png)
![image](https://user-images.githubusercontent.com/62321033/87062399-35cf7680-c237-11ea-9405-bf97d84978e7.png)
![image](https://user-images.githubusercontent.com/62321033/87062432-3f58de80-c237-11ea-9456-0e4efd5cd5fb.png)
![image](https://user-images.githubusercontent.com/62321033/87062457-467fec80-c237-11ea-905f-059b07ca8d15.png)

Lalu membuat 2 file baru didalam **_app/views_** untuk `login dan registrasi.`
![image](https://user-images.githubusercontent.com/62321033/87062659-8d6de200-c237-11ea-813c-879e23bce778.png)
![image](https://user-images.githubusercontent.com/62321033/87062683-95c61d00-c237-11ea-88c1-a4bf9b530e31.png)

9. Membuat file baru di dalam **_app/Controllers** dengan nama _user.php_. Dan pada controller “user.php” tersebut terdapat satu fungsi, yaitu function index(). Dengan demikian, Anda dapat memanggil semua function yang terdapat pada model “login.php” dari function index pada Controller.
![image](https://user-images.githubusercontent.com/62321033/87062913-da51b880-c237-11ea-9a44-d5637c82d2f5.png)

10. Buka **_app/Config/Routes.php** untuk mengakses sebuah halaman website yang ingin kita tuju.
![image](https://user-images.githubusercontent.com/62321033/87066183-52ba7880-c23c-11ea-819c-2c0e729caf78.png)

11. Kemudian membuat file baru di **_app/Models_** dengan nama M_user.php untuk bekerja dengan informasi yang ada pada / dalam database. 
![image](https://user-images.githubusercontent.com/62321033/87113981-ac9d5b80-c299-11ea-8381-802da823e3b0.png)

12. Kemudian membuat method _regis_ didalam _Controllers/user.php_ agar semua form nya bisa berfungsi. Dengan sebelumnya kita input terlebih dahulu file model kedalam file user.
![image](https://user-images.githubusercontent.com/62321033/87114770-9bede500-c29b-11ea-8cdc-e8f6ca550d0f.png)
Selanjutnya kita membuat pesan _setFlashdata_ untuk memberitahu bahwa kita sudah berhasil registrasi.
![image](https://user-images.githubusercontent.com/62321033/87114827-c6d83900-c29b-11ea-863c-b7693af00268.png)

13. Selanjutnya kita ambil pesannya dan masukan ke _views/login.php_
![image](https://user-images.githubusercontent.com/62321033/87119373-00af3c80-c2a8-11ea-85e0-0ddfcd27bf20.png)
Kita cek di _`http://localhost/sistem-login/public/user`_ apakah sudah berhasil atau belum. Jika sudah berhasil maka akan menampilkan seperti ini.
![image](https://user-images.githubusercontent.com/62321033/87120403-80d6a180-c2aa-11ea-92ff-71040292c74e.png)

14. Selanjutnya kita lakukan validasi utnuk form login apabila email / password salah akan ada pesan bahwa login gagal. 
![image](https://user-images.githubusercontent.com/62321033/87122036-440ca980-c2ae-11ea-94d1-d502485d3999.png)

Lalu, sesuaikan database dengan projek yang kita buat dengan koneksi.php.
![image](https://user-images.githubusercontent.com/62321033/87122068-51c22f00-c2ae-11ea-8111-907b57cc24f6.png)
