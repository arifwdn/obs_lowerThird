OBS Lower Third & Running Text Pack (100% JS + localStorage)
=============================================================

Isi paket:
1. overlay.html     -> Halaman overlay transparan 1920x1080 (horizontal) untuk Browser Source OBS.
2. controller.html  -> Halaman controller 1080x1920 (vertical) untuk Custom Browser Dock OBS.
3. server.js        -> Server lokal ringan berbasis Node.js (opsional, tanpa Python & tanpa npm install).

Semua data Speakers, Running Text, dan Settings disimpan otomatis di database browser (localStorage).
Sinkronisasi real-time antara Controller dan Overlay menggunakan:
  - BroadcastChannel
  - localStorage 'storage' event
  - Polling ringan tiap 400ms (agar tetap sinkron di semua versi OBS Studio)

Cara 1 — Tanpa Server (Langsung file lokal di OBS)
--------------------------------------------------
1. Di OBS Studio, tambahkan Browser Source:
   - Centang "Local file", pilih overlay.html
   - Width: 1920, Height: 1080
2. Di OBS Studio, buka Docks -> Custom Browser Docks...
   - Dock Name: Lower Third Controller
   - URL: file:///PATH_KE_FOLDER/controller.html
   - Klik Apply.

Cara 2 — Pakai Server JS (Rekomendasi jika browser/OBS membatasi file://)
------------------------------------------------------------------------
Pastikan Node.js terpasang, lalu jalankan di folder hasil ekstrak:

  node server.js

Lalu di OBS Studio:
1. Browser Source:
   - URL: http://localhost:8080/overlay.html
   - Width: 1920, Height: 1080
2. Custom Browser Dock:
   - Dock Name: Lower Third Controller
   - URL: http://localhost:8080/controller.html

Catatan:
- Tidak perlu Python, PHP, atau database eksternal.
- Data tidak hilang saat OBS ditutup karena tersimpan di localStorage.
- Time show = 0 berarti tampil terus sampai tombol Hide ditekan.
- Interval (second) > 0 akan mengulang tampil otomatis setelah jeda tersebut.
