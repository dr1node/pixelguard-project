# PixelGuard — Documentation Repository

> Repository perencanaan dan dokumentasi teknis. **Bukan implementasi aplikasi.**

PixelGuard direncanakan sebagai web tool yang membantu pengguna memproses ulang gambar dan mengelola metadata privasi sebelum gambar dibagikan.

## Status
- Tahap: perencanaan / pra-implementasi
- Versi dokumen: 0.2
- Status keputusan arsitektur: sementara, perlu divalidasi lewat prototipe

## Tujuan MVP
1. Memuat gambar secara lokal di browser.
2. Memeriksa metadata yang tersedia.
3. Memberi pilihan pemrosesan dan format ekspor.
4. Menghapus metadata privasi yang dipilih pengguna.
5. Memeriksa hasil ekspor dan memberi ringkasan.

PixelGuard tidak dirancang untuk menghapus watermark AI tersembunyi, mengakali detektor AI, atau menyatakan gambar hasil edit sebagai foto yang tidak pernah diedit.

## Mulai membaca
1. [Project overview](docs/01-project/overview.md)
2. [Scope dan non-goals](docs/01-project/scope.md)
3. [Arsitektur kandidat](docs/02-architecture/overview.md)
4. [Alur pemrosesan](docs/02-architecture/image-pipeline.md)
5. [Struktur repository aplikasi yang direncanakan](docs/03-design/proposed-app-structure.md)
6. [Roadmap](docs/05-planning/roadmap.md)

## Catatan penting
Semua pilihan teknologi dan rancangan di repository ini adalah hipotesis awal. Validasi kemampuan browser, dukungan format, kualitas hasil, dan perilaku metadata sebelum mengunci implementasi.
