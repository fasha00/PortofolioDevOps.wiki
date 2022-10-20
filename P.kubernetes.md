# install kubernetes
1.masuk ke root server sudo su

2.buat server untuk master

3.sudo apt install apt-transport-https curl untuk mengenable jalur http dan https

lalu add kubernetes sign key `curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add`

menambahkan kubernetes repositori sebagai package resource 
`echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" >> ~/kubernetes.list`

`sudo mv ~/kubernetes.list /etc/apt/sources.list.d`

`sudo apt update` untuk update nodenya

![kubernetesnew1](https://user-images.githubusercontent.com/111863692/191663346-c236d0ff-cddb-4f85-a388-c1577ee862ce.png)

## install kubernetes tools

1. install kubelet `sudo apt install kubelet`

![kubernetesnew1 (another copy)](https://user-images.githubusercontent.com/111863692/191666696-8c35cd92-0fec-4745-a866-6cc59f9f14d1.png)

2. install kubeadm  `sudo apt install kubeadm`

![kubernetesnew1 (copy)](https://user-images.githubusercontent.com/111863692/191665206-4c2bc0a6-3b1d-4f6c-a35d-ac40c300db44.png)

3. install kubectl `sudo apt install kubectl`
 `sudo apt-get install -y kubernetes-cni`

![kubernetesnew2](https://user-images.githubusercontent.com/111863692/191667604-b92bb372-22b9-4394-98c8-7d0ccd02d8dd.png)

# nonaktifkan swap memory
1. sudo swapoff -a

# set hostname
1. sudo hostnamectl set-hostname (namahost)

# membiarkan iptables melihat bridged traffic

1. `lsmod | grep br_netfilter`
`sudo modprobe br_netfilter`
`sudo sysctl net.bridge.bridge-nf-call-iptables=1`

![kubernetesnew3](https://user-images.githubusercontent.com/111863692/191669181-189cf454-e15f-45c5-8916-52f97887a36e.png)

# merubah docker cgroup driver

1. buat dir dulu `mkdir /etc/docker
  jalankan 

`` cat <<EOF | sudo tee /etc/docker/daemon.json
{ "exec-opts": ["native.cgroupdriver=systemd"],
"log-driver": "json-file",
"log-opts":
{ "max-size": "100m" },
"storage-driver": "overlay2"
}
EOF ``

![kubernetesnew3 (another copy)](https://user-images.githubusercontent.com/111863692/191669704-a45d239d-0b65-4974-8abb-a4d6142c269f.png)

2. restart dan enabled docker nya

`sudo systemctl enable docker`
`sudo systemctl daemon-reload`
`sudo systemctl restart docker`

# initial untuk node master
lakukan perintah ini hanya untuk master dan tidak untuk worker

1.`sudo kubeadm init --pod-network-cidr=10.244.0.0/16`

![kubernetesnew5](https://user-images.githubusercontent.com/111863692/191670668-4e583668-a071-4bbf-9141-1964340cd255.png)

![kubernetesnew6](https://user-images.githubusercontent.com/111863692/191670767-5599bb9a-3897-48ec-9e3f-46ef78a0ae40.png)
di output bisa terlihat ada kube adm join ip itu kalian lakukan untuk node worker agar bisa menjadi clusternya master


2. kita ikuti ketentuan yang di sarankan, kembali ke user biasa dulu lalu jalankan perintah:

`mkdir -p $HOME/ .kube`
`sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config`
`sudo chown $(id -u):$(id -g) $HOME/.kube/config`

# deploy pod network

agar cluster bisa saling terhubung dan berkerja satu sama lain

1. `kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml`
  `kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/k8s-manifests/kube-flannel-rbac`
  `kubectl get pods --all-namespaces`

![kubernetesnew7](https://user-images.githubusercontent.com/111863692/191671982-e2ef9ee8-835b-48cc-90c9-da5ac520b04a.png)

# node worker
buat server baru khusus worker
pastikan kalian sudah melakukan installasi kubernetes,config dan sebagainya seperti sebelumnya

1.jalankan sudo kubeadm join tadi yang ada di output master setelah melakukan intialisasi

![kubernetesworker1](https://user-images.githubusercontent.com/111863692/191672538-70a7e20b-9bc7-4d21-a2e1-1da94630384e.png)

# deploy nginx
kembali ke node master

1.kubectl create deployment nginx --image=nginx 
`kubectl describe deployment nginx` untuk melihat apakah deployment nginx sudah terinstall

![kubectl1](https://user-images.githubusercontent.com/111863692/191673103-43f4fa08-7bb3-4b28-9276-4eb37aa6bfbe.png)

2.`kubectl create service nodeport nginx --tcp=80:80` buat service nginx dengan port 80

![kubernetes3](https://user-images.githubusercontent.com/111863692/191673302-264dc02a-8d5f-400a-9aca-b177e67e87bc.png)

3. cek apakah nginx deployment berjalan

![nginx kubernetes succesful](https://user-images.githubusercontent.com/111863692/191673536-e7da4f54-b17d-4d59-948c-4b0c262d1671.png)

untuk menjalankan nginxnya gunakan port yang 3000++ bukan yang 80

gunakan curl untuk melihat apakah nginx berjalan `curl namaip:portnginx`

atau kalian bisa langsung ke browser dan masukkan ip dan port nginx berjalan

![kubernetesnginxsucces](https://user-images.githubusercontent.com/111863692/191673758-a14ec499-241d-4ecc-900c-844e5c322d2d.png)


note: jika kalian tidak bisa run nginxnya 

1. `lakukan `ps -ef | grep "kubectl proxy"`
2. `jika ada kill proxynya`
 `kill -9 <pid>`

maka kalian tiba tiba akan keluar dari server master, masuk kembali

lakukan perintah di atas sebelum install nginx

## deploy app
1. lakukan clone repository appnya `git clone https://github.com/toolkeet/dumbways-docker-microservices.git`
2. masuk ke folder appnya lalu masuk ke file docker-compose.yml lakukan konfigurasi seperti berikut untuk buat nama image sesuaikan dengan akun docker kalian

![kuberapp0](https://user-images.githubusercontent.com/111863692/191707335-b9658f26-2a20-48ae-aad9-9cfb28ed14b5.png)

3.jika sudah save dan exit, lalu masuk ke file kubernetes.yml,sesuaikan dengan nama imagennya

![kuberapp0 5](https://user-images.githubusercontent.com/111863692/191707290-053d9c85-20e7-4254-8d0b-a02f66468a80.png)

4.lakukan docker-compose build masih di direkotori app

![kubernetapp2 (copy)](https://user-images.githubusercontent.com/111863692/191708152-b5619daa-29f8-4725-821d-337018aa195c.png)

5.pastikan kalian sudah login ke akun docker kalian, lalu lakukan push `docker push namaimages/todo-user:latest`

![kuberapp4](https://user-images.githubusercontent.com/111863692/191709503-9f1aad93-db43-4533-bb97-9dd4a016059f.png)

6.jika sudah lakukan kubectl apply -f kubernetes.yml di folder appnya

![kuberdeployapp3](https://user-images.githubusercontent.com/111863692/191710187-2f4d806b-35c4-4909-84e1-c98eae96ed10.png)

7.deploy mongo `kubectl expose deploy mongo --port 27017 --type nodeport

![mongo](https://user-images.githubusercontent.com/111863692/191710488-1d125745-5894-4aa8-974f-06f5f48de629.png)

![mongo2](https://user-images.githubusercontent.com/111863692/191710767-d6c87435-d69b-4cbf-88a6-4e9c866ccb83.png)
