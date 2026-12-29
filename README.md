# ⚡ Kartu Kilat

Game kartu warna ala UNO + papan **Juragan Kota**, bisa dimainkan 2–5 orang di HP masing-masing.

**Main sekarang:** https://senkirss.github.io/kartu-kilat/

## Fitur

- **Kartu Kilat** — buang semua kartu duluan; kartu angka, Skip, Reverse, +2, Wild, +4, dan seruan "Kilat!" saat sisa 1 kartu.
- **Juragan Kota** — papan keliling 20 petak, beli properti, bayar sewa, pajak, kartu kesempatan, bangkrut, pemenang ditentukan dari kekayaan.
- **Multiplayer online** — buat ruang, bagikan kode 4 huruf, pemain lain gabung dari perangkat mana pun.
- **Bot** — isi kursi kosong dengan bot kalau pemain kurang.
- **Mode lokal** — kalau tidak ada koneksi ke server real-time, game otomatis sinkron antar tab di browser yang sama.

## Cara main bareng teman

1. Semua pemain buka https://senkirss.github.io/kartu-kilat/
2. Pastikan di bawah tombol **Gabung** tertulis **"Mode online: pemain di perangkat lain bisa gabung dengan kode ruang."**
3. Pemain 1: isi nama → **Buat ruang Kartu Kilat** atau **Buat ruang Juragan Kota** → bagikan kode 4 huruf.
4. Pemain lain: isi nama + kode ruang → **Gabung**.
5. Pembuat ruang klik **Mulai** (atau tambah bot).

Tidak perlu akun atau instalasi. Koneksi awal ke broker publik biasanya 1–4 detik.

## Cara kerja singkat

- Seluruh game ada di satu file `index.html` (tanpa build step, tanpa dependensi).
- Sinkronisasi online memakai broker MQTT publik lewat WebSocket aman (`wss://`), dengan pesan *retained* sebagai penyimpan state ruang. Beberapa broker dicoba bersamaan, termasuk yang berada di port 443 (ramah jaringan kantor/kampus):
  - `wss://demo.tbmq.io:443/mqtt` (port 443)
  - `wss://public.cloud.shiftr.io:443/mqtt` (port 443)
  - `wss://broker.connectmq.com:8084/mqtt`
  - `wss://test.mosquitto.org:8081`
  - `wss://broker.hivemq.com:8884/mqtt`
- Semua broker yang bisa dijangkau dipakai bersamaan (subscribe + publish ke semuanya), jadi pemain tetap sinkron walau sebagian broker sedang tidak bisa diakses.
- Kalau semua broker gagal (mis. jaringan memblokir semuanya), game masuk mode lokal dan menampilkan tombol **🔄 Coba sambung online lagi**.
- Kalau lingkungan menyediakan `window.claude.use('db')`, database itu yang dipakai lebih dulu.
- Kalau internet/broker tidak tersedia, otomatis jatuh ke mode lokal (`localStorage` + `BroadcastChannel`).
- Kode ruang hanya 4 karakter dan data tersimpan di broker publik — cocok untuk main santai, bukan untuk data sensitif.

## Hosting sendiri

File `index.html` bersifat statis, jadi bisa di-host di mana saja:

- **GitHub Pages** — repo ini sudah aktif di `main` / root.
- **Netlify Drop / Vercel / Cloudflare Pages** — upload `index.html`.
- Atau buka langsung file `index.html` di browser (tetap bisa online selama ada internet).
