# WorkLab Insight - Labor Market Simulator

## 📌 Deskripsi
WorkLab Insight adalah platform edukasi, simulasi interaktif, dan penyaji data statistik yang menyoroti dinamika pasar tenaga kerja di Indonesia secara komprehensif. Platform berbasis web ini dirancang untuk memberikan wawasan mendalam (insights) seputar tantangan pengangguran, kesenjangan keterampilan (skills gap), dampak ekonomi dari kecerdasan buatan, serta pergeseran tren peluang kerja di masa kini dan masa depan.

## 🚀 Fitur Utama
1. **Dasbor Statistik Ketenagakerjaan Nasional (`dashboard.html` / `employmentdata.html`)**
   Menyajikan tinjauan makro komprehensif tentang kondisi tenaga kerja di Indonesia. Fitur ini menggunakan visualisasi grafik interaktif dari Chart.js untuk menampilkan tren historis selama 5 tahun terakhir, mencakup metrik utama seperti tingkat pengangguran terbuka (TPT), tingkat partisipasi angkatan kerja (TPAK), pertumbuhan persentase pekerja sektor informal, serta partisipasi lulusan baru (*fresh graduates*). Dasbor ini sangat berguna untuk memantau pergerakan dan dinamika makro ketenagakerjaan dengan cepat.
2. **Analisis Upah (*Wage Analysis* - `wageAnalysis.html`)**
   Memberikan komparasi dan penjabaran mendalam terkait tren pertumbuhan upah/gaji harian dan bulanan antar berbagai sektor industri vital, seperti Teknologi Informasi & Komunikasi (TIK), Manufaktur, Ritel, Jasa Keuangan, Pertanian, Pendidikan, dan Kesehatan. Pengguna dapat melacak disparitas atau sebaran gaji secara spesifik dari beragam sektor padat karya.
3. **Peta Demografi Pekerja (`workforce.html`)**
   Visualisasi sebaran angka pekerja nasional yang dikurasi berdasarkan beragam karakteristik demografis, dengan fokus pada sebaran rentang usia (mulai dari angkatan kerja muda perintis dan Gen Z, hingga pekerja di usia matang). Fitur ini membantu mengevaluasi keseimbangan rasio penyerapan demografi usia ke dunia kerja nasional.
4. **Sorotan Isu Pekerja Strategis & Berita (`laborissues.html`)**
   Portal literasi sentris yang mengurasi artikel, laporan analisis pakar, kebijakan pemerintah, serta berita terbaru yang berkaitan erat dengan ancaman kesejahteraan buruh modern. Ini secara rinci menyoroti berkembang luasnya fenomena pekerja lepas tanpa asuransi tetap (*Gig Economy*), ancaman gelombang *layoffs* (PHK) pada sektor StartUp teknologi, kesenjangan antara kurikulum sekolah dan kebutuhan industri (*Skills Gap*), adaptasi teknologi dalam Kecerdasan Buatan (AI) & Otomasi, serta pergeseran ke arah lapangan kerja hijau (*Green Jobs*) secara besar-besaran.
5. **Portal Lowongan Kerja Terintegrasi (`lowongan.html`)**
   Fasilitas portal pencarian karir terintegrasi yang memudahkan pengakses setelah melihat prospek tren analisis pertumbuhan keterampilan dari sektor-sektor industri tinggi. Fasilitas ini memandu pencari kerja dan pengunjung dengan menyediakan visibilitas penuh perihal lowongan dan *demand* nyata yang dapat direkomendasikan langsung sesuai minat atau kompetensi.
6. **Korelasi Makro dan Analisis Pertumbuhan Ekonomi (`economicgrowth.html`)**
   Sebuah modul analisis perbandingan komprehensif yang memvisualisasikan data interaksi antara angka indikator ekonomi makro (misalnya, angka pertumbuhan Pendapatan Domestik Bruto tahunan atau inflasi harga) dengan kondisi serapan pekerjaan terbaru. Modul ini secara jelas meninjau efek dan dampak langsung realitas ekonomi untuk memastikan pertumbuhan yang hadir adalah penciptaan ruang kerja berkualitas (*job-creating growth*).

## 🛠️ Teknologi yang Digunakan
Proyek ini dibangun menggunakan arsitektur web semantik responsif yang memprioritaskan performa:
- **Core Stax**: Semantic HTML5, Vanilla CSS3, Vanilla JavaScript (ES6+).
- **Framework & Interaktivitas UI**:
  - Tailwind CSS (Via CDN, uncompiled untuk kemudahan struktur layout).
  - Alpine.js (Melengkapi modul JS kecil untuk kelola interaksi menu atau transisional komponen).
- **Visualisasi Data Visual**: Chart.js digunakan di dalam dasbor demografis dan analisis untuk menyajikan diagram yang halus.
- **Tipografi & Ikonografi**: Google Fonts (*Inter*, *Outfit*) & FontAwesome.
- **Dukungan Desain UX**: Toggle dukungan Mode Gelap/Terang (Dark/Light Mode) yang terintegrasi pada navigasi utama.

## 📁 Struktur Direktori Singkat
- `index.html`: Beranda *landing page* utama (Gambaran profil awal aplikasi).
- `dashboard.html` / `employmentdata.html`: Pusat visualisasi data ketenagakerjaan.
- `wageAnalysis.html`: Halaman sentris analisis upah per sektor.
- `workforce.html`: Halaman info sebaran angkatan pekerja.
- `laborissues.html`: Rincian mendalam berita atau isu isu strategis buruh.
- `lowongan.html`: Kanal eksternal untuk melamar lapangan pekerjaan.
- `economicgrowth.html`: Halaman laporan makro tren ekonomi komparasi Indonesia.
- `aboutme.html`: Halaman profil inisiator *"Tentang Kami"*.
- `assete/`:
  - `css/`: Menyimpan konfigurasi khusus tampilan desain utama (`style.css`).
  - `img/`: Kompilasi gambar, ilustrasi blob, gedung, dan logo resmi aplikasi.
  - `js/`: Modular *scripting* aplikasi (`app.js`, dan ekstensi lainnya yang menyimpan konfigurasi *state* / modul logis animasi *chart*).
  - `data/`: Contoh raw data file seperti `jobs.json` pendukung portal lowongan.

## ⚙️ Cara Menjalankan (*How to Use*)
1. Repositori ini berjalan secara murni menggunakan klien-sisi peladen lokal.
2. Cukup unduh (*clone*) *project* WorkLab Insight ke dalam komputer lokal Anda.
3. Buka file `index.html` menggunakan peramban situs modern yang mumpuni (Seperti Chrome, Firefox, atau Edge).
4. Pastikan Anda memiliki koneksi internet aktif karena proyek ini mengambil Tailwind CSS, Alpine.js, dan Chart.js melalui antarmuka *Content Delivery Network (CDN)* pihak ketiga.

---
**WorkLab Insight** — *Selangkah lebih dekat untuk mengenal dan mengantisipasi masa depan ruang gerak tenaga kerja masyarakat Nusantara.*
