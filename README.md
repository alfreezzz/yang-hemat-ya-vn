# Yang Hemat Ya — Visual Novel Edukasi Literasi Keuangan & QRIS

**Yang Hemat Ya** adalah gim bergenre *visual novel* edukatif yang dirancang sebagai produk kreatif dari artikel ilmiah berjudul **"Pembayaran Digital Berbasis QRIS dan Perilaku Konsumsi Generasi Muda: Kajian Literatur"**. Gim ini mengajak pemain untuk mengalami simulasi pengambilan keputusan finansial sehari-hari di era pembayaran digital melalui narasi yang interaktif dan relevan dengan kehidupan anak muda.

🔗 **Mainkan Gim Secara Langsung (Web / Unduh):** [https://alfreezzz.itch.io/yang-hemat-ya](https://alfreezzz.itch.io/yang-hemat-ya)  
💻 **Repositori Kode Sumber:** [https://github.com/alfreezzz/yang-hemat-ya-vn](https://github.com/alfreezzz/yang-hemat-ya-vn)

---

## 🎯 Tujuan Pengembangan

1. **Edukasi Literasi Keuangan Interaktif:** Menyampaikan pesan mengenai pentingnya pengendalian diri (*self-control*) dan literasi keuangan dalam menggunakan pembayaran digital (QRIS) dengan cara yang menyenangkan dan mudah dipahami.
2. **Simulasi Dampak Perilaku Konsumsi:** Memberikan gambaran nyata mengenai konsekuensi dari keputusan belanja impulsif (*impulsive buying*) akibat promo digital, FOMO (*Fear of Missing Out*), dan tren media sosial.
3. **Implementasi Kajian Literatur:** Menerjemahkan temuan dan kerangka konseptual dari artikel ilmiah ke dalam media interaktif yang aplikatif bagi masyarakat luas.

---

## 👥 Sasaran Pengguna

* **Generasi Muda (Gen Z & Milenial):** Pelajar dan mahasiswa yang aktif menggunakan dompet digital serta QRIS dalam transaksi sehari-hari (seperti di kantin kampus, transportasi, maupun UMKM).
* **Masyarakat Umum & Akademisi:** Pembaca artikel ilmiah maupun masyarakat yang ingin mempelajari dinamika psikologis di balik transaksi nontunai dengan pendekatan visual yang ringan.

---

## 🎮 Fitur & Gameplay

* **Narasi Interaktif:** Alur cerita yang dekat dengan keseharian mahasiswa dan anak muda dalam menghadapi godaan diskon, ajakan nongkrong, dan kemudahan *scan* QRIS.
* **3 Variasi Akhir Cerita (*3 Endings*):** Setiap pilihan keputusan finansial yang diambil pemain akan memengaruhi kondisi keuangan dan menentukan salah satu dari tiga *ending* yang berbeda (mulai dari kondisi finansial yang sehat hingga krisis keuangan di akhir bulan).

---

## 🕹️ Cara Pakai / Cara Memainkan

### Opsi 1: Bermain Langsung via Browser / Unduh Build (Direkomendasikan)
1. Kunjungi halaman resmi gim di **[itch.io/yang-hemat-ya](https://alfreezzz.itch.io/yang-hemat-ya)**.
2. Klik tombol **Run Game** untuk langsung memainkannya di peramban (*browser*), atau unduh paket gim yang tersedia di halaman tersebut.
3. Ikuti alur cerita, baca dialog, dan pilih opsi keputusan yang paling bijak saat dihadapkan pada situasi transaksi.

### Opsi 2: Menjalankan dari Kode Sumber (Ren'Py SDK)
1. Pastikan Anda telah mengunduh dan memasang **Ren'Py SDK** (versi 8.x direkomendasikan) dari [renpy.org](https://www.renpy.org/).
2. Kloning repositori ini ke komputer Anda:
   ```bash
   git clone https://github.com/alfreezzz/yang-hemat-ya-vn.git
   ```
3. Buka aplikasi **Ren'Py Launcher**, lalu arahkan direktori proyek (*Projects Directory*) ke folder tempat repositori disimpan.
4. Pilih proyek **yang-hemat-ya-vn** dan klik **Launch Project**.

---

## 📚 Landasan Teori

Pengembangan cerita dan mekanik pilihan dalam gim ini berpijak pada lima kerangka teori utama yang dibahas dalam kajian literatur kami:

1. **Technology Acceptance Model (TAM) — Davis (1989)**  
   Menjelaskan bagaimana persepsi kemudahan dan kepraktisan penggunaan QRIS mendorong adopsi yang cepat serta memengaruhi frekuensi transaksi generasi muda.
2. **Theory of Planned Behaviour (TPB) — Ajzen (1991)**  
   Menggambarkan pengaruh norma sosial, tekanan teman sebaya, tren media sosial, dan fenomena *FOMO* terhadap niat serta keputusan pembelian.
3. **Mental Accounting — Thaler (1999)**  
   Konsep pengelolaan dan pengelompokan anggaran pribadi (membedakan antara kebutuhan/*needs* dan keinginan/*wants*) serta pemanfaatan riwayat transaksi digital untuk mengevaluasi pengeluaran.
4. **Pain of Paying & Payment Decoupling — Prelec & Loewenstein (1998); Soman (2001)**  
   Transaksi nirsentuh (*cashless*) seperti QRIS mengurangi rasa "kehilangan uang" secara fisik (*pain of paying*), sehingga memicu kepuasan instan dan risiko *impulsive buying*.
5. **Self-Control & Financial Mindfulness — Baumeister dkk. (1994); Tangney dkk. (2004)**  
   Menekankan bahwa kontrol diri dan kesadaran finansial merupakan benteng regulasi internal utama (*moderator*) untuk menahan perilaku konsumtif di tengah gempuran promosi digital.

---

## 📂 Struktur Direktori

```text
alfreezzz-yang-hemat-ya-vn/
├── README.md                   # Dokumentasi proyek
├── progressive_download.txt    # Konfigurasi unduhan bertahap untuk versi web
└── game/
    ├── gui.rpy                 # Pengaturan antarmuka grafis (GUI)
    ├── menu_utama.rpy          # Skrip tampilan dan logika menu utama
    ├── options.rpy             # Konfigurasi dasar proyek gim Ren'Py
    ├── screens.rpy             # Definisi layar antarmuka (save, load, preferences, dll.)
    ├── script.rpy              # Skrip utama alur cerita, dialog, percabangan, dan 3 ending
    ├── libs/
    │   └── libs.txt            # Daftar pustaka pendukung
    └── tl/
        └── None/
            └── common.rpym     # Berkas lokalisasi/terjemahan bawaan
```

---

## 🛠️ Teknologi yang Digunakan

* **Game Engine:** [Ren'Py Visual Novel Engine](https://www.renpy.org/)
* **Asisten Pengembangan:** Claude AI (membantu penyusunan struktur skrip dan alur percabangan)

---

## 👨‍💻 Tim Penyusun (Kelompok 10 — Ilmu Komputer 2026)

Produk kreatif dan artikel ilmiah ini disusun oleh:
* **Nandha Najmi Ihsani** (2606884)
* **Reyfan Raharjo** (2605576)
* **Alfriza Akhmad Rahadi** (2605350)
* **Rifo Rijal Al Hakim** (2605987)

---

## 📄 Referensi Artikel Ilmiah
> **Judul:** *Pembayaran Digital Berbasis QRIS dan Perilaku Konsumsi Generasi Muda: Kajian Literatur*  
> **Disusun oleh:** Kelompok 10 — Ilmu Komputer 2026
