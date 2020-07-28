# Yang dibutuhkan untuk membuat aplikasi
1. Instalasi Angular
2. Instalasi CodeIgniter
3. Data server / Rest Api

# Langkah-Langkah
1. Masukan perintah **ng new login-apl** untuk  membuat aplikasi angular dengan nama login-apl. Jawab **y** untuk pertanyaan 'Would you like to uadd angular routing?' dan pada pertanyaan 'Which stylesheet format do you like to use?' jawab **CSS**.

   ![1](https://user-images.githubusercontent.com/62318295/88642249-727de780-d0ea-11ea-8224-1cbfe2adca71.PNG)

2. Setelah selesai membuat aplikasi, jalankan perintah **cd login-apl** untuk masuk ke project aplikasi login-apl.

   ![2 (2)](https://user-images.githubusercontent.com/62318295/88642942-4adb4f00-d0eb-11ea-9a34-b7fb5e4bacdd.PNG)

3. Untuk memastikan bahwa aplikasi Angular sudah berhasil dibuat, masukkan perintah **ng s --open**

   ![2 (3)](https://user-images.githubusercontent.com/62318295/88642925-4747c800-d0eb-11ea-8ad6-e7c02906d5f3.PNG)

   ![3](https://user-images.githubusercontent.com/62318295/88644347-0b156700-d0ed-11ea-85a2-f1d287b73df1.PNG)

4. Selanjutnya, membuat halaman baru dengan memasukkan perintah berikut.

   ![21](https://user-images.githubusercontent.com/62318295/88643829-67c45200-d0ec-11ea-9967-0e5984fc42eb.PNG)

   ![22](https://user-images.githubusercontent.com/62318295/88643837-6abf4280-d0ec-11ea-8049-9cc2bbd91ee9.PNG)

   ![23](https://user-images.githubusercontent.com/62318295/88643843-6bf06f80-d0ec-11ea-84a1-41012da8824a.PNG)

   ![24](https://user-images.githubusercontent.com/62318295/88643851-6dba3300-d0ec-11ea-84a1-814c15b45588.PNG)

   ![27](https://user-images.githubusercontent.com/62318295/88644515-42841380-d0ed-11ea-8573-b4151f6b52d1.PNG)

5. Pastikan berikut sudah ada file-file berikut.

   ![25](https://user-images.githubusercontent.com/62318295/88644061-b4a82880-d0ec-11ea-91e1-40d9e19ffac0.PNG)

6. Buat folder di dalem folder App dengan nama material. buat file dengan nama material.ts di dalam folder material.

   ![26](https://user-images.githubusercontent.com/62318295/88644618-62b3d280-d0ed-11ea-97b8-3ed263ab0db8.PNG)

7. Buka file **material.ts**, masukkan perintah berikut untuk mengimport hal yang diperlukan.

   ![12](https://user-images.githubusercontent.com/62318295/88644825-a1e22380-d0ed-11ea-91cd-1882ff311409.PNG)

   ![13](https://user-images.githubusercontent.com/62318295/88644835-a4dd1400-d0ed-11ea-8c16-6b0d611208f4.PNG) 

8. Buka file **App.module.ts**, tambahkan skrip berikut.

   ![31](https://user-images.githubusercontent.com/62318295/88645161-01403380-d0ee-11ea-8151-33c60b4fcf18.PNG) 

   ![32](https://user-images.githubusercontent.com/62318295/88645146-fdacac80-d0ed-11ea-8a53-6859250195d6.PNG)

9. Selanjutnya, mengatur halaman buku-tamu. buka file **buku.alamat.component.css**, isi dengan skrip berikut

   ![41](https://user-images.githubusercontent.com/62318295/88646018-f3d77900-d0ee-11ea-9273-ee9aaab080cb.PNG)

10. Pada file **buku.alamat.component.html** tambahkan skrip berikut

   ![42](https://user-images.githubusercontent.com/62318295/88645976-e9b57a80-d0ee-11ea-92c3-821e80a02264.PNG)

   ![43](https://user-images.githubusercontent.com/62318295/88645988-ede19800-d0ee-11ea-8390-967412df99d4.PNG)

11. pada file **buku-alamat.component.ts**, tambahkan skrip beriku untuk membuat fungsi pemanggilan componentnya agar bisa melakukan perintah CRUD.

    ![44](https://user-images.githubusercontent.com/62318295/88645996-ef12c500-d0ee-11ea-8ecb-a1637edce12a.PNG)

    ![45](https://user-images.githubusercontent.com/62318295/88646004-f1751f00-d0ee-11ea-827f-c1aae1801138.PNG)

    ![46](https://user-images.githubusercontent.com/62318295/88646008-f20db580-d0ee-11ea-885c-004cc40bffda.PNG)

12. pada file **detail-alamat.component.html**, tambahkan skrip berikut.

    ![47](https://user-images.githubusercontent.com/62318295/88648964-b0323e80-d0f1-11ea-988c-e5130cb0f641.PNG)

13. tambahkan skrip seperti berikut pada file **dialog-konfirmasi.component.html** dan **dialog-konfirmasi.component.ts**.

    ![48](https://user-images.githubusercontent.com/62318295/88648999-b9231000-d0f1-11ea-912b-498565b830ec.PNG)

    ![49](https://user-images.githubusercontent.com/62318295/88649021-bc1e0080-d0f1-11ea-9c72-0cd56ea8046d.PNG)

14. Selanjutnya membuat tampilan tambah-alamat. pada file yang di dalam folder tambah-alamat tambahkan skrip berikut pada masing-masing file.

    **Tambah-alamat.component.html**

    ![54](https://user-images.githubusercontent.com/62318295/88649077-c63fff00-d0f1-11ea-9d9b-272b4c4baeb9.PNG)

    ![55](https://user-images.githubusercontent.com/62318295/88648938-a9a3c700-d0f1-11ea-950c-61ff0e5628c2.PNG)

    **Tambah-alamat.component.ts**

    ![56](https://user-images.githubusercontent.com/62318295/88649932-7a418a00-d0f2-11ea-97f4-6a2fde6dd2b3.PNG)

    ![57](https://user-images.githubusercontent.com/62318295/88649954-7e6da780-d0f2-11ea-9f45-c23328e6ac35.PNG)

15. Pada file api.service.ts sesuaikan skrip agar menjadi seperti berikut.

    ![58](https://user-images.githubusercontent.com/62318295/88649827-6433c980-d0f2-11ea-93db-4d8ddaa9cb1a.PNG)

16. tambahkan skrip berikut pada file app.component.ts

    ![63](https://user-images.githubusercontent.com/62318295/88649892-71e94f00-d0f2-11ea-90e1-81f6251f402e.PNG)

    ![64](https://user-images.githubusercontent.com/62318295/88649919-76156c80-d0f2-11ea-88a9-2d6e953ce799.PNG)

    ![65](https://user-images.githubusercontent.com/62318295/88649927-79105d00-d0f2-11ea-82f1-0b0f05ea684e.PNG)

17. masukkan skrip berikut ke dalam file **app.component.css** dan **app.component.html**

    app.component.ts

    ![61](https://user-images.githubusercontent.com/62318295/88649860-6e55c800-d0f2-11ea-93d9-1422a5bcab43.PNG)

    app.component.html

    ![62](https://user-images.githubusercontent.com/62318295/88649883-70b82200-d0f2-11ea-8863-6e504e0e0626.PNG)

18. Selanjutnya membuat tampilan login. Tambahkan skrip berikut ke masing-masing file.

    **login.component.css**

    ![50](https://user-images.githubusercontent.com/62318295/88650943-65b1c180-d0f3-11ea-9e5a-bcfebcb2d332.PNG)
    
    **login.component.html**

    ![51](https://user-images.githubusercontent.com/62318295/88650973-6cd8cf80-d0f3-11ea-917e-98a2a8cc1500.PNG)

    **login.component.ts**

    ![52](https://user-images.githubusercontent.com/62318295/88650987-6fd3c000-d0f3-11ea-94b3-f7aeee99ea01.PNG)

    ![53](https://user-images.githubusercontent.com/62318295/88651015-73674700-d0f3-11ea-9156-32af395126b6.PNG)

19. Tambahkan dan sesuaikan skrip berikut pada file **app-routing.module.ts**

    ![59](https://user-images.githubusercontent.com/62318295/88649851-6ac24100-d0f2-11ea-8c7c-3f382c372372.PNG)

    ![60](https://user-images.githubusercontent.com/62318295/88649855-6c8c0480-d0f2-11ea-9924-273747c122e9.PNG)

20. Selanjutnya, membuat rest api. buka localhost/phpmyadmin. buat databasenya seperti berikut.

    ![77](https://user-images.githubusercontent.com/62318295/88666134-d82d9c00-d109-11ea-9730-7e5bd4cfb3be.PNG)

21. unduh terlebih dahulu codeigniter 3 di  https://codeigniter.com/download. ekstrak file, lalu ubah nama folder menjadi rest-api. Lalu, pindahkan folder ke xampp/htdocs.

    ![71](https://user-images.githubusercontent.com/62318295/88666087-c946e980-d109-11ea-9e90-93790e3e782c.PNG)

22. Buka folder rest-api di editor. Lalu, buka file Application/Config/Database.php , sesuaikan menjadi seperti berikut ini.

    ![72](https://user-images.githubusercontent.com/62318295/88666093-cba94380-d109-11ea-83ef-a742a0075355.PNG)

23. Buat file Api.php di dalam folder Controllers.

    ![73](https://user-images.githubusercontent.com/62318295/88666097-ccda7080-d109-11ea-881e-04ddba479db5.PNG)

24. Sesuaikan skrip kode nya menjadi seperti di bawah ini.

    ![74](https://user-images.githubusercontent.com/62318295/88666100-ce0b9d80-d109-11ea-9589-27d329b5238b.PNG)

    ![75](https://user-images.githubusercontent.com/62318295/88666105-cf3cca80-d109-11ea-9f75-a1fd2230bd7c.PNG)
    

# Hasilnya

* Tampilan Login 

  ![3](https://user-images.githubusercontent.com/62318295/88668126-6a36a400-d10c-11ea-96e1-8f009ba7a8c5.PNG)

* Notifikasi Password dan email harus diisi

  ![4 1](https://user-images.githubusercontent.com/62318295/88668131-6c006780-d10c-11ea-83dc-769118ecf5d3.PNG)

  ![4](https://user-images.githubusercontent.com/62318295/88668137-6dca2b00-d10c-11ea-9ec7-1f1aa9b3b320.PNG)
 
* Tampilan Tambah Data (Create)

  ![5](https://user-images.githubusercontent.com/62318295/88668151-715db200-d10c-11ea-8b58-e41dad18324b.PNG)

* Tampilan Detail Data (Read)

  ![6](https://user-images.githubusercontent.com/62318295/88668165-7589cf80-d10c-11ea-84fa-d7d2e5ab88eb.PNG)

* Tampilan Mengedit Data (Update)

  ![8](https://user-images.githubusercontent.com/62318295/88668115-673bb380-d10c-11ea-8706-0fb11177621e.PNG)

* Tampilan Hapus Data (Delete)

  ![7](https://user-images.githubusercontent.com/62318295/88668189-7f133780-d10c-11ea-8cb7-6be385212089.PNG)
