# SSH

SSH adalah sebuah protokol administrasi yang memungkinkan user untuk mengakses dan memodifikasi berbagai macam pengaturan maupun file yang ada di dalam server. 

## cara setup ssh key antar server

1.copy file ssh key yang sudah di generate di server 1 lalu paste ke server 2 dengan cara `scp .ssh/* username@ipaddress:~/ .ssh nanti

![scp1](https://user-images.githubusercontent.com/111863692/189035296-52520484-b569-4289-936f-a152e55eaf0c.png)

masukkan pass server yang dituju setelah itu maka akan berhasil menggunakan scp

![scp2](https://user-images.githubusercontent.com/111863692/189035358-9b9a60fd-f3c1-4ae9-bd37-7e623e5b84a8.png)

![scp3](https://user-images.githubusercontent.com/111863692/189035421-663f9b17-a348-4181-ad6b-9302cab672f1.png)

jika ingin simple lagi kamu bisa copy rsa pub kamu di server1 lalu  ke .ssh/authorized key di server 2

![ssh1](https://user-images.githubusercontent.com/111863692/189036000-fdae22c5-5ff4-4138-bfde-50f7707a7c62.png)

![ssh2](https://user-images.githubusercontent.com/111863692/189036034-623d94fe-85e4-4808-935a-13a1678747b4.png)

![ssh3](https://user-images.githubusercontent.com/111863692/189036041-634161ba-6c68-4a20-ae60-7724c5ffd949.png)

2.tips agar tidak ribet menghapal ip masuk ke file /etc/hosts di server1 kamu 

![day2tips3](https://user-images.githubusercontent.com/111863692/189035569-34751483-8d2c-4e96-8c1c-8e3b791be5c9.png)

masukkan ip server tujuan lalu masukkan name di sebelah ipnya agar ketik ingin menggunakan ssh tidak perlu memasukkan ip lagi hanya memasukkan name saja

![day2tips4](https://user-images.githubusercontent.com/111863692/189035690-b3301fe3-ff7b-4ba5-bfc7-7a914529413a.png)

## cara install database

1.buat vm untuk database terlebih dahulu setelah terbuat masuk ke vmnya  dan jalankan perintah `sudo apt update` 

![sql1](https://user-images.githubusercontent.com/111863692/189058361-b8dc55ad-cbff-4c0e-b9dc-2e094d371ec4.png)

setelah itu install mysql `sudo apt install mysql-server`

![sql2](https://user-images.githubusercontent.com/111863692/189058486-92ccd317-e53e-4803-b4bb-933b84c894ef.png)

2.setelah terinstall jalankan `sudo systemctl start mysql` agar mysql berjalan pada vm

![sql3](https://user-images.githubusercontent.com/111863692/189058734-90e012c3-e6f4-451f-bf0e-2f8be2ff2ec2.png)

3.jalankan `sudo mysql` agar masuk ke root sudo 

lalu jalankan perintah `ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password'; agar membuat alter user root untuk bisa menjalankan my_secure_installation nanti, setelah sudah exit

![mysql33](https://user-images.githubusercontent.com/111863692/189061467-3c7061c0-af15-46f8-a969-db7dbfb0741c.png)

4.lalu jalankan `sudo mysql_secure_installation` untuk melakukan installasi mysql

![mysql55](https://user-images.githubusercontent.com/111863692/189061520-c59d01ee-1316-4034-bb0b-e7f911cf4059.png)

kalian bisa sesuaikan dengan keinginan kalian y untuk yes n untuk no

![sql8](https://user-images.githubusercontent.com/111863692/189061857-90be5761-f58c-4b0f-9e09-55ead38075c1.png)

5.setelah berhasil melakukan instalasi masuk ke root `sudo mysql -u root -p lalu jalankan perintah `ALTER USER 'root'@'localhost' IDENTIFIED WITH auth_socket; untuk mengembalikan perintah masuk sudo ke default 

![mysql22](https://user-images.githubusercontent.com/111863692/189063343-895b190c-dbcd-45bf-8105-95507e530a0b.png)

set up database

1. masuk ke root `sudo mysql` jalankan perintah `CREATE USER 'fasha'@'%' INDETIFIED BY '12desember'

ket : fasha : nama user pilihan kamu

      % : memberikan akses remote dari server lain
   
      12desember: password pilihan kamu
    
![mysql99](https://user-images.githubusercontent.com/111863692/189064757-153d6b5f-310b-459f-87c8-4444136f78d5.png)

2.lalu lakukan perintah `GRANT ALL PRIVILEGES 'fasha'@'%' WITH GRANT OPTION;` untuk memberikan semua akses atau semua wewenang

  setelah selesai lakukan FLUSH PRIVILEGES agar perubahan kamu tersimpan 

![mysql110](https://user-images.githubusercontent.com/111863692/189064932-51de8441-62ad-490b-97c9-6ac4750501b0.png)

jika sudah exit

3.sekarang kita akan melakukan perubahan config pada mysql agar mysql menerima semua akses jaringan

  masuk ke file `sudo nano /etc/mysql/mysql.conf.d/mysqd.cnf

![mysql130](https://user-images.githubusercontent.com/111863692/189066367-0ba5bbcf-2701-459f-b98c-c898e47f79c5.png)

ubah ip pada bind address dan dibawahnya menjadi 0.0.0.0 

![mysql120](https://user-images.githubusercontent.com/111863692/189066677-354e7eb3-bf37-4604-832a-8c18bd34043a.png)

4.lalu restart mysql agar perubahan terkonfirmasi 

![Uploading mysql140.png…]()

## setup app backend

1.










































