# Dasar-Dasar Ubuntu & Git

## Perintah-perintah Dasar Ubuntu
Berikut adalah beberapa *basic commands* yang sering digunakan dalam sistem operasi Linux (Ubuntu) untuk *navigation*, *file manipulation*, dan *system management*.

---

### **Perintah Navigasi File dan Direktori**

| Command | Usage |
| -------- | ---------------------------------------- |
| `cd` | Pindah ke direktori yang dituju (*change directory*) |
| `ls` | Menampilkan daftar isi dari direktori (*list directory contents*) |
| `ll` | Menampilkan daftar isi direktori dengan detail (termasuk *permissions*, *size*, dan *last modified date*) |
| `pwd` | Menampilkan direktori aktif saat ini (*print working directory*) |
| `find <nama file>` | Mencari file berdasarkan nama di sistem (*find file by name*) |
| `locate` | Mencari file menggunakan *pre-indexed database* |

---

### **Perintah Manipulasi File dan Direktori**

| Command | Usage |
| --------------------- | ---------------------------------------- |
| `cp <asal> <tujuan>` | Menyalin file atau direktori (*copy file/folder*) |
| `mv <asal> <tujuan>` | Memindahkan atau mengganti nama file/direktori (*move or rename*) |
| `rm <file>` | Menghapus file (*remove file*) |
| `rmdir <nama folder>` | Menghapus folder kosong (*remove empty directory*) |
| `touch <file>` | Membuat file baru (*create empty file*) |
| `mkdir <nama folder>` | Membuat folder baru (*make directory*) |
| `cat <file>` | Menampilkan isi file (*concatenate and display file content*) |
| `echo` | Menampilkan teks ke *terminal* |
| `nano <nama file>` | Membuka dan mengedit file menggunakan *Nano editor* |

---

### **Perintah Pengelolaan User dan Permissions**

| Command | Usage |
| ----------------- | ---------------------------------------- |
| `sudo <perintah>` | Menjalankan perintah dengan hak akses *superuser* (*run as administrator*) |
| `su` | Mengganti pengguna aktif saat ini (*switch user*) |
| `passwd` | Mengubah *password* pengguna |
| `who` | Menampilkan informasi tentang user yang sedang *logged in* |
| `chmod` | Mengubah hak akses file atau direktori (*change mode/permissions*) |
| `chown` | Mengubah pemilik file atau direktori (*change ownership*) |

---

### **Perintah Lainnya**

| Command | Usage |
| --------------------------- | ----------------------------------------- |
| `history` | Menampilkan *command history* |
| `grep` | Mencari pola atau kata dalam file (*search text pattern*) |
| `sort` | Mengurutkan isi file atau *command output* |
| `ps` | Menampilkan proses yang sedang berjalan (*process status*) |
| `kill` | Menghentikan proses tertentu (*terminate process*) |
| `tar` | Mengompresi beberapa file menjadi satu file *archive* |
| `zip` | Mengompresi file atau direktori menjadi file *.zip* |
| `unzip` | Mengekstrak file *.zip* |
| `ssh` | Mengakses sistem secara *remote* melalui protokol *SSH* |
| `ifconfig` | Menampilkan konfigurasi *network* dan alamat IP |
| `date` | Menampilkan tanggal dan waktu saat ini |
| `clear` | Membersihkan layar *terminal* |

--- 

### **Catatan**
Untuk mendapatkan informasi lebih lanjut tentang setiap perintah, kita dapat menambahkan `--help` di belakang perintah, misalnya: `<command> --help`.

---


---

## Git

Git (*Global Information Tracker*) adalah *version control system* yang banyak digunakan untuk pengelolaan *source code*, terutama dalam proyek pengembangan perangkat lunak (*software development projects*).

---

### **Mendapatkan dan Membuat Proyek**

| Command | Usage |
| ----------------- | ------------------------------------------ |
| `git init` | Menginisialisasi repositori Git lokal baru (*initialize new local repository*) |
| `git clone <url>` | Membuat salinan lokal dari repositori Git yang ada di *remote* |

---

### **Staging dan Commit**

| Command | Usage |
| ----------------------------------- | --------------------------------------------- |
| `git status` | Memeriksa status perubahan dalam repositori (*check repository status*) |
| `git add <filename>` | Menambahkan file tertentu ke *staging area* |
| `git add .` | Menambahkan semua file yang telah dimodifikasi ke *staging area* |
| `git commit` | Membuat *commit* dari file yang ada di *staging area* |
| `git commit -m "<pesan commit>"` | Membuat *commit* dengan pesan deskriptif (*commit message*) |

---

### **Branching**

| Command | Usage |
| ------------------------------------------------- | ---------------------------------------------------------------- |
| `git branch` | Menampilkan daftar semua *branches* lokal, dengan *active branch* ditandai tanda bintang (*) |
| `git branch -a` | Menampilkan semua *branches* (lokal dan *remote*) |
| `git branch <nama branch>` | Membuat *new branch* dengan nama tertentu |
| `git checkout -b <nama branch>` | Membuat dan langsung beralih ke *new branch* |
| `git checkout -b <nama branch> origin/<nama branch>` | Membuat salinan *remote branch* dan langsung beralih ke sana |
| `git branch -m <lama> <baru>` | Mengganti nama *local branch* |
| `git checkout <nama branch>` | Beralih ke *branch* yang ditentukan |

---

### **Menggabungkan dan Menyimpan Perubahan Sementara**

| Command | Usage |
| ------------------------------------------------ | --------------------------------------------------------------- |
| `git merge <nama branch>` | Menggabungkan *branch* yang ditentukan ke *current branch* |
| `git merge <source branch> <target branch>` | Menggabungkan *source branch* ke dalam *target branch* |
| `git stash` | Menyimpan sementara perubahan yang belum di-*commit* (*temporary save changes*) |

---

### **Operasi Remote**

| Command | Usage |
| ------------------------------------------------- | --------------------------------------------------------------- |
| `git push origin <nama branch>` | Mengirimkan perubahan dari *local branch* ke *remote repository* |
| `git push` | Mengirimkan *latest commits* ke *remote repository* |
| `git pull` | Mengambil dan menggabungkan perubahan terbaru dari *remote branch* ke *local branch* |
| `git diff <source> <target>` | Menampilkan perbedaan antara dua *branches* sebelum *merge* |

---

### **Panduan Penulisan Pesan Commit**

Untuk panduan lebih lanjut tentang cara menulis pesan *commit* yang efektif dan konsisten, kita dapat merujuk pada  
[*Commit Message Guidelines*](https://gist.github.com/nyancodeid/63f19941c81252bb0cca9c14497cf9f7#file-commit-message-md).
