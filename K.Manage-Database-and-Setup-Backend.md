# SSH

SSH adalah sebuah protokol administrasi yang memungkinkan user untuk mengakses dan memodifikasi berbagai macam pengaturan maupun file yang ada di dalam server. 

## cara setup ssh key antar server

1.copy file ssh key yang sudah di generate di server 1 lalu paste ke server 2 dengan cara `scp .ssh/* username@ipaddress:~/ .ssh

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

# Database

Database adalah sekumpulan informasi yang tersimpan di komputer secara sistematis, sehingga mudah untuk diakses oleh sebuah program komputer untuk memperoleh informasi data.

## cara install database mysql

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

![mysql140](https://user-images.githubusercontent.com/111863692/189069620-c090b566-b6e3-4da7-9653-ad1834b26bf7.png)

5.untuk melihat database tanpa harus masuk ke database gunakan `sudo mysqladmin -p -u fasha version`

![databasescreen](https://user-images.githubusercontent.com/111863692/189086377-57c65437-0634-4724-8516-ec6d22f18244.png)

## setup app backend

1.install app dumbflix-backend terlebih dahulu `git clone https://github.com/dumbwaysdev/dumbflix-backend.git` 

![installbckend1](https://user-images.githubusercontent.com/111863692/189072320-d956c533-0e9d-4952-9de7-8f5221efb46d.png)

2.install engine untuk install nodejs 10, jika sudah jalankan `nvm i 10` lalu `nvm use 10` lalu `npm install` di folder backend

![backend install](https://user-images.githubusercontent.com/111863692/189252990-f27ce78d-8892-4e6d-8684-8c1faa0e4273.png)

3.lalu masuk ke file config.json `sudo nano config/config.json` 

  ubah ketentuan development sesuai database server kamu
 
host untuk ip pada database kamu

![setupbackend2](https://user-images.githubusercontent.com/111863692/189074283-2f24ae38-5d02-4ca5-a824-8277c50520fe.png)

4.balik ke folder dumbflix-backend lalu jalankan `npm install  -g sequelize-cli `

![backend1 1](https://user-images.githubusercontent.com/111863692/189075576-04519cba-64cf-4451-aa0d-660b3c47ae97.png)

5.jika sudah jalankan `squelize db:create` lalu jalankan `sequelize db:migrate`

![backend1 2](https://user-images.githubusercontent.com/111863692/189075910-11a360c4-9610-4db5-b3d6-6a807535200e.png)

6.lalu cek di mysql apakah sudah terimigrasi `mysql -u user -p` `SHOW DATABASES;` 

![backend5](https://user-images.githubusercontent.com/111863692/189076144-7b8a6130-b6ec-45e2-9763-a310d1b719ea.png)

## reverse proxy pada backend

1.buat domain di cloudflare 

![backendnew3](https://user-images.githubusercontent.com/111863692/189077228-17e27d2c-42c5-4b04-b373-c22c4d421a08.png)

2.buat konfigurasi reverse proxy baru untuk backend 

![backendnew1](https://user-images.githubusercontent.com/111863692/189077743-4bf93cb8-1aa5-4e28-86e4-577941c26259.png)

masukkan domain dan ip sesuai di serverbackend dan sesuai cloudflare, jika sudah save lalu keluar

coba jalankan backendnya dengan `npm start`

![backend npm start](https://user-images.githubusercontent.com/111863692/189078441-d1f17f2b-54db-433e-b63e-90c270ed7c5a.png)

lalu masuk domain yang sudah di konfigurasi tadi

![backendnew2](https://user-images.githubusercontent.com/111863692/189077954-1dbaef6b-c379-4a8d-b02d-2dbf211842ae.png)

## gunakan certbot untuk domain backend

1. install snapd terlebih dahulu `sudo snap install core; sudo snap refresh core`
   
![certbot1](https://user-images.githubusercontent.com/111863692/189080545-9996a855-b012-4c54-ace5-820eed8ae7d4.png)

2.lalu install cerbot sudo snap install --classic certbot

![certbot3](https://user-images.githubusercontent.com/111863692/189080759-7d65dbed-335a-4510-99be-d9fe3546ea4a.png)

3.sudo ln -s /snap/bin/certbot /usr/bin/certbot untuk memastikan perintah certbot bisa di jalankan

4.jika sudah jalankan `sudo certbot --nginx`

![certbotnew1](https://user-images.githubusercontent.com/111863692/189081395-30213fc2-291a-4431-84fa-7974dd5fc6a8.png)

di sini certbot akan meminta email agar certbot bisa mengirimkan informasi ke email, dan juga certbot akan meminta persetujuan 

5.jika sudah selesai untuk memastikan apakah telah berhasil pergi ke domain kamu jika tanda di kiri sudah terkunci berarti certbot telah bekerja

![certbotconfirm](https://user-images.githubusercontent.com/111863692/189082448-47ca781e-cccd-4a8d-8e1e-b459bb748e75.png)

# integrasi antar frontend dan backend

1.masuk ke file dumbflix-frontend/src/config/api.js

![setupbackend7](https://user-images.githubusercontent.com/111863692/189083713-28af6147-e132-4f3c-8a29-9a28abc0b5e1.png)

2.ganti nama domain backend kamu pada base url tersebut

![apiconfig](https://user-images.githubusercontent.com/111863692/189084477-9e4d98a4-9b91-4025-8136-2ddfa61d7465.png)

3.jika sudah jalankan aplikasi backend dan frontend 

4.buka browser kalian masukan domain frontend lalu lakukan register

![final backend](https://user-images.githubusercontent.com/111863692/189274276-554979c6-f9a2-4fc4-87f2-277ae0e1dce0.png)

![final backendfrontend](https://user-images.githubusercontent.com/111863692/189274287-497528f5-c86f-42ff-bf1f-661ee24f416c.png)

jika muncul seperti di atas maka telah sukses melakukan integrasi frontend dan backend

challange certbot

1.install certbot terlebih dahulu jika sudah  lakuka confirm plugin containment level

  `sudo snap set certbot trust-plugin-with-root=ok`

 disini saya akan menggunakan dns plugin cloudflare  `sudo snap install certbot-dns-cloudflare`

![challnge0](https://user-images.githubusercontent.com/111863692/189094338-bb56f1ff-ecec-4349-8095-f169f96ead38.png)

2.lalu masukkan api token ke server kamu seperti kemarin, jika sudah lakukan
  certbot certonly \
  --dns-cloudflare \
  --dns-cloudflare-credentials ~/.secrets/certbot/cloudflare.ini \
  -d nama domain kamu

![challnge2](https://user-images.githubusercontent.com/111863692/189095164-c44064ad-f58b-4055-8f08-481e94c4c5a5.png)

nanti cerbot akan meminta konfirmasi pergantian certbot jika sudah ada