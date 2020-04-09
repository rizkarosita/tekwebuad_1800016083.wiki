## Langkah-langkah
1. Membuka cmd terlebih dahulu, kemudian pindah dari direktori C ke direktori D, kemudian tuliskan perintah ng new buku-alamat. 
    ![1](https://user-images.githubusercontent.com/62317649/78791953-b5e90480-79da-11ea-8308-d35c356e3e54.PNG)

   Dari gambar diatas dapat diketahui bahwa perintah yang dimuat dalam cmd yang saya buat error. Solusi dari error ini adalah menurut cara saya yang dibantu teman saya dengan cara menuliskan perintah ng new buku-alamat --skip-install. 
   ![7](https://user-images.githubusercontent.com/62317649/78891988-b6dd6d00-7a92-11ea-8b95-21d7d1f404f7.PNG)

   ![8](https://user-images.githubusercontent.com/62317649/78892097-f015dd00-7a92-11ea-8846-7fa28a75b106.PNG)

2. Jika sudah kemudian tuliskan perintah cd buku-alamat

   ![3](https://user-images.githubusercontent.com/62317649/78792708-afa75800-79db-11ea-912b-dcdd8b2b0b84.PNG)

3. Kemudian jika sudah masuk ke dalam folder buku-alamat lalu tuliskan perintah ng s atau ng serve, maka akan menjadi seperti di bawah ini.

   ![4](https://user-images.githubusercontent.com/62317649/78792929-f85f1100-79db-11ea-82aa-16608b2e6004.PNG)

4. Jika sudah pencet ctrl+c agar bisa mengetikan perintah lagi kemudian pilih yes.

   ![5](https://user-images.githubusercontent.com/62317649/78794048-6a842580-79dd-11ea-86d7-1623e5bc7a39.PNG)
5. Lalu tuliskan perintah ng add @angular/material jika masih error seperti dibawah ini
   ![9](https://user-images.githubusercontent.com/62317649/78892419-877b3000-7a93-11ea-9dc9-9656ca10a0fc.PNG)
   
    Maka artinya dicek kembali pada file node_modules bagian package-lock.json sudah ada atau belum, karena saya belum ada maka copy pada project kemarin baru di run kembali perintah ng add @angular/material. Jika berhasil maka akan seperti di bawah ini:

    ![10](https://user-images.githubusercontent.com/62317649/78892692-08d2c280-7a94-11ea-829c-8a5b36e3850a.PNG)

6. Kemudian jika sudah membuka file app.module.ts tambahkan beberapa perintah seperti pada materi yang telah diberikan.

   ![11](https://user-images.githubusercontent.com/62317649/78894023-88619100-7a96-11ea-9b14-a21b60f28e97.PNG)

7. Lalu membuka file app.component.html dan menghapus semua coding yang di bawakan oleh angular, diganti dengan coding yang sudah diberikan di materi. Seperti di bawah ini:

   ![12](https://user-images.githubusercontent.com/62317649/78894221-eb532800-7a96-11ea-8876-9b0a8ef07f3a.PNG)

   Kemudian ketika di cek pada localhost:4200 menjadi seperti di bawah ini:

   ![13](https://user-images.githubusercontent.com/62317649/78894384-22c1d480-7a97-11ea-960b-7ca788640493.PNG)

8. Tambahkan CSS pada file app.component.css seperti di bawah ini :

   ![15](https://user-images.githubusercontent.com/62317649/78895304-c6f84b00-7a98-11ea-9140-0b3c4de700dd.PNG)

9. Kemudian tambahkan komponen Button pada app.module.ts seperti di bawah ini:

   ![14](https://user-images.githubusercontent.com/62317649/78895307-c8c20e80-7a98-11ea-8d06-3ef8f3d7af77.PNG)

10. Lalu tambahkan juga button pada app.component.html didalam toolbar, seperti di bawah ini :
     ![16](https://user-images.githubusercontent.com/62317649/78895646-6ae1f680-7a99-11ea-9f9f-41de55171533.PNG)

     Maka tampilan pada localhost akan seperti ini:
     ![17](https://user-images.githubusercontent.com/62317649/78895938-d926b900-7a99-11ea-8882-af2435deb779.PNG)

11. Selanjutnya masukkan komponen Card,List dan Icon kedalam app.module.ts
     ![18](https://user-images.githubusercontent.com/62317649/78897085-d1681400-7a9b-11ea-80fe-7e833b5d604e.PNG)

12. Kemudian tambahkan coding sesuai dengan materi yang sudah diberikan pada app.component.html untuk menampilkan gambar dengan nama seperti di bawah ini :

    ![19](https://user-images.githubusercontent.com/62317649/78900095-8f8d9c80-7aa0-11ea-8bf1-b4a9293b8ba5.PNG)
     
13. Lalu tambahkan coding CSS pada app.component.css untuk membuat tampilan card yang memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan di bawah. Seperti di bawah ini:

    ![20](https://user-images.githubusercontent.com/62317649/78900107-91eff680-7aa0-11ea-89f2-34b0c883e310.PNG)

14. Maka tampilan akan menjadi seperti di bawah ini :
    ![21](https://user-images.githubusercontent.com/62317649/78900117-95837d80-7aa0-11ea-9072-6fb0de68397c.PNG)

15. Jika sudah kemudian tambahkan coding menu pada app.module.ts
    ![22](https://user-images.githubusercontent.com/62317649/78901518-a208d580-7aa2-11ea-985b-e532523bbfc4.PNG)

16. Kemudian tambahkan coding menu pada app.component.html. Perhatikan baik-baik dalam penempatan tambahan coding karena dapat mempengaruhi hasil.

    ![23](https://user-images.githubusercontent.com/62317649/78912046-56a9f380-7ab1-11ea-9775-ecc4bd5b57a5.PNG)

17. Maka tampilan localhost akan menjadi seperti ini:
    ![24](https://user-images.githubusercontent.com/62317649/78912299-a12b7000-7ab1-11ea-9b1c-8d726dd63d6f.PNG)

18. Lalu membuat modul dialog tambahkan pada app.module.ts, seperti di bawah ini:
    
     ![25](https://user-images.githubusercontent.com/62317649/78913077-a937df80-7ab2-11ea-8261-1c6528326e7f.PNG)

19. Selanjutnya tambahkan component baru untuk dialog melalui terminal ng generate component tambah-alamat, maka akan menjadi seperti di bawah ini:

    ![26](https://user-images.githubusercontent.com/62317649/78913476-4135c900-7ab3-11ea-82b2-6745191e3019.PNG)

20. Komponen baru yang sudah ditambahkan secara otomatis menambahkan kode baru pada app.module.ts
    ![27](https://user-images.githubusercontent.com/62317649/78913951-f8cadb00-7ab3-11ea-931b-cc5f811b8b60.PNG)

21. Karena komponen tersebut akan ditampilkan sebagai Dialog, maka kita perlu menambahkan pada atribut seperti di bawah ini pada app.module.ts
   
     ![28](https://user-images.githubusercontent.com/62317649/78914679-f3ba5b80-7ab4-11ea-8ef8-215dd7cc3bb4.PNG)

22. Untuk mendesain HTML maka tambahkan alamat baru pada file tambah-alamat.component.html.

    ![29](https://user-images.githubusercontent.com/62317649/78915744-96bfa500-7ab6-11ea-93fa-c59de508f0b0.PNG)

23. Kemudian tambahkan perintah untuk menampilkan dialog dengan menambahkan code pada app.component.ts

    

 
     






