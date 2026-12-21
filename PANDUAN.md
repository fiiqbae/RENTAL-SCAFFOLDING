# Panduan memasang Dashboard Rental Scaffolding di GitHub + Firebase

Hasil akhirnya: dashboard bisa dibuka di alamat seperti `https://namaanda.github.io/rental/` dari HP, laptop, atau komputer mana pun. Setiap orang login dengan **email + password**, ada **Lupa sandi**, ada **riwayat login**, dan **datanya sama di semua perangkat**.

- **GitHub Pages** = tempat menaruh halaman web (gratis).
- **Firebase** (Google) = login, kirim email reset sandi, dan database bersama (gratis untuk pemakaian seperti ini).

Data order dan kwitansi disimpan di Firebase, **bukan** di GitHub. Yang ada di GitHub hanya file halaman web, jadi walaupun repositorinya publik, datanya tetap hanya bisa dibuka setelah login.

Waktu yang dibutuhkan: sekitar 30–45 menit, cukup sekali saja.

---

## Isi paket

| File | Fungsi |
|---|---|
| `index.html` | Halaman dashboard |
| `firebase-config.js` | Kunci penghubung ke Firebase Anda (diisi di Langkah 2) |
| `xlsxmaker.js`, `exceljs.min.js` | Pembuat file Excel konfirmasi & kwitansi |
| `firestore.rules` | Aturan keamanan database (ditempel di Langkah 1) |
| `PANDUAN.md` | Panduan ini |

---

## Langkah 1 — Buat project Firebase

1. Buka **https://console.firebase.google.com** dan login dengan akun Google.
2. Klik **Create a project / Buat project** → beri nama, misalnya `ncr-rental` → Google Analytics boleh dimatikan → **Create project**.
3. **Aktifkan login email:**
   - Menu kiri **Build → Authentication** → **Get started**.
   - Tab **Sign-in method** → pilih **Email/Password** → aktifkan saklar pertama (Email/Password) → **Save**.
4. **Matikan pendaftaran bebas** (supaya orang asing tidak bisa membuat akun sendiri):
   - Masih di Authentication → tab **Settings** → **User actions** → **hilangkan centang "Enable create (sign-up)"** → **Save**.
5. **Buat akun pengguna:**
   - Tab **Users** → **Add user** → isi email dan password untuk setiap orang (Anda, admin, staf).
   - Untuk menonaktifkan atau menghapus akun nanti juga dari sini (klik titik tiga di baris pengguna).
6. **(Opsional) Email reset sandi berbahasa Indonesia:**
   - Tab **Templates** → **Password reset** → ikon pensil → ubah **Template language** ke **Indonesian**.
7. **Buat database:**
   - Menu kiri **Build → Firestore Database** → **Create database**.
   - Lokasi: pilih **asia-southeast2 (Jakarta)** → mode **Production** → **Create**.
8. **Pasang aturan keamanan:**
   - Di Firestore, buka tab **Rules** → hapus semua isinya → tempel seluruh isi file `firestore.rules` → **Publish**.

## Langkah 2 — Isi `firebase-config.js`

1. Di Firebase Console klik ikon **roda gigi → Project settings**.
2. Di bagian **Your apps**, klik ikon **`</>` (Web)** → beri nama `dashboard` → **Register app** (tidak perlu Firebase Hosting).
3. Akan muncul kode berisi `const firebaseConfig = { apiKey: "...", authDomain: "...", ... }`.
4. Buka file `firebase-config.js` dengan Notepad, lalu ganti setiap `"ISI_..."` dengan nilai yang sama dari kode tersebut. Simpan.

Contoh hasil:

```js
window.FIREBASE_CONFIG = {
  apiKey: "AIzaSyB....",
  authDomain: "ncr-rental.firebaseapp.com",
  projectId: "ncr-rental",
  storageBucket: "ncr-rental.appspot.com",
  messagingSenderId: "1234567890",
  appId: "1:1234567890:web:abcd1234"
};
```

> Kunci ini memang boleh ada di halaman web; keamanannya dijaga oleh login + aturan di Langkah 1.8.

## Langkah 3 — Upload ke GitHub

1. Buat akun di **https://github.com** (kalau belum punya).
2. Klik **+** (kanan atas) → **New repository**.
   - Repository name: `rental`
   - Pilih **Public** (GitHub Pages gratis untuk repositori publik).
   - Klik **Create repository**.
3. Di halaman repositori klik **uploading an existing file** (atau **Add file → Upload files**).
4. Seret **semua file** dari paket ini (`index.html`, `firebase-config.js` yang sudah diisi, `xlsxmaker.js`, `exceljs.min.js`, `firestore.rules`, `PANDUAN.md`) → **Commit changes**.
5. Masuk ke **Settings → Pages**:
   - Source: **Deploy from a branch**
   - Branch: **main** dan folder **/ (root)** → **Save**.
6. Tunggu 1–3 menit, lalu muncul alamat: **`https://namaanda.github.io/rental/`**.

## Langkah 4 — Izinkan alamat GitHub di Firebase

1. Firebase Console → **Authentication → Settings → Authorized domains** → **Add domain**.
2. Isi **`namaanda.github.io`** (tanpa `https://` dan tanpa `/rental`) → **Add**.

Tanpa langkah ini login akan ditolak.

## Langkah 5 — Pindahkan data dari dashboard lama

1. Buka dashboard lama (di Claude) → tab **Pengaturan** → **Unduh semua data (.json)**. Simpan filenya.
2. Buka alamat baru `https://namaanda.github.io/rental/` → login.
3. Tab **Pengaturan** → **Impor data (.json)** → pilih file tadi.
4. Akan muncul: *"Selesai: … order, … kwitansi, … barang diimpor."*

Setelah pindah, pakai **satu dashboard saja** (yang di GitHub), supaya data tidak terpecah.

---

## Pemakaian sehari-hari

- **Login:** buka alamatnya, isi email + password. Tetap login di perangkat itu sampai menekan **Keluar** (kanan atas).
- **Lupa sandi:** di layar login klik **Lupa sandi?** → isi email → link pembuatan sandi baru dikirim ke email itu (cek juga folder Spam).
- **Riwayat login:** tab **Pengaturan → Riwayat login**: 50 login terakhir (waktu, email, jenis perangkat).
- **Siapa yang mengubah data:** setiap order, kwitansi, dan barang menyimpan email orang terakhir yang mengubahnya.
- **Tambah / hapus pengguna:** Firebase Console → Authentication → Users.
- **Di HP:** buka alamatnya di Chrome → menu titik tiga → **Tambahkan ke layar utama**, supaya muncul seperti aplikasi.

## Kalau mengubah tampilan / fitur nanti

Ganti file `index.html` di GitHub: buka file di repositori → ikon pensil (Edit) atau **Add file → Upload files** dengan file baru → **Commit**. Data di Firebase tidak ikut berubah.

## Masalah yang sering terjadi

| Gejala | Penyebab & solusi |
|---|---|
| Layar login bertuliskan "firebase-config.js belum diisi" | Langkah 2 belum dikerjakan, atau file yang di-upload masih versi lama. |
| "Email atau password salah" | Cek akun di Authentication → Users; atau pakai **Lupa sandi?**. |
| Login gagal / muncul error *unauthorized-domain* | Langkah 4 belum dikerjakan. |
| Setelah login data tidak muncul / "Gagal memuat … permission-denied" | Aturan di Langkah 1.8 belum di-*Publish*. |
| Email reset tidak datang | Cek folder Spam; pastikan email itu terdaftar di Users. |
| Halaman GitHub 404 | Tunggu beberapa menit setelah Langkah 3.5; pastikan `index.html` ada di folder utama repositori. |

Batas paket gratis Firebase (Spark): 50.000 baca dan 20.000 tulis data per hari, jauh di atas kebutuhan pemakaian kantor sehari-hari.
