# Terminal
Terminal adalah sebuah command prompt atau shell dimana kita dapat mengontrol file, membuat folder, membuat akses, mengubah akses ataupun membaca dan sebagainya.

## pentingnya belajar terminal
 karena Pada sistem operasi server berbasis unix/linux memiliki tampilan berbasis text, Sehingga memerlukan keahlian khusus untuk memanajemen server-server linux.

# Bash
adalah bahasa yang berjalan di atas kernel (linux / unix), yang berfungsi sebagai penerjemah antara user dan sistem operasi.

# Text Editor

1.biasanya text editor nano sudah terinsall secara default untuk ceknya lakukan perintah `nano --version`

![text editor](https://user-images.githubusercontent.com/111863692/187424468-2aad3d49-8cd2-484f-902c-783525ce9f6d.png)

2.cara buka nano `nano (file_name)` atau `nno (location/foldername/file-name)

![texteditor1](https://user-images.githubusercontent.com/111863692/187425050-a45d0b6e-0b70-41c1-b7b6-ee397cd3e0ca.png)

![textedi3](https://user-images.githubusercontent.com/111863692/187425346-a27a0bff-95a2-471b-9f17-72dbe499aa11.png)

3.Keluar dari text editor

gunakan `ctrl+x` lalu akan dimintai konfirmasi apakah yakin ingin mengubah jika iya ketik `ctrl + y` lalu enter

bisa juga menggunakan `ctrl + o` untuk save tanpa keluar file  

![text edit5](https://user-images.githubusercontent.com/111863692/187425720-0be44b6e-3990-4e7e-956c-0d7478727ca5.png)

jika kalian ingin merubah nama file bisa rubah nama filenya di bagian akhir lalu ganti dengan nama yang kalian inginkan 

![textedit4](https://user-images.githubusercontent.com/111863692/187425751-6eb5dfca-8ae7-42b4-9ccf-71bc2b3224a5.png)

4.Mencari text gunakan `ctrl + w` pada nano lalu ketik kata yang ingin dicari lalu tekan enter

![textedit7](https://user-images.githubusercontent.com/111863692/187427662-6d42b4e8-5573-4dcf-9fdf-245908718381.png)

5.memilih text gunakan perintah `alt + a`

![textedit9](https://user-images.githubusercontent.com/111863692/187427895-3c5fa6ee-4e36-4ce6-a936-ffb0158a4d38.png)

6.Copy dan Paste setelah memilih file untuk mengcopy tekan `alt + 6` lalu paste `ctrl +u`

![textedit10](https://user-images.githubusercontent.com/111863692/187428355-4d9fff97-eae4-4462-9e6a-673bd178166e.png)

7.pilih text yang ingin dicut

![textedit11](https://user-images.githubusercontent.com/111863692/187428943-840fef6e-aedb-4958-8ea1-1cbf77ecae42.png)

dicut lalu gunakan `ctrl + k`

![textedit12](https://user-images.githubusercontent.com/111863692/187428954-59865357-b2f8-4039-8b21-d3362367a515.png)

lalu paste `ctrl + u`

![textedit13](https://user-images.githubusercontent.com/111863692/187428958-ec3fe0ed-7621-4c9a-ac7c-4d6e9446b716.png)

8.untuk memindahkan cursor ke barisan depan gunakan `ctrl + a` 

![textedit14](https://user-images.githubusercontent.com/111863692/187429422-0a431c24-6e5f-4304-aec0-6448c870ac4b.png)

untuk memindahkan ke belakang baris gunakan `ctrl + e`

![textedit15](https://user-images.githubusercontent.com/111863692/187429430-0ad3094f-721b-4958-b6a6-550d0bd5ced7.png)

9.mengambil konten dari file lain

![textedit19](https://user-images.githubusercontent.com/111863692/187430365-f8461899-dddb-499b-9ca7-c1a79b9cbf9b.png)

kita lihat disini saya memilik file bernama lat dengan berisi text seperti di foto di dalam directory dokumentasi. Sekarang kita akan coba 

untuk mengambil isi dari file lat tersebut ke dalam file howtonano kita. 

10.lakukan `ctrl + r` difile howtonano, lalu masukkan nama file yang ingin diambil kontennya setelah itu tekan enter 

![textedit17](https://user-images.githubusercontent.com/111863692/187454510-8fceff4a-b8dd-4400-b302-c86f3da99258.png)

11.maka isi konten dari file lat tadi akan masuk ke file howtonano, isi konten file yang diambil tidak akan kehilangan kontennya ini seperti 
copy paste

![textedit18](https://user-images.githubusercontent.com/111863692/187455153-10c743d0-023b-42c7-99c6-3f62e6ed035a.png)

# Teks Manipulation

### Cat
Cat adalah salah satu perintah yang berfungsi untuk membuat daftar konten atau isi file pada standard output (sdout)

1.cara melihat isi file menggunakan `cat (nama_file)`

![cat1](https://user-images.githubusercontent.com/111863692/187456671-f88ab4b2-37da-4148-9258-ab44c80aed32.png)

2.untuk membuat suatu file baru serta memasukkan teks menggunakan cat > (nama_file), untuk keluar gunakan `ctrl + c`

![cat2](https://user-images.githubusercontent.com/111863692/187457194-3f96682e-4307-4536-9139-9ed9e3b90ed8.png)

3.menggabungkan isi file dan membentuk file baru dengan isi konten dari file yang digabungkan gunakan `cat (nama_file) (nama_file) > 
(nama_file)`

![Untitled](https://user-images.githubusercontent.com/111863692/187458922-8957c053-b558-489b-8eee-4ff5674ef01c.png)

### sed
adalah singkatan dari stream editor. Gunanya untuk memanipulasi teks dasar pada file.

1.berikut kita akan merubah kata dingin menjdi cool dengan perintah `sed -i 's/dingin/cool/g' hidup

![sed1](https://user-images.githubusercontent.com/111863692/187461140-4aa87cab-c674-4f3e-b661-2c8dc6c958e7.png)

2.maka kata dingin tersebut akan berubah menjadi cool

![sed2](https://user-images.githubusercontent.com/111863692/187461679-2c6ebe1e-5c48-48e2-a347-ab3e8f8415aa.png)

### grep
Grep merupakan perintah untuk melakukan pencarian sebuah text dalam sebuah file yang telah dibuat

1.gunakan perintah `cat (kata_yang_dicari) (nama_file)`

![grep1 (copy)](https://user-images.githubusercontent.com/111863692/187462728-88b89cba-457c-4e12-89cc-535098d93aad.png)

2.untuk menghitung total kata yang dicari pada file gunakan `grep -c (nama_kata) (nama_file) 

![grep2 (copy)](https://user-images.githubusercontent.com/111863692/187463078-908ed03f-8da7-44a7-a045-1d9c64e9418d.png)

3.untuk mencari semua file yang berisikan kata Dumbways gunakan `grep (nama_kata) *`

![grep3 (copy)](https://user-images.githubusercontent.com/111863692/187463391-7add2f76-1c25-47fd-90d4-53cb504d1ed3.png)

### sort
untuk mengurutkan data secara ascending dan descending

1.untuk mengurutkan data secara ascending gunakan `sort (nama_file)`

![sort1](https://user-images.githubusercontent.com/111863692/187464061-49e010a9-3350-4654-a3bf-e8bf89d7a6c6.png)

2.untuk mengurutkan secara descending gunakan `sort -r (nama_file)

![sort2](https://user-images.githubusercontent.com/111863692/187464274-c3fe6a7c-4262-4ca2-bac5-ec0d86e160af.png)

### echo
digunakan untuk mencetak string / pesan dari hasil perintah lain

1.gunakan perintah `echo "sangat sangat" untuk mencetak string

![echo1](https://user-images.githubusercontent.com/111863692/187465210-539d7bc4-6c09-440e-92aa-eead0bbc73fd.png)

2.gunakan perintah `echo "betul betul" >> file3` untuk menyisipkan kata ke file combinetext 

![echo4](https://user-images.githubusercontent.com/111863692/187466269-fc939af3-607d-464f-98b5-99f928d8cdcc.png)

3.gunakan perintah `echo "ayam" > combinetext untuk mereplace semua data di file5 dan menggantinya dengan "ayam"

![echo5](https://user-images.githubusercontent.com/111863692/187466631-7f1fb024-d30b-42c9-82c4-dfdca0045efa.png)

# Monitoring
Monitoring merupakan aktivitas untuk melihat kinerja sistem secara realtime.

htop salah satu aplikasi monitoring yang sering digunakan, berikut cara menggunakan htop

1.instal terlebih dahulu htop menggunakan `sudo apt install htop -y`

2.setelah terinstal gunakan perintah `htop` untuk masuk ke monitoring htopnya

![htop](https://user-images.githubusercontent.com/111863692/187467526-25055a07-cbc0-45bc-8cd8-122d000d9ecf.png)

keterangan :

1.di atas kiri ada angka 1,2,3,4 itu berarti jumlah core yang digunakan untuk mentenagai os anda

2.Mem :jumlah ram yang digunakan 

3.swp :swap memori berguna sebagai memori cadangan dengan cara kerja jika memori utama penuh maka 

       penyimpanan akan beralih ke swap

4.uptime : durasi device kalian telah terbangun/hidup

5.Load average adalah beban rata rata pada server

PID(Process ID) adalah nomor proses id setiap proses yang berjalan di linux.

VIRT adalah memory yang terpakai.

PRI (priority) adalah tingkat prioritas proses tersebut

RES adalah memori fisik yang digunakan oleh proses

SHR menampilkan Memori bersama yang digunakan proses.

CPU menampilkan presentase CPU yang digunakan

%MEM: Persentase RAM fisik yang digunakan oleh proses.

TIME+: Waktu prosesor yang digunakan proses.

Command adalah perintah apa yang sedang di jalankan.

![htop2](https://user-images.githubusercontent.com/111863692/187471702-6fe9a23a-9cbc-4dc6-ba3c-c4471914f235.png)

mengenal warna pada monitoring htop

1.cpu : 

        biru : prioritas rendah(di pakai juga ga papa ga di pakai juga ga papa)

        hijau : prioritas normal(sedang di pakai)

        merah : menunjukkan kernel thread

        aqua blue : menunjukkan proses virtualized

2.memory :

           hijau : sedang digunakan

           biru  : menujukkan buffers pada page

           orange : menunjukkan alokasi cache  
             
3.swap : 
           
           merah : sedang digunakan

# Network firewall

Firewall merupakan garis pertahanan pertama dalam menjaga keamanan jaringan komputer. Firewall menjadi bagian penting dari teknologi sistem keamanan

tanpa firewall otomatis network kamu akan terbuka dan tentu saja sangat tidak aman sekali dan rawan di hack

Network Firewall merupakan perintah yang dapat digunakan untuk mengamankan sebuah server.

tools yang dapat digunakan :

IPTables merupakan sebuah modul di linux yang memberikan dukungan langsung terhadap kernel untuk keamanan sistem serta beberapa keperluan
jaringan. Iptables juga dapat digunakan untuk melakukan seleksi terhadap paket-paket yang datang baik itu output, input berdasarkan IP, port
dan sebagainya.

UFW (Uncomplicated Firewall) adalah salah satu fitur frontend iptables pada linux untuk mengkonfigurasi sistem firewall.

## cara menggunakan ufw

1.install ufw lakukan `sudo apt install ufw -y`

![firewall](https://user-images.githubusercontent.com/111863692/187599109-18aec01a-d5ff-46b4-a8d0-9c3f8f376451.png)

2.ufw deny incoming untuk mengeblock akses yang masuk `sudo ufw default deny incoming 

![firewall2](https://user-images.githubusercontent.com/111863692/187599196-b5b8d2b4-f782-4711-a610-e5c8a18d49aa.png)

untuk membuka akses yang keluar gunakan `sudo ufw default allow outgoing

![firewall3](https://user-images.githubusercontent.com/111863692/187599341-f039f4a7-edcc-49b5-975d-497cc8ad9ce6.png)


3.ufw app list untuk melihat aplikasi yang didukung oleh firewall `sudo ufw app list`

![firewall4](https://user-images.githubusercontent.com/111863692/187599544-cd277c25-38b4-4359-9441-228baa522113.png)

4.ufw allow agar menerima aplikasi dari luar ke dalam,port dan lain lain ke firewall `sudo ufw allow "apache"`

![firewall5](https://user-images.githubusercontent.com/111863692/187599813-399a6245-e698-4dfc-a75f-01630367a988.png)

5.ufw allow /tcp 

TCP/IP adalah standar komunikasi data yang digunakan oleh komunitas internet dalam proses tukar-menukar data dari satu komputer ke komputer 
lain di dalam jaringan Internet.

`sudo ufw allow 22/tcp` membuka akses koneksi tcp ke port 22/

![firewall7](https://user-images.githubusercontent.com/111863692/187600458-dc02cdf7-bcb3-4534-bc96-3f3ac4c6c803.png)

6.ufw allow /udp
udp singkatan dari user datagram protocol salah satu protocol yang menjadi lapisan transport TCP/IP sehingga mendukung atau memungkinkan terjadinya komunikasi tanpa adanya koneksi antar host jaringan yang menggunakan tcp

`sudo ufw allow 22/udp` membuka akses koneksi udp port 22

7.ufw deny untuk mengabaikan aplikasi atau port yang ingin masuk dengan perintah `sudo ufw deny 22 `

![firewall9](https://user-images.githubusercontent.com/111863692/187602362-84a8cb98-360b-4e8e-acf4-076b6ca422c7.png)

8.sudo ufw delete menghapus rule pada firewall contoh `sudo ufw delete deny 22`

![firewall10](https://user-images.githubusercontent.com/111863692/187603048-b62b9194-64da-42db-bc7f-b94a5e9aa17f.png)

9.untuk mengecek status pada ufw gunakan `sudo ufw verbose`

![firewall12](https://user-images.githubusercontent.com/111863692/187603243-1c7d25a1-032d-4ccc-8b41-269cbfadde71.png)

10.untuk mengaktifkan firewall gunakan `sudo ufw enable` gunakan `sudo ufw disable` untuk menonaktifkan

![firewall15](https://user-images.githubusercontent.com/111863692/187603494-9725ae44-f29f-45ce-ba09-6dbc8a75bd9a.png)

![firewall16](https://user-images.githubusercontent.com/111863692/187603545-34bb6f14-fb0a-4519-b619-1727831fb7a8.png)

# cara buat file bash sederhana dengan fungsi sebagai update dan upgrade sistem

1.buat file dengang ekstensi .sh dengan perintah `touch (nama_file).sh` seperti contoh berikut 

![make bash1](https://user-images.githubusercontent.com/111863692/187608413-2c89c60d-97da-47e7-9bcb-85ec63fb9769.png)

![make bsh2](https://user-images.githubusercontent.com/111863692/187608419-3948e303-120f-4ae6-9570-525a6b251c40.png)

2.masuk ke file yang telah dibuat `sudo nano updateandupgrade.sh`

![updtupg5 new](https://user-images.githubusercontent.com/111863692/187608671-e5006e8d-ab4e-4dac-85d2-5bcf92849795.png)

3.setelah masuk masukan perintah update dan upgrade ke file tersebut setelah selesai tekan `ctrl + x` y lalu enter

![updtupg6](https://user-images.githubusercontent.com/111863692/187608696-d559aeac-f57d-409b-8f41-cabe2cc302d9.png)

4.jalankan file tadi dengan perintah bash `sh updateandupgrade.sh`

![updtupg7](https://user-images.githubusercontent.com/111863692/187608933-cbe18a3c-2b0c-4fa4-8383-ea9f6d074252.png)

![updtupg9](https://user-images.githubusercontent.com/111863692/187609007-efe1692a-683d-4e03-b890-3bc8f9e24f77.png)

# buat file bash sederhana untuk membuat firewall port 22 80 443

1.buat file bashnya `touch (nama_file).sh`

![mkbashf1](https://user-images.githubusercontent.com/111863692/187609396-d4d1bc38-e0f3-4af4-a4c5-2ccc1859d7e5.png)

2.masuk ke dalam file dengan nano `sudo nano firewallport.sh` lalu masukkan perintah ufw allow ke port yang ingin diizinkan

![bashf2](https://user-images.githubusercontent.com/111863692/187609609-85f432dd-c6a3-4eec-8a31-71833de75d75.png)

3.lalu jalankan file bashnya dengan perintah `sh firewallport.sh`

![mkbashf4](https://user-images.githubusercontent.com/111863692/187609848-b5ced380-151d-497f-bc8a-49004f13151b.png)

maka akan muncul keterangan rule added berarti telah berhasil menjalankan file bash cek sudo ufw status untuk memastikan

# buat 1 file bash yang berfungsi sebagai update,upgrade,mengizinkan port 22 80 443

1.gunakan perintah `cat updateandupgrade.sh firewallport.sh > combine.sh` perintah tersebut untuk menggabungkan 2 isi konten file lalu membuat file baru dengan berisi konten yang digabung tadi

![challange](https://user-images.githubusercontent.com/111863692/187610563-4bbae01b-f0bb-4a81-9dfb-f4b7bc0a8754.png)

2.untuk memastikan apakah isi file telah sesuai gunakan `cat (nama_file)`

![challange3](https://user-images.githubusercontent.com/111863692/187610770-e553707b-d0af-42a1-af4a-8364267c5c2b.png)

3. lalu jalankan perintahnya dengan `sh combine.sh`

![challange6](https://user-images.githubusercontent.com/111863692/187610921-4a6e518a-0488-47cc-8a47-40a8b314afe0.png)

