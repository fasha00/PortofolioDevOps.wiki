1. install apache2 utilis `sudo apt install apache2-utilis`

![auth prometheus1](https://user-images.githubusercontent.com/111863692/192836509-c51a4889-4a0f-4784-a2d0-8d01202e701b.png)

2.generate pwnya untuk auth nanti `sudo .htpasswd fashanew`

![authprometheus1](https://user-images.githubusercontent.com/111863692/192837388-9ffdaea8-90d3-401a-a758-3432a29652d2.png)

3.masuk ke file reverse proxy prometheus config seperti ini

![authprometheus2](https://user-images.githubusercontent.com/111863692/192837636-4aa9c199-3f20-47d4-8ec1-51f14c1c8e53.png)

4.jika sudah check apakah tidak ada kesalahan pada nginx lalu restart nginx

![authprometheus3](https://user-images.githubusercontent.com/111863692/192838233-9de178ad-3991-442d-9045-1c537a901af6.png)

5.lalu masuk ke prometheusnya

![authprometheus5](https://user-images.githubusercontent.com/111863692/192838401-05c4244c-dc16-48f3-978f-a1a3416f7726.png)

di sini masukkan username pass kamu yang tadi kamu input

![authprometheus6](https://user-images.githubusercontent.com/111863692/192838622-28709cba-15b1-4915-96b8-f3c1d07295e3.png)

jika berhasil maka akan masuk





