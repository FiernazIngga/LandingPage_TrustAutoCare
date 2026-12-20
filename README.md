# Trust Auto Care n Service Website

Website profil digital **Trust Auto Care n Service**, sebuah bengkel mobil. Website ini dikembangkan menggunakan React dan TypeScript untuk menyediakan informasi mengenai profil bengkel, layanan, fasilitas, tim teknisi, dokumentasi kegiatan, serta informasi kontak.

Website juga dilengkapi dengan chatbot **Trust Auto Assistant** yang terhubung ke layanan backend melalui API untuk membantu pengunjung memperoleh informasi seputar bengkel.

---

## 1. Teknologi yang Digunakan

| Teknologi | Fungsi |
|---|---|
| React 19 | Membangun antarmuka website menggunakan komponen. |
| TypeScript | Memberikan tipe data pada kode agar lebih terstruktur. |
| Vite | Menjalankan development server dan membangun aplikasi untuk deployment. |
| Tailwind CSS 4 | Mengatur tampilan, layout, responsivitas, dan styling. |
| Supabase Storage | Menyimpan dan menyediakan file gambar yang digunakan website. |
| Fetch API | Menghubungkan frontend dengan backend chatbot. |

## 2. Struktur Source Code

```text
trust-auto-care-website/
│
├── public/
│
├── src/
│   ├── components/
│   │   ├── About.tsx
│   │   ├── Carousel.tsx
│   │   ├── Chatbot.tsx
│   │   ├── Facilities.tsx
│   │   ├── Footer.tsx
│   │   ├── Gallery.tsx
│   │   ├── Hero.tsx
│   │   ├── Icon.tsx
│   │   ├── Navbar.tsx
│   │   ├── Services.tsx
│   │   ├── Technicians.tsx
│   │   └── WorkshopInfo.tsx
│   │
│   ├── data/
│   │   ├── businessData.ts
│   │   ├── galleryData.ts
│   │   ├── imageUrls.ts
│   │   └── servicesData.ts
│   │
│   ├── services/
│   │   └── chatbotApi.ts
│   │
│   ├── App.tsx
│   ├── index.css
│   ├── main.tsx
│   └── vite-env.d.ts
│
├── .env.example
├── .gitignore
├── index.html
├── package.json
├── pnpm-lock.yaml
├── tsconfig.json
└── vite.config.ts
```

### Penjelasan direktori

**`components/`**

Berisi komponen antarmuka yang membentuk setiap bagian website. Setiap file memiliki tanggung jawab tersendiri sehingga tampilan tidak ditulis seluruhnya dalam satu file.

**`data/`**

Berisi data statis yang digunakan oleh komponen, seperti informasi bengkel, daftar layanan, daftar galeri, dan alamat gambar.

**`services/`**

Berisi fungsi untuk menangani komunikasi dengan layanan eksternal, khususnya API chatbot.

**`App.tsx`**

Merupakan komponen utama yang menggabungkan seluruh bagian website.

**`main.tsx`**

Merupakan titik awal aplikasi React. File ini menghubungkan komponen `App` ke elemen HTML dengan ID `root`.

**`index.css`**

Mengatur styling global, konfigurasi Tailwind CSS, tipografi, warna, komponen umum, serta animasi tampilan.

---

## 3. Alur Kerja Aplikasi

### 3.1. Proses inisialisasi aplikasi

Ketika website dibuka melalui browser, prosesnya dimulai dari `index.html`.

1. Browser membaca dokumen HTML dan menemukan elemen dengan ID `root`.
2. File `main.tsx` dijalankan sebagai entry point aplikasi.
3. React membuat root menggunakan `ReactDOM.createRoot()`.
4. Komponen utama `App` ditampilkan ke dalam elemen `root`.
5. `App.tsx` memanggil dan menyusun seluruh komponen website.
6. `index.css` diterapkan untuk mengatur tampilan aplikasi.

Dengan demikian, `main.tsx` bertugas memulai aplikasi, sedangkan `App.tsx` bertugas menyusun isi website.

### 3.2. Penyusunan halaman website

Di dalam `App.tsx`, komponen disusun berdasarkan urutan tampilan halaman:

```tsx
<Navbar />

<main>
  <Hero />
  <About />
  <Services />
  <Facilities />
  <Technicians />
  <Gallery />
  <WorkshopInfo />
</main>

<Footer />
<Chatbot />
```

Masing-masing komponen memiliki fungsi berikut:

| Komponen | Fungsi |
|---|---|
| Navbar | Navigasi antarbagian halaman dan penanda bagian yang sedang aktif. |
| Hero | Menampilkan bagian pembuka website dan informasi utama bengkel. |
| About | Menjelaskan profil, sejarah, visi, dan misi bengkel. |
| Services | Menampilkan daftar layanan yang tersedia. |
| Facilities | Menjelaskan fasilitas bengkel. |
| Technicians | Menampilkan informasi tim teknisi. |
| Gallery | Menampilkan dokumentasi kegiatan bengkel dalam bentuk galeri. |
| WorkshopInfo | Menampilkan lokasi dan informasi kontak bengkel. |
| Footer | Menampilkan informasi penutup dan tautan penting. |
| Chatbot | Menyediakan fitur percakapan dengan Trust Auto Assistant. |

Selain menyusun komponen, `App.tsx` juga menggunakan `IntersectionObserver` untuk menjalankan animasi *scroll reveal*. Elemen akan ditampilkan secara bertahap ketika mulai terlihat pada layar pengguna.

### 3.3. Pengelolaan data website

Data website dipisahkan dari komponen agar informasi lebih mudah dikelola.

- `businessData.ts`: menyimpan identitas bengkel, alamat, tautan kontak, Google Maps, visi dan misi, serta informasi lainnya.
- `servicesData.ts`: menyimpan nama, deskripsi, dan gambar layanan bengkel.
- `galleryData.ts`: menyimpan daftar gambar dan judul dokumentasi galeri.
- `imageUrls.ts`: menyimpan alamat gambar yang berasal dari Supabase Storage.

Contohnya, komponen `Services.tsx` mengambil data dari `servicesData.ts`, kemudian menampilkan setiap layanan menggunakan perulangan `map()`.

Pendekatan ini membuat perubahan data tidak harus dilakukan dengan mengubah struktur komponen.

### 3.4. Pengelolaan gambar melalui Supabase Storage

Gambar website tidak disimpan langsung di dalam kode komponen. Alamat gambar dikelola melalui `imageUrls.ts`.

File tersebut memiliki variabel `STORAGE_BASE` yang mengarah ke public bucket Supabase bernama `trust-auto-images`.

Selanjutnya, alamat gambar disusun berdasarkan kategori, seperti:

- `logo/` untuk logo website dan chatbot.
- `hero/` untuk gambar bagian pembuka.
- `about/` untuk gambar profil bengkel.
- `services/` untuk gambar layanan.
- `technicians/` untuk gambar teknisi.
- `galery/` untuk gambar dokumentasi.

Komponen cukup mengimpor `imageUrls` dan menggunakan alamat gambar yang dibutuhkan.

Dengan cara ini, pengelolaan aset gambar menjadi terpusat dan tidak perlu menuliskan URL yang sama berulang kali di banyak komponen.

---

## 4. Alur Kerja Fitur Interaktif

### 4.1. Navigasi halaman

Navigasi dikelola oleh `Navbar.tsx`.

Setiap menu memiliki tautan menuju ID section tertentu, misalnya `#beranda`, `#tentang`, dan `#layanan`.

Ketika pengguna menekan menu, browser berpindah ke bagian halaman yang dituju.

Komponen ini juga menggunakan React State dan event listener scroll untuk mengetahui bagian halaman yang sedang aktif. Pada perangkat dengan layar lebih kecil, menu navigasi dapat dibuka dan ditutup melalui tombol menu.

### 4.2. Carousel

Carousel digunakan pada bagian layanan, fasilitas, dan tim teknisi.

Logika carousel berada di `Carousel.tsx`, sehingga dapat digunakan kembali oleh beberapa komponen.

Cara kerjanya:

1. Komponen menerima daftar elemen melalui `children`.
2. Elemen ditampilkan dalam satu jalur horizontal.
3. Pengguna dapat menggeser daftar secara horizontal.
4. Tombol navigasi digunakan untuk berpindah halaman.
5. `ResizeObserver` membantu menghitung ulang jumlah halaman ketika ukuran tampilan berubah.

Dengan pendekatan ini, setiap bagian tidak perlu membuat logika carousel sendiri.

### 4.3. Galeri dokumentasi

Galeri dikelola oleh `Gallery.tsx`.

Komponen menggunakan React State bernama `active` untuk menentukan gambar yang sedang ditampilkan.

Ketika tombol sebelumnya atau berikutnya ditekan, nilai `active` berubah dan gambar utama diperbarui berdasarkan data dari `galleryData.ts`.

Pengguna juga dapat memilih gambar melalui thumbnail yang tersedia di bawah gambar utama.

---

## 5. Integrasi Chatbot Trust Auto Assistant

Chatbot merupakan salah satu fitur interaktif website yang berkomunikasi dengan backend melalui API.

Implementasinya dibagi menjadi dua bagian utama:

- `Chatbot.tsx` bertanggung jawab atas tampilan dan interaksi percakapan.
- `chatbotApi.ts` bertanggung jawab atas komunikasi HTTP dengan backend.

### 5.1. Konfigurasi alamat backend

Alamat backend dibaca melalui environment variable:

```env
VITE_API_BASE_URL=https://trust-auto-chatbot.vercel.app
```

Jika environment variable tidak tersedia, kode menggunakan alamat backend fallback yang telah ditentukan di `chatbotApi.ts`.

Alamat tersebut digunakan sebagai dasar untuk mengakses endpoint chatbot.

### 5.2. Pemeriksaan koneksi

Ketika komponen chatbot pertama kali dijalankan, fungsi `checkChatbotHealth()` dipanggil.

Fungsi tersebut mengirim permintaan ke endpoint:

```http
GET /health
```

Hasilnya digunakan untuk menentukan status koneksi chatbot, seperti terhubung atau mengalami gangguan.

### 5.3. Pengiriman pertanyaan

Ketika pengguna mengirim pertanyaan, alurnya adalah:

1. Pengguna mengetik pertanyaan pada kolom input.
2. `Chatbot.tsx` memeriksa apakah pertanyaan kosong atau permintaan sebelumnya masih berjalan.
3. Pesan pengguna ditampilkan pada area percakapan.
4. Komponen mengambil riwayat percakapan sebelumnya.
5. Fungsi `sendChatMessage()` dipanggil.
6. Frontend mengirim permintaan POST ke backend.
7. Backend memproses pertanyaan dan mengembalikan jawaban.
8. Jawaban diterima dan ditampilkan pada area percakapan.

Endpoint yang digunakan:

```http
POST /chat
Content-Type: application/json
```

Contoh struktur data permintaan:

```json
{
  "message": "Apa saja layanan yang tersedia?",
  "history": [
    {
      "role": "user",
      "content": "Halo"
    },
    {
      "role": "assistant",
      "content": "Halo, ada yang bisa saya bantu?"
    }
  ]
}
```

Riwayat percakapan yang dikirim dibatasi maksimal 10 pesan sebelumnya. Pesan terbaru dikirim melalui properti `message`.

### 5.4. Struktur respons chatbot

Frontend mengharapkan respons dengan struktur berikut:

```json
{
  "reply": "Bengkel menyediakan layanan servis mesin dan kaki-kaki.",
  "status": "answered",
  "source_ids": []
}
```

Properti yang digunakan:

| Properti | Keterangan |
|---|---|
| `reply` | Jawaban yang diberikan backend. |
| `status` | Status hasil pemrosesan chatbot. |
| `source_ids` | Daftar identitas sumber informasi jika tersedia. |

Status chatbot yang didefinisikan dalam source code:

- `answered`: pertanyaan berhasil dijawab.
- `out_of_scope`: pertanyaan berada di luar cakupan chatbot.
- `needs_human`: pengguna perlu diarahkan ke bantuan manusia.
- `unclear`: pertanyaan belum dapat dipahami dengan jelas.

Apabila respons memiliki status `needs_human`, frontend menampilkan tautan untuk menghubungi admin melalui WhatsApp.

### 5.5. Penanganan kesalahan

`chatbotApi.ts` memiliki mekanisme klasifikasi kesalahan:

| Jenis kesalahan | Penjelasan |
|---|---|
| `validation` | Pertanyaan tidak memenuhi ketentuan validasi. |
| `server` | Backend memberikan respons kesalahan. |
| `network` | Permintaan gagal karena masalah jaringan atau kemungkinan pembatasan CORS. |

Untuk kesalahan yang dapat dicoba kembali, antarmuka menyediakan tombol **Coba lagi**.

Apabila chatbot tidak dapat diakses, pengguna tetap dapat diarahkan untuk menghubungi bengkel melalui WhatsApp.

---

## 6. Alur Hubungan Antarbagian

Secara keseluruhan, hubungan antarfile dapat dipahami melalui alur berikut:

```text
index.html
    |
    v
main.tsx
    |
    v
App.tsx
    |
    +-----------------------------+
    |                             |
    v                             v
Komponen Website              Chatbot.tsx
    |                             |
    v                             v
Data Website                 chatbotApi.ts
    |                             |
    v                             v
Supabase Storage             Backend Chatbot
    |                             |
    v                             v
Gambar Ditampilkan           Jawaban API
    |                             |
    +-------------+---------------+
                  |
                  v
          Tampilan di Browser
```

Penjelasan alur:

1. Browser menjalankan aplikasi React.
2. `App.tsx` menyusun seluruh komponen website.
3. Komponen mengambil data dari direktori `data/`.
4. Gambar diambil dari public bucket Supabase Storage.
5. Ketika pengguna berinteraksi dengan chatbot, frontend mengirim permintaan ke backend.
6. Backend mengembalikan respons melalui API.
7. Frontend menampilkan respons tersebut kepada pengguna.

---

## 7. Menjalankan Proyek

### Persyaratan

Pastikan perangkat telah memiliki:

- Node.js.
- npm.
- Git (jika proyek diperoleh melalui repository).

### Instalasi dependensi

Buka terminal pada direktori proyek, kemudian jalankan:

```bash
npm install
```

### Konfigurasi environment variable

Buat file `.env` pada direktori utama proyek.

Contoh:

```env
VITE_API_BASE_URL=https://trust-auto-chatbot.vercel.app
```

Variabel tersebut digunakan untuk menentukan alamat backend chatbot.

### Menjalankan development server

```bash
npm run dev
```

Vite akan menjalankan server pengembangan dan menampilkan alamat website di terminal.

### Membuat build production

```bash
npm run build
```

Hasil build akan disimpan dalam direktori:

```text
dist/
```

Direktori tersebut berisi file hasil kompilasi yang dapat digunakan untuk deployment website statis.

### Menjalankan preview production

```bash
npm run preview
```

Perintah ini digunakan untuk melihat hasil build production secara lokal.

---

## 8. Konfigurasi Deployment ke VPS

Website Trust Auto Care n Service di-deploy menggunakan VPS Ubuntu dengan Nginx sebagai web server. Deployment dilakukan dengan membangun source code React menjadi file statis terlebih dahulu, kemudian menempatkan hasil build pada direktori website yang dilayani oleh Nginx.

### 8.1. Konfigurasi Vite

Konfigurasi deployment frontend diatur melalui `vite.config.ts`.

```ts
base: "/trust-auto-care/",
```

Properti `base` menentukan alamat dasar untuk pemanggilan aset seperti JavaScript, CSS, dan gambar hasil build.

Website dikonfigurasi agar dapat diakses melalui subdirektori `/trust-auto-care/`.

### 8.2. Proses Build

Sebelum di-deploy, source code dibangun menggunakan perintah:

```bash
npm run build
```

Vite akan menghasilkan direktori `dist/` yang berisi file statis hasil kompilasi aplikasi.

### 8.3. Penempatan File pada VPS

Hasil build kemudian dipindahkan ke direktori website pada VPS:

```text
/var/www/sites/trust-auto-care/
```

Direktori tersebut berisi file `index.html` dan folder `assets/` hasil build.

### 8.4. Konfigurasi Nginx

Nginx digunakan untuk melayani file statis hasil build kepada pengunjung.

Konfigurasi Nginx diarahkan agar permintaan ke path `/trust-auto-care/` mengambil file dari direktori website yang telah disiapkan.

Dengan demikian, pengunjung dapat mengakses website melalui browser tanpa harus menjalankan development server Vite.

### 8.5. Hubungan Frontend dengan Backend Chatbot

Meskipun frontend di-host pada VPS, chatbot tetap berkomunikasi dengan backend melalui alamat API yang ditentukan pada environment variable:

```env
VITE_API_BASE_URL=https://trust-auto-chatbot.vercel.app
```

Artinya, VPS berfungsi sebagai tempat hosting frontend, sedangkan pemrosesan chatbot dilakukan oleh layanan backend melalui API.

### 8.6. Alur Deployment

```text
Source Code React
       |
       v
npm run build
       |
       v
Direktori dist/
       |
       v
Transfer ke VPS
       |
       v
/var/www/sites/trust-auto-care/
       |
       v
Nginx Web Server
       |
       v
Website dapat diakses
melalui browser
```
---

## 9. Batasan dan Cakupan Source Code

Berdasarkan implementasi yang diperiksa, source code ini berfokus pada website profil bengkel dan integrasi chatbot.

Beberapa hal yang perlu dibedakan:

1. Website ini menggunakan Supabase Storage untuk menyediakan aset gambar, bukan sebagai database transaksi bengkel berdasarkan kode yang diperiksa.
2. Backend yang terlihat terintegrasi langsung dengan frontend ini adalah backend chatbot melalui endpoint `/health` dan `/chat`.
3. Implementasi algoritma segmentasi pelanggan, pengelolaan transaksi, autentikasi admin, dan dashboard segmentasi tidak ditemukan dalam source code frontend ini.

Dengan demikian, source code ini merupakan bagian frontend website Trust Auto Care n Service. Fungsinya adalah menyediakan antarmuka informasi bengkel dan menghubungkan pengunjung dengan layanan chatbot.

Alur aplikasi dimulai dari `main.tsx`, kemudian dilanjutkan ke `App.tsx` yang menyusun seluruh komponen website. Data informasi bengkel dikelola melalui direktori `data/`, sementara gambar disediakan melalui Supabase Storage.

Fitur chatbot menghubungkan frontend dengan backend menggunakan Fetch API. Frontend mengirim pertanyaan beserta riwayat percakapan, menerima respons backend, kemudian menampilkannya kepada pengguna.

Struktur tersebut membuat source code lebih terorganisasi, mudah dipahami, dan lebih mudah dikembangkan ketika terdapat penambahan maupun perubahan fitur.
