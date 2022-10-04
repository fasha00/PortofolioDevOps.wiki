# reverse proxy
1. buat revprox untuk domain yang dibutuhkan seperti berikut

![backendrevprox](https://user-images.githubusercontent.com/111863692/192731995-38b9a721-0496-44a3-835f-73d8f33b4dd5.png)

![fe revprox](https://user-images.githubusercontent.com/111863692/192732029-2ff2526a-c939-4004-ada5-9627caf4e496.png)

![grafanaerrorfix](https://user-images.githubusercontent.com/111863692/193068962-d81140fd-bdc8-4c65-9e71-6de354a4005b.png)

![jenkins revprox](https://user-images.githubusercontent.com/111863692/192732076-91f7f114-acdf-47b9-b3df-51f910ac6390.png)

![promrevprox](https://user-images.githubusercontent.com/111863692/192732101-b4c9549f-17cb-475b-9bd3-f04f312dbc5a.png)

2.lakukan konfigurasi ke nginx.conf

![nginx4](https://user-images.githubusercontent.com/111863692/192714283-745a0f47-1593-4572-82b6-a7a94ec64935.png)

2.konfigurasi domain kamu pada cloudflare ke server nginx

![certbot5](https://user-images.githubusercontent.com/111863692/192714149-702013e9-88a8-4147-8edf-56666f2c220b.png)

# dns plugin

1.isntall dns plugin cloudflarenya

![certbot1](https://user-images.githubusercontent.com/111863692/192712893-53fa527b-73c4-4cf2-8c1b-8f4f64cdfff7.png)

untuk cek apakah sudah terinstall gunakan `certbot plugins`

2.masukkan api token cloudflarenya ke server kamu

![certbot6](https://user-images.githubusercontent.com/111863692/192713308-9eb206e8-2060-4b94-87e5-17d93cd7a1da.png)

3.buat file untuk menjalankan cloudflare pluginnya

![certbot3](https://user-images.githubusercontent.com/111863692/193228588-a84726dd-012d-4e37-a42e-a7aa7e805ce5.png)

4.buat file bash dan isi perintah berikut sesuaikan letak cloudflare.ini nya dengan letak punya kamu lalu jalankan

![certbot4](https://user-images.githubusercontent.com/111863692/192713734-3a5b2b2e-60a0-479c-b3d4-08456f21f4db.png)