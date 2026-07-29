Stock Counter — Aplikasi Stock Opname Multi-User (Gratis)
Aplikasi web mandiri (server sendiri) untuk perhitungan stok gudang (stock opname)
dengan alur: admin unggah data sekali → semua counter tinggal login dan menghitung
dari perangkat mereka masing-masing, datanya tersinkron otomatis lewat server.
Setup ini dirancang supaya bisa 100% gratis: Render Free untuk menjalankan
aplikasinya, dan Upstash Redis Free untuk menyimpan datanya (karena Render Free
tidak punya disk persisten — datanya disimpan di luar Render, jadi tidak masalah).
Fitur
Login terpisah untuk Admin dan User Counter, akun counter dibatasi per WH ID.
Perhitungan per SKU per lokasi (bukan per lokasi keseluruhan): SKU yang sudah
Match langsung terkunci, tidak perlu dihitung ulang. SKU yang selisih otomatis
dilempar ke putaran berikutnya (maks. 3x) dan wajib ditugaskan ke counter yang berbeda.
SKU temuan (tidak terdaftar di lokasi) otomatis terbawa ke putaran berikutnya,
dengan autocomplete dari master SKU seluruh data inventory.
Dashboard admin: ringkasan akurasi & progres per WH ID, penugasan langsung dari tabel,
filter WH ID / Location Type / Status / Counter / pencarian SKU-Lokasi.
Ekspor laporan XLSX: Detail Semua Perhitungan (per SKU, kolom terpisah untuk tiap
putaran hitung) dan Ringkasan per Lokasi.
Aman untuk banyak pengguna sekaligus (60+): setiap penugasan/submit hitung
divalidasi ulang di server sebelum disimpan — kalau dua orang mencoba menugaskan
lokasi yang sama di saat bersamaan, hanya satu yang berhasil dan yang lain dapat
pesan "sudah berubah, silakan cek ulang" (tidak ada data yang tertimpa diam-diam).
Ini sudah diuji langsung dengan simulasi dua permintaan bersamaan.
Struktur Proyek
```
server.js         -> Express app + semua route API
logic.js          -> Aturan bisnis (build lokasi dari CSV, logika match per SKU, dst)
db.js             -> Penyimpanan ke Upstash Redis + antrian tulis yang aman untuk akses bersamaan
public/index.html -> Frontend (satu file, vanilla JS, memanggil API di atas)
```
Langkah 1 — Buat Database Gratis di Upstash (5 menit)
Buka upstash.com → daftar gratis (bisa pakai akun Google/GitHub).
Klik Create Database → pilih tipe Redis → pilih region terdekat → paket Free.
Setelah database dibuat, buka tab REST API pada database tersebut.
Catat dua nilai ini (akan dipakai di Langkah 3):
`UPSTASH_REDIS_REST_URL`
`UPSTASH_REDIS_REST_TOKEN`
Langkah 2 — Unggah Kode ke GitHub
Render deploy dari repo Git, jadi kode ini perlu ada di GitHub dulu:
```bash
cd stockcounter-server
git init
git add .
git commit -m "Stock Counter app"
git branch -M main
git remote add origin https://github.com/USERNAME-ANDA/stock-counter.git
git push -u origin main
```
(Buat dulu repo kosong bernama `stock-counter` di github.com/new, lalu jalankan perintah
di atas dari dalam folder proyek hasil ekstrak zip ini.)
Langkah 3 — Deploy di Render (Free)
Repo ini sudah dilengkapi `render.yaml` supaya bisa deploy sebagai Blueprint:
Buka dashboard.render.com → New → Blueprint.
Hubungkan akun GitHub Anda, pilih repo `stock-counter` tadi.
Render membaca `render.yaml` dan menyiapkan Web Service plan Free secara otomatis.
Render akan minta Anda mengisi 2 environment variable yang tadi ditandai "sync: false"
(karena isinya rahasia, tidak ikut tersimpan di kode) — isi dengan nilai dari Langkah 1:
`UPSTASH_REDIS_REST_URL`
`UPSTASH_REDIS_REST_TOKEN`
Klik Apply / Deploy. Tunggu build selesai (~1-3 menit).
Selesai — Anda dapat URL publik seperti `https://stock-counter-xxxx.onrender.com`.
Inilah link yang dibagikan ke seluruh tim (admin & semua counter).
Kalau tidak pakai Blueprint (setup manual)
New → Web Service → connect repo → plan Free.
Build Command: `npm install`. Start Command: `npm start`.
Tab Environment → tambahkan `UPSTASH_REDIS_REST_URL` dan `UPSTASH_REDIS_REST_TOKEN`.
Deploy.
Catatan soal plan Free
Data aman walau plan Free — karena disimpan di Upstash (bukan di disk Render),
data tidak akan hilang meski service Render "tidur" atau di-redeploy ulang.
Satu-satunya konsekuensi plan Free: service akan "tidur" setelah ~15 menit tanpa
trafik, dan permintaan pertama setelah itu butuh sekitar 30-60 detik untuk
"membangunkan" servernya (permintaan berikutnya kembali cepat normal). Ini hanya
soal kecepatan, bukan kehilangan data — beri tahu tim untuk bersabar sebentar kalau
aplikasinya baru dibuka setelah lama tidak dipakai.
Upstash Redis Free punya batas jumlah perintah/hari yang cukup besar untuk pemakaian
normal alat ini (setiap login/assign/submit hanya makan 1-2 perintah) — cek limit
terkini di dashboard Upstash kalau tim Anda sangat besar/aktif.
Cara Pakai
Buka URL aplikasi. Karena belum ada data, akan muncul layar Setup — unggah CSV
data stok (format kolom mengikuti export WMS asli: Warehouse ID, Location Type,
Location ID, Product ID, Description, Stock Type, Base Qty, dst) dan CSV daftar akun
(`username,password,role,full_name,wh_id`).
Klik Simpan & Mulai — data tersimpan di Upstash.
Dari perangkat lain mana pun, buka URL yang sama → langsung muncul layar Login
(tidak perlu upload lagi) → admin/counter tinggal masuk dengan akun masing-masing.
Admin menugaskan lokasi ke counter dari tab Detail Lokasi. Counter login dan
langsung melihat tugasnya di dashboard mereka.
Menjalankan di Komputer Sendiri (uji coba lokal)
Butuh Node.js versi 18 ke atas dan kredensial Upstash dari Langkah 1.
```bash
npm install
UPSTASH_REDIS_REST_URL="isi-milik-anda" UPSTASH_REDIS_REST_TOKEN="isi-milik-anda" npm start
```
Lalu buka `http://localhost:3000` di browser.
Catatan Keamanan
Ini alat operasional internal, bukan sistem yang dirancang untuk data sangat sensitif:
password disimpan apa adanya (plain text) di database, dan sesi login sederhana (token
di memori server, hilang saat server restart/tidur — user tinggal login ulang). Untuk
pemakaian internal tim gudang ini biasanya cukup, tapi:
Render otomatis memberi HTTPS — pastikan selalu akses lewat `https://`, jangan `http://`.
Jangan gunakan password yang sama dengan akun penting lain.
Ekspor laporan XLSX secara rutin dari dashboard admin sebagai cadangan.
Reset Data
Tombol "Reset / Data Baru" di dashboard admin akan menghapus seluruh data (stok,
akun, tugas, hasil hitung) di Upstash untuk semua orang. Pastikan sudah ekspor laporan
sebelum menekan tombol ini.
