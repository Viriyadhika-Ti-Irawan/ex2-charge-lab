# EX2 Charge Lab — PWA package

Paket ini mengubah kalkulator EX2 Charge Lab menjadi **Progressive Web App (PWA)**:
- Bisa dipasang ke homescreen Android seperti aplikasi.
- Dibuka dalam mode standalone (tanpa address bar browser).
- App shell dan kalkulator bisa dibuka offline setelah pertama kali berhasil dimuat.
- Tidak membutuhkan APK atau Play Store.

## Cara paling mudah: deploy gratis lewat GitHub Pages

### A. Buat repository
1. Login atau daftar di https://github.com
2. Buat repository baru, misalnya `ex2-charge-lab`.
3. Pilih **Public** agar GitHub Pages gratis bisa dipakai.
4. Jangan buat README tambahan jika ingin mengunggah isi folder ini apa adanya.

### B. Upload file paket
Upload semua isi folder `EX2_Charge_Lab_PWA` ke root repository. Pastikan struktur akhirnya seperti ini:

```
index.html
manifest.webmanifest
sw.js
icons/
  icon-192.png
  icon-512.png
  icon-maskable-512.png
  apple-touch-icon.png
```

Penting: `index.html`, `manifest.webmanifest`, dan `sw.js` harus berada sejajar di root, bukan di dalam folder tambahan.

### C. Aktifkan GitHub Pages
1. Buka repository → **Settings**.
2. Pilih **Pages**.
3. Pada **Build and deployment**, pilih **Deploy from a branch**.
4. Branch: `main`; folder: `/ (root)`.
5. Tekan **Save**.
6. Tunggu proses deploy selesai. URL akan muncul di bagian Pages, biasanya:
   `https://USERNAME.github.io/ex2-charge-lab/`

### D. Install di Android
1. Buka URL GitHub Pages tadi di **Google Chrome Android**.
2. Tunggu halaman selesai dimuat dan service worker terdaftar (sekitar beberapa detik).
3. Tekan menu Chrome `⋮`.
4. Pilih **Install app** atau **Add to Home screen**.
5. Konfirmasi **Install**.
6. Ikon **EX2 Charge** akan muncul di homescreen/app drawer. Buka seperti aplikasi biasa.

Jika tombol `＋ INSTALL APP` muncul di header, tombol itu juga bisa dipakai untuk memunculkan dialog instalasi Chrome.

## Offline
Buka aplikasi sekali dengan koneksi internet sampai halaman termuat sempurna. Setelah itu, app shell tersimpan di cache dan halaman kalkulator dapat dibuka tanpa koneksi. Google Fonts membutuhkan internet; jika offline, font fallback sistem digunakan.

## Update kalkulator
Jika ada versi baru:
1. Ganti `index.html` di repository dengan file terbaru.
2. Naikkan versi cache pada baris pertama `sw.js`, misalnya `ex2-charge-lab-v2`.
3. Commit perubahan.
4. Buka ulang aplikasi dengan internet. Service worker akan mengambil versi baru.

## Catatan
- PWA harus diakses melalui HTTPS (GitHub Pages sudah menyediakan HTTPS). Membuka `index.html` langsung dari penyimpanan HP tidak mengaktifkan instalasi PWA/offline service worker.
- Ini aplikasi web lokal di perangkat, bukan aplikasi Play Store.
- Perhitungan waktu charging tetap estimasi berdasarkan asumsi model kalkulator, bukan telemetri langsung dari mobil.
