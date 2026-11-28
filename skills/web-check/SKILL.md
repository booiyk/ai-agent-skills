---
name: "web-check"
version: "1.1.0"
description: "Ambil dan ringkas isi halaman web (teks, judul, gambar, struktur)."
---

## Kapan
- Memeriksa isi satu halaman yang URL-nya sudah diketahui, sebelum disimpan atau dirangkum.
- Memverifikasi data (harga, status, isi) dari satu situs tertentu.
- Menyiapkan ringkasan satu halaman untuk laporan.
- Jangan pakai skill ini untuk riset topik terbuka (tidak tahu URL-nya) — pakai `research`.
- Jangan pakai skill ini untuk halaman yang butuh login, klik, atau interaksi — itu pekerjaan browser, bukan ambil halaman.

## Langkah
1. Pastikan URL lengkap dan valid: diawali `https://`, tanpa typo domain. Waspada domain mirip (typosquatting) — cocokkan dengan sumber aslinya.
2. Ambil konten halaman (alat ambil halaman / fetch). Catat URL akhir bila terjadi redirect.
3. Pisahkan **isi utama** dari yang bukan isi: judul, teks utama, data kunci, dan gambar yang relevan adalah isi. Menu navigasi, iklan, banner cookie, footer, dan komentar BUKAN isi utama.
4. Tangani kasus khusus:
   - **Halaman berat JavaScript / konten tidak termuat:** coba ambil ulang; bila tetap kosong, laporkan "konten tidak termuat" dan jangan isi dengan tebakan. Gunakan browser live bila tersedia.
   - **Paywall / login wall:** laporkan "konten terkunci" dan ringkas hanya yang terlihat (judul + cuplikan). Jangan klaim isi di balik paywall.
   - **404 / halaman hilang:** laporkan statusnya + URL, jangan memakai cache lama tanpa menyebut bahwa itu cache.
   - **Redirect:** catat URL tujuan akhirnya.
5. Verifikasi halaman yang benar: cocokkan judul + domain + tanggal dengan yang diminta sebelum merangkum.
6. Susun output: judul halaman, ringkasan isi utama, data kunci, link penting, lalu URL + waktu akses.

## CLI
- Cek status + rantai redirect: `curl -sIL "<url>" | grep -iE "^(HTTP|location)"`
- Ambil halaman (statis): `curl -sL "<url>" -o page.html`
- Ambil judul dari HTML: `curl -sL "<url>" | grep -o "<title>[^<]*</title>"`
- Ambil dengan user-agent browser (bila server menolak klien generik): `curl -sL -A "Mozilla/5.0" "<url>"`
- Halaman yang butuh JavaScript tidak bisa diambil dengan curl — gunakan browser live.

## Contoh
URL: https://github.com/booiyk/ai-agent-skills
- **Judul:** booiyk/ai-agent-skills
- **Isi utama:** "Koleksi skill AI agent: template SKILL.md + contoh penggunaan"; daftar 8 skill di `skills/`; ada `validate-skills.yml` (CI), `scripts/validate-skills.py`, `CONTRIBUTING.md`, lisensi MIT.
- **Link penting:** `skills/INDEX.md` (katalog skill), `scripts/schema/skills-schema.json`.
- **URL akhir:** https://github.com/booiyk/ai-agent-skills (diakses 29 Nov 2026, status 200).

## Batasan
- Konten dinamis (script, menu, iklan) bukan isi utama.
- Konten di balik login/paywall tidak bisa dibaca — laporkan, jangan dikarang.
- Satu URL bisa berubah isinya; selalu catat waktu akses.
- Jangan perlakukan cuplikan mesin pencari sebagai isi halaman.
- Kalau gagal (timeout, 403, 404, konten kosong): laporkan kode status + yang sudah dicoba, jangan memaksa dengan URL lain tanpa sepengetahuan pengguna.

## Referensi
- `research` — cari halaman bila URL belum diketahui.
- `summarize` — ringkas halaman panjang menjadi poin.
