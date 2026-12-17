AGENDAKU - PWA AGENDA SEKRETARIS
================================

Isi paket
- index.html              aplikasi (satu file)
- manifest.webmanifest    data instalasi (nama, ikon, warna)
- sw.js                   service worker (mode offline)
- icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png

Cara memasang
1. Unggah SEMUA file di folder ini ke hosting HTTPS. Pilihan gratis:
   - Netlify Drop (app.netlify.com/drop): seret folder hasil ekstrak zip.
   - GitHub Pages, Cloudflare Pages, atau Vercel.
   PWA wajib diakses lewat HTTPS (atau http://localhost). Membuka index.html
   langsung dari penyimpanan ponsel tidak bisa dipasang.
2. Buka alamat situs di Chrome/Edge (Android, Windows) lalu tekan tombol
   "Pasang aplikasi" di pojok atas, atau menu titik tiga > Instal aplikasi.
3. iPhone/iPad: buka di Safari > tombol Bagikan > Tambah ke Layar Utama.

Uji di komputer
   python3 -m http.server 8080   (di dalam folder ini)
   lalu buka http://localhost:8080

Catatan
- Data tersimpan di browser perangkat (localStorage), tidak dikirim ke server.
  Gunakan menu Cadangan (ikon unduh di sidebar) untuk menyalin cadangan.
- Setelah dibuka sekali secara online, aplikasi bisa dipakai offline.
  Font Plus Jakarta Sans disimpan setelah pemuatan pertama; tanpa itu
  tampilan memakai font bawaan sistem.
- Jika Anda mengubah index.html, naikkan nomor versi pada sw.js
  (const V='agendaku-v2') agar pembaruan sampai ke perangkat pengguna.
