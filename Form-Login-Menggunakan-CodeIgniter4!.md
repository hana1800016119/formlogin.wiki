Langkah - langkah :

1. Download CodeIgniter4 di **https://codeigniter.com/**
![Screenshot_1](https://user-images.githubusercontent.com/62321033/87049482-3a8c2e80-c227-11ea-9709-b2b76a11cc1e.png)
Kemudian extract file dan simpan di **xampp/htdocs/sistem-login**

2. Kemudian download templates yang ingin digunakan, disini saya menggunakan templates dari stisla **https://getstisla.com**
![Screenshot_2](https://user-images.githubusercontent.com/62321033/87049488-3cee8880-c227-11ea-8632-39f853379be2.png)
Kemudian extract file dan simpan file didalam folder **_xampp/sistem-login/public_**
![image](https://user-images.githubusercontent.com/62321033/87052626-2cd8a800-c22b-11ea-94ef-a3bcd2720b08.png)

3. Buatlah database di MySql sesuai apa yang ingin anda isi
![image](https://user-images.githubusercontent.com/62321033/87050278-3dd3ea00-c228-11ea-9c50-f0d3393baf5c.png)

4. Kemudian buka **_app/Config/App.php_** dan ubah URL sesuai dengan url dari file yang anda simpan di **xampp/htdocs/sistem-login**
![image](https://user-images.githubusercontent.com/62321033/87050681-c81c4e00-c228-11ea-999a-2dbbc509f2fa.png)

5. Kemudian buka **_app/Config/Database.php_** agar terhubung dengan database yang telah kita buat dan isi sesuai dengan nama database nya.
![image](https://user-images.githubusercontent.com/62321033/87051108-57c1fc80-c229-11ea-8327-147d05cade1c.png)

6. Rename file env menjadi .env (diawali dengan titik) karena system mengenali file konfigurasi dengan nama .env(dotenv).

7. Ubah konfigurasi CI_ENVIRONMENT menjadi seperti berikut.
![image](https://user-images.githubusercontent.com/62321033/87052094-9b693600-c22a-11ea-95ae-d81ced5ad087.png)
Jangan lupa untuk menghapus tanda pagar (#), karena line yang diawali tanda # berarti di comment, sehingga tidak akan terbaca di aplikasi.

8. 
