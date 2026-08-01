# Dokumentasi arsitektur Zentara

Dua halaman HTML mandiri. Buka langsung di browser — tidak perlu server,
tidak perlu login, tidak ada dependensi build.

| Berkas | Isi |
|---|---|
| `zentara-arsitektur.html` | Peta sistem: alur, katalog service, kelompok, keterhubungan, database, MinIO, gateway, lino-workflow, payment, worker, enkripsi, compose & k8s |
| `zentara-anatomi-service.html` | Bedah per-service: proto, kolom database, relasi, koneksi. Angkatan 1 — account, pillar-registry, account-detail, auth-service |

## Membuka

```bash
open docs/arsitektur/zentara-arsitektur.html
```

Atau seret berkasnya ke jendela browser.

## Membagikan

Karena hanya berkas statis, semua cara berikut bekerja:

```bash
# 1. Server lokal — bisa diakses dari HP di Wi-Fi yang sama
python3 -m http.server 8000 --directory docs/arsitektur
#    lalu buka http://<ip-laptop>:8000/zentara-arsitektur.html

# 2. Kirim berkasnya langsung
#    Satu berkas = satu halaman utuh, aman dilampirkan ke chat atau email.

# 3. Terbitkan lewat GitHub Pages, Netlify, atau Caddy yang sudah ada.
```

## Catatan tentang diagram

Diagram digambar dengan [mermaid](https://mermaid.js.org), dimuat dari CDN saat
halaman terbuka. **Tanpa internet, diagram tampil sebagai teks** — seluruh isi
halaman lainnya tetap terbaca normal.

Untuk membuatnya bekerja penuh secara luring, unduh mermaid lalu ganti URL impor
di bagian bawah kedua berkas:

```bash
curl -o docs/arsitektur/mermaid.esm.min.mjs \
  https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs
# lalu ubah import(...) menjadi import("./mermaid.esm.min.mjs")
```

## Memperbarui

Kedua berkas ditulis tangan, bukan hasil generate. Sunting langsung, atau minta
Claude memperbaruinya — struktur tiap tab adalah satu
`<section class="panel" data-tab="...">`.
