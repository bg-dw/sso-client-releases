# Rilis Client SSO

Repo ini adalah **kanal unduhan resmi ZIP client SSO** untuk sekolah yang
memasang SSO sendiri di web hosting. Setiap rilis berisi satu file ZIP
(`sso-client-vX.Y.Z.zip`) yang dibangun dari repo `bg-dw/sso` oleh
`scripts/build-client.php`.

## Yang penting: ZIP ini TIDAK bisa membuat kode aktivasi

ZIP client **sengaja tidak mengandung modul issuer** (pembuatan kode
aktivasi). Di dalamnya tidak ada:

- kode pembuatan kode aktivasi, dan
- kunci privat / kunci HMAC apa pun.

Yang ada hanya kunci **publik** Ed25519, yang dipakai memeriksa tanda
tangan jawaban server saat instalasi. Jadi instalasi dari ZIP ini
**tidak bisa** menjadi server penerbit kode — pembuatan kode aktivasi
hanya ada di SSO Ayah. Bila Anda menemukan file bernama
`ActivationCodeController`, `ActivationCodeVerifier`, atau route
`/api/activation/verify` di dalam ZIP, JANGAN dipakai dan laporkan.

## Cara pasang di shared hosting

1. **Unduh ZIP** rilis terbaru di halaman [Releases](../../releases)
   (`sso-client-vX.Y.Z.zip`).
2. **Unggah** ZIP ke hosting (mis. lewat File Manager cPanel) lalu
   **ekstrak** di folder yang Anda siapkan, mis. `public_html/sso/`.
3. **Arahkan document root** domain/subdomain ke folder `public/`
   di dalam hasil ekstrak (bukan ke root hasil ekstrak).
4. **Buka `https://domain-anda/install`** di browser dan ikuti wizard:
   cek syarat → database → aplikasi → **aktivasi** → admin pertama →
   pasang. Sesudah instalasi selesai, `/install` tidak bisa dibuka lagi.
5. Masuk lewat `https://domain-anda/login` dengan akun admin yang
   dibuat di wizard.

## Syarat hosting

- PHP **8.2 atau lebih baru**, dengan ekstensi: sodium, intl, mbstring,
  openssl, pdo (+ pdo_mysql atau pdo_pgsql), xml, ctype, json, zip,
  bcmath, fileinfo, tokenizer, curl.
- Database **MySQL/MariaDB atau PostgreSQL** (buat database + user
  dulu lewat panel hosting).
- Folder `storage/` dan `bootstrap/cache/` harus bisa ditulis.
- **HTTPS wajib** — instalasi tanpa HTTPS ditolak di langkah aplikasi.
- Wizard akan menulis `.env` sendiri; Anda hanya perlu mengisi
  data database, alamat URL, dan kode aktivasi.

## Kode aktivasi

Instalasi **wajib** memasukkan kode aktivasi di langkah Aktivasi.
Kode diverifikasi **online** ke SSO Ayah — tanpa internet, instalasi
tidak bisa lanjut. Kode didapat dari Ayah (satu kode untuk satu
instalasi, sekali pakai). Kode **tidak pernah** disimpan di instalasi
ini sesudah verifikasi.

## Versi

- Tag rilis berpola `client-vX.Y.Z` (versi client, terpisah dari versi
  internal SSO).
- Di dalam ZIP ada `version.json` berisi tag + SHA commit sumber —
  cocokkan dengan tag rilis bila Anda meragukan isi ZIP.
- Bila ada versi baru, pasang ulang dari ZIP terbaru lalu jalankan
  migrasi — jangan menimpa `.env` (berisi kunci aplikasi + token
  Anda).

## Bila instalasi gagal

- Wizard menampilkan galat berbahasa Indonesia di langkah yang
  bermasalah (mis. koneksi database gagal, kode salah, kunci publik
  kosong). Perbaiki yang ditunjuk lalu ulangi langkah itu.
- Bila halaman `/install` menampilkan 404 padahal belum pernah
  terpasang, periksa document root sudah mengarah ke `public/` dan
  `storage/` bisa ditulis.
