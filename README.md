# White Clover: aplikasi layar utama

Folder ini adalah "rumah" WHITE CLOVER di GitHub Pages. Setelah dipasang, pasangan bisa menambahkan WHITE CLOVER ke **Home Screen iPhone** (juga Android). Hasilnya:

- ikon semanggi navy dan nama *White Clover* di layar utama;
- terbuka layar penuh, tanpa bilah alamat Safari;
- tetap masuk (*Keep me signed in*) walaupun aplikasi ditutup.

Isinya tetap WHITE CLOVER yang sama di Google Apps Script. GitHub hanya menyimpan halaman pembungkus ini. Data pernikahan, kata sandi, dan file tetap di Google Drive kamu.

Semua langkah di bawah dilakukan lewat browser. Tidak perlu menulis kode.

---

## Sebelum mulai

Pastikan web app WHITE CLOVER versi terbaru sudah berjalan:

1. Di Apps Script, ganti isi **Code.gs**, **CSS.html**, dan **JavaScript.html** dengan file terbaru, lalu simpan.
2. Pilih **Deploy → Manage deployments → ✏️ Edit → Version: New version → Deploy**.
3. Salin **URL web app** yang berakhiran `/exec`. Alamat ini dipakai di langkah 5.

---

## Langkah 1: Buat akun GitHub

Buka **github.com** dan daftar (gratis). Nama pengguna kamu akan menjadi bagian dari alamat aplikasi, misalnya `pepita` → `https://pepita.github.io/whiteclover/`.

## Langkah 2: Buat repository

1. Setelah masuk, klik **+** di kanan atas → **New repository**.
2. **Repository name:** `whiteclover`
3. Pilih **Public**. GitHub Pages gratis hanya untuk repository publik. Ini aman, karena yang terlihat hanya halaman pembungkus, bukan data kalian.
4. Jangan centang *Add a README file*.
5. Klik **Create repository**.

## Langkah 3: Upload file

1. Di halaman repository yang masih kosong, klik tautan **uploading an existing file**.
2. Ekstrak `WHITE CLOVER home-screen app.zip` di komputer, lalu buka folder `home-app`.
3. Pilih **semua isi** folder `home-app` lalu seret ke halaman GitHub: `index.html`, `config.js`, `manifest.webmanifest`, `sw.js`, `README.md`, dan folder `icons`. Seret isinya, bukan folder `home-app`-nya.
4. Tunggu sampai semua nama file muncul di daftar, lalu klik **Commit changes**.

Pastikan folder `icons` ikut terupload. Kalau tidak bisa diseret sekaligus, buat lagi lewat **Add file → Upload files**, lalu seret folder `icons`.

## Langkah 4: Nyalakan GitHub Pages

1. Di repository, klik **Settings** (tab paling kanan) → menu kiri **Pages**.
2. Di **Build and deployment → Source**, pilih **Deploy from a branch**.
3. **Branch:** pilih `main` dan folder `/ (root)` → **Save**.
4. Tunggu 1–2 menit lalu muat ulang halaman. Alamat aplikasi muncul di atas, misalnya **https://pepita.github.io/whiteclover/**. Salin alamat ini.

## Langkah 5: Isi alamat web app

1. Di repository, klik file **config.js** → ikon pensil ✏️ (*Edit this file*).
2. Tempel URL web app di antara tanda kutip:
   ```js
   window.WC_APP_URL = 'https://script.google.com/macros/s/AKfycb.../exec';
   ```
3. Klik **Commit changes** → **Commit changes**.

## Langkah 6: Daftarkan alamat aplikasi di WHITE CLOVER

Langkah ini wajib. Tanpa langkah ini Google menolak menampilkan aplikasi di dalam halaman GitHub.

1. Buka web app WHITE CLOVER dan masuk sebagai administrator.
2. Buka **Admin**. Di panel *Who can create an account*, isi **Home-screen app address** dengan alamat dari langkah 4, misalnya `https://pepita.github.io/whiteclover/`.
3. Klik **Save**.

Setelah ini, kode pendaftaran, kode undangan pasangan, dan email pengingat otomatis memakai alamat GitHub tersebut.

## Langkah 7: Pasang di HP

Saat alamat aplikasi dibuka di browser HP, akan muncul layar **Install White Clover** berisi petunjuk pemasangan. Jadi pasangan lain cukup dikirimi alamatnya. Kalau dibuka dari ikon di layar utama, layar ini dilewati dan aplikasi langsung terbuka.

**iPhone / iPad:**
1. Buka alamat aplikasi di **Safari**.
2. Ketuk tombol **Share** (kotak dengan panah ke atas; di iPhone terbaru ada di dalam menu **⋯** di sebelah alamat) → **Add to Home Screen** → nyalakan **Open as Web App** kalau ada → **Add**.
3. Buka WHITE CLOVER dari ikon di layar utama, lalu masuk dengan tetap mencentang **Keep me signed in**.

**Android:**
1. Buka alamat aplikasi di **Chrome**.
2. Ketuk tombol **Install White Clover** di layar pemasangan, atau ketuk **⋮** → **Install app** / **Add to Home screen**.

Bagikan alamat aplikasi ini ke pasangan lain yang ingin memakai WHITE CLOVER. Mereka memasangnya dengan cara yang sama, lalu membuat akun atau masuk dengan akun mereka sendiri.

---

## Kalau ada masalah

| Yang terlihat | Penyebab dan solusi |
|---|---|
| *Almost there: add the web app address to config.js* | Langkah 5 belum dilakukan. |
| *The web app address in config.js is not right* | Alamat di `config.js` salah. Harus diawali `https://script.google.com/` dan diakhiri `/exec`. Cek lagi tanda kutipnya. |
| Kotak kosong atau *script.google.com refused to connect* | Langkah 6 belum dilakukan, atau web app terbaru belum di-deploy sebagai **New version** (lihat *Sebelum mulai*). |
| Halaman GitHub 404 | Tunggu beberapa menit setelah langkah 4. Pastikan repository **Public** dan alamatnya diakhiri `/whiteclover/`. |
| Harus masuk lagi setiap kali membuka | Centang **Keep me signed in** saat masuk, buka dari ikon di layar utama (bukan dari tab Safari), dan pastikan langkah 6 sudah dilakukan. |
| Masih ada bilah alamat Safari | Aplikasi dibuka dari Safari, bukan dari ikon. Buka dari ikon di layar utama. |
| Ikon lama setelah mengganti ikon | Hapus ikon dari layar utama, lalu tambahkan lagi. |

## Perlu diketahui

- Safari dan aplikasi di layar utama menyimpan login masing-masing. Kalau kamu masuk di Safari, di aplikasi layar utama tetap perlu masuk sekali lagi.
- Laporan yang diunduh (CSV/PDF) di iPhone terbuka di penampil file. Simpan atau bagikan dari tombol Share di sana.
- Pembaruan WHITE CLOVER di Apps Script langsung terasa di aplikasi layar utama. File di GitHub tidak perlu diubah lagi, kecuali alamat web app berubah.
