LANDING PAGE CUAN MOTION - SIAP DEPLOY
=======================================
Isi folder:
  index.html           halaman utama (semua CSS & JS sudah di dalam)
  favicon.svg, favicon-32.png, apple-touch-icon.png   ikon tab browser
  og-image.png         gambar pratinjau saat link dibagikan
  vercel.json, _headers   pengaturan opsional (aman dihapus)

CARA DEPLOY
-----------
NETLIFY (paling mudah, tanpa akun Git)
  1. Buka app.netlify.com/drop
  2. Seret FOLDER ini (atau file ZIP-nya) ke halaman itu
  3. Selesai. Ubah nama situs di Site settings > Change site name

VERCEL
  Vercel tidak punya "seret dan lepas" di web. Pilih salah satu:
  a) CLI: install Node.js, lalu di dalam folder ini jalankan:  npx vercel --prod
  b) GitHub: unggah isi folder ke repositori, lalu Import Project di vercel.com
     (Framework Preset: Other, tanpa build command)

SETELAH ONLINE
--------------
1. Buka index.html dengan editor teks, cari bagian paling bawah (cari: PENGATURAN).
   Di sana ada:
     CHECKOUT_URL        link checkout Lynk
     VOUCHER_END         batas waktu promo (samakan dengan voucher di Lynk)
     VOUCHER_KUOTA_TEKS  teks kuota (samakan dengan batas pemakaian voucher)
2. Ganti alamat gambar pratinjau jadi alamat lengkap (agar muncul saat dibagikan):
   cari  content="/og-image.png"  lalu ubah menjadi
   content="https://NAMA-DOMAINMU/og-image.png"
3. Video dan gambar contoh masih diambil dari server pihak lain
   (cdn.scalev.com dan media.sulapmotion.com). Untuk jangka panjang, unduh
   dan simpan di hosting sendiri supaya halaman tidak rusak kalau file mereka dipindah.
