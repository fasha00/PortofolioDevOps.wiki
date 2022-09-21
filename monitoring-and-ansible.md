# using ansible
1.pastikan sudah terinstall dengan mengikuti sesaui dengan install docs ansible https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html

2.buat direkotri khusus projek ansible kamu nanti, dibuat di home saja

![ansible1](https://user-images.githubusercontent.com/111863692/191465066-ce41f75b-93bc-4c1c-bf4a-c6859c95c1da.png)

3.buat file untuk inventory kamu, masukkan ip server yang ingin anda konfigurasi

![ansible2](https://user-images.githubusercontent.com/111863692/191465279-d43a8c60-5392-4868-aa5a-7b624ba16fea.png)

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



10.
