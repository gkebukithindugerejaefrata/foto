# 📸 Fotobooth — Foto + Voice Note + Galeri

Aplikasi fotobooth berbasis web, **satu file HTML saja**, tanpa server sendiri.
Foto dan voice note disimpan ke **Google Drive** lewat **Google Apps Script**.

Cocok untuk acara, perayaan, pameran, pernikahan, ibadah, dan kumpul keluarga:
tamu foto sendiri, tinggalkan pesan suara, tulis caption, lalu hasilnya tampil di galeri bersama.

> Live demo / kiosk: buka `fotobooth.html` di browser (HTTPS) atau hosting statis seperti GitHub Pages.

---

## ✨ Fitur Utama

### 📷 Ambil Foto
- Kamera depan / belakang, cermin (mirror) untuk kamera depan
- Hitung mundur 0 / 3 / 5 detik
- Bisa juga ambil dari galeri perangkat
- Preview kartu langsung sebelum lanjut

### 🃏 Kartu Foto Otomatis
- Layout: Polaroid, Judul di atas, dan Foto penuh
- Frame kustom sebagai **background card** (tidak menutupi foto)
- Latar belakang tulisan dengan warna + opasitas yang bisa diatur
- Ukuran nama dan ukuran caption bisa diatur dari admin
- Nama, tanggal, dan teks bawah (footer) otomatis
- **Caption wrap + auto text size:** caption panjang otomatis dibungkus ke maksimal 3 baris dan hurufnya mengecil supaya tidak pernah melewati card

### 🎙️ Voice Note
- Rekam pesan suara, maksimal bisa diatur (default 30 detik)
- Bisa dilewati, direkam ulang, dan didengarkan dulu
- Di galeri, voice note tampil sebagai **ikon play saja**, tanpa teks, di sebelah tombol love

### ✍️ Caption Manual
- Diisi setelah voice note, maksimal 120 karakter, boleh dikosongkan
- Caption tampil di dalam foto dan di bawah foto galeri
- Caption di galeri memakai wrap, kata panjang tidak membuat card melebar

### ❤️ Galeri Gaya Instagram
- Card putih bersih, foto 9:16 di atas
- Baris aksi ringkas: **hati + angka love, ikon voice note, ikon bak sampah (untuk foto sendiri)**
- Tanpa nama di bawah foto, karena nama sudah ada di dalam foto
- Tanpa label kurasi di galeri — tampilan tetap bersih
- Ketuk foto untuk memperbesar (lightbox)

### ❤️ Love
- Satu love per perangkat per foto
- Angka love tersimpan di Drive (`likes.json`), bukan hanya di browser
- Foto yang masih antre kurasi tetap bisa di-love
- Kalau foto dihapus, love-nya ikut terhapus

### 🛡️ Kurasi Admin
- Foto baru masuk antrean kurasi
- Foto yang belum disetujui **hanya bisa dilihat oleh pengunggahnya sendiri**
- Admin bisa melihat foto besar, memperbesar foto, memutar voice note, lalu **Setujui / Tolak**
- Foto yang ditolak akan terhapus permanen (foto + voice note + love)

### 🗑️ Hapus Foto Sendiri
- Pengguna bisa menghapus fotonya sendiri dari galeri
- Foto, voice note, love, dan status kurasi ikut terhapus
- Card menghilang dengan animasi tanpa refresh halaman

### 🔒 Anti Download Foto Orang Lain
- Klik kanan, drag, dan tekan-lama (long-press) diblokir untuk foto orang lain
- Foto sendiri tetap bisa diklik kanan / dihapus

### 🖼️ Logo & Template
- Logo besar di layar awal (PNG transparan, lebar bisa diatur 160–420 px)
- Frame / gambar latar kustom (rasio 9:16, disarankan 1080 × 1920)
- Font, warna latar, warna teks, warna aksen, dan radius foto bisa diatur

### ⚙️ Panel Admin
- Dibuka dengan **ketuk logo 5x**, lalu masukkan PIN
- Tab: **Google Drive, Template Kartu, Umum, Kurasi**
- Semua pengaturan tersimpan di Drive dan dipakai semua perangkat

---

## 🗂️ Struktur File

```text
fotobooth/
├── fotobooth.html   # Satu-satunya file aplikasi (HTML + CSS + JS)
├── README.md        # File ini
└── (tidak ada build / dependency)
```

Kode Google Apps Script **sudah ada di dalam** `fotobooth.html`.
Buka panel admin untuk menyalinnya, atau cari di dalam file pada `id="gsCode"`.

---

## 🚀 Cara Pasang (5 Menit)

### 1. Siapkan Google Apps Script

1. Buka [script.google.com](https://script.google.com) → **New project**
2. Hapus semua isi `Code.gs`
3. Buka `fotobooth.html` → ketuk logo 5x → masuk admin → tab **Google Drive** → **Salin kode**
4. Tempel kode tersebut ke `Code.gs`
5. Ganti `ADMIN_PIN` di dalam kode dengan PIN kamu sendiri, contoh: `const ADMIN_PIN = '4829';`
6. Klik **Deploy → New deployment → Web app**
   - **Execute as:** Me
   - **Who has access:** Anyone
7. Klik **Deploy**, izinkan akses Google Drive
8. Salin URL Web App yang berakhiran `/exec`

> ⚠️ Setiap mengubah kode Apps Script, wajib buat **New deployment** lagi agar perubahan berlaku.

### 2. Hubungkan Aplikasi ke Drive

1. Buka `fotobooth.html` → ketuk logo 5x → masukkan PIN
2. Di tab **Google Drive**, tempel URL Web App ke kolom **URL Web App**
3. Klik **Tes koneksi**
4. Klik **Simpan dan terapkan**
5. Klik **Salin link kiosk**, lalu bagikan link itu ke perangkat kiosk / tamu

Link kiosk sudah membawa URL Web App, jadi perangkat lain langsung terhubung tanpa input ulang.

### 3. Hosting (Opsional)

Karena hanya satu file HTML, kamu bisa hosting di mana saja:

- **GitHub Pages:** upload `fotobooth.html` → Settings → Pages → Deploy from branch
- **Netlify / Vercel:** drag & drop file
- **Hosting biasa:** upload lewat File Manager / FTP

> Wajib pakai **HTTPS** agar kamera dan mikrofon bisa diakses browser.

---

## 🧑‍🤝‍🧑 Cara Pakai untuk Tamu

1. Buka link kiosk
2. Isi nama (opsional / wajib, tergantung setting admin)
3. Ketuk **Mulai**
4. Ambil foto → cek hasil kartu
5. Rekam voice note (boleh **Lewati**)
6. Tulis caption (boleh **Lewati**)
7. Foto terkirim → muncul di galeri
8. Di galeri: ketuk ❤️ untuk love, ketuk ▶️ untuk dengar voice note, ketuk foto untuk memperbesar

## 🧑‍💼 Cara Pakai untuk Admin

1. Ketuk **logo 5x** di pojok kiri atas
2. Masukkan PIN
3. Tab **Template Kartu:** atur layout, warna, ukuran nama / caption, frame, latar tulisan
4. Tab **Umum:** atur nama acara, judul layar awal, logo, durasi voice note, kamera, wajib isi nama
5. Tab **Kurasi:** lihat foto yang masuk antrean
   - Ketuk foto untuk memperbesar
   - Putar voice note-nya
   - Klik **Setujui** agar tampil di galeri publik, atau **Tolak** untuk menghapus permanen
6. Klik **Simpan dan terapkan** setelah mengubah pengaturan

---

## 💾 Cara Data Disimpan di Google Drive

Semua file dibuat otomatis di satu folder Drive:

| File | Isi |
| --- | --- |
| `fb_<sid>_photo.jpg` | Foto kartu hasil render (1080 × 1920) |
| `fb_<sid>_voice.webm` | Voice note (jika ada) |
| `likes.json` | Jumlah love per foto |
| `moderation.json` | Status kurasi: `pending` / `approved` / `rejected` |
| `config.json` | Pengaturan admin (template, logo, umum) |

- `sid` adalah ID unik per foto, disimpan juga di `localStorage` perangkat tamu untuk mengenali “foto saya”.
- Foto lama yang sudah ada sebelum fitur kurasi dianggap `approved`.
- Menghapus foto akan menghapus foto + voice note + love + status kurasi-nya.

---

## ⚙️ Pengaturan yang Bisa Diubah

### Template Kartu
- Tata letak: Polaroid / Judul di atas / Foto penuh
- Ukuran nama (40–140 px) dan ukuran caption (30–120 px)
- Teks bawah, tampilkan nama, tampilkan tanggal
- Font, warna latar 1 & 2, warna teks, warna aksen
- Radius sudut foto
- Gambar latar / frame kustom
- Latar belakang tulisan: tampil / sembunyi, warna, opasitas

### Umum
- Nama acara (di header)
- Judul, teks, dan teks tombol layar awal
- Logo layar awal, tampilkan logo, lebar logo
- Durasi maksimal voice note (5–120 detik)
- Hitung mundur, kamera bawaan, cerminkan kamera depan
- Wajib isi nama sebelum mulai

---

## 🔐 Privasi & Keamanan

- PIN admin hanya disimpan sebagai hash di browser dan dicek di Apps Script
- Jangan bagikan PIN admin ke tamu
- Foto yang belum dikurasi tidak tampil di galeri publik
- Pengguna hanya bisa menghapus fotonya sendiri (berdasarkan `sid` di perangkatnya)
- Klik kanan / drag / long-press foto orang lain diblokir
- Voice note dan foto hanya bisa diakses lewat link Drive yang dibuat aplikasi

---

## 🧪 Checklist Sebelum Acara

- [ ] Apps Script sudah di-deploy sebagai **New deployment**
- [ ] URL Web App sudah ditempel di admin dan **Tes koneksi** berhasil
- [ ] PIN admin sudah diganti dari default
- [ ] Logo dan frame sudah di-upload (jika pakai)
- [ ] Coba satu alur penuh: foto → voice note → caption → galeri → love → hapus
- [ ] Coba kurasi: Setujui satu foto, Tolak satu foto
- [ ] Coba di HP tamu: kamera, mikrofon, dan galeri terbuka normal
- [ ] Perangkat kiosk dikunci ke link kiosk (mode kiosk / fullscreen)

---

## 🛠️ Troubleshooting

| Gejala | Penyebab / Solusi |
| --- | --- |
| Kamera tidak terbuka | Buka lewat HTTPS, izinkan kamera di browser |
| Mikrofon tidak bisa direkam | Buka lewat HTTPS, izinkan mikrofon, atau ketuk Lewati |
| Galeri kosong / “belum terhubung” | URL Web App belum ditempel, atau belum New deployment |
| Foto tidak muncul setelah upload | Cek tab Kurasi, foto mungkin masih antre |
| Love tidak bertambah | Cek koneksi ke Apps Script, lalu refresh galeri |
| Pengaturan tidak berubah di perangkat lain | Pastikan klik Simpan dan terapkan, dan perangkat lain refresh |
| Admin tidak bisa masuk | PIN salah, atau URL Web App belum tersimpan |

---

## 📱 Browser yang Didukung

- Chrome / Edge (Android & Desktop) — paling direkomendasikan
- Safari (iOS 16+ / macOS)
- Firefox (Desktop)

Butuh HTTPS + izin kamera & mikrofon.

---

## 🤝 Kontribusi

1. Fork repo ini
2. Buat branch baru: `git checkout -b fitur-baru`
3. Edit `fotobooth.html`
4. Commit dan buat Pull Request dengan penjelasan + screenshot

Karena ini satu file, usahakan tidak menambah dependency eksternal.

---

## 📄 Lisensi

Bebas dipakai untuk acara pribadi, komunitas, sekolah, dan organisasi.
Kalau dipakai untuk produk komersial, cantumkan kredit ke repo ini.

---

Dibuat dengan satu file HTML + Google Apps Script + Google Drive.
