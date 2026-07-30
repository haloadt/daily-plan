DAILY PLAN (PWA) — CARA PAKAI
==================================

Isi folder ini:
- index.html        (aplikasi utama)
- manifest.json      (info app untuk install ke Home Screen)
- service-worker.js  (bikin app bisa jalan offline)
- icon-192.png, icon-512.png (ikon app)

PENTING: Semua file harus tetap dalam satu folder yang sama.


CARA HOSTING (supaya bisa di-install ke HP) — PILIH SALAH SATU:

1) Netlify Drop (paling cepat, gratis, tanpa akun)
   - Buka https://app.netlify.com/drop
   - Drag & drop folder ini ke halaman tsb
   - Link langsung jadi, buka dari HP

2) GitHub Pages (gratis)
   - Buat repo baru di github.com
   - Upload semua file ini ke repo tsb
   - Masuk ke Settings > Pages > pilih branch "main" > Save
   - Tunggu 1-2 menit, buka link yang muncul dari HP


CARA INSTALL DI HP:

Android (Chrome):
   - Buka link hosting-nya
   - Ketuk menu titik tiga > "Add to Home screen" / "Install app"

iPhone (Safari):
   - Buka link hosting-nya
   - Ketuk ikon Share (kotak dengan panah ke atas)
   - Pilih "Add to Home Screen"

Setelah di-install, buka dari icon di Home Screen — aplikasi akan
tetap bisa dipakai walau HP dalam mode pesawat / tanpa internet.
Semua data (fokus harian, checklist, jadwal, mood, dll) tersimpan
langsung di HP kamu, tidak butuh koneksi internet dan tidak
tergantung layanan cloud apapun.


CATATAN:
- Data tersimpan per perangkat/browser. Kalau ganti HP atau hapus
  data browser, isian akan reset ke tampilan kosong.
- Setiap tanggal punya isian sendiri (bisa maju/mundur pakai kalender di atas).
