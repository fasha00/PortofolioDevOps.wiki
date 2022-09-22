# using ansible
1.pastikan sudah terinstall dengan mengikuti sesaui dengan install docs ansible https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html

2.buat direkotri khusus projek ansible kamu nanti, dibuat di home saja

![ansible1](https://user-images.githubusercontent.com/111863692/191465066-ce41f75b-93bc-4c1c-bf4a-c6859c95c1da.png)

3.buat file untuk inventory kamu, masukkan ip server yang ingin anda konfigurasi

![inventory](https://user-images.githubusercontent.com/111863692/191764509-226dbb07-f2c3-4bc4-913f-e9323938ba12.png)

4.buat file untuk menampung priv key server kamu masih di folder ansible

5.jika sudah buat file ansible.cfg, untuk mengenali file inventory kamu dan private key kamu

![ansible3](https://user-images.githubusercontent.com/111863692/191466487-0f4974f6-ec66-4cd2-bedc-5a7ff789eacf.png)

6.untuk memastikan apakah kamu sudah terhubung dengan server di inventory kamu lakukan `ansible all -i namainventorykamu -m ping`

![ansible5](https://user-images.githubusercontent.com/111863692/191469637-3802a060-7b67-472d-9d9c-5553f8ec1027.png)

jika berhasil maka akan terlihat seperti di atas

7.jika sudah save lalu kita mencoba buat user untuk server tertentu, buat file dengan ekstensi.yaml 

![ansible4](https://user-images.githubusercontent.com/111863692/191467695-aed5b2f3-ed5d-4f7e-b530-70630c1b6271.png)

8.untuk pw kamu harus generate dulu dengan 
`apt install whois`
`mkpasswd --method=sha-512`
nanti akan di suruh masukkan password server jika sudah maka akan keluar password acak kamu itu kamu copy untuk di masukkan ke password user

![ansible4](https://user-images.githubusercontent.com/111863692/191468733-2d5bf28c-be85-4506-928c-7d8477068522.png)

9.jika sudah bisa dicek di server kalian

![ansible7](https://user-images.githubusercontent.com/111863692/191470698-7870ae6a-72e5-4433-a6bd-fbd6a3bf41e7.png)

bisa terlihat konfigurasi telah berhasil dengan password yang sama dengan server kalian

# install nginx with ansible
1.buat directory yang berisi file konfigurasi reverse proxy untuk menyimpan konfigurasi reverse proxy

![ansiblenginx1](https://user-images.githubusercontent.com/111863692/191486822-894f9bd4-a1d2-4b15-8474-7a5ac0dbd14c.png)


2. buat file script untuk menjalankan install nginx dengan ansible

![ansiblenginx3](https://user-images.githubusercontent.com/111863692/191487704-8d3cad63-a059-43fc-a399-c7ea5451412f.png)

3. bisa di lihat file yang ada di local terpindah ke directory site available lalu link ke sites enable

![ansiblenginx4](https://user-images.githubusercontent.com/111863692/191487846-e6d7d449-3e3e-44c7-a8e9-adb255ae5f2d.png)

# use certbot with ansible
1.buat script install certbot dan memakai certbot

![ansiblenginx5](https://user-images.githubusercontent.com/111863692/191493500-8b19b957-c94d-4fc0-87ed-a9c1363dcacd.png)

2.jalankan `ansible-playbook namafile.yaml`

![ansiblenginx6](https://user-images.githubusercontent.com/111863692/191493647-dc64e394-e4b4-472e-a6fe-8e292acaace7.png)

3.cek apakah situs sudah berjalan secara secure

![ansiblenginx](https://user-images.githubusercontent.com/111863692/191493731-766b8975-da65-46d7-8d83-36e30ab6bb6f.png)

# install docker with ansible

1.kita buat file dengan ekstensi .yaml agar bisa di lakukan, lalu lakukan scripting install docker

![ansibledock1](https://user-images.githubusercontent.com/111863692/191474176-541fe8ea-3652-4113-866e-dba083c68c90.png)

2.lakukan perintah `ansible-playbook installdocker.yaml` untuk menjalankan perintahnya

![ansibledock2](https://user-images.githubusercontent.com/111863692/191474878-35973d1b-ab0b-414e-acfd-a4af5d367f42.png)

3.bisa di lihat di server sudah terinstall docker secara otomatis

![ansibledock4](https://user-images.githubusercontent.com/111863692/191475722-9551b3b3-a4e2-4598-9b7a-5c06c05f2b75.png)

4.buat direktori baru untuk docker compose

![ansibledock10](https://user-images.githubusercontent.com/111863692/191478440-374d290b-99dc-46a8-af93-7388b06e2299.png)

5.buat file docker compose untuk server yang dituju, di sini saya ingin install tools untuk monitoring(node exporter.prometheus,grafana)

![ansibledock8](https://user-images.githubusercontent.com/111863692/191478089-dc72a198-841f-4020-a0ac-1b37e6b58f81.png)

![ansibledock9](https://user-images.githubusercontent.com/111863692/191478193-74d51d55-d6ce-41b4-b9df-672644a1cdce.png)

6.jika sudah kita buat dulu file konfigurasi prometheus.yaml agar bisa terkonfigurasi dengan nodeexporter masih di dalam folder yang tadi

![ansibledock12](https://user-images.githubusercontent.com/111863692/191478901-8d007fbb-6169-4d29-84f4-2fef43e8d7a3.png)

masukkan ip yang dituju dengan port sesuai dengan docker compose tadi

8.kembali ke direktori ansible lalu buat file untuk menjalankan tugas tugasnya 

![ansibledock15](https://user-images.githubusercontent.com/111863692/191484895-319de28f-3cba-4a34-bbe7-22d3a6d032b5.png)

bisa di lihat kita akan mengopy semua file yang ada di docker compose tadi ke server remote yang di tuju

9.lalu jalankan `ansible-playbook dockermonitoring.yaml`

![ansibledock16](https://user-images.githubusercontent.com/111863692/191484709-8a97536c-5e1a-45ce-a24d-5cc47b94fef6.png)

![ansibledock16](https://user-images.githubusercontent.com/111863692/191485133-cf62613f-4738-456c-8335-83506dbb2309.png)

![monitoring1](https://user-images.githubusercontent.com/111863692/191485457-38ea26a7-3f82-46fe-9a3d-f3495f9c19e9.png)

![ansibledock18](https://user-images.githubusercontent.com/111863692/191485560-67ca9d8e-94d7-4008-a13b-2c22e8ded937.png)

![ansiblenginx](https://user-images.githubusercontent.com/111863692/191493334-e7abe4eb-9311-44cf-92f8-309554fcf534.png)

bisa terlihat aplikasi telah berjalan

## grafana

1.masuk ke grafana dengan domain yang sudah di reverse proxy untuk id dan pw default masukkan saja id: admin pw: admin

![grafana0 0 0](https://user-images.githubusercontent.com/111863692/191518105-95296709-a171-4aae-9b56-c6ed171326dd.png)

![grafana0 0](https://user-images.githubusercontent.com/111863692/191517657-21e5f56b-b54a-4d97-9129-5cf8b6901132.png)

2.masuk ke configuration (roda di sebelah kiri bawah)

![grafananew1](https://user-images.githubusercontent.com/111863692/191521726-3f2a1578-67a1-4058-8a26-04e2b27a4b92.png)

3.lalu add data source karena kita menggunakan prometheus jadi kita pilih prometheus

![Uploading grafananew2.png…]()

4.lalu masukkan url prometheus

![grafananew3](https://user-images.githubusercontent.com/111863692/191522477-2b97fdac-3e34-4083-99cb-c8007e44696e.png)

jika sudah save and exit di pilihan bawah

5.lalu kembali ke menu awal pilih + new dashboard

![grafananew4](https://user-images.githubusercontent.com/111863692/191522756-9ad9b363-62fa-4fba-a1c6-d49a0cb3a410.png)

![grafananew5](https://user-images.githubusercontent.com/111863692/191522823-3f553dd6-c0a5-4d4f-b4ed-e9e4f98474a5.png)


6.lalu pilih data source prometheus jika ingin memonitoring sesuatu pilih metric dan cari apa yang ingin di monitoring, run queries

![grafananew6](https://user-images.githubusercontent.com/111863692/191523044-6bdb3ef7-221e-424b-b3d7-a28d6828060a.png)

jika sudah click apply dan save dashboard

![grafananew8](https://user-images.githubusercontent.com/111863692/191523368-e0ac5634-f755-44cd-976e-9adb6e7be660.png)

challange

1. gunakan `--ask-become-pass` untuk menggunakan password server

![challange1](https://user-images.githubusercontent.com/111863692/191762943-275187b3-1b4d-4d5c-93d0-a5f23301e517.png)



 











