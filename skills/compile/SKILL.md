---
name: "compile"
version: "1.1.0"
description: "Bangun atau proses project (JavaScript, Python, web, dan lain-lain) sampai berhasil."
---

## Kapan
- Menjalankan build, install dependensi, test, atau lint sebuah project.
- Memproses berkas (minifikasi, konversi, generate).
- Jangan pakai skill ini untuk menjalankan proses panjang yang harus jalan terus di latar — pakai `hold`.
- Jangan pakai skill ini untuk sekadar membaca kode — baca langsung tanpa build.

## Langkah
1. Deteksi package manager / sistem build dari file yang ada:
   - `package-lock.json` → npm; `yarn.lock` → yarn; `pnpm-lock.yaml` → pnpm.
   - `pyproject.toml` / `requirements.txt` → pip; `go.mod` → go; `Cargo.toml` → cargo.
2. Cek versi tool dan catat: `node --version`, `python3 --version`. Beda versi adalah sumber error yang umum — jangan dilewati.
3. Install dependensi bila belum ada, atau bila lockfile berubah sejak install terakhir. Utamakan install bersih (`npm ci`) untuk Node bila lockfile ada.
4. Jalankan perintah build/test/lint **dari repo** (script di `package.json`, Makefile, atau README) — jangan mengarang perintah.
5. **Loop perbaikan saat build gagal** (ini inti skill ini):
   a. Baca pesan error lengkap; cari baris pertama yang menyebut file proyek sendiri (bukan file di `node_modules`).
   b. Kelompokkan penyebabnya: dependensi hilang → install; sintaks/tipe → perbaiki file yang disebut error; konfigurasi → cek file config terkait; versi tool → sesuaikan versi.
   c. Perbaiki SATU hal, lalu jalankan ulang perintah yang sama. Catat apa yang diubah.
   d. Bila 3 kali gagal dengan pola error yang sama, BERHENTI: laporkan error lengkap + semua yang sudah dicoba. Jangan mengulang perintah yang sama tanpa perubahan.
6. Verifikasi hasil: exit code 0; output benar-benar ada (folder `dist/`, file hasil, atau laporan test); dan cek hasilnya (browser / console) bila perlu.

## CLI
- `node --version` / `python3 --version` — cek versi tool.
- `npm ci` atau `npm install` — install dependensi Node.
- `npm run build` — build project web/JS.
- `npm test` / `npm run lint` — test dan lint.
- `pip install -r requirements.txt` — install dependensi Python.
- `python -m pytest` — test Python.
- `go build ./...` / `cargo build` — build Go/Rust.

## Contoh
Project web, `npm run build` gagal:
- Error: `Cannot find module 'vite'` (baris pertama menyebut dependensi, bukan kode proyek).
- Diagnosis: dependensi belum ter-install.
- Perbaiki: `npm install`, lalu `npm run build` lagi.
- Verifikasi: exit code 0 dan folder `dist/` terisi (mis. `dist/index.html` ada).

## Batasan
- Jangan ubah lockfile (`package-lock.json`, `yarn.lock`, dsb.) sembarangan — install dari lockfile yang ada.
- Jangan install paket global tanpa alasan yang jelas.
- Error tidak boleh diabaikan; warning boleh dicatat dan dilanjutkan bila build lolos.
- Jangan mengarang perintah build — pakai yang tertulis di repo.
- Kalau gagal dan sudah 3 kali mencoba pola yang sama: berhenti dan laporkan, jangan terus mencoba buta.

## Referensi
- `hold` — untuk build/proses panjang yang jalan di latar.
- Terminal (bash / zsh); Node/npm, Python, atau tool lain yang dibutuhkan.
