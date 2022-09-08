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



