# Version Control Systems
 adalah sebuah tools yang digunakan untuk memanajemen perubahan dari code.

# GIT
salah satu version control system yang memiliki fitur penyimpanan git tidak hanya berada dalam satu tempat saja. Tetapi semua orang yang terlibat dalam pengkodean proyek akan menyimpan database git, sehingga akan memudahkan dalam mengelola proyek baik offline maupun online

## GIT config
1.langkah ini awal yang di perlukan agar dapat terhubung ke akun kalian melalui terminal

**!PASTIKAN KALIAN MEMASUKKAN AKUN GIT YANG SUDAH DI BUAT**

git config --global user.name "your.github-user.name"

git config --global user.email "your.github-user.email"

2.maka akan muncul seperti ini

![akan muncul 2 baris seperti di atas user](https://user-images.githubusercontent.com/111863692/186808138-84a1f9ef-3f5f-4653-bb33-9d9c8af1e0fa.png)

  untuk yang baru awal memasukkan hanya akan muncul keterangan user.name dan user.email

## memasukkan ssh key 

  1.SSH key berguna untuk mengintegrasikan antara repository local anda dengan platform github. gunakan perintah `ssh-keygen`
    nanti akan ada konfirmasi peletakkan ssh key dan memasukkan pass untuk ssh key tekan enter saja untuk peletakkan ssh key agar meletak 
    sesuai default

  2.Untuk lokasi SSH key yang sudah kalian generate tadi berada di .ssh/id_rsa.pub. Jika sudah lakukan copy pada SSH-key tersebut.

    `cat .ssh/id_rsa.pub

![ssh key](https://user-images.githubusercontent.com/111863692/186821455-cb0baa39-bf0e-4f61-b41a-bdbc28d06f2c.png)

3.setting ssh key untuk git, masuk ke aplikasi/web github, pilih profile bagian kanan lalu pilih settings

![ssh key 2](https://user-images.githubusercontent.com/111863692/186821583-40004d51-d809-4719-8b9f-5a1e67fc5421.png)

4.lalu pilih menu SSH key ang GPG key, pilih new ssh key

![ssh key 3](https://user-images.githubusercontent.com/111863692/186821700-81f12660-b7e8-4a73-a230-229338efee61.png)

5.lalu paste ssh key yang kalian copy tadi, lalu pilih add ssh key

![paste ssh key yang kalian copy tad](https://user-images.githubusercontent.com/111863692/186821846-8e35d0d0-deab-4019-ba2b-bf7acf056762.png)

6.maka ssh key kalian sudah terintegrasi dengan github

![ssh k4](https://user-images.githubusercontent.com/111863692/186822034-61adf8a3-8c60-4b17-b219-f0c597f8758e.png)


# cara membuat repository, branch dan push masing masing aplikasi

  Repository adalah suatu penyimpanan file project.

  dimana kamu bisa menyimpan apapun yang berkaitan dengan project kalian, seperti code, gambar, ataupun audio.
 
  repo sendiri bertempat di penyimpanan atau storage github atau repository local di komputer anda.

1.click new di bagian kiri

![1G](https://user-images.githubusercontent.com/111863692/186748350-11142e93-521b-456d-955a-53897f2e5dbf.png)

2.setelah itu masukkan nama repositori, tentukan deskripsi (optional) dan visibility
 
![2G](https://user-images.githubusercontent.com/111863692/186748692-9bcc1bb0-92c9-4198-83b4-5180c0c50516.png)

3.lalu pilih create repository di git

![3G](https://user-images.githubusercontent.com/111863692/186748813-fee5c603-6563-4048-829c-a837be4ba82c.png)

4.lakukan inisiasi di terminal dengan code `git init nama_repository`

![git init 11](https://user-images.githubusercontent.com/111863692/186750594-9d8efe4d-d690-4606-af0c-fad2685db9e6.png)

5. agar repository terintergrasi dengan terminal linux harus add git remote pastikan ssh key linux sudah di buat dan di masukkan di setting 
   git (masih di file yang sudah di inisiasi tadi)

   copy link ssh

![make repo1](https://user-images.githubusercontent.com/111863692/186749162-bda51beb-655f-428d-bce4-04997c394145.png)

6.setelah itu git remote add nodejs git@github.com:fasha00/nodejs.git

7.untuk memastikan git remote terintergrasi bisa cek `git remote -v`

![gitremote1](https://user-images.githubusercontent.com/111863692/186750112-7a14cc42-d0f7-4277-aab8-190502d67a93.png)

8.bisa tambahkan file yang telah di buat ke repositori (nama_repositori) 

![listnode](https://user-images.githubusercontent.com/111863692/186751046-26767ad0-072b-424e-8d2a-b89b622f6bd0.png)

9.jika sudah ada filenya lakukan perintah git add (nama_file) lalu git status untuk melihat status yang siap di commit

![nodejs git](https://user-images.githubusercontent.com/111863692/186751254-4cf24ebc-2f83-4dc0-81f8-1f4f25493b2c.png)

10.lakukan perintah `git commit -m "git merge"` 

![nodejsgit 2](https://user-images.githubusercontent.com/111863692/186751931-fbc6a5a8-89fb-4756-8f68-da20aaf1a219.png)

11.setelah itu kita push dengan `git push (nama repository yang di sebelah kiri pada remote ssh) (nama_branch)`

![nodejsgit4](https://user-images.githubusercontent.com/111863692/186752329-3f1671fb-28b3-43bc-a02a-6649f120938f.png)

12.maka akan muncul file yang dicommit tadi ke repository github

![finalnodejsgit](https://user-images.githubusercontent.com/111863692/186752477-d7c79a67-3581-47d7-bf5c-644a352a5f0e.png)

13.kembali ke menu repository node js di terminal tadi berikut cara membuat branch git `git branch development` `git branch production` 
   `git branch staging` agar membuat 3 branch

![maka akan terbuat 3 branch](https://user-images.githubusercontent.com/111863692/186753350-d58ad392-2efb-4dba-96b6-d4a35eb64d35.png)

14.setelah itu pindah branch menggunakan git checkout development

15.untuk commitnya bisa menggunakan git merge `(the name of the file you want to merge)`

   merge development agar merge dari branch staged sebelumnya lakukan pada tiap branch

16.setelah itu lakukan perintah `git push all -- (nama repository yang di sebelah kiri pada remote ssh) untuk ceknya bisa pakai 
   `git remote -v` 

    agar push semua file yang siap pada tiap tiap branch
 
    akan terpush

![push sekaligus](https://user-images.githubusercontent.com/111863692/186755643-156052b2-6518-42cc-b88a-58f3e584d14a.png)

1.cara hapus branch jika ada yang tidak di inginkan secara online

  menggunakan perintah `git push (nama_repository) (nama_branch)

![delete branch](https://user-images.githubusercontent.com/111863692/186754761-22cf9084-7720-4143-b3ee-f5ce4fbbd2ea.png)



