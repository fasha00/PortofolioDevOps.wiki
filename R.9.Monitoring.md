1.install node exporter pada tiap server

![nodeexportergaskeun](https://user-images.githubusercontent.com/111863692/193071920-1d2ecf79-f4f7-4a95-bbd4-3ef7adac71c4.png)

2.install grafana dan prometheus dan nodenya

![monitoring1](https://user-images.githubusercontent.com/111863692/192812821-9ee74cf1-97aa-41d2-890d-0a200c7bc158.png)

![monitoring2](https://user-images.githubusercontent.com/111863692/192812849-cd4bd8b4-45f9-4d36-b2ff-88937939919d.png)

3.buat file prometheus.yml di isi seperti berikut

![new prometheus1](https://user-images.githubusercontent.com/111863692/192813125-c12b84f1-5232-425b-b2ff-ee0d1b51e623.png)

sesuaikan dengan node yang sudah kalian install per server

4.jalankan docker composenya

![monitoring4](https://user-images.githubusercontent.com/111863692/192813720-60f43623-568d-4c79-9651-4e9bf806de15.png)

5.bisa di cek di prometheus apakah semua sudah terintegrasi

![monitoringintegration1](https://user-images.githubusercontent.com/111863692/192813895-541c67ae-821e-4cd3-a4fd-448f6c7d91f1.png)

![monitoringintegration2](https://user-images.githubusercontent.com/111863692/192813909-04ac03c2-feca-4db7-bc8b-afc503c97559.png)

# monitoring specific container

1.instal cadvisor dan redis pada server di tuju

![monitoringcontainer2](https://user-images.githubusercontent.com/111863692/192814237-ffcf426a-b645-43bb-be1a-73b9de6d2a7e.png)

2.sesuaikan prometheus.yml nya

![new prometheus1](https://user-images.githubusercontent.com/111863692/192814423-f0b52183-b141-4ee3-833e-ee49c98dd0bf.png)

3.jalankan compose cadvisornya

![monitoringcontainer3](https://user-images.githubusercontent.com/111863692/192814665-73929b43-9e2f-4e50-a4ce-cf97c6898bc2.png)

4.maka prometheus akan menerima hasil ip dan port yang sudah di konfigurasi pada prometheus.yml

5.masuk ke grafana nanti akan ada login masukka name `admin` pw `admin`

6.click configuration lalu add data source

![grafana1](https://user-images.githubusercontent.com/111863692/192815742-2fad0007-26d1-4fa0-91e2-08dbd331176c.png)

7.masukkan url prometheus kalian

![grafana2](https://user-images.githubusercontent.com/111863692/192815982-d3c5ce91-556b-4136-bb75-b0ba74c9d052.png)

8.jika sudah buat dashboard baru yang gambar kota di sebelah kiri

![grafana3](https://user-images.githubusercontent.com/111863692/192816126-a20b0fa9-ed7a-44b5-9d35-801907b957d6.png)

9.lalu kalian cari apa yang ingin di monitoring sesuaikan data source dengan prometheus

![grafana4](https://user-images.githubusercontent.com/111863692/192816251-aa9e3090-8d67-4c38-a616-02a077cc8403.png)

10.jika sudah apply 

![grafana5](https://user-images.githubusercontent.com/111863692/192816370-76adaeca-9b37-417e-bc15-edfe266b16ff.png)

![grafanamonitoringserver](https://user-images.githubusercontent.com/111863692/194811382-feb3117d-921c-4d12-812e-4a9ef610ff26.png)

ini untuk specific container

![newnewcontainermonitoring](https://user-images.githubusercontent.com/111863692/193245910-aadb293a-c13d-4d95-873a-bc4bbe5f2a6d.png)

11.jika prometheus kalian sudah kalian auth maka kalian harus sesuaikan dengan berikut

![monitoringgrafananewnew](https://user-images.githubusercontent.com/111863692/193068284-b0017739-c6f3-4838-99e1-b09c56f7171d.png)

gunakan basic auth dan masukkan username dan pw prometheus kamu

