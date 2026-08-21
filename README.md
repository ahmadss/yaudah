# Zentara — Dokumentasi Arsitektur

Platform microservice Go untuk super-app multi-domain. Tiap domain fungsional — spiritual, keluarga, mobilitas, dagang, pendidikan, kepemimpinan — berdiri sebagai *bounded context*: punya service sendiri, database sendiri, dan tidak ada join lintas service.

Sistemnya bertumpu pada tiga titik temu:

- **API gateway ber-shard** — satu shard per domain, menerjemahkan REST di tepi menjadi gRPC ke dalam. Autentikasi, tracing, dan rate limit dikerjakan di rantai interceptor, bukan diulang di tiap handler.
- **Event bus** — perubahan state dan event-nya ditulis dalam satu transaksi lewat tabel outbox; relay yang menerbitkan ke Redis Streams / NATS setelahnya, sehingga event tak pernah hilang saat proses mati antara commit dan publish.
- **`lino-workflow`** — mesin saga untuk transaksi lintas service. State instance disimpan di database, bukan di request: langkah bisa parkir di `WAITING` menunggu kejadian luar, dilanjutkan proses lain setelah restart, dan dikompensasi terbalik saat gagal.

Komunikasi antar service memakai gRPC di atas HTTP/2 dengan kontrak protobuf. Persistensinya poliglot dan dipilih per beban kerja — PostgreSQL untuk inti transaksional, MySQL untuk baris saldo yang di-update di tempat, ScyllaDB untuk linimasa, ClickHouse untuk audit dan risk, Redis dipecah per jenis beban, OpenSearch untuk pencarian, MinIO untuk objek.

Jalur uang dijaga terpisah: dana ditahan sebelum berpindah, kunci idempotensi diturunkan deterministik dari transaksinya, dan escrow disegel lalu dibagi di dalam satu transaksi settlement — bukan dilepas lalu ditarik ulang.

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
