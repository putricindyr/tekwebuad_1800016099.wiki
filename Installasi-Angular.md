# **Langkah-Langkah Pengerjaan**

## **Melakukan Installasi Angular Menggunakan Command Prompt (CMD)**

1. Pastikan di PC anda sudah terinstall **Node.js** dan **NPM** terlebih dahulu, cara mengeceknya adalah buka **Command 
   Prompt (CMD)** lalu ketikkan **node -v** dan **npm -v**. Jika sudah _terinstall_ maka akan muncul seperti gambar 
   dibawah ini.
   
   ![1](https://user-images.githubusercontent.com/62317240/77821879-244ade80-7120-11ea-9175-6b34995263cf.jpg)
   
2. Setelah itu untuk menginstall angular ketikkan **npm isntall -g @angular/cli** pada CMD, pada saat proses penginstallan 
   jika muncul pertanyaan **Would you like to share anonymous usage data with the Angular...?(y/N)** maka **tekan y** lalu 
   akan muncul seperti gambar dibawah ini.

   ![2](https://user-images.githubusercontent.com/62317240/77823049-beb01f80-712a-11ea-8d15-fa1580458ebc.jpg)

3. Ketikkan **ng new version** pada CMD, ketika muncul pertanyaan **Would you like to add Angular routing?(y/N)** maka 
   **ketik y**. Setelah itu akan muncul pertanyaan lagi yaitu **Which stylesheet format would you like to use?** maka 
   pilihlah **SCSS** lalu **enter**, maka akan muncul seperti gambar dibawah ini.

   ![3](https://user-images.githubusercontent.com/62317240/77823374-426b0b80-712d-11ea-876f-3bfa0cbe14c6.jpg)

4. Untuk melihat versi Angular yang tadi sudah di install maka ketikkan **ng --version** pada CMD, maka akan muncul 
   seperti gambar dibawah ini.

   ![4](https://user-images.githubusercontent.com/62317240/77823384-5e6ead00-712d-11ea-9f81-d33288d13e45.jpg)

5. Buatlah project baru dengan nama **tekweb1800016099** atau bisa nama lain pada direktori dengan mengetikkan **ng new 
   tekweb1800016099** pada CMD, jika berhasil dibuat maka akan muncul tulisan **package installed successfully** seperti 
   gambar dibawah ini.

   ![5](https://user-images.githubusercontent.com/62317240/77823390-6c243280-712d-11ea-9ba8-7f6b011b8964.jpg)

6. Masukklah ke direktori dimana project baru dibuat yaitu dengan mengetikkan perintah **cd tekweb1800016099** seperti 
   gambar dibawah ini.

   ![6](https://user-images.githubusercontent.com/62317240/77823399-7d6d3f00-712d-11ea-978f-537a9d43a68c.jpg)

7. Ketikkan perintah **ng serve** pada CMD untuk menjalankan project yang tadi sudah dibuat seperti gambar dibawah ini.

   ![7](https://user-images.githubusercontent.com/62317240/77823413-94ac2c80-712d-11ea-89f7-5184a99bce89.jpg)

8. Sebelum proses menjalankan project akan muncul pertanyaan **Would you like to share anonymous usage data about this **
   **project...?(y/N)** maka **ketik y**, setelah proses compiling berhasil maka akan muncul tulisan **compiled 
   successfully** seperti gambar dibawah ini.

   ![8](https://user-images.githubusercontent.com/62317240/77823420-a2fa4880-712d-11ea-8034-c5e524769bd8.jpg)

9. Bukalah **localhost:4200** pada peramban web, lalu akan muncul beranda Angular yang telah berhasil di install 
   seperti gambar dibawah ini.

   ![9](https://user-images.githubusercontent.com/62317240/77823426-b9a09f80-712d-11ea-85db-1d8321455f55.jpg)


## **Membuat New HTML File**

1. Bukalah **Notepad++** pada PC lalu buatlah file baru dengan mengklik **File - New**, setelah itu simpan file di lokasi 
   direktori **app** pada project tekweb1800016099 yang tadi telah dibuat saat installasi dengan nama file **halaman- 
   utama.html**. Lalu ketiklah kodingan seperti gambar dibawah ini.

   ![10](https://user-images.githubusercontent.com/62317240/77823437-d1782380-712d-11ea-929a-361299c1dc2c.jpg)

2. Bukalah file **app.component.ts** pada **Notepad++**. Lalu ubahlah component pada 
   **templateUrl: './app.component.html',** menjadi **templateUrl: './halaman-utama.html',** sesuai dengan nama file yang 
   sebelumnya sudah dibuat pada langkah pertama dan jangan lupa di **save**.

   ![11](https://user-images.githubusercontent.com/62317240/77823459-e94fa780-712d-11ea-942c-976034f7139f.jpg)

3. Tampilan beranda pada Angular project akan seperti gambar dibawah ini jika langkah-langkah sebelumnya telah benar dan 
   berhasil.

   ![12](https://user-images.githubusercontent.com/62317240/77823469-f7052d00-712d-11ea-88ae-20791a02a25d.jpg)


## **Mengunggah Project ke Github**

1. Pastikan di PC telah terinstall **Git** terlebih dahulu, jika belum downloadlah Git pada laman **https://git-scm.com**, 
   setelah itu install Git seperti penginstallan pada umumnya.

2. Bukalah folder project Angular, kemudian **klik kanan** pada cursor lalu klik **Git Bash Here** seperti gambar berikut.

   ![13](https://user-images.githubusercontent.com/62317240/77823478-097f6680-712e-11ea-9a19-0a8d3022b62e.JPG)

3. Setelah Command Line terbuka, ketikkan **git init** untuk menginisialisasi seperti gambar berikut.

   ![14](https://user-images.githubusercontent.com/62317240/77823598-e0130a80-712e-11ea-87a9-f1438e1e0c27.JPG)

4. Kemudian ketikkan perintah **git add README.md** seperti gambar berikut.

   ![15](https://user-images.githubusercontent.com/62317240/77823626-223c4c00-712f-11ea-8809-f66981885f1d.JPG)

5. Lalu ketikkan perintah **git status** untuk memperlihatkan status file yang terdapat dalam project seperti gambar 
   berikut.

   ![16](https://user-images.githubusercontent.com/62317240/77823634-34b68580-712f-11ea-8930-9ae4b1d3422b.JPG)

6. Ketikkan perintah **git commit -m "first commit"** seperti pada gambar berikut.

   ![17](https://user-images.githubusercontent.com/62317240/77823643-4304a180-712f-11ea-854c-6b936b94a671.JPG)

7. Ketikkan perintah **git remote add origin https://github.com/putricindyr/tekwebuad_1800016099.git**.

   ![18](https://user-images.githubusercontent.com/62317240/77823653-5283ea80-712f-11ea-8790-0b501453101e.JPG)

8. Ketikkan perintah **git push -u origin master**. Lalu akan muncul laman untuk login ke **Github** dengan memasukkan 
   **username dan password**, kemudian klik **login**.

   ![19](https://user-images.githubusercontent.com/62317240/77823728-e1910280-712f-11ea-8c71-0980e4d4daf6.jpg)   
   ![20](https://user-images.githubusercontent.com/62317240/77823782-40567c00-7130-11ea-8ae6-f8414a90fb78.JPG)

9. Setelah login berhasil maka di Command Line akan muncul informasi seperti gambar berikut yang menunjukkan push project 
   telah berhasil.

   ![21](https://user-images.githubusercontent.com/62317240/77823808-78f65580-7130-11ea-94c0-94ba37030b17.JPG)

10. Cobalah untuk mereload laman Github lalu klik pada bagian Code, jika muncul seperti gambar berikut maka pengunggahan 
    project ke Github telah sukses.

   ![22](https://user-images.githubusercontent.com/62317240/77823969-9d066680-7131-11ea-97e5-2a1e9f1bdd4e.JPG)


## **Sekian Terimakasih**



   
