<div align="center">

# QRCode Generator HD

**Generator QR Code beresolusi tinggi (hingga 4K) & Vektor SVG yang tetap tajam saat diperbesar.**  
Tanpa dependensi pada library inti, cepat, ringan, dan hadir dengan antarmuka web modern.

[![License: MIT](https://img.shields.io/badge/License-MIT-38bdf8.svg?style=flat-square)](LICENSE)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla%20ES5+-facc15.svg?style=flat-square)](#)
[![Output](https://img.shields.io/badge/Output-PNG%204K%20%7C%20SVG%20Vector-6366f1.svg?style=flat-square)](#fitur-utama)
[![Website](https://img.shields.io/badge/Website-dntpos.my.id-10b981.svg?style=flat-square)](https://dntpos.my.id)

</div>

---

## Fitur Utama

- **Render Tajam Presisi Piksel (*Crisp Integer Alignment*)** — Setiap modul QR digambar pada koordinat piksel bilangan bulat tanpa blur *anti-aliasing*, sehingga tetap tajam saat diperbesar maupun dicetak.
- **Pilihan Resolusi Tinggi (HD hingga 4K)** — Mendukung output `512px`, `1024px (HD)`, `2048px (Ultra HD)`, dan `4096px (Print 4K)`.
- **Mode Vektor SVG Murni** — Menggunakan satu elemen `<path>` dengan `shape-rendering="crispEdges"` untuk ketajaman tanpa batas (*infinite zoom*), ideal untuk spanduk, stiker, dan media cetak besar.
- **Pratinjau Zoom & Layar Penuh** — Dilengkapi slider perbesaran langsung dan modal layar penuh (*fullscreen lightbox*) agar QR Code mudah dipindai dari jarak jauh.
- **Kustomisasi Lengkap** — Atur tingkat koreksi kesalahan (`L`, `M`, `Q`, `H`), margin (*quiet zone*), warna QR, dan warna latar secara *real-time*.
- **Ekspor Sekali Klik** — Unduh langsung sebagai **PNG HD** atau **SVG Vektor**.
- **Antarmuka Modern & Responsif** — Desain *dark glassmorphic* yang rapi di desktop maupun perangkat mobile, tanpa perlu koneksi internet.

---

## Struktur Proyek

```text
qrcodejs/
├── index.html        # Antarmuka utama mode Canvas HD (PNG & SVG export)
├── index-svg.html    # Antarmuka khusus mode Vektor SVG
├── index.svg         # Contoh QR Code interaktif berbasis standalone SVG
├── style.css         # Stylesheet antarmuka modern & responsif
├── qrcode.js         # Library inti QRCode.js HD (sumber lengkap)
├── qrcode.min.js     # Versi minified dari qrcode.js untuk produksi
├── jquery.min.js     # jQuery lokal untuk interaksi UI demo
├── bower.json        # Metadata paket
├── LICENSE           # Lisensi MIT — Dali Parlindungan
└── README.md         # Dokumentasi proyek
```

---

## Cara Menjalankan

### 1. Buka Langsung di Browser
Clone repository ini lalu buka file `index.html` atau `index-svg.html` langsung di browser modern:

```bash
git clone https://github.com/dnt30/qrcode.git
cd qrcode
```

### 2. Jalankan via Server Lokal (XAMPP / Localhost)
Letakkan folder proyek di direktori web server Anda (misalnya `htdocs`), lalu akses melalui browser:

```text
http://localhost/QRcode%20Generator/qrcodejs/index.html
```

---

## Penggunaan Library (`qrcode.js`)

### Penggunaan Dasar

```html
<div id="qrcode"></div>

<script src="qrcode.js"></script>
<script>
  new QRCode(document.getElementById("qrcode"), "https://dntpos.my.id");
</script>
```

### Penggunaan Lanjutan (Resolusi HD & Kustomisasi)

```html
<div id="qrcode"></div>

<script src="qrcode.js"></script>
<script>
  var qrcode = new QRCode(document.getElementById("qrcode"), {
    text: "https://dntpos.my.id",
    width: 1024,
    height: 1024,
    quietZone: 2,
    colorDark: "#000000",
    colorLight: "#ffffff",
    correctLevel: QRCode.CorrectLevel.H,
    useSVG: false
  });

  // Membuat ulang QR Code dengan data baru
  qrcode.makeCode("https://dntpos.my.id");

  // Ekspor ke PNG resolusi tinggi (Data URL)
  var pngDataUrl = qrcode.toDataURL();

  // Ekspor ke string Vektor SVG
  var svgMarkup = qrcode.toSVG();
</script>
```

---

## Referensi Opsi & Metode

### Opsi Konfigurasi

| Opsi | Tipe | Default | Deskripsi |
| :--- | :--- | :--- | :--- |
| `text` | `string` | `""` | Teks atau URL yang akan dikodekan ke QR Code. |
| `width` | `number` | `512` | Lebar output QR Code dalam piksel (disarankan `1024`–`4096` untuk cetak). |
| `height` | `number` | `512` | Tinggi output QR Code dalam piksel. |
| `quietZone` | `number` | `2` | Lebar margin kosong di sekeliling QR dalam satuan modul (`0`–`6`). |
| `colorDark` | `string` | `"#000000"` | Warna modul gelap (kode QR). |
| `colorLight` | `string` | `"#ffffff"` | Warna latar belakang & *quiet zone*. |
| `correctLevel` | `enum` | `QRCode.CorrectLevel.H` | Tingkat koreksi kesalahan (`L`, `M`, `Q`, `H`). |
| `useSVG` | `boolean` | `false` | Jika `true`, merender langsung ke elemen `<svg>` vektor. |

### Metode Instance

| Metode | Return | Deskripsi |
| :--- | :--- | :--- |
| `makeCode(text)` | `void` | Menghasilkan atau memperbarui QR Code dengan data baru. |
| `clear()` | `void` | Menghapus tampilan QR Code dari elemen target. |
| `toDataURL()` | `string` | Mengembalikan string `data:image/png;base64,...` beresolusi tinggi. |
| `toSVG()` | `string` | Mengembalikan markup `<svg>` standalone yang tajam di segala ukuran. |

### Tingkat Koreksi Kesalahan (*Error Correction*)

| Level | Kapasitas Pemulihan | Rekomendasi Penggunaan |
| :--- | :---: | :--- |
| `QRCode.CorrectLevel.L` | ~7% | Teks sangat panjang / kepadatan rendah |
| `QRCode.CorrectLevel.M` | ~15% | Penggunaan umum / standar |
| `QRCode.CorrectLevel.Q` | ~25% | Lingkungan dengan risiko goresan/kotor |
| `QRCode.CorrectLevel.H` | ~30% | Ketahanan pemindaian terbaik *(default)* |

---

## Kompatibilitas Browser

Mendukung seluruh browser modern desktop maupun mobile:
**Chrome**, **Microsoft Edge**, **Mozilla Firefox**, **Safari**, **Opera**, **Chrome Android**, dan **iOS Safari**.

---

## Lisensi & Penulis

Proyek ini dirilis di bawah **MIT License** — silakan lihat file [LICENSE](LICENSE) untuk detail lengkap.

- **Copyright &copy; 2026 Dali Parlindungan**
- **Website:** [https://dntpos.my.id](https://dntpos.my.id)
- **Repository:** [https://github.com/dnt30/qrcode](https://github.com/dnt30/qrcode)
