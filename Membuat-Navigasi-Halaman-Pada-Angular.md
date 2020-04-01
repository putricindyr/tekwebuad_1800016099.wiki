# **Langkah-Langkah Pengerjaan**

## **Membuat Navigasi Halaman Dengan Command Line Git**

1. Bukalah **CMD** (Windows+R ketikkan CMD) lalu ketikkan perintah **cd tekweb1800016099** untuk masuk ke dalam direktori 
   project yang akan dijalankan seperti gambar berikut.

   ![32](https://user-images.githubusercontent.com/62317240/78178490-f0f2b180-7489-11ea-98bb-517ebe5d6632.jpg)

2. Untuk menjalankan project ketikkan perintah **ng serve** pada CMD setelah itu tunggu sampai compiled successfully 
   (menandakan compiling file telah berhasil).

   ![5](https://user-images.githubusercontent.com/62317240/78165303-54261900-7475-11ea-92f6-9b05c9421fef.JPG)

3. Bukalah Notepad++ pada PC, buatlah file html baru dengan nama **halaman-baru.html** dengan mengklik **File-New**.
   
   ![1](https://user-images.githubusercontent.com/62317240/78165108-05787f00-7475-11ea-86aa-598e84f4f1a6.JPG)

4. Ketiklah script seperti gambar dibawah ini. Untuk src gambar yang akan diinputkan dalam script koding pastikan file 
   tersebut disimpan dalam folder **assests** untuk pemanggilannya. Setelah itu simpan file tersebut didalam folder 
   **app** dengan format file html.

   ![3](https://user-images.githubusercontent.com/62317240/78165123-0c9f8d00-7475-11ea-865e-bd0a71961225.JPG)

   ![2](https://user-images.githubusercontent.com/62317240/78165113-08736f80-7475-11ea-8e92-c0a0ce8c957e.JPG)

5. Bukalah file **app.component.ts** lalu ubahlah **templateUrl: './app.component.html',** menjadi **templateUrl: 
   './halaman-baru.html',**.

   ![4](https://user-images.githubusercontent.com/62317240/78165127-0f9a7d80-7475-11ea-94a4-d2d675298734.JPG)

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

10. Bukalah file **app.module.ts** dari direktori **app** dengan Notepad++ maka secara otomatis akan muncul **import { 
    STUDENTComponent } from './pages/student/student.component';** dan **import { HOMEComponent } 
    from'./pages/home/home.component';**, selain itu pada bagian **@NgModule** di **declarations** juga secara otomatis 
    ada kedua component tersebut yaitu **StudentComponent** dan "HomeComponent** seperti gambar dibawah ini.

    ![31](https://user-images.githubusercontent.com/62317240/78168429-20012700-747a-11ea-8fd5-656db17d9bd1.JPG)

11. Bukalah file **app-routing.module.ts** dari direktori **app** dengan Notepad++ seperti gambar dibawah ini. Pada file 
    ini lah kita dapat mengatur penambahan component untuk dirouting.

    ![10](https://user-images.githubusercontent.com/62317240/78166808-951f2d00-7477-11ea-9977-f73dde9d99d1.JPG)

12. Ubahlah isi file **app-routing.module.ts** dengan menambahkan **import { StudentComponent } from 
    './pages/student/student.component';** dan **import { HomeComponent } from './pages/home/home.component';** (dapat di 
    copy dari file app.module.ts) serta menambahkan object baru pada router yaitu 
    **path:'student',component:StudentComponent** & **path:'home',component:HomeComponent** seperti pada gambar dibawah 
    ini.

    ![29](https://user-images.githubusercontent.com/62317240/78181175-1e415e80-748e-11ea-90b5-2d346a757ba5.JPG)

13. Bukalah file **student.component.html** dan **home.component.html** dari direktori **app**, ubahlah script koding 
    sesuai dengan keinginan atau yang ditugaskan seperti gambar berikut.

    ![17](https://user-images.githubusercontent.com/62317240/78182443-66fa1700-7490-11ea-9420-3149e7b3424f.JPG)

    ![12](https://user-images.githubusercontent.com/62317240/78182480-75e0c980-7490-11ea-9e66-efb93490215f.JPG)

14. Bukalah file **halaman-baru.html** lalu ubahlah dengan menambahkan script **routerLink="/student"** setelah perintah 
    href pada line **STUDENT** dan **routerLink="/home"** setelah perintah href pada line **HOME**  kemudian tambahkan 
    sintaks <router-outlet></router-outlet> sebelum </ul> untuk mengaktifkan router guna melakukan pemanggilan seperti 
    gambar dibawah ini.

    ![30](https://user-images.githubusercontent.com/62317240/78181499-b7707500-748e-11ea-9bbd-812648695649.JPG)

15. Bukalah peramban web lalu ketikkan **localhost:4200** untuk menampilkan beranda Angular dari file html yang telah 
    diubah. Kemudian klik navigasi **STUDENT** dan **HOME** maka akan muncul tulisan seperti gambar dibawah ini.

    ![22](https://user-images.githubusercontent.com/62317240/78182982-601fd400-7491-11ea-80c3-799095373de4.JPG)

    ![21](https://user-images.githubusercontent.com/62317240/78183032-70d04a00-7491-11ea-9d35-9ea5f1d3dc02.JPG)

## **Membuat Navigasi Halaman Dengan Cara Manual**

1. Bukalah lokasi direktori project Angular **tekweb1800016099**, kemudian menuju ke direktori **..\src\app\pages**, 
   kemudian buatlah dua folder baru (direktori) dengan nama **teacher** dan **praktikum**.

   ![33](https://user-images.githubusercontent.com/62317240/78184455-baba2f80-7493-11ea-8e42-865e6283724c.JPG)

2. Copylah seluruh isi dari folder (direktori) **student/home** (salah satu bisa menggunakan mana saja) ke folder 
   (direktori) **teacher** dan **praktikum** yang baru saja di buat.

   ![34](https://user-images.githubusercontent.com/62317240/78184380-9eb68e00-7493-11ea-8d75-53c063a45ecc.png)

3. Bukalah file **app.module.ts** dari direktori **app** dengan Notepad++ tambahkan **import { TeacherComponent } from 
   './pages/teacher/teacher.component';** dan **import { PraktikumComponent } 
   from'./pages/praktikum/praktikum.component';** pada script, selain itu pada bagian **@NgModule** di **declarations** 
   juga tambahkan kedua component tersebut yaitu **TeacherComponent** dan "PraktikumComponent** seperti gambar dibawah 
   ini.

   ![14](https://user-images.githubusercontent.com/62317240/78184993-9dd22c00-7494-11ea-8b06-465d69c6d2d4.JPG)

4. Buka file **app-routing.module.ts** lalu ubahlah isi file **app-routing.module.ts** dengan menambahkan **import { 
   TeacherComponent } from './pages/teacher/teacher.component';** dan **import { PraktikumComponent } 
   from'./pages/praktikum/praktikum.component';** (dapat di copy dari file app.module.ts) serta menambahkan object baru 
   pada router yaitu **path:'teacher',component:TeacherComponent** & **path:'praktikum',component:PraktikumComponent** 
   seperti pada gambar dibawah ini.

   ![18](https://user-images.githubusercontent.com/62317240/78185551-76c82a00-7495-11ea-813e-5d2de79418c9.JPG)

   ![19](https://user-images.githubusercontent.com/62317240/78185559-7af44780-7495-11ea-90a6-27e98059a945.JPG)

5. Editlah setiap file dan isi script file yang ada sesuai dengan nama file yang ada dengan nama **teacher** pada folder 
   teacher dan dengan nama **praktikum** pada folder praktikum.

6. Bukalah file **teacher.component.html** dan **praktikum.component.html** yang telah diedit pada langkah sebelumnya, 
   ubahlah script koding sesuai dengan keinginan atau yang ditugaskan seperti gambar berikut.

   ![16](https://user-images.githubusercontent.com/62317240/78186825-97917f00-7497-11ea-99cc-46dd46a90952.JPG)

   ![15](https://user-images.githubusercontent.com/62317240/78186839-9d876000-7497-11ea-9d6f-6d35a9dc8115.JPG)

7. Bukalah file **halaman-baru.html** lalu ubahlah dengan menambahkan script **routerLink="/teacher"** setelah perintah 
   href pada line **TEACHER** dan **routerLink="/praktikum"** setelah perintah href pada line **PRAKTIKUM** seperti gambar 
   dibawah ini.

   ![11](https://user-images.githubusercontent.com/62317240/78186351-cf4bf700-7496-11ea-87ce-8647254b3029.JPG)

8. Bukalah peramban web lalu ketikkan **localhost:4200** untuk menampilkan beranda Angular dari file html yang telah 
   diubah. Kemudian klik navigasi **TEACHER** dan **PRAKTIKUM** maka akan muncul tulisan seperti gambar dibawah ini.

   ![20](https://user-images.githubusercontent.com/62317240/78186529-19cd7380-7497-11ea-938f-597c56a9aeb6.JPG)    

   ![23](https://user-images.githubusercontent.com/62317240/78186283-ae83a180-7496-11ea-8128-b398ace81ce4.JPG)

   ![24](https://user-images.githubusercontent.com/62317240/78186307-b80d0980-7496-11ea-97de-e9e15fc34f84.JPG)

=========================================================================================
## **Tangkapan Layar Re-Push Project**

1. Langkah 1

   ![25](https://user-images.githubusercontent.com/62317240/78187837-5f8b3b80-7499-11ea-9c1d-4f674389c097.JPG)

2. Langkah 2
 
   ![26](https://user-images.githubusercontent.com/62317240/78187855-67e37680-7499-11ea-8f54-3b4d3259ffed.JPG)

3. Langkah 3

   ![27](https://user-images.githubusercontent.com/62317240/78187874-6dd95780-7499-11ea-871d-7c8c7e72c068.JPG)

4. Hasil Akhir

   ![28](https://user-images.githubusercontent.com/62317240/78187881-75006580-7499-11ea-94a2-87b656f29f04.JPG)


   

    















