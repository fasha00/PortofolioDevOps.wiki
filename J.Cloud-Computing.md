cloud computing yaitu mengakses server atau meremote secara virtual kita ga harus berada di lokasi tersebut untuk meremote server tersebut, digunakan untuk menyimpan data data pengguna server tersebut dan tidak memberatkan device yang user pakai

![Cloud-Computing-660x400](https://user-images.githubusercontent.com/111863692/188627823-ee8f1499-e8fe-49b3-af3a-8eeb17641d1f.jpg)

# cara membuat vm pada salah satu layanan web hosting IDCH

1.masuk ke menu console lalu login ke akun yang sudah anda buat

![idcldhst1](https://user-images.githubusercontent.com/111863692/188629527-2b8fdced-c4ee-4bfe-a0e3-76d038abcd4c.png)

2.setelah masuk pilih menu compute lalu pilih + create new resource

![idcldhst2](https://user-images.githubusercontent.com/111863692/188630316-9df2055d-b362-44ba-9512-e1372a6ac664.png)

3.maka akan muncul menu berikut pilih sesuai kebutuhan anda

![idcldhst3](https://user-images.githubusercontent.com/111863692/188630505-c643dc8a-e9a8-47a5-a5b6-7b31b613d92a.png)

4.jika sudah click create dipojok kanan bawah

![idcldhst4](https://user-images.githubusercontent.com/111863692/188630723-515d1e14-c015-4533-afe1-c8ac65b22849.png)

5.tunggu loading hingga selesai

![idcldhst5](https://user-images.githubusercontent.com/111863692/188630800-7258244c-031a-4708-860f-36110d3f6672.png)

6.jika sudah selesai click vm yang sudah dibuat tadi maka akan muncul informasi tentang vm tersebut

![idcldhst6](https://user-images.githubusercontent.com/111863692/188631203-f8e4c4bb-21cb-4145-91b3-7ff8a2e69ed7.png)

7.lalu connect ke local anda dengan `ssh (username)@(ip_address_server)` masukkan password yang sudah anda setup tadi

![cdlhst8](https://user-images.githubusercontent.com/111863692/188631542-b82f3c11-8297-40e1-9c8a-ab7c0a64d2ac.png)

8.maka anda akan berhasil masuk vm yang telah anda buat 

![cldhst9](https://user-images.githubusercontent.com/111863692/188631728-8fe2d724-c460-483f-b05d-4490af3afd2f.png)

# deploy aplikasi dumbflix menggunakan pm2 di vm IDCH

1.di sini saya mengclone aplikasi dari repositori dengan cara pilih code lalu copy linknya

![cldhst10](https://user-images.githubusercontent.com/111863692/188633437-5dfeec28-6197-487d-906e-b1f28cbaf5ef.png)

2.masuk ke vm idch yang sudah di buat lalu gunakan perintah `git clone https://github.com/dumbwaysdev/dumbflix-frontend.git` 

![cldhst11](https://user-images.githubusercontent.com/111863692/188633826-373b48c4-ece5-4c49-a21c-409a4709fe54.png)

3.melakukan instalasi nodejs untuk aplikasi tersebut gunakan perintah `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash` untuk install enginenya 

![cldhst17](https://user-images.githubusercontent.com/111863692/188635040-ead4ded7-8c5b-435a-917d-8fd9c24d5325.png)

4.lalu exec bash, cek apakah nvm berhasil terinstall `nvm -v`

![cldhst18](https://user-images.githubusercontent.com/111863692/188634958-ddcd10b4-acad-45d5-bb2b-76c8d04b539b.png)

5.lakukan nvm install 16 untuk install nodejs versi 16

![cldhst19](https://user-images.githubusercontent.com/111863692/188635213-cf19d6ec-2382-4824-92c6-0c1ab2be7d19.png)

6.setelah selesai masuk ke file aplikasi tadi lalu jalankan perintah `npm install` 

![cldhst120](https://user-images.githubusercontent.com/111863692/188635843-e401eac3-41b9-4b5f-ac9f-3ebd6f6d571b.png)

7.sekarang kita akan install pm2 `npm install pm2 -g`

![cldhst24](https://user-images.githubusercontent.com/111863692/188636176-5d4ad54a-0845-4d47-ba5d-c47243bc59b8.png)

8.lalu jalankan perintah `pm2 init simple` untuk membuat file ecosystem.config.js secara simple

![cldhst24 5](https://user-images.githubusercontent.com/111863692/188636415-a9d04c12-ba3d-47bd-9fe4-3c1ba2eebee8.png)

![cldhst25](https://user-images.githubusercontent.com/111863692/188636604-60356c20-a4b9-4cf0-9181-67054babf9b4.png)

9.lalu kita masuk ke file tersebut `sudo nano ecosystem.config.js` isi script menjadi npm start 

  ket : **name** untuk menampilkan nama program yang di tampilkan pada pm2 nanti
        **script** perintah untuk menjalankan aplikasi tersebut

![cldhst25 5](https://user-images.githubusercontent.com/111863692/188636927-7446d694-7ef1-46aa-b9e3-6b8c23294da6.png)

10.lalu jalankan `pm2 start ecosystem.config.js`

![cldhst26](https://user-images.githubusercontent.com/111863692/188637258-c5588aeb-6eea-4fbc-9afc-b76bc0fbbd16.png)

11.masukkan ip kalian beserta portnya, maka aplikasi tersebut akan berjalan secara daemon 

![cldhst27](https://user-images.githubusercontent.com/111863692/188637500-b5d10e5d-4313-49ff-a269-6c93055eed7c.png)

12.untuk menghentikkan aplikasi bisa gunakan `pm2 stop (name)`

![pm2bonus](https://user-images.githubusercontent.com/111863692/188637700-0d612670-3a71-4099-88ef-f88801715b12.png)

![pm2bonus2](https://user-images.githubusercontent.com/111863692/188637728-1234d9c7-8412-4933-ada4-a48922374a12.png)

# melakukan reverse proxy dan setup domain menggunakan cloudflare

1.buka cloudflare lalu pilih menu dns, lalu pilih add record

masukkan nama yang kalian inginkan lalu masukkan ip address server yang anda buat tadi di IDCH

proxy status = fitur dari cloudflare agar memberikan jaringan Https untuk pengguna

nonaktifkan proxy status karena aplikasi tadi berjalan secara http agar tidak terjadi kendala

![buatcldflarenew](https://user-images.githubusercontent.com/111863692/188639891-717fa6ff-5781-4436-b28e-60761dc06d79.png)

jika sudah click save

![buatcldflare](https://user-images.githubusercontent.com/111863692/188640903-f7ae7783-40b8-498f-a5f7-fb0b0ecc112d.png)


2.memasukkan API token ke server click profile di pojok kanan atats lalu pilih myprofil

![token1](https://user-images.githubusercontent.com/111863692/188641440-b5093122-31da-4b77-a6ea-cd71c18b091f.png)

3.pilih menu api tokens dan click view pada global api key di situ akan ada token yang harus kalian copy

![token3](https://user-images.githubusercontent.com/111863692/188641670-01edf288-6025-44d6-981e-a8fd14d9ebcf.png)

4.masuk ke server kalian, buat direktori baru 

![fortoken](https://user-images.githubusercontent.com/111863692/188642560-63d2fbce-69af-4634-9114-1e4f94d08e1d.png)

5.buat file untuk menampung token dan email `sudo nano (namafile)`

![fortoken2](https://user-images.githubusercontent.com/111863692/188642732-67f5143c-2dba-4e4f-963a-ab43e3aa4203.png)

![cldflareint](https://user-images.githubusercontent.com/111863692/188642848-64924d84-c32d-4ae6-a604-c6d018e10cc3.png)

6.sekarang kembali ke menu awal server lalu kita lakukan install nginx `sudo apt install nginx`

![cldhst13](https://user-images.githubusercontent.com/111863692/188643491-cbe8827c-8b35-4613-ad8c-dac2afe878f6.png)

7.setelah sudah masuk ke `cd /etc/nginx` buat folder `sudo mkdir (namafolder)` 

![idchrevprox1](https://user-images.githubusercontent.com/111863692/188643765-6d573ffc-0b54-4c35-ad88-a7cf2fb1a682.png)

8.masuk ke folder yang sudah dibuat tadi lalu buat file untuk reverse proxynya 

![idchrevprox2](https://user-images.githubusercontent.com/111863692/188644123-b525e0a3-9087-420c-a461-e0d271033214.png)

9.masukkan konfigurasi reverse proxynya untuk **nama domain** masukkan yang sesuai di cloudflare tadi untuk **server** masukkan ip server kalian setelah selesai save lalu keluar

![idchcloudflare1](https://user-images.githubusercontent.com/111863692/188644302-352d9796-f580-4c2d-8f76-8eb63c4e5587.png)

10.kembali ke folder /etc/nginx lalu buka file nginx.conf

![idchrevprox4](https://user-images.githubusercontent.com/111863692/188644668-cd91e261-9832-44b4-9d34-0026735096c6.png)

11.lakukan include agr file reverse proxy yang dibuat terbaca oleh nginx

![idchrevprox5](https://user-images.githubusercontent.com/111863692/188644864-7fe1e929-5cae-4238-90af-14f08c06dc4c.png)

setelah selesai save dan keluar

12.lakukan pengecekkan apakah terjadi error atau tidak pada syntax nginx `sudo nginx -t` jika tidak ada error lakukan restart systemctl 

![idchrevprox6](https://user-images.githubusercontent.com/111863692/188645091-e62b164c-67bb-470a-927b-c088b45febf0.png)

13.buka web browser kalian masukkan domain kalian yang sudah di konfigurasi 

![pakai dns cldflare](https://user-images.githubusercontent.com/111863692/188645301-eb510c97-7bdc-4e67-9c57-e55132cd2b2b.png)

jika muncul seperti berikut maka konfigurasi telah berhasil dilakukan

14.sekarang kita akan menjalankan aplikasi kita,masuk ke folder dumbflix jalankan `pm2 start ecosystem.config.js` untuk menjalankan secara daemon

![jalankanapp](https://user-images.githubusercontent.com/111863692/188645857-b7c898ae-c7af-4399-bfdd-631446a83078.png)

15.lalu buka browser kalian masukkan nama domain yang sudah di konfigurasi pada nginx

![final cloudflare](https://user-images.githubusercontent.com/111863692/188646100-33d2e215-210c-41db-ba0b-dc95211f66f7.png)
