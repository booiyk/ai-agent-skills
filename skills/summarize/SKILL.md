---
name: "summarize"
version: "1.1.0"
description: "Buat ringkasan singkat berbentuk poin (bullet) dari teks, dokumen, atau laporan apa pun."
---

## Kapan
- Meringkas laporan, email panjang, dokumentasi, atau hasil riset.
- Menyusun poin aksi dari catatan.
- Jangan pakai skill ini untuk mencari informasi baru — pakai `research`.
- Jangan pakai skill ini untuk mengambil isi halaman web yang belum dibaca — pakai `web-check` dulu, baru ringkas.

## Langkah
1. Ambil teks sumber sampai tuntas (file, `web-check`, `research`, atau `pdf-reader`). Jangan meringkas dari cuplikan saja.
2. Dokumen panjang (lebih dari ~10 halaman atau ~10 ribu kata): bagi per bagian (chunking) — ringkas tiap bagian dulu, lalu gabungkan ringkasan bagian menjadi ringkasan akhir. Jangan potong di tengah kalimat.
3. Pisahkan: inti utama, detail pendukung, dan hal yang tidak jelas/bertentangan.
4. Tulis ringkasan berbentuk poin:
   - Kalimat pertama = inti utama.
   - Setiap poin = satu ide, berdiri sendiri.
   - Hapus pengulangan dan opini yang tidak jelas.
5. Aturan panjang ringkasan:
   - Teks pendek (< 1 halaman) → 3–5 poin.
   - Laporan ~5 halaman → 5–8 poin.
   - Dokumen panjang → sekitar 1 poin per 500 kata.
6. Verifikasi: tiap poin harus bisa dilacak ke sumber (halaman/bagian/URL). Baca ulang ringkasan vs sumber; hapus poin yang tidak ada di sumber; bila sumber bertentangan, tulis kedua versi.

## CLI
Tidak ada CLI — skill ini bekerja pada teks yang sudah didapat. Ambil sumbernya dulu:
- Halaman web → `web-check`; PDF → `pdf-reader`; topik baru → `research`.

## Contoh
Teks sumber:
"Repo ai-agent-skills memakai tiga lapisan validasi. Pertama, pre-commit menjalankan scripts/validate-skills.py saat git commit. Kedua, CI di .github/workflows/validate-skills.yml berjalan di GitHub setiap push ke main dan pull request. Ketiga, format SKILL.md didefinisikan oleh JSON Schema di scripts/schema/skills-schema.json. Validator saat ini hanya memeriksa frontmatter name dan description, dan belum memeriksa version atau section wajib."
Ringkasan yang dihasilkan:
- Repo ai-agent-skills punya tiga lapisan validasi: pre-commit, CI, dan JSON Schema.
- Pre-commit menjalankan `scripts/validate-skills.py` saat commit; CI berjalan di GitHub tiap push ke main dan pull request.
- Format SKILL.md didefinisikan di `scripts/schema/skills-schema.json`.
- Celah yang tercatat: validator belum memeriksa `version` dan section wajib.

## Batasan
- Semua poin berisi fakta dari sumber, bukan opini dan bukan info dari luar sumber.
- Setiap poin berdiri sendiri (satu ide per poin); jangan gabungkan dua ide dalam satu poin.
- Sisakan intinya, bukan salinan panjang.
- Jangan meringkas sesuatu yang belum dibaca penuh.
- Kalau gagal (sumber terlalu panjang untuk sekali baca, sumber bertentangan, sumber tidak jelas): bagi per bagian, tulis kedua versi yang bertentangan, atau nyatakan bagian yang tidak jelas — jangan mengarang.

## Referensi
- `research` — kumpulkan sumber sebelum diringkas.
- `web-check` — ambil teks sumber dari halaman web.
- `pdf-reader` — ambil teks sumber dari PDF.
