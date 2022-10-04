1.git config terlebih dahulu agar kamu terkonfigurasi dengan akun git kamu 
`git config --global user.name "uname"`
`git config --global user.email "uemail"`

2.masukkan ssh public key kamu ke github jika blom ada buat keynya `ssh-keygen`

![sshkey1](https://user-images.githubusercontent.com/111863692/192692042-40dabb61-2b33-4d89-aaa7-957186701ed8.png)

pergi ke setting dan add ssh and gpg key lalu add ssh key, untuk check apakah ssh kamu bekerja pada git gunakan `ssh -T git@github.com

3.clone app kamu lalu remove remote nya dulu `git remote remove origin` 

lalu tambahkan remote kamu `git remote add origin1 (link_repo)` jika blom ada buat dulu repo di github kamu

lalu buat branch development staging production `git branch (nama_branch)`

![git backend](https://user-images.githubusercontent.com/111863692/192693229-88cc6e67-ca4f-411d-9339-45d515dbba66.png)

4.jika sudah push repo mu ke github kamu `git push (nama_remote) (nama_branch)`

![git pushbe](https://user-images.githubusercontent.com/111863692/192693225-05f43509-e628-428d-b0d5-3c260b1a2872.png)

![gitrepobe](https://user-images.githubusercontent.com/111863692/192693439-4c385c95-c3a8-4b2a-ad4c-890ba8c0907f.png)

![gitfebranch](https://user-images.githubusercontent.com/111863692/192993150-b7c13e68-6840-4196-a1a1-28bb85dfdad3.png)

