# load balancing

1. install nginx terlebih dahulu
2. pergi ke config reverse proxy yang sudah di buat lalu lakukan config load balancingnya

![loadbalancfe1](https://user-images.githubusercontent.com/111863692/192693871-2447a803-cbe8-41da-a527-8dde4e9b9b9f.png)

![loadbalancingbe3](https://user-images.githubusercontent.com/111863692/192694760-49f2c9e6-37ee-4108-828e-806e1e5531b0.png)

itu nantinya kita akan membuat aplikasi dengan port yang berbeda dan di jalankan di 1 server

include file reverse proxy kita ke nginx.conf

jika sudah lakukan `sudo nginx -t` `sudo systemctl restart nginx`

# ufw

1.di sini saya menggunakan ansible untuk install ufw ke masing masing server

2.dengan inventory seperti berikut

![ansibleufw1](https://user-images.githubusercontent.com/111863692/192694366-d7350602-5fbd-4db7-8ea1-3c97a6460fc4.png)

3.ansible.cfg seperti berikut

![ansibleufw2](https://user-images.githubusercontent.com/111863692/192694495-7d7b2812-e82b-405f-a9c4-6a3940798bf6.png)

3. dan untuk script ansible install ufw dan allownya

![ansible ufw3](https://user-images.githubusercontent.com/111863692/192694534-59f76679-6b62-433d-9a22-f9e4b54a6c15.png)

![ufw2](https://user-images.githubusercontent.com/111863692/192697106-24f21d2a-a77f-44da-bf29-b9598848a072.png)
