# Akio Florist — Katalog Papan Bunga

Website katalog statis (HTML/CSS/JS) yang cepat, responsif, dan siap tampil di
pencarian Google. Semua isi diatur dari folder `data/`.

- **Lihat di komputer:** `npm start` lalu buka <http://localhost:5173>
- **Panel admin:** <https://app.pagescms.org> (setelah repo terhubung)
- **Hosting:** Cloudflare Pages (gratis)

## Perintah

```bash
node build.js          # membuat website di folder dist/
node alat/periksa.js   # memeriksa tautan, gambar, meta, dan data SEO
npm start              # build + pratinjau di http://localhost:5173
```

## Mengganti isi

| Yang diubah | Berkas |
|---|---|
| Produk, deskripsi, foto | `data/katalog.json` |
| Nama, WhatsApp, alamat, jam buka | `data/toko.json` |
| Kategori | `data/kategori.json` |
| Foto produk | folder `gambar/` |
| Foto orderan (galeri) | folder `data/galeri/` |

Setelah mengubah data, jalankan `node build.js` (atau cukup commit ke GitHub —
Cloudflare Pages membangun ulang otomatis).

## Pengaturan Cloudflare Pages

- **Build command:** `node build.js`
- **Build output directory:** `dist`
- **Production branch:** `main`
- **Node version:** 20 (Environment variable `NODE_VERSION=20` bila perlu)
- Tidak perlu perintah install (proyek tanpa dependensi).

File `_headers` (cache CSS/JS) dan `_redirects` (pengalihan tautan lama) dibaca
otomatis oleh Cloudflare Pages. Halaman 404 memakai `dist/404.html` tanpa aturan
tambahan.

## Menambah produk (cukup 3 isian)

Di panel CMS (Pages CMS) atau langsung di `data/katalog.json`, satu produk cukup
berisi:

```json
{
  "gambar": "/gambar/foto-papan-bunga.webp",
  "nama": "Papan Bunga Duka Cita",
  "kategori": "Papan Bunga Standard",
  "ringkas": "Ungkapan belasungkawa, siap diantar cepat.",
  "harga": 200000
}
```

`harga` opsional (angka saja, tanpa titik). Kalau dikosongkan, dipakai `hargaMulai`
dari Pengaturan Toko. Harga hanya tampil bila `tampilkanHarga` bernilai `true`.

`build.js` mengisi sendiri alamat halaman (slug), ukuran, bahan, lama pengerjaan,
dan kata kunci pencarian jika tidak diisi. Halaman katalog menampilkan foto dalam
bentuk grid; klik foto untuk melihat ukuran penuh dan tombol pesan WhatsApp.

Foto yang diunggah lewat CMS otomatis diubah ke WebP (≤200 KB) oleh GitHub
Actions, dan file aslinya (JPG/PNG) dihapus supaya folder `gambar/` hanya berisi
WebP.

> Ganti `url` setelah website punya alamat tetap, dan ganti seluruh gambar
> contoh dengan foto asli sebelum website dipublikasikan.
