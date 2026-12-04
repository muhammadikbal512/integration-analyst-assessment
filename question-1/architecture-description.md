# Question 1 - System Architecture Description

## 1. Overview

Diagram di atas menampilkan struktur sistem yang digunakan untuk membantu pembuatan aplikasi fintech, terutama aplikasi pinjaman online.

Dari diagram tersebut, terdapat beberapa teknologi dan sistem yang digunakan, mulai dari Spring Boot yang digunakan untuk membangun bagian backend, SOA yang digunakan untuk menghubungkan berbagai layanan, Core Banking System yang digunakan untuk mengelola proses transaksi keuangan, serta beberapa alat seperti Kibana dan Jenkins yang digunakan untuk memantau dan mengirimkan aplikasi ke produksi.

Berikut penjelasan dari masing-masing komponen.

## 2. Architecture Components

### 2.1 Spring Boot

Spring Boot adalah sebuah framework yang menggunakan bahasa Java untuk membuat aplikasi bagian belakang sistem.

Dalam sistem ini, Spring Boot dapat digunakan untuk:
Membuat REST API yang akan digunakan oleh aplikasi mobile atau sistem lainnya.
- Mengelola proses bisnis atau business logic.
- Menerima dan memproses request dari aplikasi.
Menghubungkan aplikasi dengan layanan atau sistem lainnya.

Dengan menggunakan Spring Boot, pengembangan bagian backend bisa diatur dengan lebih rapi dan memudahkan penambahan fitur baru.

### 2.2 Service Worker

Service Worker berjalan di belakang layar untuk melaksanakan tugas / job tertentu, sehingga beberapa job tidak perlu dilakukan langsung oleh aplikasi utama.

Dalam aplikasi fintech, proses ini bisa digunakan untuk melakukan tugas secara asynchronous, seperti memproses data.

### 2.3 SOA (Service-Oriented Architecture)

SOA adalah konsep desain aplikasi yang membagi program menjadi beberapa layanan / service berdasarkan tugas atau fungsi masing-masing. Setiap service bisa berkomunikasi dengan service lainnya untuk melaksanakan suatu proses bisnis.

Misalnya di aplikasi pinjaman online, ada fitur yang mengurus data pengguna, pengajuan pinjaman, pembayaran, dan transaksi.

Dengan cara ini, perubahan pada salah satu layanan tidak selalu harus memengaruhi seluruh sistem. Selain itu, layanan yang sudah ada juga bisa dipakai kembali oleh aplikasi atau sistem lainnya.

### 2.4 Core Banking System

Core Banking System adalah sistem yang mengurus aktivitas utama dalam bidang perbankan, terutama yang berkaitan dengan rekening dan transaksi keuangan.

Dalam aplikasi pinjaman online, sistem ini bisa digunakan untuk membantu proses pengurusan pinjaman, pencairan uang, dan pembayaran cicilan.

Misalnya, setelah permohonan pinjaman disetujui, sistem bisa terintegrasi dengan Core Banking agar bisa mencairkan dana ke rekening pengguna.

### 2.5 OpenAPI 3.1

OpenAPI 3.1 digunakan untuk menyusun dokumentasi API sehingga setiap endpoint yang ada memiliki penjelasan yang jelas.

Biasa nya hal hal yang berada dalam dokumen API sebagai berikut:
- Endpoint dan metode HTTP seperti GET, POST, PUT, serta DELETE.
- Parameter yang dibutuhkan.
- Format request dan response.
- Authentication.
- HTTP status code.

Dokumentasi ini nantinya dapat menjadi acuan bagi developer ketika melakukan integrasi antar-sistem, sehingga format data dan cara komunikasi yang digunakan sudah jelas.

### 2.6 Kibana

Kibana digunakan untuk melihat dan menganalisis log dari aplikasi. Tools ini cukup membantu ketika melakukan monitoring maupun mencari penyebab suatu permasalahan.

Misalnya, ketika terjadi kegagalan request API atau error pada proses integrasi, pada Kibana dapat melakukan pengecekan log, untuk melihat informasi error dan menelusuri penyebabnya.

Dengan begitu, proses troubleshooting dapat dilakukan dengan lebih mudah.

### 2.7 Jenkins

Jenkins merupakan tools yang digunakan untuk mengotomatisasi proses CI/CD (Continuous Integration dan Continuous Deployment).

Jenkins dapat membantu beberapa proses, seperti:
- Build aplikasi secara otomatis.
- Menjalankan automated testing.
- Membantu proses deployment ke environment tertentu.

Dengan adanya Jenkins, proses update aplikasi tidak harus dilakukan sepenuhnya secara manual, sehingga proses deployment dapat berjalan lebih konsisten.

## 3. Overall Architecture Explanation

Jika dilihat secara keseluruhan, komponen-komponen pada diagram tersebut memiliki peran masing-masing dalam mendukung operasional aplikasi fintech.

Spring Boot digunakan untuk mengembangkan backend service, kemudian SOA membantu mengatur komunikasi antar-service agar setiap fungsi aplikasi dapat berjalan secara terpisah tetapi tetap saling terhubung.

Untuk kebutuhan transaksi keuangan, aplikasi dapat terintegrasi dengan Core Banking System. Sementara itu, OpenAPI 3.1 digunakan sebagai dokumentasi yang menjadi acuan dalam proses komunikasi antar-sistem.

Dari sisi operasional, Kibana membantu tim IT dalam melakukan monitoring dan pengecekan log apabila terjadi kendala. Jenkins juga mendukung proses build, testing, dan deployment aplikasi.

Dengan kombinasi komponen tersebut, proses pengembangan, integrasi, dan pemeliharaan aplikasi fintech dapat dilakukan dengan lebih terstruktur.

