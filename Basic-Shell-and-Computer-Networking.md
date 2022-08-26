# Computernetworking
 
Jaringan komputer adalah koneksi antara 2 komputer atau lebih, melalui media transmisi bisa melalui wire dan wireless, jaringan komputer akan bekerja jika masing masing device saling terhubung dan bertukar informasi 

## Network Types
jaringan client server 

![jaringan-client-server](https://user-images.githubusercontent.com/111863692/186712552-276553ba-44b6-4602-953b-87c84cac9cbe.jpg)

 
 Server adalah suatu sistem komputer yang menyediakan fasilitas bagi komputer komputer lain dalam suatu jaringan, Client adalah komputer komputer yang menggunakan fasilitas server 

Jaringan peer - peer

![jaringan peer to peer](https://user-images.githubusercontent.com/111863692/186712846-83886747-583c-48cc-8d98-a0b8cedef6f7.jpg)

jaringan peer to peer artinya setiap workstation dapat bertindak sebagai server maupun client.

## Jenis IP Address
serangkaian angka unik milik perangkat yang terhubung ke jaringan yang lebih luas, ip address ini juga sebagai alamat komputer
* Ip Address Public 
  adalah alamat ip yang digunakan oleh router agar bisa terkoneksi ke jaringan lebih luas(publik) 
* Ip Address Private
  adalah alamat ip yang dimiliki setiap perangkat yang terhubung ke jaringan local 

## Sifat-Sifat IP Address :
* Ip Address Dinamis 
  merupakan pemberian IP secara otomatis dalam sebuah jaringan baik itu bersifat IP publik atau IP private
* IP Address Statis
  IP Address Statis merupakan pemberian IP yang tidak akan berubah

## Linux Shell
Shell Linux merupakan program berbasis unix atau linux yang menghubungkan antara users dengan sistem operasi.

## Setup Computer Network
Setup Computer Network merupakan cara seorang DevOps ataupun System Administrator untuk mengganti default IP pada sebuah server.

## cara Setup Computer Network
1. gunakan perintah `sudo nano /etc/netplan/00-installer-config.yaml`

2. maka akan muncul seperti berikut, di bagian address kalian bisa ganti ip kalian yang kalian mau jangan 

   lupa gateway juga mengikuti ip address setelah selesai ketik ctrl + s lalu ctrl + x


![1](https://user-images.githubusercontent.com/111863692/186802873-60f28d96-76ac-4dd6-be06-c2a25e7ee08c.jpg)


3.lalu ketik perintah `sudo netplan apply` untuk mengkonfirmasi perubahan pada ip 

![3](https://user-images.githubusercontent.com/111863692/186721835-be892231-6fc2-442d-90d6-3a82092c9837.jpg)

4.untuk memastikan ip sudah berubah bisa cek di perintah `ip -a`

![4](https://user-images.githubusercontent.com/111863692/186722214-533695a9-6a64-46e8-aa83-4f71348ed71b.jpg)

5.lalu cek apakah bisa terhubung ke internet dengan cara `ping google.com`

![5](https://user-images.githubusercontent.com/111863692/186722595-8e90a763-7d50-4e50-b7e7-54e16c29f1ca.jpg)

1. Setelah itu kita dapat melakukan pengecekan terhadap IP yang telah diubah tersebut melalui remote server
menggunakan perintah

`ssh user@Ip_Address`

2. Jika sudah nanti akan muncul Are you sure you want to continue connecting langsung ketik saja yes. Jika sudah masukkan Password dari Server yang sudah kalian buat sebelumnya.

![1](https://user-images.githubusercontent.com/111863692/186723997-876ff48e-d288-4156-b9a3-3f809bfed7ca.jpg)

3. tahap pertama setelah masuk server adalah dengan melakukan update dan upgrade
  `sudo apt update; sudo apt upgrade`

![2](https://user-images.githubusercontent.com/111863692/186724051-9cba7674-f4f5-4b31-869f-6fb5720ea80a.jpg)

4. setelah itu kita instal apache2, nanti ada pilihan y/no pilih yes
 
   `sudo apt install apache2`

![3](https://user-images.githubusercontent.com/111863692/186724114-8d7651af-df79-42ab-8423-8bc1cfd31c9f.jpg)

5. di sini saya akan install firewall dulu agar dapat memastikan apakah apache2 berjalan dengan jelas dan lancar 
`sudo apt insall ufw`

![4](https://user-images.githubusercontent.com/111863692/186724834-9b92ea80-d226-4276-91da-01d37368313b.jpg)

6. lalu cek apache2nya `sudo ufw app list`
 
![5](https://user-images.githubusercontent.com/111863692/186725196-fcd1c254-127c-46f8-9501-40b654670d9e.jpg)

7.setelah itu lakukan `sudo ufw allow 'Apache'` untuk mengecek apakah berhasil diizin kan di firewalls pakai `sudo ufw status`

![6](https://user-images.githubusercontent.com/111863692/186725827-9b7e2277-a69b-423a-a4ae-9e6ec63dca61.jpg)

8.lalu lakukan `sudo systemctl status apache2`

![7](https://user-images.githubusercontent.com/111863692/186726002-70b883c0-d29b-47a8-a401-e753d5d7bbf4.jpg)

9.cek ip kalian `hostname ip-a` maka akan tertera ip kalian lalu

![8](https://user-images.githubusercontent.com/111863692/186726226-db74768c-89c9-46ea-8279-c8deced3e529.jpg)

10. sekarang buka ip kalian di browser maka harusnya akan muncul seperti ini

![9](https://user-images.githubusercontent.com/111863692/186726993-ae4b7bc4-87df-4121-bbde-b31e9becf22f.jpg)

11.sekarang kita coba jalankan menggunakan localtunnel dengan menggunakan `lt --port 80

![9](https://user-images.githubusercontent.com/111863692/186727669-d9a67c91-92b5-4dcf-9c02-6776ab71a127.jpg)

12. maka akan muncul seperti ini

![10](https://user-images.githubusercontent.com/111863692/186727754-bf1611be-6c30-42ed-b803-dcee7f0ff73a.jpg)

13. click to continue maka akan langsung masuk ke apachenya

![11](https://user-images.githubusercontent.com/111863692/186727907-31b61fd3-ed82-4b22-bf76-6a53637d7171.jpg)
 