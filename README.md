# Dasar-Dasar Ubuntu & Git

## Perintah-perintah Dasar Ubuntu

Berikut adalah beberapa perintah dasar yang sering kita gunakan dalam sistem operasi Linux (Ubuntu) untuk navigasi, manipulasi file, dan pengelolaan sistem:

### **Perintah Navigasi File dan Direktori**
| Command            | Usage                                    |
| ------------------ | ---------------------------------------- |
| `cd`               | Pindah ke direktori yang dituju          |
| `ls`               | Menampilkan daftar isi dari direktori    |
| `ll`               | Menampilkan daftar isi direktori dengan detail (termasuk izin akses, ukuran, dan tanggal terakhir diubah) |
| `pwd`              | Menampilkan direktori aktif saat ini     |
| `find <nama file>` | Mencari file berdasarkan nama di sistem  |
| `locate`           | Mencari file menggunakan database file yang telah diindeks |

### **Perintah Manipulasi File dan Direktori**
| Command               | Usage                                    |
| --------------------- | ---------------------------------------- |
| `cp <asal> <tujuan>`   | Menyalin file atau direktori             |
| `mv <asal> <tujuan>`   | Memindahkan atau merename file/direktori |
| `rm <file>`            | Menghapus file                          |
| `rmdir <nama folder>`  | Menghapus folder kosong                 |
| `touch <file>`         | Membuat file baru                       |
| `mkdir <nama folder>`  | Membuat folder baru                     |
| `cat <file>`           | Menampilkan isi file                    |
| `echo`                 | Menampilkan teks ke terminal            |
| `nano <nama file>`     | Membuka dan mengedit file menggunakan editor Nano |

### **Perintah Pengelolaan User dan Permissions**
| Command           | Usage                                    |
| ----------------- | ---------------------------------------- |
| `sudo <perintah>` | Menjalankan perintah dengan hak akses superuser (administrator) |
| `su`              | Mengganti pengguna aktif saat ini        |
| `passwd`          | Mengubah password pengguna               |
| `who`             | Menampilkan informasi tentang user yang sedang login |
| `chmod`           | Mengubah hak akses file atau direktori   |
| `chown`           | Mengubah pemilik file atau direktori     |

### **Perintah Lainnya**
| Command                     | Usage                                     |
| --------------------------- | ----------------------------------------- |
| `history`                   | Menampilkan riwayat perintah yang telah dijalankan |
| `grep`                      | Mencari pola atau kata dalam file        |
| `sort`                      | Mengurutkan isi file atau output perintah |
| `ps`                        | Menampilkan proses yang sedang berjalan  |
| `kill`                      | Menghentikan atau membunuh proses         |
| `tar`                       | Mengompresi beberapa file menjadi satu file arsip |
| `zip`                       | Mengompresi file atau direktori menjadi file zip |
| `unzip`                     | Mengekstrak file zip                     |
| `ssh`                       | Mengakses sistem secara remote melalui protokol SSH |
| `ifconfig`                  | Menampilkan konfigurasi jaringan dan IP   |
| `date`                      | Menampilkan tanggal dan waktu saat ini   |
| `clear`                     | Membersihkan layar terminal              |

### **Catatan**
Untuk mendapatkan informasi lebih lanjut tentang setiap perintah, kita dapat menambahkan `--help` di belakang perintah, misalnya: `<command> --help`.

---

## Git

Git adalah sistem kontrol versi yang banyak digunakan untuk pengelolaan kode sumber, terutama dalam proyek-proyek pengembangan perangkat lunak. Berikut adalah beberapa perintah dasar Git yang sering kita gunakan.

### **Mendapatkan dan Membuat Proyek**
| Command           | Usage                                      |
| ----------------- | ------------------------------------------ |
| `git init`        | Menginisialisasi repositori Git lokal baru |
| `git clone <url>` | Membuat salinan lokal dari repositori Git yang ada di remote |

### **Staging dan Commit**
| Command                            | Usage                                         |
| ----------------------------------- | --------------------------------------------- |
| `git status`                        | Memeriksa status perubahan dalam repositori   |
| `git add <filename>`                | Menambahkan file tertentu ke staging area     |
| `git add .`                         | Menambahkan semua file yang telah dimodifikasi ke staging area |
| `git commit`                        | Membuat commit dari file yang ada di staging area |
| `git commit -m "<pesan commit>"`    | Membuat commit dengan pesan deskriptif         |

### **Branching**
| Command                                           | Usage                                                            |
| ------------------------------------------------- | ---------------------------------------------------------------- |
| `git branch`                                      | Menampilkan daftar semua branch lokal, dengan branch aktif ditandai dengan tanda bintang (*) |
| `git branch -a`                                   | Menampilkan daftar semua branch (lokal dan remote)               |
| `git branch <nama branch>`                        | Membuat branch baru dengan nama yang ditentukan                  |
| `git checkout -b <nama branch>`                   | Membuat dan langsung beralih ke branch baru                      |
| `git checkout -b <nama branch> origin/<nama branch>` | Membuat salinan branch remote dan langsung beralih ke branch tersebut |
| `git branch -m <nama branch lama> <nama branch baru>` | Mengganti nama branch lokal                                      |
| `git checkout <nama branch>`                      | Beralih ke branch yang ditentukan                               |

### **Menggabungkan dan Menyimpan Perubahan Sementara**
| Command                                          | Usage                                                           |
| ------------------------------------------------ | --------------------------------------------------------------- |
| `git merge <nama branch>`                        | Menggabungkan branch yang ditentukan ke branch saat ini          |
| `git merge <source branch> <target branch>`      | Menggabungkan branch sumber ke dalam branch target               |
| `git stash`                                      | Menyimpan sementara perubahan yang belum di-commit ke dalam storage yang aman |

### **Operasi Remote**
| Command                                           | Usage                                                           |
| ------------------------------------------------- | --------------------------------------------------------------- |
| `git push origin <nama branch>`                   | Mengirimkan perubahan pada branch lokal ke repositori remote     |
| `git push`                                        | Mengirimkan commit terbaru ke repositori remote (ke branch aktif)|
| `git pull`                                        | Mengambil dan menggabungkan perubahan terbaru dari branch remote ke branch lokal |
| `git diff <branch sumber> <branch target>`        | Menampilkan perbedaan antara dua branch sebelum melakukan merge |

---

### **Panduan Penulisan Pesan Commit**
Untuk panduan lebih lanjut tentang cara menulis pesan commit yang efektif dan konsisten, kita dapat merujuk pada [Commit Message Guidelines](https://gist.github.com/nyancodeid/63f19941c81252bb0cca9c14497cf9f7#file-commit-message-md).
