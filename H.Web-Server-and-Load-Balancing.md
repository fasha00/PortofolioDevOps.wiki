# Web Server
web server adalah software menyediakan layanan berupa data, Berfungsi untuk menerima permintaan HTTP atau HTTPS dari client atau di kenal dengan web browser lalu web server tersebut akan memberikan respon dan memberikan halaman web ke client, web server penting dalam mengendalikan proses website

## cara kerja web server

![kerja-web-server-1](https://user-images.githubusercontent.com/111863692/187686062-ae8c71fb-9387-43e6-9882-77c6e5d4a05e.png)


bisa dilihat seperti gambar berikut dari web browser yang digunakan client lalu client merequest melalui internet lalu request tersebut akan dikirim ke database web server setelah itu web server akan merespon sesuai request dari kalian lalu mengirimkan respon tersebut ke client melalui internet

web server berfungsi menyediakan data sesuai request client agar mendapatkan keamanan sistem yang lancar 
dan juga Melakukan pemeriksaan terhadap sistem security yang berasal dari permintaan HTTP berdasarkan request client atau web browser.

## Service Management
Systemd adalah standar manager sistem linux saat ini. Fungsinya memberikan sebuah metode untuk mengaktifkan system resources, daemons dan proses lainnya baik itu ketika booting maupun ketika sistem berjalan.

## Instalasi Nginx dan Service Management

1.lakukan update dan upgrade terlebih dahulu `sudo apt update; sudo apt upgrade`

![webserver1](https://user-images.githubusercontent.com/111863692/187732627-e654e24e-b53c-44b6-9c18-de5ae0524c4e.png)

lalu install nginx `sudo apt install nginx`

![instalnginx1](https://user-images.githubusercontent.com/111863692/187732708-dbdd8b64-1c65-40be-9da0-a32b50937b8a.png)

2.konfirmasi apakah nginx sudah terinstall `nginx -v`

![installnginx2](https://user-images.githubusercontent.com/111863692/187732889-64715942-24e6-47d5-9305-ff57677fd2b3.png)

3.cek Nginx Status `sudo systemctl status nginx`

![isntallnginx3](https://user-images.githubusercontent.com/111863692/187733010-c6e63db4-2961-4ad1-addd-7ff712918dc3.png)

4.menghidupkan nginx gunakan `sudo systemctl enable nginx`

![installnginx4](https://user-images.githubusercontent.com/111863692/187733311-753ee5a6-9c53-4ccc-b030-07aae3f8d9b7.png)

5.menjalankan nginx gunakan `sudo systemctl start nginx`

![installnginx5](https://user-images.githubusercontent.com/111863692/187733462-3c5b1939-8f03-434b-851a-7a4fa982cecd.png)

6.menjalankan ulang nginx `sudo systemctl restart nginx`

![installnginx6](https://user-images.githubusercontent.com/111863692/187733892-8cbfbf14-f0f3-490f-923c-5adcc81653f7.png)

7.untuk memuat ulang sistem nginx `sudo systemctl reload nginx`

![installnginx7](https://user-images.githubusercontent.com/111863692/187733825-1157c802-9fe5-4b25-a6d4-6c177a007c80.png)

8.untuk menonaktifkan sistem nginx `sudo systemctl disable nginx`

![installnginx8](https://user-images.githubusercontent.com/111863692/187734126-a228e46f-ecc4-48dc-94e2-b5a22b26f0d3.png)

9.memberhentikan sistem njinx `sudo systemctl stop njinx`

![installnginx9](https://user-images.githubusercontent.com/111863692/187734251-12f98a4f-fdf9-4af5-ac46-360188888689.png)

10.untuk check nginx gunakan serangkaian perintah berikut

`sudo systemctl enable njinx`

`sudo systemctl start njinx`

`sudo systemctl status njinx`


![install nginx10](https://user-images.githubusercontent.com/111863692/187734700-f05f71db-320a-43a4-be21-0a3db506c641.png)

11.lalu akses ip kalian ke web browser

![installnginx11](https://user-images.githubusercontent.com/111863692/187734800-56c0e8a0-bcce-4284-bf76-7882918a145a.png)

# Reverse Proxy

Reverse proxy adalah konfigurasi standar yang digunakan untuk mengubah jalur traffic, misalkan aplikasi tersebut berjalan di port 3000 agar port 80 bisa mengaksesnya gunakan reverse proxy

## pentingnya reverse proxy

agar mengamankan aplikasi yang berjalan agar user tidak dapat mengakses ke aplikasi secara langsung

## membuat konfigurasi reverse proxy

1.masuk ke folder nginx `cd /etc/nginx`

![revproxy1](https://user-images.githubusercontent.com/111863692/187737876-7d7bedee-3f65-4f57-8a29-c4aae102a1aa.png)

2.buat direktori di dalam file nginx `sudo mkdir reverseproxy`

![revprox2](https://user-images.githubusercontent.com/111863692/187738060-e24e033c-bcef-476f-b655-a1e637ca361e.png)

3.lalu gunakan perintah nano agar membuat file sekaligus masuk kefile tersebut `sudo nano reverseproxyme.conf`

![revprox4](https://user-images.githubusercontent.com/111863692/187738231-9cdcbbe4-4ff2-418b-9056-145d3068a107.png)

4. masukkan konfigurasi berikut 

server { 

    server_name davinci.xyz; 
  
    location / { 

             proxy_pass http://127.0.0.1:3000;
    }

}

![revprox](https://user-images.githubusercontent.com/111863692/187761560-0c202592-ea77-4f4b-92a6-b29ca741c38e.png)

simpan konfigurasi tersebut

5.kembali ke folder /etc/nginx lalu masuk ke file nginx.conf `sudo nano nginx.conf`

![revprox6](https://user-images.githubusercontent.com/111863692/187738965-0361a4e2-a3ff-4eb0-bef5-c93dd7e78710.png)

6.pergi ke bawah sampai menemukan virtual host config lalu masukkan include sesuai letak file yang kalian konfigurasi tadi

/*; menandakan file nginx.conf akan membaca seluruh file yang berada di dalam directory reverseproxy

![revprox7](https://user-images.githubusercontent.com/111863692/187739292-589132b4-6fc4-48c5-8663-9bfb99310c0c.png)

setelah selesai simpan perubahan lalu keluar

7.lakukan pengecekan apakah konfigurasi nginx tidak ada masalah `sudo nginx -t`

![revprox8](https://user-images.githubusercontent.com/111863692/187739746-c0be0716-9512-4d67-bc55-b05fffe96c25.png)

8.restart nginx agar konfigurasi termuat ulang `sudo systemctl restart nginx`

![revprox9](https://user-images.githubusercontent.com/111863692/187739885-891eeec5-6258-4167-9b56-af3904bb6db2.png)

9.Sekarang kita akan membuat sebuah virtual host. Untuk membuat virtual host kita harus masuk ke local server kita setelah itu masuk ke dalam file /etc/hosts `sudo nano /etc/hosts`

![revprox10](https://user-images.githubusercontent.com/111863692/187742783-8a639f5e-4931-4f4f-865f-c4dd4c324b0e.png)

10.setelah itu masukkan IP server kita selanjutnya masukkan nama domain yang kalian inginkan 

![revprox11](https://user-images.githubusercontent.com/111863692/187742795-ef56faa7-7362-4a61-b220-0146f3a6a35a.png)

11.coba buka browser dan akses sesuai nama domain kalian

![revprox12](https://user-images.githubusercontent.com/111863692/187743220-74f90c3d-5870-436e-bdbc-b24308dcf90d.png)

bisa dilihat ada 502 bad gateway artinya aplikasi belum dijalankan 

12.sekarang akan kita mencoba jalankan aplikasi dumbflix gunakan `git clone https://github.com/dumbwaysdev/dumbflix-frontend.git`
 
![revprox12new](https://user-images.githubusercontent.com/111863692/187743727-3c51d651-813c-400f-83d0-11ea6040946d.png)

13.masuk ke file dumbflix-frontend `cd dumbflix-frontend` lalu lakukan `npm install` untuk menginstall module dari nodejs

![revprox14new](https://user-images.githubusercontent.com/111863692/187744103-0afe1668-f4a2-47f2-8067-8cd7222e8f2f.png)

14.jalankan aplikasi di folder tersebut `npm start`

![revprox15new](https://user-images.githubusercontent.com/111863692/187744356-da3f40a8-f8df-4d6b-ae34-14f235586739.png)

15.lalu refresh webrowser yang sudah dibuka tadi 

![revprox16](https://user-images.githubusercontent.com/111863692/187744503-7d20dc6f-d09a-4f00-9099-7940d0c3e0d8.png)

maka apliksi telah berjalan

## Load Balancing
Load Balancing adalah suatu jaringan komputer yang menggunakan metode untuk mendistribusikan beban kerjaan pada dua atau bahkan lebih suatu koneksi jaringan secara seimbang agar pekerjaan dapat berjalan optimal dan tidak overload (kelebihan) beban pada salah satu jalur koneksi.

pentingnya menggunakan load balancing agar aplikasi berjalan stabil dan aman dan lebih powerful ketika banyak beban kerja karena beban kerja tersebut bisa dibagi bagi ke server lain 

### Membuat Konfigurasi Load Balancing

1.buat server baru jika sudah buatlah aplikasi sama seperti sebelumnya (node.js). setelah itu jalankan aplikasi tersebut.

![lobalanc1](https://user-images.githubusercontent.com/111863692/187745768-6c7921b8-6138-4ffb-a1db-1f89d91cce4f.png)

![loadbalanc2](https://user-images.githubusercontent.com/111863692/187745903-f80d6798-7f4e-4dda-8bf1-f5597b5d4c49.png)

![loadbalanc3](https://user-images.githubusercontent.com/111863692/187745959-71f31108-6c6f-47fb-84b4-bb3aa719063f.png)

Sekarang kita sudah mempunyai 2 buah server untuk aplikasi kita.

1.untuk buat konfigurasi load balancing masuk kedalam konfigurasi reverse proxy yang telah dibuat sebelumnya
tambahkan

 upstream domain { 

    server 192.168.64.6:3000;

    server 192.168.64.2:3000;
}

server { 

    server_name mydomain.xyz; 
  
    location / { 

             proxy_pass http://domain;
    }

}

* pada bagian domain bisa ganti nama doman yang kalian inginkan

* pada bagian server masukkan ip server kalian yang ingin di load balancing lalu diikuti port aplikasi

* pada bagin proxy_pass ubah yang sebelumnya nama ip kalian ke nama upstream

![sudonano3](https://user-images.githubusercontent.com/111863692/187748238-f446e740-c14a-4f79-92b0-bf3065de29ff.png)

2.lakukan pengecekan apakah ada error atau tidak pada nginx `sudo nginx -t` jika tidak ada error restart nginx `sudo systemctl restart nginx`

![lobalannew2](https://user-images.githubusercontent.com/111863692/187749929-67883bf1-cd68-4e12-96b6-8e8a92f5f25f.png)

3.jalankan aplikasi di server tersebut

![lobalan 4](https://user-images.githubusercontent.com/111863692/187750172-21c528ab-8870-4acd-ad0d-ca6ea0108a98.png)

4.jika sudah coba buka web browser lalu akses domain kali yang telah di konfigurasi tadi

![lobalanc9](https://user-images.githubusercontent.com/111863692/187750357-70ed81d6-01c4-4b80-9e1f-404bca3c1d12.png)

5.lalu kita pastikan apakah load blancing bekerja, masuk ke salah satu server lalu nonaktifkan aplikasi yang berjalan tadi `ctrl + c`

![lobalan10](https://user-images.githubusercontent.com/111863692/187750771-e11d20a7-7c32-4568-bf9c-8d198eedb023.png)

6.cek di browser kalian lalu akses nama domain kalian jika aplikasi tetap berjalan maka kalian telah berhasil melakukan load balancing

![lobalanc9](https://user-images.githubusercontent.com/111863692/187751709-2ab446a7-2a06-47df-b4ec-08f8cb3b85f5.png)
