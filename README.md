# 🌤️ Atmosfera — Aplikasi Prakiraan Cuaca Real-Time

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Open-Meteo](https://img.shields.io/badge/API-Open--Meteo-0284C7?style=for-the-badge)

**Atmosfera** adalah aplikasi web prakiraan cuaca modern berbasis **Single-File Architecture** yang mengambil data meteorologi dan kualitas udara secara *real-time* dari [Open-Meteo API](https://open-meteo.com/). Didesain dengan antarmuka *Glassmorphism* yang elegan, responsif di semua perangkat, dan dapat langsung dijalankan tanpa memerlukan *API Key* maupun proses *build* yang rumit.

---

## ✨ Fitur Utama

- **🎨 Latar Belakang Dinamis & Glassmorphism**: Tema warna latar belakang berubah otomatis menyesuaikan kondisi cuaca dan waktu lokal (siang cerah, malam berbintang, berawan, hujan, hingga badai petir).
- **🔍 Pencarian Kota Global (Autocomplete)**: Cari jutaan kota di seluruh dunia secara instan menggunakan **Open-Meteo Geocoding API**.
- **📍 Deteksi Lokasi GPS**: Mendukung fitur *Geolocation* untuk menampilkan cuaca tepat di titik koordinat pengguna berada.
- **📈 Prakiraan 24 Jam & Grafik Kurva Suhu**: Visualisasi tren perubahan suhu 24 jam ke depan menggunakan grafik kurva SVG interaktif beserta peluang hujan per jam.
- **📅 Prakiraan 7 Hari**: Dilengkapi indikator bilah rentang suhu (*temperature range bar*) relatif untuk membandingkan suhu terendah dan tertinggi sepanjang minggu.
- **🧭 Detail Kondisi Atmosfer Lengkap**:
  - **Indeks UV Maksimal** & saran perlindungan kulit.
  - **Kecepatan & Kompas Arah Angin** (animasi jarum kompas sesuai derajat angin).
  - **Kelembaban Udara** dengan indikator kenyamanan.
  - **Siklus Matahari** (visualisasi busur posisi matahari antara waktu terbit dan terbenam).
  - **Kualitas Udara (AQI & PM2.5)** dari Open-Meteo Air Quality API.
  - **Tekanan Udara Permukaan Laut (hPa)**.
- **🌡️ Konversi Satuan Suhu**: Beralih dengan mudah antara Celcius (`°C`) dan Fahrenheit (`°F`).

---

## 🛠️ Teknologi yang Digunakan

- **HTML5 Semantic**
- **Tailwind CSS (via CDN)** — Styling responsif dan tata letak Bento Grid modern.
- **Vanilla JavaScript (ES6+)** — Pengambilan data asinkron (`Fetch API` & `Promise.all`) serta manipulasi SVG dinamis.
- **Open-Meteo API** — Sumber data prakiraan cuaca, geocoding, dan kualitas udara gratis (tanpa registrasi/API key).

---

## 🚀 Cara Menjalankan & Deploy ke GitHub Pages

Karena aplikasi ini dikemas dalam satu file `index.html` yang mandiri, Anda dapat menjalankannya secara lokal maupun menerbitkannya secara gratis di **GitHub Pages**:

### 1. Menjalankan Secara Lokal
Clone repositori ini lalu buka file `index.html` langsung di browser pilihan Anda:

~~~bash
git clone https://github.com/username-kamu/atmosfera-weather.git
cd atmosfera-weather
~~~

*(Tips: Gunakan ekstensi **Live Server** di VS Code agar fitur Geolocation browser berjalan optimal melalui `localhost`.)*

### 2. Deploy ke GitHub Pages
1. Unggah file `index.html` dan `README.md` ke repositori GitHub Anda.
2. Buka tab **Settings** pada repositori GitHub Anda.
3. Pilih menu **Pages** di bilah sisi kiri.
4. Pada bagian **Build and deployment > Branch**, pilih `main` (atau `master`) dan folder `/ (root)`, lalu klik **Save**.
5. Tunggu beberapa saat hingga tautan situs Anda aktif!

---

## 📂 Struktur Proyek

~~~text
atmosfera-weather/
├── index.html      # Kode lengkap aplikasi (HTML, CSS kustom, & JavaScript)
└── README.md       # Dokumentasi proyek untuk GitHub
~~~

---

## 🙏 Kredit & Sumber Data

- Data cuaca, geocoding, dan kualitas udara disediakan oleh **[Open-Meteo.com](https://open-meteo.com/)** di bawah lisensi *Attribution 4.0 International (CC BY 4.0)*.
- Font menggunakan **Plus Jakarta Sans** & **JetBrains Mono** dari Google Fonts.

---

## 📄 Lisensi

Proyek ini bersifat *open-source* dan bebas digunakan maupun dimodifikasi untuk keperluan belajar maupun portofolio pribadi.