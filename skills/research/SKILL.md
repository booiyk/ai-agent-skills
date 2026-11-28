---
name: "research"
version: "1.1.0"
description: "Cari berita, riset, atau data, lalu ringkas hasilnya beserta sumber."
---

## Kapan
- Menemukan informasi terbaru yang belum kamu ketahui.
- Membandingkan opsi, harga, atau alat sebelum memutuskan.
- Mengumpulkan data untuk laporan atau keputusan.
- Jangan pakai skill ini untuk mengambil isi satu halaman yang URL-nya sudah diketahui — pakai `web-check`.
- Jangan pakai skill ini untuk meringkas dokumen yang sudah ada di tangan — pakai `summarize` (atau `pdf-reader` untuk PDF).

## Langkah
1. Rumuskan pertanyaan riset dalam satu kalimat, plus jenis jawaban yang dicari (fakta, angka, perbandingan, cara).
2. Buat 2–3 variasi kata kunci: sinonim, istilah bahasa Inggris bila topiknya teknis, dan tambah tahun bila datanya sensitif waktu (mis. harga, statistik).
3. Cari dengan alat pencarian web. Kumpulkan 3–5 sumber yang berbeda, bukan satu.
4. Nilai kualitas tiap sumber sebelum dipakai:
   - Primer (dokumen resmi, situs pembuat, data mentah) lebih kuat dari sekunder (blog yang mengutip orang lain).
   - Periksa tanggal terbit — data 2023 tidak menjawab pertanyaan 2026.
   - Otoritas: situs resmi, jurnal, dan dokumentasi lebih kuat dari halaman tanpa penulis/sumber.
5. Kalau sumber bertentangan: utamakan sumber primer dan yang terbaru. Kalau tetap bertentangan, laporkan KEDUA versi beserta sumber dan tanggalnya — jangan memilih satu diam-diam.
6. Bila ringkasan pencarian tidak cukup, baca halaman kuncinya (pakai `web-check`).
7. Susun jawaban dengan format output berikut:
   - **Jawaban singkat** (1–3 kalimat).
   - **Bukti** (poin-poin fakta, tiap poin dengan sumbernya).
   - **Sumber** (daftar URL + tanggal akses).
8. Kalau tidak ada hasil yang relevan: ubah kata kunci, longgarkan filter tanggal, atau nyatakan "tidak ditemukan" — jangan mengarang jawaban.

## CLI
Tidak ada CLI riset bawaan di terminal; gunakan alat pencarian web agen. Pola kueri:
- Kueri 1 (umum): `harga BBM Indonesia Januari 2026`
- Kueri 2 (spesifik): `site:pertamina.com harga BBM Januari 2026`
- Kueri 3 (Inggris): `Indonesia fuel price January 2026 Pertamina`
- Ambil halaman kunci bila perlu: `curl -sL "<url>" | head -c 2000`
- Cek tanggal hari ini sebelum menilai kebaruan sumber: `date`

## Contoh
Topik: "Apa isi repo booiyk/ai-agent-skills dan skill apa saja yang tersedia?"
- Kueri: `booiyk ai-agent-skills`, `site:github.com/booiyk/ai-agent-skills`.
- Hasil ringkasan:
  - **Jawaban singkat:** Repo publik berisi 8 skill AI agent (SKILL.md) dengan validasi otomatis dan lisensi MIT.
  - **Bukti:** 8 skill: compile, hold, makefun, pdf-reader, research, summarize, template, web-check; ada workflow CI `validate-skills.yml` dan script `scripts/validate-skills.py`; commit terakhir 26 Nov 2026.
  - **Sumber:** https://github.com/booiyk/ai-agent-skills (diakses 29 Nov 2026), `skills/INDEX.md` di repo yang sama.

## Batasan
- Setiap klaim harus punya sumber. Tanpa sumber, tulis "belum terverifikasi".
- Data yang sensitif waktu wajib mencantumkan tahun/tanggal sumber.
- Opini tidak boleh disajikan sebagai fakta.
- Jangan mengarang URL, angka, atau kutipan.
- Kalau gagal (tidak ada hasil, halaman tidak bisa dibuka, sumber bertentangan tanpa penengah): laporkan apa yang dicoba dan apa yang tidak ditemukan, lalu tanyakan arah lanjutan — jangan memaksa jawaban.

## Referensi
- `web-check` — ambil dan verifikasi isi satu halaman.
- `summarize` — ringkas hasil riset menjadi poin.
- `skills/INDEX.md` — daftar skill yang tersedia.
