## Langkah-langkah

### Memulai Angular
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

### Memasang Template
1. Lalu tuliskan perintah ng add @angular/material jika masih error seperti dibawah ini
   ![9](https://user-images.githubusercontent.com/62317649/78892419-877b3000-7a93-11ea-9dc9-9656ca10a0fc.PNG)
   
    Maka artinya dicek kembali pada file node_modules bagian package-lock.json sudah ada atau belum, karena saya belum ada maka copy pada project kemarin baru di run kembali perintah ng add @angular/material. Jika berhasil maka akan seperti di bawah ini:

    ![10](https://user-images.githubusercontent.com/62317649/78892692-08d2c280-7a94-11ea-829c-8a5b36e3850a.PNG)

2. Kemudian jika sudah membuka file app.module.ts tambahkan beberapa perintah seperti pada materi yang telah diberikan.

   ![11](https://user-images.githubusercontent.com/62317649/78894023-88619100-7a96-11ea-9b14-a21b60f28e97.PNG)

3. Lalu membuka file app.component.html dan menghapus semua coding yang di bawakan oleh angular, diganti dengan coding yang sudah diberikan di materi. Seperti di bawah ini:

   ![12](https://user-images.githubusercontent.com/62317649/78894221-eb532800-7a96-11ea-8876-9b0a8ef07f3a.PNG)

   Kemudian ketika di cek pada localhost:4200 menjadi seperti di bawah ini:

   ![13](https://user-images.githubusercontent.com/62317649/78894384-22c1d480-7a97-11ea-960b-7ca788640493.PNG)

### Membuat Toolbar

1. Tambahkan CSS pada file app.component.css seperti di bawah ini :

   ![15](https://user-images.githubusercontent.com/62317649/78895304-c6f84b00-7a98-11ea-9140-0b3c4de700dd.PNG)

2. Kemudian tambahkan komponen Button pada app.module.ts seperti di bawah ini:

   ![14](https://user-images.githubusercontent.com/62317649/78895307-c8c20e80-7a98-11ea-8d06-3ef8f3d7af77.PNG)

3. Lalu tambahkan juga button pada app.component.html didalam toolbar, seperti di bawah ini :
     ![16](https://user-images.githubusercontent.com/62317649/78895646-6ae1f680-7a99-11ea-9f9f-41de55171533.PNG)

     Maka tampilan pada localhost akan seperti ini:
     ![17](https://user-images.githubusercontent.com/62317649/78895938-d926b900-7a99-11ea-8882-af2435deb779.PNG)

### Membuat Card Daftar Alamat
1. Selanjutnya masukkan komponen Card,List dan Icon kedalam app.module.ts
     ![18](https://user-images.githubusercontent.com/62317649/78897085-d1681400-7a9b-11ea-80fe-7e833b5d604e.PNG)

2. Kemudian tambahkan coding sesuai dengan materi yang sudah diberikan pada app.component.html untuk menampilkan gambar dengan nama seperti di bawah ini :

    ![19](https://user-images.githubusercontent.com/62317649/78900095-8f8d9c80-7aa0-11ea-8bf1-b4a9293b8ba5.PNG)
     
3. Lalu tambahkan coding CSS pada app.component.css untuk membuat tampilan card yang memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan di bawah. Seperti di bawah ini:

    ![20](https://user-images.githubusercontent.com/62317649/78900107-91eff680-7aa0-11ea-89f2-34b0c883e310.PNG)

4. Maka tampilan akan menjadi seperti di bawah ini :
    ![21](https://user-images.githubusercontent.com/62317649/78900117-95837d80-7aa0-11ea-9072-6fb0de68397c.PNG)

### Membuat List Menu

1. Jika sudah kemudian tambahkan coding menu pada app.module.ts
    ![22](https://user-images.githubusercontent.com/62317649/78901518-a208d580-7aa2-11ea-985b-e532523bbfc4.PNG)

2. Kemudian tambahkan coding menu pada app.component.html. Perhatikan baik-baik dalam penempatan tambahan coding karena dapat mempengaruhi hasil.

    ![23](https://user-images.githubusercontent.com/62317649/78912046-56a9f380-7ab1-11ea-9775-ecc4bd5b57a5.PNG)

3. Maka tampilan localhost akan menjadi seperti ini:
    ![24](https://user-images.githubusercontent.com/62317649/78912299-a12b7000-7ab1-11ea-9b1c-8d726dd63d6f.PNG)

### Dialog Penambahan Alamat

1. Lalu membuat modul dialog tambahkan pada app.module.ts, seperti di bawah ini:
    
    ![25](https://user-images.githubusercontent.com/62317649/78913077-a937df80-7ab2-11ea-8261-1c6528326e7f.PNG)

2. Selanjutnya tambahkan component baru untuk dialog melalui terminal ng generate component tambah-alamat, maka akan menjadi seperti di bawah ini:

    ![26](https://user-images.githubusercontent.com/62317649/78913476-4135c900-7ab3-11ea-82b2-6745191e3019.PNG)

3. Komponen baru yang sudah ditambahkan secara otomatis menambahkan kode baru pada app.module.ts
    ![27](https://user-images.githubusercontent.com/62317649/78913951-f8cadb00-7ab3-11ea-931b-cc5f811b8b60.PNG)

4. Karena komponen tersebut akan ditampilkan sebagai Dialog, maka kita perlu menambahkan pada atribut seperti di bawah ini pada app.module.ts
   
    ![5](https://user-images.githubusercontent.com/62317649/78995336-5589cc80-7b6c-11ea-90ea-483545adac1f.PNG)

5. Untuk mendesain HTML maka tambahkan alamat baru pada file tambah-alamat.component.html.

    ![29](https://user-images.githubusercontent.com/62317649/78915744-96bfa500-7ab6-11ea-93fa-c59de508f0b0.PNG)

6. Kemudian tambahkan perintah untuk menampilkan dialog dengan menambahkan code pada app.component.ts
    ![1](https://user-images.githubusercontent.com/62317649/78989144-f3759b00-7b5c-11ea-9e9c-c8c46e70df67.PNG)

7. Menambahkan trigger pada tomol TAMBAH ALAMAT, dengan menggunakan perintah (click)="tambahAlamat()"

    ![2](https://user-images.githubusercontent.com/62317649/78989316-7bf43b80-7b5d-11ea-87c4-e44ade6068ff.PNG)

8. Maka tampilan sementara akan seperti di bawah ini:
    ![6](https://user-images.githubusercontent.com/62317649/78995852-7b63a100-7b6d-11ea-8395-ea254fce713e.PNG)

### Dialog Detail Alamat
1. Selanjutnya menambahkan detail-alamat dengan melakukan perintah pada cmd ng generate component detail-alamat

    ![3](https://user-images.githubusercontent.com/62317649/78991770-e60fdf00-7b63-11ea-9c61-0ce92f41297d.PNG)
   
2. Kemudian tambahkan coding pada detail-alamat.component.html seperti di bawah ini:

    ![7](https://user-images.githubusercontent.com/62317649/78996892-be267880-7b6f-11ea-83c5-9b086b2abfce.PNG)

3. Tambahkan komponen detail-alamat yang sudah ada ke dalam entrycomponent pada app.module.ts
     
    ![8](https://user-images.githubusercontent.com/62317649/78997194-4573ec00-7b70-11ea-9f3c-b1cdaa8049f1.PNG)

4. Jika sudah kemudian tambahkan komponen detailalamatcomponent dan fungsi membuka dialog pada app.component.ts

    ![9](https://user-images.githubusercontent.com/62317649/78998115-22e2d280-7b72-11ea-8960-638860753281.PNG)

5. Lalu panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu

    ![10](https://user-images.githubusercontent.com/62317649/78998304-8a991d80-7b72-11ea-8c50-792a15661ac1.PNG)

### Membuat Dialog Konfirmasi Hapus Data
1. Maka tampilan akan menjadi seperti di bawah ini
    ![11](https://user-images.githubusercontent.com/62317649/78998675-4c502e00-7b73-11ea-99c8-4335a9e8d57b.PNG)

2. Selanjutnya membuat komponen dialog-konfirmasi menggunakan perintah ng g c dialog-konfirmasi

    ![12](https://user-images.githubusercontent.com/62317649/78998894-c385c200-7b73-11ea-9104-16dbbf9d516d.PNG)

3. Kemudian menambahkan dialogkonfirmasicomponent pada atribut entrycomponent pada app.module.ts
    
    ![13](https://user-images.githubusercontent.com/62317649/78999056-0f386b80-7b74-11ea-9eb4-b5611b680988.PNG)

4. Lalu import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.

    ![14](https://user-images.githubusercontent.com/62317649/78999451-d8af2080-7b74-11ea-99d5-fcd3579ad75e.PNG)

5. Kemudian tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html

    ![15](https://user-images.githubusercontent.com/62317649/78999781-87ebf780-7b75-11ea-96e2-74bbf1271a59.PNG)

6. Selanjutnya tambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.component.ts

     ![17](https://user-images.githubusercontent.com/62317649/79002200-2417fd80-7b7a-11ea-95bd-604e645903ab.PNG)

### Mengatur Koneksi HTTP Angular

1. Yang kita lakukan adalah memasang modul HTTP pada app.module.ts, seperti di bawah ini:

   ![1](https://user-images.githubusercontent.com/62317649/79035349-c6ba9580-7be7-11ea-8fdd-7dd0d7f329f1.PNG)

2. Setelah itu membuat api.servise.ts dengan perintah ng g services api

   ![2](https://user-images.githubusercontent.com/62317649/79035378-22851e80-7be8-11ea-80c4-23bc21f2cf32.PNG)

3. Jika sudah kemudian, tuliskan coding sesuai dengan module pada api.service.ts

   ![3](https://user-images.githubusercontent.com/62317649/79035417-96272b80-7be8-11ea-95cb-ffcfab437a4f.PNG)

4. Selanjutnya membuat fungsi pada api.service.ts

   ![4](https://user-images.githubusercontent.com/62317649/79035454-16e62780-7be9-11ea-88e6-f7370d0f553e.PNG)

5. Kemudian tambahkan code sesuai pada modul di app.component.ts

   ![6](https://user-images.githubusercontent.com/62317649/79036112-1b154380-7bef-11ea-9023-1bb3dd8a8f2d.PNG)

6. Jika sudah semua, kemudian buka aplikasi xampp untuk mengaktifkan apache dan mysql. Baru pada localhost:4200 tekan ctrl+shift+i kemudian klik status, jika masih merah pada status tandanya belum aktif, jika sudah aktif maka tandanya akan seperti di bawah ini:

   ![7](https://user-images.githubusercontent.com/62317649/79036246-975c5680-7bf0-11ea-900a-48b630c43ae5.PNG)

### Menyediakan Data pada API

1. Membuat database dengan menggunakan alamat localhost/phpmyadmin, database yang baru dengan nama buku_alamat.

   ![9](https://user-images.githubusercontent.com/62317649/79042360-4749b800-7c21-11ea-947f-d8e06c3c9351.PNG)

2. Kemudian pada Nama diisikan dnegan alamat kemudian pada kolom dituliskan 8, lalu kirim

   ![10](https://user-images.githubusercontent.com/62317649/79042398-c6d78700-7c21-11ea-8052-fcaa1fd4db28.PNG)

3. Lalu isikan tabel tersebut 8 kolom yang berisi id, nama, hp, email, alamat, kota, provinsi, kode_pos

   ![11](https://user-images.githubusercontent.com/62317649/79042729-33ec1c00-7c24-11ea-948c-6dcae43b33ab.PNG)

4. Jika sudah akan menjadi detail dari kolom alamat, jangan lupa untuk menjadikan id sebagai primary

   ![12](https://user-images.githubusercontent.com/62317649/79042833-31d68d00-7c25-11ea-88ef-874fb7eb339c.PNG)

5. Kemudian klik/centang id pilih ubah dan centang A_I dan kirim.

   ![13](https://user-images.githubusercontent.com/62317649/79042917-db1d8300-7c25-11ea-8da5-9bf753d5d4d4.PNG)

6. Kemudian isikan SQL seperti di bawah ini

   ![14](https://user-images.githubusercontent.com/62317649/79043118-68150c00-7c27-11ea-9e96-54e18a36f861.PNG)

7. Lalu isikan pada database dengan nama database yang sudah dibuat tadi pada database.php

   ![15](https://user-images.githubusercontent.com/62317649/79043374-fd64d000-7c28-11ea-9c65-43be60585809.PNG)

8. Lalu buka file Api.php

   ![16](https://user-images.githubusercontent.com/62317649/79043514-d35fdd80-7c29-11ea-88b4-71998494f97e.PNG)

### Menampilkan Data pada Aplikasi Angular

1. Pertama update file api.service.ts seperti di bawah ini

   ![2](https://user-images.githubusercontent.com/62317649/79043716-12daf980-7c2b-11ea-831d-86012b0d1eaa.PNG)

2. Kemudian update juga pada app.component.ts

   ![4](https://user-images.githubusercontent.com/62317649/79044527-d231af00-7c2f-11ea-84c0-12c2b52ed0d9.PNG)
   
3. Lalu jalankan pada localhost dengan ctrl+shift+i, lihat bagian network file data

   ![4](https://user-images.githubusercontent.com/62317649/79044418-3b64f280-7c2f-11ea-96ae-2dd1cc673933.PNG)

4. Kemudian tambahkan coding sesuai pada modul pada app.component.html

   ![6](https://user-images.githubusercontent.com/62317649/79045377-f8a61900-7c34-11ea-879f-173480d346a4.PNG)

5. Maka tampilan akan menjadi seperti di bawah ini:

   ![5](https://user-images.githubusercontent.com/62317649/79045322-b086f680-7c34-11ea-9933-205a756899b9.PNG)


### Menambahkan Data Baru

1. Buka kembali file api.service.ts dan sesuaikan dengan kode yang ada di modul

   ![1](https://user-images.githubusercontent.com/62317649/79045618-48391480-7c36-11ea-8999-e02efc66ca1c.PNG)

2. Kemudian tambahkan kode sesuai modul pada file tambah-alamat.component.ts

   ![10](https://user-images.githubusercontent.com/62317649/79068697-028e5180-7cf3-11ea-975c-6db21ba6675a.PNG)

3. Kemudian tambahkan kode sesuai modul pada file tambah-alamat.component.html

   ![3](https://user-images.githubusercontent.com/62317649/79046123-2725f300-7c39-11ea-85cc-bdf6d4599f04.PNG)
 
4. Jika sudah kemudian tambahkan pada app.module.ts

   ![4](https://user-images.githubusercontent.com/62317649/79046628-5d18a680-7c3c-11ea-9ac1-2f10b7ed8302.PNG)

### Membuat List Daftar Alamat Otomatis Diperbarui

   Tambahkan kode pada file app.component.ts
   
   ![5](https://user-images.githubusercontent.com/62317649/79046754-ed56eb80-7c3c-11ea-8663-fd17b35f22e0.PNG)

### Menampilkan Data

1. Sesuaikan trigger pada app.component.html

   ![6](https://user-images.githubusercontent.com/62317649/79046833-4fafec00-7c3d-11ea-829f-ed261865b7bd.PNG)

2. Tambahkan kode pada app.component.ts sesuaikan dengan modul

   ![7](https://user-images.githubusercontent.com/62317649/79046930-d238ab80-7c3d-11ea-8302-e4b50a7294ab.PNG)

3. Tambahkan kode pada detail-alamat.compone.ts sesuaikan dengan modul

   ![12](https://user-images.githubusercontent.com/62317649/79069465-a9c1b780-7cf8-11ea-8d63-20e242f73dde.PNG)

4. Lalu tambahkan kode sesuai modul pada file detail-alamat.component.html

   ![9](https://user-images.githubusercontent.com/62317649/79047324-1927a080-7c40-11ea-99a0-38590277e24d.PNG)


### Memperbarui Data

1.  Edit data sesuai modul tambahkan coding seperti di bawah ini 
    
    ![13](https://user-images.githubusercontent.com/62317649/79070972-29ed1a80-7d03-11ea-91cf-ad8ae7862f1f.PNG)

2. Jika sudah sesuaikan code pada app.component.ts
 
   ![14](https://user-images.githubusercontent.com/62317649/79071106-05457280-7d04-11ea-8592-94f4cde7e7ec.PNG)

3. Kemudian tambahkan coding sesuai pada modul pada file tambah-alamat.component.ts

   ![15](https://user-images.githubusercontent.com/62317649/79071572-b2b98580-7d06-11ea-9f79-a53a8b9c89b0.PNG)

4. Kemudian sesuaikan coding pada file app.component.ts
 
   ![16](https://user-images.githubusercontent.com/62317649/79071650-193ea380-7d07-11ea-8f8f-5b7438890282.PNG)

5. Ketika kita menambahkan ubah pada api, maka di cmd akan error karena belum ditambahkan di file api.service.ts
   
   ![17](https://user-images.githubusercontent.com/62317649/79072015-f1e8d600-7d08-11ea-93e5-a110cbaf675a.PNG)

6. Maka Kita Perlu untuk menambahkan seperti di bawah ini

  ![18](https://user-images.githubusercontent.com/62317649/79072049-1e045700-7d09-11ea-9e10-c3bfa94173d3.PNG)

### Menghapus Data

1. Sesuaikan kode dengan modul pada file app.component.ts

   ![21](https://user-images.githubusercontent.com/62317649/79072458-5016b880-7d0b-11ea-82b9-0934722ef62f.PNG)

2. Pastikan tombol sudah dilengkapi paramter id

   ![20](https://user-images.githubusercontent.com/62317649/79072178-cca89780-7d09-11ea-8688-91064a7f3524.PNG)

### Mendistribusikan Aplikasi ke Website

1. Tuliskan perintah ng build --base-href ./

   ![22](https://user-images.githubusercontent.com/62317649/79072603-25792f80-7d0c-11ea-9f79-abb268fee887.PNG)

2. Kemudian pindahkan isi folder pada htdocs di xampp dengan nama folder buku-alamat.

   ![23](https://user-images.githubusercontent.com/62317649/79072712-aa644900-7d0c-11ea-88b4-ea518937cdb2.PNG)

### Hasil akhir

1. Ketika menambahkan tambah alamat

   ![24](https://user-images.githubusercontent.com/62317649/79089025-bc76d380-7d6e-11ea-9acf-6b325adf2d6e.PNG)

2. Tampilan sesudah di tambah alamat

   ![25](https://user-images.githubusercontent.com/62317649/79089063-e203dd00-7d6e-11ea-9820-1e5ff9e4d48e.PNG)

3. Tampilan di lihat pada detail

   ![26](https://user-images.githubusercontent.com/62317649/79089096-05c72300-7d6f-11ea-8bdd-09572dc17488.PNG

4. Kemudian kita edit Kota menjadi Bantul, dan di lihat dari detail

   ![27](https://user-images.githubusercontent.com/62317649/79089188-5fc7e880-7d6f-11ea-875b-72f01429b76f.PNG)

5. Lalu kita pilih delete

   ![28](https://user-images.githubusercontent.com/62317649/79089202-7a9a5d00-7d6f-11ea-9354-f1b710a2a46c.PNG)

6. Tampilan akhir setelah di hapus

   ![29](https://user-images.githubusercontent.com/62317649/79089217-930a7780-7d6f-11ea-988a-39e1498f7544.PNG)


SEKIAN ATAS BEBERAPA HARI IBADAH NGODING, SEMOGA DIBERIKAN KESEHATAN UNTUK KITA SEMUA
SEKIAN DAN TERIMA KASIH :).






