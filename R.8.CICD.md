# deploy ci/cd tools with docker

1.sekarang kita akan install jenkins don top docker dengan docker compose

![jenkins1](https://user-images.githubusercontent.com/111863692/192715928-365b3894-d4cf-4761-ba47-78efa248b15e.png)

![jenkins2](https://user-images.githubusercontent.com/111863692/192715975-bc4ca9d1-b793-4793-8151-97fdbb8720c6.png)

2.lalu cek logs untuk mengambil password yang nanti akan di butuhkan

![jenkins3](https://user-images.githubusercontent.com/111863692/192716063-dd83c598-883d-4e2c-849e-e9670a9e9791.png)

3.di menu ini masukkan pass yang di copy tadi

![installjenkins7new](https://user-images.githubusercontent.com/111863692/192716345-51142770-dbec-4daa-80bf-e68e831bceda.png)

selanjutnya bisa di sesuaikan dengan preferensi

# telegram bot be

1.cari botfather lalu buat bot pada tele

![jeninsbebot22](https://user-images.githubusercontent.com/111863692/192718734-7164d2a2-8dee-4377-b5d6-c5359353f617.png)

copy token tersebut karena nanti akan dibutuhkan

2. install telegram bot plugin dan build notif plugin

![jenkinsbebot1](https://user-images.githubusercontent.com/111863692/192718337-583546d0-7293-43c0-be61-f7e353fccc1c.png)

3. pergi ke configure system scrool ke bawah telegram bot

![jenkinsbebot2](https://user-images.githubusercontent.com/111863692/192718966-c2c540d3-9f5d-4569-8209-d82567a90cf4.png)

masukkan bot name yang di buat tadi dan token kamu jika sudah save

4.pada script pipeline masukkan script untuk memberikan notifikasi

![jenkinsbenew2](https://user-images.githubusercontent.com/111863692/192982881-423db89e-1d5a-4600-8e35-4d3f4c56aa5a.png)

# jenkins be

1.download ssh agent plugin di manage jenkins>manage plugins

![jenkins7](https://user-images.githubusercontent.com/111863692/192716759-7de0e673-7926-4364-bb09-7422e34be976.png)

2.masuk ke direktori app server kamu lalu buat Jenkinsfile

![jenkinsbenew1](https://user-images.githubusercontent.com/111863692/192982960-953a8f15-4c1f-441f-b261-b8a56b1f5357.png)

3.jika sudah push repo server kamu ke repo github `git push origin1 Production`

![jenkinsbe2](https://user-images.githubusercontent.com/111863692/192717428-43c88569-84c2-4bab-9514-f1497b0c3f01.png)

4.lakukan webhook agar backend auto trigger

pergi ke repo github kamu lalu setting dan pilih webhooks lalu add webhook

![jenkinsbe8](https://user-images.githubusercontent.com/111863692/192717729-9b74b28b-0f34-460a-926f-ad3dc24fb36b.png)

5.masukkan urljenkins/github-webhook pada payload url

lalu pilih application/json

![jenkinsbe9](https://user-images.githubusercontent.com/111863692/192717822-392180ed-4aeb-4a68-aadd-72aa4ee53f99.png)

jika sudah save

6.masukkan credential kamu di manage jenkins>Credentials

![jenkinsbecredential](https://user-images.githubusercontent.com/111863692/192719621-109f42af-c91a-4569-8f79-086f4c1cb0b7.png)

nanti akan diminta private key, masukkan private key server appnya

7.kembali ke menu awal jenkins pilih + new item

![jenkinsbe3](https://user-images.githubusercontent.com/111863692/192719973-dd413b38-8407-4759-a0fa-3e675f4a0e6f.png)

lalu pilih pipeline

8.aktifkan github hook trigge poll scm agar auto trigger

![jenkinsbe4](https://user-images.githubusercontent.com/111863692/192720147-3baa9f80-5f82-4b36-bc86-fccdacfaf045.png)

9.pilih definisi pipeline script for scm 

scm pilih git 

gunakan credential yang tadi dibuat

![jenkinsbe5](https://user-images.githubusercontent.com/111863692/192720411-186ecd02-4f51-4d29-bfd0-7cc8910acd2a.png)

![jenkinsbe6](https://user-images.githubusercontent.com/111863692/192720456-4d50a2ac-708a-49fb-83c0-84de393e9173.png)

jika sudah lalu save

10.jika sudah build now

![jenkinsbe7](https://user-images.githubusercontent.com/111863692/192720704-d02f01fb-a7ab-499d-8c49-52b22779be31.png)

# jenkins fe

1. install publish over ssh plugin

![jenkinsfe1](https://user-images.githubusercontent.com/111863692/192721277-9db80811-cbd8-4692-8107-ac5daada07d0.png)

2.lalu pergi ke configure system scrool ke bawah cari publish over ssh

![jenkinsfe2](https://user-images.githubusercontent.com/111863692/192721396-71712ab7-fb2d-4668-8fdc-d65b86576f6d.png)

masukka passphrase semau kamu, lalu masukkan ip private server app pada key

3.sesuaikan dengan server kamu dan user server kamu

![jenkinsfe3](https://user-images.githubusercontent.com/111863692/192721618-9bf7d325-0e7c-4e89-a87d-48f51c15952b.png)


4.konfigurasikan dengan git dan aktifkan github poll scm

![jenkinsfe4](https://user-images.githubusercontent.com/111863692/192721740-73280506-eb7c-48a2-9925-8cd095b625b3.png)

5.send execute commandnya 

`cd /home/fashanew/literature-frontend; git pull origin production; docker build -t fasha00/literature-fe:v2 .; docker compose -f fe.yaml up -d`

![jenkins fenew](https://user-images.githubusercontent.com/111863692/192789658-c0712bd3-d02a-48e3-858f-4c15c0842c12.png)

click advance di bawahnya lalu ubah exec time menjadi 0

![jenkinsfenew2](https://user-images.githubusercontent.com/111863692/192789681-620a2013-1db5-4ace-a52d-b63683f07457.png)

jika sudah save


