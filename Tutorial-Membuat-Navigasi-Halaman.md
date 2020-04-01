# **Langkah-Langkah**

1. Bukalah Notepad++ pada PC, buatlah file html baru dengan nama **halaman-baru.html** dengan mengklik **File-New**.
   
   ![1](https://user-images.githubusercontent.com/62317240/78165108-05787f00-7475-11ea-86aa-598e84f4f1a6.JPG)

2. Ketiklah kodingan seperti gambar dibawah ini. Untuk src gambar yang akan diinputkan dalam kodingan pastikan file 
   tersebut disimpan dalam folder **assests** untuk pemanggilannya. Setelah itu simpan file tersebut didalam folder 
   **app** dengan format file html.

   ![3](https://user-images.githubusercontent.com/62317240/78165123-0c9f8d00-7475-11ea-865e-bd0a71961225.JPG)
   ![2](https://user-images.githubusercontent.com/62317240/78165113-08736f80-7475-11ea-8e92-c0a0ce8c957e.JPG)

3. Bukalah file **app.component.ts** lalu ubahlah **templateUrl: './app.component.html',** menjadi **templateUrl: 
   './halaman-baru.html',**.

   ![4](https://user-images.githubusercontent.com/62317240/78165127-0f9a7d80-7475-11ea-94a4-d2d675298734.JPG)

4. Bukalah **CMD** (Windows+R ketikkan CMD) lalu ketikkan perintah **cd tekweb1800016099** untuk masuk ke dalam direktori 
   project yang akan dijalankan.

   ![5](https://user-images.githubusercontent.com/62317240/78165303-54261900-7475-11ea-92f6-9b05c9421fef.JPG)

5. Untuk menjalankan project ketikkan perintah **ng serve** pada CMD setelah itu tunggu sampai compiled successfully 
   (menandakan compiling file telah berhasil).
   
   ![5](https://user-images.githubusercontent.com/62317240/78165303-54261900-7475-11ea-92f6-9b05c9421fef.JPG)

6. Bukalah peramban web lalu ketikkan **localhost:4200** (bisa dilihat pada bagian bawah diatas tulisan compiled 
   successfully) untuk menampilkan beranda Angular dari file html yang telah dibuat pada langkah awal tadi.

   ![6](https://user-images.githubusercontent.com/62317240/78165738-fd6d0f00-7475-11ea-8745-f609a2b60b0a.JPG)

7. Buatlah konten (halaman isi) pada **HOME** dan **STUDENT** dengan membuka folder project **tekweb180016099** lalu klik 
   kanan pada kursor kemudian klik **Git Bash Here** maka akan muncul jendela command line.

   ![7](https://user-images.githubusercontent.com/62317240/78165795-0fe74880-7476-11ea-9597-6cd5a8364bcb.jpg)

8. Ketikkan perintah **ng generate component pages/student** untuk men-_generate_ (menambahkan) component pages student ke 
   dalam direktori app jika sudah berhasil di create maka ketikkan lagi perintah **ng generate component pages/home** 
   untuk men-_generate_ (menambahkan) component pages home seperti gambar dibawah ini.
  
   ![8](https://user-images.githubusercontent.com/62317240/78165818-170e5680-7476-11ea-82c3-348f853ea2af.JPG)

9. Cek direktori **app** maka secara otomatis akan tertambah direktori **pages** yang mana didalamnya ada dua direktori 
   lain yaitu component **student** dan **home** yang sudah di generate.

   ![9](https://user-images.githubusercontent.com/62317240/78166796-905a7900-7477-11ea-9932-efb37aa329c0.JPG)

10. Bukalah file **app.module.ts** dari direktori **app** dengan Notepad++ maka secara otomatis akan ada import dari 
    component student dan home, selain itu pada bagian @NgModule di declarations juga secara otomatis ada kedua component 
    tersebut seperti gambar dibawah ini.

    ![31](https://user-images.githubusercontent.com/62317240/78168429-20012700-747a-11ea-8fd5-656db17d9bd1.JPG)

11. Bukalah file **app-routing.module.ts** dari direktori **app** dengan Notepad++ seperti gambar dibawah ini. Pada file 
    ini lah kita dapat mengatur penambahan component untuk dirouting.

    ![10](https://user-images.githubusercontent.com/62317240/78166808-951f2d00-7477-11ea-9977-f73dde9d99d1.JPG)

11. Ubahlah isi file **app-routing.module.ts** dengan menambahkan sintaks import component **student** dan **home** (dapat 
    di copy dari file app.module.ts) serta sintaks path dan component dari student dan home dengan kodingan seperti pada 
    gambar dibawah ini.

    















