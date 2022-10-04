# create user with pw

1.install whois untuk generate pass

2.lalu lakukan `mkpasswd --method=sha-512` 

![useransible6](https://user-images.githubusercontent.com/111863692/192695564-b91ed4b9-3468-4c66-9633-d46a1e832c1d.png)

lalu akan dminta masukkan pw

jika sudah copy output yang angka asing itu

3.dengan script seperti ini

![useransible1](https://user-images.githubusercontent.com/111863692/192695175-a8eadaf0-30f0-4009-8b23-3f9d42c5efce.png)

untuk password paste yang kalian copy tadi

# disable sign in without password

1. install ssh pass dulu di server ansible `sudo apt install sshpass -y`
2. buat inventory seperti ini

![minventory1](https://user-images.githubusercontent.com/111863692/192696693-0659ccbe-ac51-4c17-957b-b0df2c397d17.png)

ansible user itu user mana yang kamu ingin masuk ke server

karena pass server saya sama semua pada server di sini saya mengroup passnya untuk semua server

![server2](https://user-images.githubusercontent.com/111863692/192698044-c3f22ee2-b7cf-4549-b8da-108e6a6c4f1b.png)
