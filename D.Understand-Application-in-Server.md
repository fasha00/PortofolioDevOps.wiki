# Application
Application adalah sebuah perangkat lunak komputer yang melakukan fungsi spesifik secara langsung untuk pengguna akhir.

# NodeJs
NodeJs adalah runtime untuk lingkungan JavaScript di luar peramban web yang dibangun di atas mesin JavaScript V8.

## install nodejs
1.install dulu Nodejsnya `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash`

![instal node](https://user-images.githubusercontent.com/111863692/186810392-4721bc9c-acd8-4fb1-8bf6-3c36efd5c66f.png)

2.di sini kita akan menggunakan NVM(Node Version Manager) agar bisa memakai lebih dari 1 versi nodejs

  jika belum terintsall bisa install menggunakan `nvm install 16` `nvm use 14` untuk mengganti node versi 14

 ![instal node 2](https://user-images.githubusercontent.com/111863692/186810756-a217aa53-3106-43df-9f0b-58353ebe90c7.png)

  setelah itu `exec bash`

  cek versinya `node -v` `nvm -v`

 ![cek nvm](https://user-images.githubusercontent.com/111863692/186811219-b80bfcd4-d943-4efa-9d0e-9b29fac98eb0.png)

3.Selanjutnya kita akan menjalankan perintah npm init gunanya untuk mengisiasi project, Hasil dari kalian menjalankan perintah akan membuat 
  file baru dengan nama package.json, package.json ini berisikan isi informasi dari aplikasi yang akan kalian buat.
  
  `npm init -y`

![npm init](https://user-images.githubusercontent.com/111863692/186811493-52535664-4718-4f29-8e78-233059835206.png)

4.selanjutnya install framework nodejs untuk membantu tahap pengembangan aplikasi back end, untuk membantu tahap pengembangan aplikasi back 
  end.

  `npm install express --save` 
  
![npm install express](https://user-images.githubusercontent.com/111863692/186811823-0a6a8ac8-b574-4568-989b-aef7111b363a.png)

## cara menjalankan Nodejs

1.jalankan perintah `nano index.js`
 
  setelah itu masukkan code ini ke index.js lalu `ctrl + x ctrl + y dan enter`

const express = require("express");

const app = express();

const port = 3000;

app.get("/", (req, res) => {

  res.send("Hello World!");

});

app.listen(port, () => {

  console.log(`Example app listening on port ${port}`);

});

![7](https://user-images.githubusercontent.com/111863692/186729584-0c2bd266-ba8c-44de-b82f-93f87daf3b2a.png)

2.lalu jalankan perintah `node index.js`

![8](https://user-images.githubusercontent.com/111863692/186730716-32ec9258-1163-4bdf-b5e5-5c8e4c32588c.png)

3.ketik localhost:3000 di browser kalian harusnya akan muncul seperti ini

![9](https://user-images.githubusercontent.com/111863692/186730933-9aabfb22-6e47-4cf8-829a-e33c6364da56.png)

4.sekarang kita aka nmenggunakan local tunnel untuk nodejs
 
  hanya perlu lakukan perintah `lt --port 3000` 

![next level js](https://user-images.githubusercontent.com/111863692/186731349-bd467753-9732-41ba-a94c-1a4af2724cd8.png)

5.maka akan keluar seperti ini

![1123](https://user-images.githubusercontent.com/111863692/186731425-64dc775f-d8fb-411c-82bf-1acaa1fad442.png)

![9](https://user-images.githubusercontent.com/111863692/186731433-e265002c-35d8-487c-8cb2-aa474be1efe4.png)

# Golang

## cara install golang

1.sudo apt install golang-go

![0 5](https://user-images.githubusercontent.com/111863692/186812478-f28c63d3-e05d-44c0-8483-e509b6618141.png)

lalu masukkan perintah ` rm -rf /usr/local/go && tar -C /usr/local -xzf go1.16.5.linux-amd64.tar.gz && exit`

2.lalu jalankan `sudo nano .bashrc`

![ayamsambal](https://user-images.githubusercontent.com/111863692/186817783-976cb804-5e4a-4e67-8260-ee7102c38914.png)

  bikin text `export PATH=$PATH:/usr/local/go/bin` di bagian paling bawah
 
3.jika sudah coba verifikasi golang nya

  `go version`

![5 go](https://user-images.githubusercontent.com/111863692/186813223-5b79993f-39ce-4802-930f-60970d823668.png)

## cara menjalankan nano

1. jalankan perintah `nano index.go`
 
   setelah itu masukkan code ini ke nano index.go lalu `ctrl + x ctrl + y dan enter`
 
 package main

import "fmt"

func main() {

    fmt.Println("Good Night")

}

![7](https://user-images.githubusercontent.com/111863692/186733166-e77aea74-e8c6-4355-a206-f0c29aa9cdbb.png)


2.lalu jalankan golangnya `go run index.go`

![8](https://user-images.githubusercontent.com/111863692/186733473-f07bf91a-8cf7-45d1-b0be-1d9f452d10ed.png)

Jika aplikasi kalian ingin di build, maka jalankan perintah berikut ini.

 `go build index.go` jalankan aplikasinya menggunakan `./index`

![11](https://user-images.githubusercontent.com/111863692/186733784-90384372-7eb8-4fc6-b72c-83a37ba8cdee.png)

3.jika ingin di jalan pakai localtunnel bisa lakukan perintah berikut sudo `nano ayam.go`

 masukan code berikut

 setelah selesai simpan dan keluar dari ayam.go 

package main

import (
	"fmt"

	"log"

	"net/http"

)

const port string = "9090"

func welcome(w http.ResponseWriter, r *http.Request) {

	dataHTML := `<h1>Kumpulan Bahasa Pemrograman Keren</h1>

		<ul>

			<li>Golang</li>

			<li>PHP</li>

			<li>JavaScript</li>

			<li>Rust</li>

			<li>Java</li>

		</ul>

		Tutorial by : <a href="https://kodingin.com">Kodingin</a>
		`
	if r.Method == "GET" {

		fmt.Fprintf(w, dataHTML)
	}

}

func main() {

	fmt.Println("Berjalan di Port :", port)

	http.HandleFunc("/", welcome)

	if err := http.ListenAndServe(":"+port, nil); err != nil {

		log.Fatal(err)

	}

}

4.setelah itu jalankan aplikasinya `go run ayam.go` maka akan keluar portnya 

![golang web work2](https://user-images.githubusercontent.com/111863692/186735450-998d5cb2-3690-4b0b-982f-764b9f052399.png)

5.buka window baru di terminal kalian lalu lakukan perintah lt --port 9090

![golang web work](https://user-images.githubusercontent.com/111863692/186735700-8310c09a-b605-413d-85bc-08bbdf256c56.png)

6.copy urlnya lalu paste di browse

  click continue

![golanglt](https://user-images.githubusercontent.com/111863692/186736133-2c38178b-ac82-456a-b598-4ac0b2f793f1.png)

![golanglt2](https://user-images.githubusercontent.com/111863692/186736228-028eef20-5a0c-4f3f-8e6f-d569e26042c2.png)

# Python
  Python adalah Python merupakan bahasa pemrograman tingkat tinggi yang diracik oleh Guido van Rossum.

## cara install python3
1. `sudo apt update; sudo apt upgrade1` biasanya pyhton sudah terinstall di linux dan distro lainnya
2. cek pyhton3 version `python3 -v`
3. Sekarang kita install package manager dari python3. Kalian dapat menggunakan perintah berikut ini.
   `sudo apt install python3-pip`

![2](https://user-images.githubusercontent.com/111863692/186813748-baaedbf5-b5d9-451b-b83e-c06b0ca5b639.png)


4.lakukan `pip install flask`

![3](https://user-images.githubusercontent.com/111863692/186813842-ea1de460-ed94-4932-a73b-392882209855.png)

PIP adalah sebuah package management system yang biasa digunakan untuk mengatur dan menginstall package yang berisi modul-modul Python. 
PIP digunakan untuk menginstall Flask karena Flask ditulis dan dikembangkan dengan bahasa dan modul-modul pemrograman Python.

## cara menjalankan python3

1.jalankan perintah `nano index.py`

  masukkan code 

from flask import Flask

app = Flask(__name__)

@app.route("/")

def helloworld():

    return "Hello World"

if __name__ == "__main__":

    app.run()

![4](https://user-images.githubusercontent.com/111863692/186737930-d8a1ce63-457a-4f92-af56-6c34a0c3633f.png)

2.jalankan aplikasi `python3 index.py` 

![6](https://user-images.githubusercontent.com/111863692/186738030-b49f99d5-df13-42ef-a9a2-daea4a49521b.png)

3.coba akses ke browser dan akses `localhost:5000`

![final python](https://user-images.githubusercontent.com/111863692/186738518-d15793e5-b76e-41d0-921a-501d74de2d92.png)

# cara menjalankan pm2

1.gunakan perintah `pm2 start`

2.gunakn pm2 list agar melihat daftar aplikasi yang sedang di monitor

![2pm 2](https://user-images.githubusercontent.com/111863692/186739306-4168520a-bac0-4362-b84b-a7c4d5b5848d.png)

3.berikut perintah tambahan 

$ pm2 stop     <app_name|namespace|id|'all'|json_conf>

$ pm2 restart  <app_name|namespace|id|'all'|json_conf>

$ pm2 delete   <app_name|namespace|id|'all'|json_conf>




