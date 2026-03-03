# 🎨 Ruang Kreasi Anak (Kids Creativity App)

Aplikasi edukasi interaktif berbasi web ini dirancang khusus untuk memfasilitasi imajinasi dan kreativitas anak-anak. Ruang Kreasi Anak menggabungkan pengalaman menggambar bebas dan area mencatat ke dalam satu aplikasi ringan, aman, dan mudah digunakan (Kid-friendly).

## ✨ Fitur Utama (Key Features)

- **🎨 Full-Screen Canvas:** Area menggambar layar penuh dengan kontrol ketebalan dan pilihan jutaan warna dari sistem.
- **📖 Dual-Mode Notebook:** Beralih mulus dengan *dropdown* antara:
  - **Text Mode:** Area untuk mengetik cerita, ide, atau melakukan *copy-paste*.
  - **Handwriting Mode:** Kanvas tambahan untuk melatih motorik halus, menulis huruf, atau mencoret-coret santai.
- **↩️ Undo System:** Menggambar menjadi bebas dari rasa takut salah dengan fitur 'Batal' hingga 50 langkah terakhir.
- **📱 Touch & Mobile Friendly:** Mendukung *mouse* di PC serta *touchscreen/stylus* untuk pengalaman nyata di Tablet maupun Smartphone.
- **💾 Advanced Export System:** Tidak ada karya yang hilang!
  1.  **Export to PDF:** Merangkum karya gambar, hasil ketikan, dan catatan tangan dalam satu dokumen multi-halaman berstandar profesional.
  2.  **Export to PNG:** Mengunduh karya dalam bentuk file gambar beresolusi tinggi.
  3.  **Export to TXT:** Ekstrak langsung teks ketikan ke dalam format murni (*Notepad*).
- **⚡ 100% Client-Side:** Aplikasi super cepat tanpa server. Semua data tetap berada di perangkat pengguna, menjamin privasi anak sepenuhnya.

## 🛠️ Teknologi yang Digunakan

- **HTML5 & CSS3:** Variabel CSS modern dan desain responsif (Flexbox).
- **JavaScript Murni (Vanilla JS):** Pengelolaan logika aplikasi dan interaksi antarmuka tanpa *framework*.
- **HTML5 `<canvas>` API:** Mesin utama untuk fitur menggambar tingkat lanjut.
- **[jsPDF](https://github.com/parallax/jsPDF):** Library eksternal untuk melakukan konversi gambar dan teks ke format PDF langsung dari *browser*.

---

## 🚀 Cara Menjalankan Secara Lokal (Local Development)

Karena aplikasi ini berjalan 100% di sisi klien (Client-Side), Anda tidak perlu menginstal server, *Node.js*, atau paket NPM apa pun.

1. **Unduh Kode:** Kloning (clone) repositori ini atau unduh folder ZIP.
2. **Buka File:** Temukan file bernama `index.html`.
3. **Jalankan:** Cukup klik dua kali file `index.html` tersebut untuk membukanya secara otomatis di *browser* default Anda (Chrome, Safari, Firefox, Edge, dll).

---

## 🌍 Cara *Deploy* (Hosting) ke Vercel

Ingin aplikasi ini bisa diakses dari mana saja secara gratis melalui URL publik? Berikut cara mengunggahnya ke Vercel dalam hitungan detik:

### Metode Tercepat (Drag & Drop)
Ini adalah metode paling mudah tanpa memerlukan Git.

1.  Buat sebuah folder baru di komputer Anda (misal: `Kids-Creativity-App`).
2.  Masukkan file `index.html` (dan README.md ini) ke dalam folder tersebut.
3.  Buka browser dan masuk ke akun **[Vercel](https://vercel.com/)** Anda.
4.  Klik tombol **"Add New..."** lalu pilih **"Project"**.
5.  Abaikan bagian Import dari Git. Cari area yang bertuliskan **"Drag and drop your project folder here"**.
6.  Tarik folder `Kids-Creativity-App` milik Anda dan lepaskan di area Vercel tersebut.
7.  Vercel akan otomatis melakukan proses *deployment*. Setelah selesai (sekitar 10 detik), klik tombol **"Visit"**.
8.  Selesai! Anda akan mendapatkan link URL aktif (seperti `https://nama-aplikasi.vercel.app`) yang siap dibagikan.

### Metode GitHub (Untuk Developer)
Jika Anda menggunakan Git untuk manajemen versi:
1.  Buat repositori baru di GitHub Anda dan *push* proyek ini.
2.  Login ke [Vercel](https://vercel.com/), buat *Project* baru.
3.  Pilih "Import Git Repository" dan pilih repositori GitHub Anda.
4.  Pilih *Framework Preset:* **Other** (karena ini adalah HTML/JS biasa).
5.  Klik **Deploy** dan Vercel akan menangani sisanya. Setiap ada pembaruan kode (*push*) ke GitHub, Vercel akan otomatis meng-*update* situs Anda.

---
*Dibuat untuk membantu anak-anak terus berkreasi dan belajar. Selamat bersenang-senang!* 🌟
