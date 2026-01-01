
  # Streaming App Design

  This is a code bundle for Streaming App Design. The original project is available at https://www.figma.com/design/3nVjbwm0ZdO805XPkPFrDP/Streaming-App-Design.

## Menjalankan kode

1. Jalankan `npm install` untuk menginstal dependensi.
2. Jalankan `npm run dev` untuk memulai server pengembangan.

### Konfigurasi Lingkungan

Project ini menggunakan variabel lingkungan untuk konfigurasi Firebase demi menjaga kredensial tetap privat. Salin file `.env.example` menjadi `.env` di akar proyek lalu isi nilai yang sesuai dengan informasi Firebase Anda. Pastikan prefiks `VITE_` tetap ada karena Vite hanya mengekspos variabel dengan prefiks ini ke klien.

File `.gitignore` telah ditambahkan untuk mengecualikan `node_modules`, berkas build, dan file `.env` dari repositori. Jangan pernah mengunggah file `.env` yang berisi kunci rahasia ke repositori publik.

### Kredensial Admin

Tidak ada akun admin bawaan pada integrasi Firebase. Untuk menunjuk seorang pengguna sebagai admin, Anda perlu menetapkan klaim kustom `admin` pada akun tersebut menggunakan Firebase Admin SDK. Setelah klaim ditetapkan dan pengguna login, aplikasi akan membaca token ID dan mengenali peran `admin`, sehingga menu **Upload** muncul di header. Lihat bagian *Aturan Keamanan Firebase* di bawah untuk mengetahui cara menambahkan klaim kustom.

### Integrasi Firebase

Proyek ini telah terintegrasi penuh dengan Firebase. File `src/app/firebase.ts` menginisialisasi aplikasi Firebase dengan kredensial dari variabel lingkungan, dan mengekspor instance `auth`, `firestore`, dan `storage` untuk digunakan di seluruh aplikasi. Komponen `AuthContext.tsx` menggunakan Firebase Authentication untuk login, registrasi, login Google/Facebook, serta logout. Ketika pengguna login, aplikasi mengambil token ID untuk memeriksa klaim kustom `admin` dan menetapkan peran yang sesuai.

Halaman **Upload** kini terhubung ke Firebase Storage dan Cloud Firestore. Ketika admin mengunggah video:

1. Berkas disimpan di folder `videos/` pada Cloud Storage menggunakan `uploadBytesResumable`, sehingga progress dapat dipantau. Setelah selesai, URL unduhan diambil dengan `getDownloadURL()`.
2. Metadata film (judul, sinopsis, tahun, durasi, genre, jenis, `videoUrl`, dan timestamp) disimpan ke koleksi `videos` di Cloud Firestore menggunakan `addDoc()`【394229445897561†L290-L298】【394229445897561†L308-L311】.
3. Admin melihat daftar film yang baru diunggah pada halaman Upload.

Untuk menggunakan integrasi ini:

1. Pastikan semua layanan (Authentication, Firestore, Storage) sudah diaktifkan di Firebase Console sebagaimana dijelaskan pada panduan `FIREBASE_SETUP_GUIDE.md`.
2. Salin `.env.example` menjadi `.env` dan isi dengan konfigurasi proyek Firebase Anda. Contoh nilai telah disediakan untuk proyek `animestream-b49b9`.
3. Jalankan `npm install` lalu `npm run dev` untuk memulai aplikasi.
4. Daftarkan akun baru atau login dengan akun yang ada menggunakan halaman login.
5. Tambahkan klaim kustom `admin` pada akun yang harus menjadi admin agar bisa mengakses halaman Upload.

### Aturan Keamanan Firebase

Repositori ini menyertakan berkas `firestore.rules` dan `storage.rules` di direktori proyek yang menerapkan kontrol akses berbasis peran menggunakan klaim kustom `admin`.

- **Firestore** – Koleksi `videos` dapat dibaca oleh semua pengguna, tetapi hanya pengguna dengan klaim `admin` (`request.auth.token.admin == true`) yang dapat membuat, memperbarui, atau menghapus dokumen【212469808984573†L1601-L1608】. Koleksi `watchlist` dan `viewingHistory` memiliki aturan yang memastikan pengguna hanya bisa membaca dan menulis dokumen miliknya sendiri. Koleksi lain bersifat read‑only secara default.
- **Storage** – Folder `videos/` di bucket Cloud Storage menyimpan berkas video. Seluruh pengguna dapat mengunduh berkas, namun hanya admin yang dapat mengunggah atau menghapus berkas tersebut【212469808984573†L1631-L1638】. Path lain di bucket bersifat read‑only secara default.

Untuk menerapkan aturan ini ke proyek Firebase Anda:

1. **Login** ke Firebase CLI dengan `firebase login`.
2. **Inisialisasi** project (jika belum) dengan `firebase init` dan pilih Firestore dan Storage.
3. **Salin** berkas `firestore.rules` dan `storage.rules` dari repositori ini ke direktori Firebase project Anda.
4. **Deploy** aturan dengan menjalankan `firebase deploy --only firestore:rules,storage:rules`.

Pastikan Anda juga menetapkan klaim kustom `admin` pada akun admin menggunakan Firebase Admin SDK. Contoh Node.js:

```js
const { getAuth } = require('firebase-admin/auth');

// Memberikan hak admin pada user dengan UID tertentu
await getAuth().setCustomUserClaims(uid, { admin: true });
```

Kode ini harus dijalankan di lingkungan tepercaya seperti Cloud Functions atau server backend. Setelah klaim ditetapkan, minta pengguna untuk login ulang agar token mereka memuat klaim baru【212469808984573†L1601-L1608】.
  