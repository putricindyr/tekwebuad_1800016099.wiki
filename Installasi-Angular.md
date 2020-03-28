## **Langkah-Langkah Pengerjaan**

**Melakukan Installasi Angular Menggunakan Command Prompt (CMD)**

1. Pastikan di PC anda sudah terinstall **Node.js** dan **NPM** terlebih dahulu, cara mengeceknya adalah buka **Command 
   Prompt (CMD)** lalu ketikkan **node -v** dan **npm -v**. Jika sudah _terinstall_ maka akan muncul seperti gambar 
   dibawah ini.
   
   ![Gambar 1](https://github.com/putricindyr/tekwebuad_1800016099/issues/6#issue-589556915)
   
2. Setelah itu untuk menginstall angular ketikkan **npm isntall -g @angular/cli** pada CMD, pada saat proses penginstallan 
   jika muncul pertanyaan **Would you like to share anonymous usage data with the Angular...?(y/N)** maka **tekan y** lalu 
   akan muncul seperti gambar dibawah ini.

3. Ketikkan **ng new version** pada CMD, ketika muncul pertanyaan **Would you like to add Angular routing?(y/N)** maka 
   **ketik y**. Setelah itu akan muncul pertanyaan lagi yaitu **Which stylesheet format would you like to use?** maka 
   pilihlah **SCSS** lalu **enter**, maka akan muncul seperti gambar dibawah ini.

4. Untuk melihat versi Angular yang tadi sudah di install maka ketikkan **ng --version** pada CMD, maka akan muncul 
   seperti gambar dibawah ini.

5. Buatlah project baru dengan nama **tekweb1800016099** atau bisa nama lain pada direktori dengan mengetikkan **ng new 
   tekweb1800016099** pada CMD, jika berhasil dibuat maka akan muncul tulisan **package installed successfully** seperti 
   gambar dibawah ini.

6. Masukklah ke direktori dimana project baru dibuat yaitu dengan mengetikkan perintah **cd tekweb1800016099** seperti 
   gambar dibawah ini.

7. Ketikkan perintah **ng serve** pada CMD untuk menjalankan project yang tadi sudah dibuat seperti gambar dibawah ini.

8. Sebelum proses menjalankan project akan muncul pertanyaan **Would you like to share anonymous usage data about this **
   **project...?(y/N)** maka **ketik y**, setelah proses compiling berhasil maka akan muncul tulisan **compiled 
   successfully** seperti gambar dibawah ini.

9. Bukalah **localhost:4200** pada peramban web, lalu akan muncul beranda Angular yang telah berhasil di install 
   seperti gambar dibawah ini.

**Membuat New HTML File**

1. Bukalah **Notepad++** pada PC lalu buatlah file baru dengan mengklik **File - New**, setelah itu simpan file di lokasi 
   direktori **app** pada project tekweb1800016099 yang tadi telah dibuat saat installasi dengan nama file **halaman- 
   utama.html**. Lalu ketiklah kodingan seperti gambar dibawah ini.

2. Bukalah file **app.component.ts** pada **Notepad++**. Lalu ubahlah component pada 
   **templateUrl: './app.component.html',** menjadi **templateUrl: './halaman-utama.html',** sesuai dengan nama file yang 
   sebelumnya sudah dibuat pada langkah pertama dan jangan lupa di **save**.

3. Tampilan beranda pada Angular project akan seperti gambar dibawah ini jika langkah-langkah sebelumnya telah benar dan 
   berhasil.

**Mengunggah Project ke Github**

1. Pastikan di PC telah terinstall **Git** terlebih dahulu, jika belum downloadlah Git pada laman **https://git- 
   scm.com/**, setelah itu install Git seperti penginstallan pada umumnya.

2. Bukalah folder project Angular, kemudian **klik kanan** pada cursor lalu klik **Git Bash Here** seperti gambar berikut.

3. Setelah Command Line terbuka, ketikkan **git init** untuk menginisialisasi seperti gambar berikut.

4. Kemudian ketikkan perintah **git add README.md** seperti gambar berikut.

5. Lalu ketikkan perintah **git status** untuk memperlihatkan status file yang terdapat dalam project seperti gambar 
   berikut.

6. Ketikkan perintah **git commit -m "firstcommit"** seperti pada gambar berikut.

7. Ketikkan perintah **git remote add origin https://github.com/putricindyr/tekwebuad_1800016099.git**.

8. Ketikkan perintah **git push -u origin master**. Lalu akan muncul laman untuk login ke **Github** dengan memasukkan 
   **username dan password**, kemudian klik **login**.

9. Setelah login berhasil maka di Command Line akan muncul informasi seperti gambar berikut yang menunjukkan push project 
   telah berhasil.

10. Cobalah untuk mereload laman Github lalu klik pada bagian Code, jika muncul seperti gambar berikut maka pengunggahan 
    project ke Github telah sukses.



   
