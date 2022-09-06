# Pengertian Fundamental DevOps

Sesuai nama DevOps adalah Development dan Operation yang bertugas sebagai penghubung antara development dan operation jika tidak ada devops akan sering terjadi problem antara development dan operation seperti kurangnya komunikasi, lamanya dalam mendeploy aplikasi,devops hadir agar mempermudah urusan antara development dan operation 
 berikut proses bagaimana DevOps bekerja :

![devops-process](https://user-images.githubusercontent.com/111863692/186640695-637b01cb-dbd5-4c88-9571-8ad4b06499c8.png)

plan(perencanaan) - code(membuat code/coding) -build(membuat aplikasi) - test(pengujian aplikasi yang telah di buat) - release(perilisan aplikasi jika sudah siap dan sesuai plan) - Deploy(mulai di jalankan di server) - operate(siap di gunakan untuk user/publik) - monitor(pemantauan oleh tim operasi terhadap aplikasi agar berjalan dengan lancar no error)

# Operating System
operating system adalah software yang dijalankan pada suatu device yang berguna sebagai penghubung antara software dan hardware agar end user bisa menggunakan device tersebut, ada os 32 bit dan 64 bit

# Virtualization
 Virtualization bertugas untuk membagi resource besar menjadi kecil seperti membagi server,ram,rom sesuai yang diinginkan di virtualization terdapat hypervisor yang berfungsi sebagai membuat dan menjalankan virtual machine

kelebihan virtualization
memudahkan dalam deployment dan fleksibelnya dalam manage virtual machine ke server yang lain
mudah dalam backup dan recovery

## Cara Intsall VMware

1.install terlebih dahulu di website resmi vmware https://www.vmware.com/products/workstation-player/workstation-player-evaluation.html

![2](https://user-images.githubusercontent.com/111863692/186640599-bec3959e-6db6-4ff0-afe7-7196ed4013a2.jpg)

2.run as administrator setup app yang sudah di download tadi

![3 (2)](https://user-images.githubusercontent.com/111863692/186641022-2ad3f1db-1782-4e6e-bfdc-49aa9a5c59f5.jpg)

3.tunggu loading hingga selesai

![4](https://user-images.githubusercontent.com/111863692/186641385-dacd5ea7-9381-4a88-b452-36f3420d5f05.jpg)

4.setelah selesai maka akan muncul seperti ini

![5 (2)](https://user-images.githubusercontent.com/111863692/186641458-10c23fe8-f193-4887-bc37-8196918d0a4e.jpg)

5.di centang sesuai lingkaran merah lalu next

![6 (2)](https://user-images.githubusercontent.com/111863692/186641597-738cd5fd-bbc3-4d29-9293-b80eaedf39f0.jpg)

6.menentukan tempat instalasi bisa pilih di mana saja (di sarankan mengikuti default dari vmwarenya saja)

![7 (2)](https://user-images.githubusercontent.com/111863692/186641802-a0858bff-36c0-4cd1-a51c-ef59629ecf12.jpg)

7.ikuti sesuai di foto lalu next

![8 (2)](https://user-images.githubusercontent.com/111863692/186642098-c5af81d8-7321-4c3d-8067-75975a92a829.jpg)

8. setelah itu next

![9](https://user-images.githubusercontent.com/111863692/186642210-7deb23de-b09c-4e95-8954-f03ece9ad633.jpg)

9.lalu install

![10](https://user-images.githubusercontent.com/111863692/186642380-b2be7537-4698-43c5-b30f-f84cb9e3e7da.jpg)

10.tunggu loading sampai selesai

![11](https://user-images.githubusercontent.com/111863692/186642462-c31da337-249d-4269-b7d3-0d1d1821c99a.jpg)

11.setelah selesai bisa langsung finish saja

![12](https://user-images.githubusercontent.com/111863692/186642602-3f29a886-5631-4b2d-ac92-33bfb055db0f.jpg)

12.centang yang atas lalu continue

![13](https://user-images.githubusercontent.com/111863692/186642681-f436a615-8025-411c-a400-8daba8d81950.jpg)

13.vm ware sudah bisa di buka

![14](https://user-images.githubusercontent.com/111863692/186642861-40cd5f93-d978-4e58-b858-2e75dbe41bea.jpg)

## Cara Instalasi Ubuntu Server 

1.download ubuntu server melalui website resminya https://ubuntu.com/download/server

2.setelah itu buka vmwarenya run as administrator

3.maka akan terlihat seperti ini lalu pilih create a new virtual machine

![2](https://user-images.githubusercontent.com/111863692/186673690-00dedf2a-4c5f-411e-b004-3761407362ba.jpg)

4.maka akan keluar menu seperti ini lalu pilih bulatan di kiri installer disc image file (iso) dan pilih browse

![2 5](https://user-images.githubusercontent.com/111863692/186673759-3ff24937-f832-4326-8385-4b5297aeff52.jpg)

5.cari lokasi iso ubuntu server yang sudah didownload tadi 

![3](https://user-images.githubusercontent.com/111863692/186674185-e471fc2f-5a7e-44ea-a981-4a2dce4ca5ff.jpg)

6.lalu pilih next

![3 5](https://user-images.githubusercontent.com/111863692/186674566-ab606f0d-5bd2-4cca-a8bc-d750fb18ecf7.jpg)

7.maka akan keluar menu seperti ini, masukkan personalize linux semau kalian !jangan sampai lupa karena informasi di personalize linux kalian akan diperlukan nanti

![4](https://user-images.githubusercontent.com/111863692/186674700-fa6c4539-0f91-424b-8160-775e10827084.jpg)

8.tentukan dimana lokasi virtual machine yang ingin kalian simpan

![5](https://user-images.githubusercontent.com/111863692/186675444-4bf889e6-6fc2-4382-b6c9-43cd67afe1a5.jpg)

9.menu berikut untuk menentukan kapasitas memori ubuntu server user

  -Store virtual disk as a single file : opsi ini untuk langsung menetapkan total memori yang di masukkan tanpa di bagi bagi (tidak 
                                         disarankan user yang memiliki hardisk kecil)
  -Split virtual disk into multiple files : opsi ini agar memori yang di tetapkan bisa di manage atau bisa di bagi bagi 

![6](https://user-images.githubusercontent.com/111863692/186675507-7287a346-f36a-47c3-8a3d-9f9eaa1b674e.jpg)

10.di menu ini pilih customize hardware

![7](https://user-images.githubusercontent.com/111863692/186677915-0e135486-04ca-413f-86c9-4264cfff1e10.jpg)

11.di menu ini ada pilihan memory, processor, network adapter yang harus diperhatikan 

   -Memory untuk menentukan penyimpanan data yang akan di gunakan untuk ubuntu server jika tidak memiliki banyak keperluan bisa setting 
    sesuai 
    recommended memory, penyettingan memory juga bisa di lakukan kapan saja.

   -Processor untuk menentukan jumlah core yang digunakan untuk ubuntu server agar performance ubuntu server itu kuat berjalan/lancar dalam 
    memakai ubuntu server, jika merasa pemakaian tidak berat berat sangat bisa pilih sesuai recommended.
 
   -Network Adapater berfungsi untuk menghubungkan komputer ke jaringan.
 
![8](https://user-images.githubusercontent.com/111863692/186678128-4843d5f5-db95-4972-a028-597c277150d7.jpg)

12.berikut menu network adapter, ganti network connection ke Bridged setelah itu pilih close 
   - jika pilih NAT akan menyediakan ip sendiri untuk servernya
   - jika Menggunakan Bridge server yang dibuat mendapatkan ip dari internet yang sedang digunakan

![9](https://user-images.githubusercontent.com/111863692/186681885-5fe7a35b-aa04-4a5f-ad2f-db236ea914d3.jpg)

13.akan balik ke menu tadi pilih finish

![10](https://user-images.githubusercontent.com/111863692/186685272-c5d3f68b-c553-4982-b54c-4e70fe43af57.jpg)

14.tunggu sampai prosesnya selesai

![11](https://user-images.githubusercontent.com/111863692/186685733-e0cc330b-3808-4180-a5db-207e9f138c02.jpg)

15.pilih bahasa yang diinginkan lalu pilih done di bagian bawah

![12](https://user-images.githubusercontent.com/111863692/186685894-78d6972a-ea5f-4c33-a045-4e22ddc58484.jpg)

16.pilih continue without updating

![13](https://user-images.githubusercontent.com/111863692/186686213-19799a2e-775b-4000-8b9f-4a2bda2a29ac.jpg)

17.langsung done saja

![14](https://user-images.githubusercontent.com/111863692/186686603-a15b4ce6-5315-4026-9842-f50dae73e28d.jpg)

18.berikut kita akan mengubah dari dhcpv4 ke static

   -DHCP : alamat ip yang berubah ubah tiap terhubung kembali pada jaringan tersebut (otomatis)

   -static : alamat ip yang tetap yang diberikan oleh administrator (manual)

![15](https://user-images.githubusercontent.com/111863692/186687132-05601432-2873-48ed-9c3c-0c8343db0fa1.jpg)

19.pilih dibagian ens33 lalu enter maka akan muncul menu seperti ini, pilih edit Ipv4

![16](https://user-images.githubusercontent.com/111863692/186688866-44014ebe-2ebe-4ef5-9894-711122ed82e2.jpg)

20.masukan detail IP pada form yang tersedia(masukkan saja IP yang sudah tertera di bagian DHCPv4). Jika sudah langsung tekan saja Save.

  -Subnet : Istilah teknologi Informasi yang membedakan Network ID dan Host ID atau sebagai penentu porsi 
           Network ID dan Host ID pada deretan kode biner

  -Address : Alamat IP yang akan digunakan untuk Virtual Machine yang akan kalian buat. (kalian dapat 
            mengisi bagian ini dengan IP yang sudah ada di bagian DHCP)

  -Gateway : Perangkat komputer yang berfungsi untuk mengkoneksikan sebuah Jaringan komputer terhadap satu 
            jaringan komputer ke yang lain.

  -Name servers : nama sebuah web server yang digunakan untuk mengarahkan domain ke server tertentu. 
                 Dibagian Name servers ini kalian cukup memasukkan IP DNS dari google supaya dapat 
                 terhubung dengan browser.

![18](https://user-images.githubusercontent.com/111863692/186689614-845d5631-e42e-4cf5-8743-2756cb24034e.jpg)

21.maka seharusnya yang dari DHCPv4 akan berubah menjadi static itu tandanya kalian telah berhasil mengubah dari otomatis menjadi static

![19](https://user-images.githubusercontent.com/111863692/186690053-de6cbc22-4ef5-4e1e-8cdc-37579e2cf83f.jpg)

22.langsung pilih done saja dimenu berikut

![20](https://user-images.githubusercontent.com/111863692/186692099-26d129ce-5b66-4b12-83b4-8d7fee0e3d5e.jpg)

![21](https://user-images.githubusercontent.com/111863692/186692304-4fd20d21-6cce-4ba6-b9a6-202b782fb917.jpg)

23.pilih custom storage layout karena kita nantinya akan membuat 2 partisi 

![23](https://user-images.githubusercontent.com/111863692/186692635-27f1dcc1-6f55-4ee8-9633-3d1d3d9af2cb.jpg)

24.di sini kita akan membuat 2 partisi yaitu **root** dan **swap**, pilih di free space(sebagian device tidak ada freespacenya jika begitu enter saja **/dev/sda** maka harusnya akan muncul menu yang sama seperti berikut) 

  -**root** :tempat tersimpannya sistem kita

  -**swap** :sebagai memori cadangan apabila memori utama penuh

![25](https://user-images.githubusercontent.com/111863692/186693869-0c4fba1a-53ca-4b43-bf8d-d49243df880d.jpg)

25.pilih size swapnya, 1G saja cukup untuk saya lalu create

![27](https://user-images.githubusercontent.com/111863692/186694266-95ac50ad-be37-4024-9c25-c225a46707cb.jpg)

26.lakukan yang sama untuk root pastikan format dan mountnya sesuai lalu create 
 
![28](https://user-images.githubusercontent.com/111863692/186695803-84a7c88a-756e-430d-a37f-d8195bbbf00b.jpg)

27.jika sudah pilih done

![29](https://user-images.githubusercontent.com/111863692/186696163-f6fa89f2-4688-47c4-8c4f-5213b35629c4.jpg)

28.dimenu berikut continue saja

![30 new ver](https://user-images.githubusercontent.com/111863692/186697151-90b3767c-95cb-4498-8006-51915cf7a0c6.jpg)

29.isi sesuai ketentuannya pastikan kalian ingat apa yang kalian ketik karena informasi ini sangat penting

![31](https://user-images.githubusercontent.com/111863692/186697172-66b85dbc-6a35-4672-be55-11f101df6e14.jpg)

30.pilih install open shh server lalu enter agar kalian bisa meremote server kalian

![33](https://user-images.githubusercontent.com/111863692/186697712-5ae92dc8-a99c-4f16-abc0-d81eb08ddf35.jpg)

31.bisa langsung pilih done saja

![34](https://user-images.githubusercontent.com/111863692/186698143-fb15472a-5454-43ff-a3c9-fc4ae01e207f.jpg)

32.tunggu instalasi selesai

![35](https://user-images.githubusercontent.com/111863692/186698384-c6220197-ac04-4c39-ad89-e704fa737fc1.jpg)

33.setelah selesai maka akan muncul menu berikut pilih reboot now

![36](https://user-images.githubusercontent.com/111863692/186698606-a126a831-fae5-47e5-93fe-2a17effe0616.jpg)

34.setelah reboot maka kalian bisa login menggunakan id pass yang kalian buat tadi 

![38](https://user-images.githubusercontent.com/111863692/186698998-2ba5120f-71ec-4491-b6ce-f0f63c2418bb.jpg)

35.pastikan kalian terhubung ke jaringan untuk pengecekkan bisa menggunakan 

`ping google.com`

![39](https://user-images.githubusercontent.com/111863692/186699236-85ea1331-7c62-4757-86c6-5190be568ac7.jpg)

   jika muncul sesuai gambar di atas maka kalian sudah siap menggunakan ubuntu server kalian

