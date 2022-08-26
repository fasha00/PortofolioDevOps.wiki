# Application
Application adalah sebuah perangkat lunak komputer yang melakukan fungsi spesifik secara langsung untuk pengguna akhir.

# NodeJs
NodeJs adalah runtime untuk lingkungan JavaScript di luar peramban web yang dibangun di atas mesin JavaScript V8.

# cara menjalankan Nodejs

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
# cara menjalankan Golang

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

# cara menjalankan python3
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




