# Zentara — Dokumentasi Arsitektur

**Satu sistem, ratusan service, satu jalur uang.**

Zentara adalah super-app "sistem operasi kehidupan" — pilar-pilar hidup (spiritual, keluarga, mobilitas, dagang, pendidikan, kepemimpinan) berjalan sebagai microservice Go yang berbicara lewat gRPC, disatukan satu API gateway ber-shard, dan dikoordinasi satu mesin saga bernama `lino-workflow`.

Repositori ini menyimpan dokumentasi arsitekturnya.

### 📐 [Buka peta sistemnya →](https://ahmadss.github.io/yaudah/arsitektur/zentara-arsitektur.html#ringkasan)

---

## Apa yang ada di dalamnya

Satu halaman HTML mandiri, berisi:

| Bagian | Isi |
|---|---|
| **Ringkasan** | Bentuk sistem dalam satu halaman — tiga titik temu: gateway, event bus, saga engine |
| **Peta alur** | Delapan diagram, dari request masuk sampai penghapusan akun |
| **Pengelompokan & katalog service** | Kelompok per domain, lengkap dengan port dan penyimpanannya |
| **Keterhubungan** | Jalur sinkron (gRPC) dan asinkron (event) antar service |
| **Lapisan data** | Delapan mesin penyimpan, dan alasan tiap pilihannya |
| **Autentikasi & enkripsi** | Identitas berlapis, dan skema kripto yang dipakai di tiap tempat |
| **API Gateway** | Shard per domain dan rantai middleware-nya |
| **lino-workflow** | Mesin saga: workflow, executor, kompensasi |
| **Operasional** | Backup, jalan lokal, pola deployment, dan pelajaran dari insiden |

Prinsip yang dipegang: **satu service, satu database. Tidak ada join lintas service.**

## Cara membukanya

Halaman ini berkas statis — tanpa server, tanpa login, tanpa build.

```bash
open arsitektur/zentara-arsitektur.html
```

Atau seret berkasnya ke jendela browser. Untuk membukanya dari HP di Wi-Fi yang sama:

```bash
python3 -m http.server 8000 --directory arsitektur
# lalu buka http://<ip-laptop>:8000/zentara-arsitektur.html
```

## Catatan tentang diagram

Diagram digambar dengan [mermaid](https://mermaid.js.org), dimuat dari CDN saat halaman terbuka. **Tanpa internet, diagram tampil sebagai teks** — seluruh isi halaman lainnya tetap terbaca normal.

Agar bekerja penuh secara luring, unduh mermaid lalu ganti URL impor di bagian bawah berkas:

```bash
curl -o arsitektur/mermaid.esm.min.mjs \
  https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs
# lalu ubah import(...) menjadi import("./mermaid.esm.min.mjs")
```
