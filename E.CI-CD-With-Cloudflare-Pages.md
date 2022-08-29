# CI/CD
CI/CD adalah metode pengiriman code secara otomatis hingga aplikasi/code itu sudah siap rilis dan dijalankan ke public agar
      memudahkan dan meminimalisir human error yang sering terjadi

CI:Continuous Integration gunanya untuk melakukan pekerjaan otomatis dalam menjalankan code,build,test dan memastikan tidak terjadinya error 
   dalam menjalankan code 

CD:Continuous Delpoyment  adalah perilisan aplikasi ke server agar siap digunakan oleh user public

![ci-cd-diagram](https://user-images.githubusercontent.com/111863692/187205709-8ba6ef1c-55b8-4ea2-8238-217a53b2c69c.png)

## fork reopsitori

1.pilih repositori yang ingin difork,lalu click forkd dibagian kanan atas

![fork1](https://user-images.githubusercontent.com/111863692/187206243-6978ce99-9d02-40d3-aa3f-28ba93ac71cb.png)

2.setelah itu click create fork

![fork2](https://user-images.githubusercontent.com/111863692/187206518-a22fe0c7-dce7-447c-84dc-bd61636998aa.png)

3.maka bisa dilihat kiri atas repositori yang difork telah pindah ke akun git anda

![fork3](https://user-images.githubusercontent.com/111863692/187206663-56a7ea59-67e4-4a94-a43e-9c48e5fcfe55.png)

## Setup CI/CD sederhana

1.masuk akun cloudflare yang telah dibuat lalu akan muncul menu awal seperti ini

![cloudfare1](https://user-images.githubusercontent.com/111863692/187136378-7c4858dc-0d90-4b38-8156-a3708baaac90.png)

2.click dibagian kiri menu **pages**, click connect to git agar menghubungkan cloudflare dengan akun git kalian

![cldflare2](https://user-images.githubusercontent.com/111863692/187136666-631185f1-f032-49b0-a1d0-5c80f36421b3.png)

3.jika pilih **all repository** maka semua repository yang ada di akun git anda akan terbaca dan di masukkan ke list cloudflare 

  jika pilih **only selected repository** maka repository yang dipilih oleh anda saja yang akan terbaca dan di masukkan ke list cloudflare

  setelah melakukan pemilihan click install  & authorize

![CF4](https://user-images.githubusercontent.com/111863692/187136998-7f32a460-4413-4460-8e93-de6749fff62b.png)

4.maka akan muncul repository git anda di cloudflare, pilih repository yang ingin disetup lalu click begin setup

![cf5](https://user-images.githubusercontent.com/111863692/187137920-21bf7d9a-1cb4-4e91-b06c-2e5121632bea.png)

5.pakai framework preset create react app

![cf7](https://user-images.githubusercontent.com/111863692/187138179-eea71ebf-0475-4a9c-9b44-ca45a039950c.png)

6.tunggu berikut proses build dan deployment CI/CD pada code sedang di lakukan di proses ini juga jika di code ada kesalahan maka dari 
 
  cloudflare itu sendiri akan memberitahu kesalahan kalian

![cf8](https://user-images.githubusercontent.com/111863692/187138396-53403ee4-211c-4fa3-8a9f-4290a64c969e.png)

7.jika proses sudah berhasil dilakukan click continue to project

![cd9 new](https://user-images.githubusercontent.com/111863692/187139056-8b7a73fa-134a-4d81-a0d0-1b091ad68c84.png)

8.setelah itu copy paste link domain atau bisa click visit site

![cf10](https://user-images.githubusercontent.com/111863692/187139374-c6b6005e-69ab-465a-aa75-900ed146bdf5.png)

9.maka anda akan langsung dibawa ke link aplikasi yang telah dibuat tadi

![cf11](https://user-images.githubusercontent.com/111863692/187139645-5c5c4b8b-4b8e-4a3c-859f-fe3a77e7036c.png)

10.berikut kita akan mencoba bagaimana metode CI/CD itu bekerja, maka kita melakukan perubahan title wayshub diindex.html menjadi wayshub- 
   fasha athaya pada aplikasi yang sudah di delpoy tadi, jangan lupa di save perubahannya

![cf12](https://user-images.githubusercontent.com/111863692/187139981-b2f7657b-053b-405d-b41e-4512b7ba9e77.png)

11.kembali ke menu pages tadi dicloudflarenya maka akan muncul seperti ini

![cf13](https://user-images.githubusercontent.com/111863692/187140172-76bfe9ca-7885-4600-9f15-a4598c73cb45.png)

12.seperti tadi tunggu proses hingga selesai setelah selesai dan success, masuk ke link yang sudah diberikan atau kalian bisa langsung 
   refresh webpage pada link aplikasi yang telah dibuat sebelumnya

![cf14](https://user-images.githubusercontent.com/111863692/187140323-d273e64b-7cf3-4a3b-b036-e1ae58107554.png)

13.bisa dilihat title berganti sesuai yang diganti maka proses yang dilakukan telah berhasil

![cf15](https://user-images.githubusercontent.com/111863692/187140756-7ecca80f-66e4-4b8d-8ef7-4e3de5600ea6.png)

