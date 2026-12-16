# Test-halaman

Halaman login Google dengan Firebase Authentication. Setelah autentikasi berhasil, halaman menampilkan status **Berhasil Login!**, nama, email, dan foto profil pengguna. Tombol Keluar mengakhiri sesi.

## 1. Siapkan Firebase Web App

1. Buka [Firebase Console](https://console.firebase.google.com/) dan pilih project yang akan digunakan.
2. Tambahkan aplikasi **Web** (ikon </>) lalu salin konfigurasi Firebase Web SDK.
3. Di menu **Authentication → Sign-in method**, aktifkan provider **Google**.
4. Di **Authentication → Settings → Authorized domains**, tambahkan domain tempat halaman dijalankan (misalnya domain GitHub Pages Anda).

## 2. Masukkan konfigurasi

Buka file index.html, cari objek firebaseConfig, lalu ganti nilai berikut dengan konfigurasi aplikasi Web Firebase Anda:

- GANTI_API_KEY
- GANTI_PROJECT_ID pada authDomain dan projectId
- GANTI_APP_ID

Gunakan konfigurasi aplikasi **Web**, bukan file google-services.json Android. Jangan memasukkan private key atau service-account key ke halaman web.

## 3. Jalankan

Untuk pengujian lokal, jalankan melalui server lokal (bukan membuka file langsung), misalnya ekstensi Live Server di VS Code.

Untuk GitHub Pages:
1. Buka **Settings → Pages** pada repository.
2. Pilih branch **main** dan folder **/ (root)**, lalu Save.
3. Tunggu deployment selesai dan buka URL Pages yang diberikan GitHub.
4. Pastikan domain Pages tersebut sudah masuk ke **Authorized domains** Firebase.

Catatan: GitHub Pages hanya meng-host halaman. Proses login dilakukan oleh Firebase Authentication. Login belum dapat digunakan sebelum konfigurasi Firebase Web dan domain resmi diisi.
