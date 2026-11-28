---
name: "pdf-reader"
version: "1.1.0"
description: "Baca isi dokumen PDF (teks, tabel, struktur halaman)."
---

## Kapan
- Membaca laporan, kontrak, modul, atau paper PDF.
- Menyalin isi tabel / teks ke berkas lain.
- Memeriksa isi sebelum tindakan lanjutan.
- Jangan pakai skill ini untuk file yang bukan PDF — periksa dulu dengan `file`.
- Jangan pakai skill ini untuk meringkas PDF yang sudah diekstrak — pakai `summarize` setelah teks didapat.

## Langkah
1. Lokasikan file dan pastikan itu PDF yang valid: `file laporan.pdf` (harus tertulis "PDF document"). Bila rusak, laporkan — jangan dipaksa.
2. Lihat gambaran umum: `pdfinfo laporan.pdf` (jumlah halaman, ukuran, terenkripsi atau tidak).
3. Pilih tool sesuai kebutuhan:
   - Teks biasa → `pdftotext -layout` (poppler-utils).
   - Butuh struktur per halaman/blok → PyMuPDF (`fitz`) atau `pdfplumber` (Python).
   - Di dalam agen tanpa terminal → `read_file` / tool ekstraksi PDF yang tersedia.
4. Untuk PDF besar, ekstrak per rentang halaman (`-f` awal `-l` akhir) dan kerjakan per bagian.
5. Tabel: pakai `pdfplumber` (`extract_tables()`) atau PyMuPDF. Tabel hasil ekstraksi PDF sering berantakan — selalu verifikasi angka terhadap teks mentah di sekitarnya.
6. PDF hasil scan (tidak ada teks saat diekstrak): OCR dulu dengan `ocrmypdf` atau `tesseract`. Catat bahwa OCR bisa salah baca — verifikasi angka/nama penting.
7. Ringkas hasilnya: jumlah halaman, bagian-bagian, teks/tabel penting. Tulis ke file bila diminta.

## CLI
- `file laporan.pdf` — pastikan file benar PDF.
- `pdfinfo laporan.pdf` — jumlah halaman, metadata, status enkripsi.
- `pdftotext -layout laporan.pdf - | head -40` — teks 40 baris pertama.
- `pdftotext -layout -f 5 -l 8 laporan.pdf bagian.txt` — halaman 5–8 saja.
- `pip install PyMuPDF pdfplumber` — install tool Python.
- `python3 -c "import fitz; d=fitz.open('laporan.pdf'); print(d[0].get_text())"` — teks halaman pertama via PyMuPDF.
- `python3 -c "import pdfplumber; p=pdfplumber.open('laporan.pdf'); print(p.pages[0].extract_tables())"` — tabel halaman pertama.
- `ocrmypdf scan.pdf hasil-ocr.pdf` — OCR satu file PDF.
- `tesseract scan.png stdout -l ind+eng` — OCR satu gambar hasil scan.

## Contoh
Laporan tahunan `laporan.pdf` (42 halaman), butuh angka pendapatan di halaman 7:
- `pdfinfo laporan.pdf` → 42 halaman, tidak terenkripsi.
- `pdftotext -layout -f 7 -l 7 laporan.pdf -` → teks halaman 7; baris "Pendapatan 2025: Rp12,4 miliar" ditemukan.
- Tabel di halaman yang sama dicek ulang dengan `pdfplumber` — angka di tabel cocok dengan teks.
- Hasil ditulis ke `ringkasan.txt`: 42 halaman, bagian keuangan di hal. 5–9, pendapatan 2025 Rp12,4 miliar.

## Batasan
- File PDF harus valid; file corrupt/rusak dilaporkan, bukan dipaksa dibuka.
- PDF terenkripsi butuh kata sandi — jangan ditebak atau dijebol.
- OCR tidak 100% akurat: angka, nama, dan tanggal hasil OCR wajib diverifikasi.
- Tabel hasil ekstraksi harus dicek terhadap teks mentah — kolom bisa bergeser.
- Kalau gagal (tool tidak ter-install, teks kosong, file rusak): pasang tool yang kurang (`pip install` / `apt install poppler-utils`), atau laporkan kondisi file apa adanya — jangan mengarang isi.

## Referensi
- `summarize` — ringkas teks hasil ekstraksi menjadi poin.
- poppler-utils (`pdftotext`, `pdfinfo`), PyMuPDF, pdfplumber, ocrmypdf, tesseract.
