# QRCode Generator HD

Generator QR Code berbasis web untuk mengubah teks atau URL menjadi gambar **PNG hingga 4096 × 4096 piksel** atau **SVG vektor**. Bisa digunakan langsung melalui browser atau dipasang sebagai library JavaScript di proyek Anda.

[![Lisensi MIT](https://img.shields.io/badge/License-MIT-38bdf8.svg?style=flat-square)](LICENSE)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-facc15.svg?style=flat-square)](#penggunaan-library)
[![Output PNG dan SVG](https://img.shields.io/badge/Output-PNG%20%7C%20SVG-6366f1.svg?style=flat-square)](#pilihan-mode)

**Tidak perlu instalasi paket, proses build, atau backend.** Library inti tidak membutuhkan dependensi; antarmuka demo memakai jQuery yang sudah disertakan di repositori. Pembuatan QR Code dilakukan di browser dan dapat berjalan tanpa koneksi internet setelah semua file tersedia secara lokal.

## Daftar isi

- [Fitur utama](#fitur-utama)
- [Mulai cepat](#mulai-cepat)
- [Cara menggunakan aplikasi](#cara-menggunakan-aplikasi)
- [Pilihan mode](#pilihan-mode)
- [Penggunaan library](#penggunaan-library)
- [Referensi API](#referensi-api)
- [Struktur proyek](#struktur-proyek)
- [Kendala umum](#kendala-umum)
- [Lisensi dan penulis](#lisensi-dan-penulis)

## Fitur utama

- **PNG beresolusi tinggi:** pilihan ukuran 512, 1024, 2048, dan 4096 piksel pada mode Canvas HD.
- **SVG vektor:** hasil dapat diperbesar untuk kebutuhan desain dan cetak.
- **Pratinjau langsung:** QR Code diperbarui saat teks, warna, atau tingkat koreksi kesalahan diubah.
- **Kustomisasi warna:** atur warna QR Code dan latar belakang.
- **Koreksi kesalahan:** tersedia level `L`, `M`, `Q`, dan `H`.
- **Zoom pratinjau:** gunakan slider atau tampilan layar penuh untuk melihat hasil lebih besar.
- **Unduh dan salin:** ekspor PNG/SVG serta salin gambar PNG pada browser yang mendukung.
- **Pengaturan library:** atur ukuran dan margin kosong (*quiet zone*) melalui kode JavaScript.

## Mulai cepat

### Buka langsung di browser

1. Unduh repositori melalui **Code → Download ZIP** di GitHub, lalu ekstrak. Jika memakai Git, jalankan:

   ```bash
   git clone https://github.com/dnt30/qrcode.git
   cd qrcode
   ```

2. Buka file `index.html` dari folder hasil unduhan atau clone menggunakan browser.
3. Masukkan teks atau URL, lalu unduh QR Code yang dihasilkan.

Untuk mode SVG, buka `index-svg.html` dari folder yang sama.

### Jalankan melalui XAMPP

1. Salin folder proyek ke `htdocs`. Contoh lokasi di Windows: `C:\xampp\htdocs\qrcode`.
2. Jalankan **Apache** melalui XAMPP Control Panel.
3. Buka alamat berikut di browser:

   ```text
   http://localhost/qrcode/index.html
   ```

Sesuaikan bagian `/qrcode/` dengan nama dan lokasi folder Anda di dalam `htdocs`. Proyek ini tidak memerlukan PHP atau MySQL.

## Cara menggunakan aplikasi

1. Masukkan data pada kolom **URL atau Teks**.
2. Pada mode **Canvas HD**, pilih resolusi output yang diinginkan. Ukuran awal aplikasi adalah **1024 × 1024 piksel**.
3. Atur tingkat koreksi kesalahan serta warna QR dan latar belakang.
4. Periksa hasil melalui pratinjau. Gunakan slider zoom atau tombol **Perbesar Layar Penuh** bila diperlukan.
5. Klik **Unduh PNG (HD)** atau **Unduh SVG (Vektor)** sesuai kebutuhan dan mode yang digunakan.

Slider zoom hanya mengubah ukuran pratinjau. Resolusi PNG yang diunduh mengikuti pilihan **Resolusi Output**.

## Pilihan mode

| Mode | File yang dibuka | Hasil unduhan | Cocok untuk |
| --- | --- | --- | --- |
| **Canvas HD** | [index.html](index.html) | PNG dan SVG | Membuat gambar QR Code dengan ukuran piksel tertentu. |
| **Vektor SVG** | [index-svg.html](index-svg.html) | SVG | Menggunakan QR Code dalam desain atau media cetak yang perlu diperbesar. |

Tombol **Salin Gambar** tersedia pada mode Canvas HD. Fitur ini memerlukan dukungan clipboard gambar dari browser dan akses melalui HTTPS atau `localhost`.

## Penggunaan library

Salin `qrcode.js` ke proyek Anda, lalu muat sebelum kode yang membuat QR Code. Penggunaan library inti tidak memerlukan jQuery.

### Contoh dasar

Letakkan potongan berikut di dalam elemen `<body>`. Pastikan `qrcode.js` berada di folder yang sama dengan file HTML, atau sesuaikan jalur `src`.

```html
<div id="qrcode"></div>

<script src="qrcode.js"></script>
<script>
  var qrcode = new QRCode(
    document.getElementById("qrcode"),
    "https://www.instagram.com/dali_parlindungan/"
  );
</script>
```

### Ukuran dan warna khusus

Gunakan konfigurasi berikut sebagai pengganti pemanggilan `new QRCode(...)` pada contoh dasar:

```javascript
var qrcode = new QRCode(document.getElementById("qrcode"), {
  text: "https://www.instagram.com/dali_parlindungan/",
  width: 1024,
  height: 1024,
  quietZone: 2,
  colorDark: "#000000",
  colorLight: "#ffffff",
  correctLevel: QRCode.CorrectLevel.H,
  useSVG: false
});

// Perbarui isi QR Code tanpa membuat instance baru.
qrcode.makeCode("https://github.com/dnt30/qrcode");

// Ambil gambar PNG sebagai Data URL dan SVG sebagai string markup.
var pngDataUrl = qrcode.toDataURL();
var svgMarkup = qrcode.toSVG();
```

Untuk menampilkan QR Code langsung sebagai elemen SVG, gunakan `useSVG: true`. Ekspor SVG melalui `toSVG()` tersedia pada kedua mode; ekspor PNG melalui `toDataURL()` memerlukan renderer Canvas.

## Referensi API

### Konfigurasi

Nilai bawaan berikut berlaku untuk **library**, bukan pengaturan awal antarmuka aplikasi.

| Opsi | Tipe | Nilai bawaan | Keterangan |
| --- | --- | --- | --- |
| `text` | `string` | Tidak diisi | Teks atau URL yang akan diubah menjadi QR Code. Jika belum diisi, panggil `makeCode(text)` untuk membuatnya. |
| `width` | `number` | `512` | Lebar output dalam piksel. |
| `height` | `number` | `512` | Tinggi output dalam piksel. Gunakan nilai yang sama dengan `width` untuk hasil persegi. |
| `quietZone` | `number` | `2` | Margin kosong di sekeliling QR dalam satuan modul (kotak penyusun QR). Gunakan bilangan bulat `0` atau lebih. |
| `colorDark` | `string` | `"#000000"` | Warna modul QR Code. |
| `colorLight` | `string` | `"#ffffff"` | Warna latar belakang. |
| `correctLevel` | `number` | `QRCode.CorrectLevel.H` | Gunakan konstanta `QRCode.CorrectLevel.L`, `.M`, `.Q`, atau `.H`. |
| `useSVG` | `boolean` | Tidak diisi | Setel `true` untuk menggunakan renderer SVG. Pada halaman HTML dengan dukungan Canvas, renderer bawaan adalah Canvas. |

Level koreksi kesalahan berurutan dari `L`, `M`, `Q`, hingga `H`. Level lebih tinggi memberi lebih banyak kemampuan pemulihan data, tetapi mengurangi kapasitas data pada ukuran matriks QR yang sama.

### Metode

| Metode | Hasil | Keterangan |
| --- | --- | --- |
| `makeCode(text)` | Tidak ada | Membuat atau memperbarui QR Code. |
| `clear()` | Tidak ada | Menghapus tampilan QR Code dari elemen target. |
| `toDataURL()` | `string` | Data URL PNG (`data:image/png;base64,...`). Mengembalikan string kosong jika renderer tidak memakai Canvas. |
| `toSVG()` | `string` | Markup SVG yang dapat disimpan sebagai file `.svg`. Mengembalikan string kosong jika QR Code belum dibuat. |

## Struktur proyek

```text
qrcode/
├── index.html        # Aplikasi mode Canvas HD, ekspor PNG dan SVG
├── index-svg.html    # Aplikasi mode Vektor SVG
├── index.svg         # Contoh dokumen SVG interaktif
├── style.css         # Tampilan aplikasi
├── qrcode.js         # Sumber library inti
├── qrcode.min.js     # Library dalam bentuk minified
├── jquery.min.js     # jQuery lokal untuk antarmuka aplikasi
├── bower.json        # Metadata paket Bower
├── LICENSE           # Lisensi MIT
└── README.md         # Dokumentasi proyek
```

## Kendala umum

| Kendala | Langkah yang dapat dicoba |
| --- | --- |
| Tampilan atau QR Code tidak muncul | Pastikan seluruh file repositori telah diekstrak dan lokasi `style.css`, `jquery.min.js`, serta `qrcode.js` tetap sesuai dengan referensi di HTML. |
| Tombol **Salin Gambar** tidak berhasil | Buka aplikasi melalui `localhost` atau HTTPS dan izinkan akses clipboard jika diminta. Gunakan **Unduh PNG (HD)** bila browser tidak mendukung penyalinan gambar. |
| QR Code sulit dipindai | Gunakan warna QR gelap dengan latar terang, sisakan margin kosong, lalu periksa kembali hasil unduhan dengan pemindai QR. |
| Data terlalu panjang | Persingkat teks atau URL. Menambah resolusi PNG memperbesar gambar, tetapi tidak menambah kapasitas data QR Code. |

## Lisensi dan penulis

Dirilis dengan [Lisensi MIT](LICENSE).

- **Penulis:** Dali Parlindungan, © 2026
- **Instagram:** [@dali_parlindungan](https://www.instagram.com/dali_parlindungan/)
- **Repositori:** [dnt30/qrcode](https://github.com/dnt30/qrcode)
