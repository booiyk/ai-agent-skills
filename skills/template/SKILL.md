---
name: "template"
version: "1.1.0"
description: "Template untuk membuat skill baru. Salin folder ini, ganti name, description, dan isi instruksi sesuai tugas."
---

## Kapan
- Membuat skill baru yang belum ada di repo.
- Jangan pakai template ini untuk mengubah skill yang sudah ada — edit langsung SKILL.md skill tersebut.

## Langkah
1. Salin folder ini ke `skills/<nama-skill>/`.
2. Ganti `name`, `version`, dan `description` di frontmatter. Versi awal selalu `1.0.0`.
3. Isi keenam section body: `Kapan`, `Langkah`, `CLI`, `Contoh`, `Batasan`, `Referensi`. Tidak boleh ada yang kosong — bila sebuah skill memang tidak punya CLI, tulis cara mengambil inputnya (seperti di `summarize`).
4. Aturan nama: `lowercase`, boleh dash atau dot, tanpa spasi, unik di repo.
5. Tulis `Contoh` yang nyata: input konkret + output yang dihasilkan, bukan satu baris generik.
6. Tambah penanganan error di `Batasan`: apa yang dilakukan agen kalau langkah utama gagal.
7. Jalankan validator: `python3 scripts/validate-skills.py` (harus exit 0).
8. Perbarui `skills/INDEX.md` (tambah baris skill baru) dan `README.md` bila struktur berubah.
9. Naik versi (SemVer) setiap kali mengubah skill yang sudah ada:
   - Patch (`1.0.1`): perbaikan kecil, klarifikasi kata, perbaiki typo.
   - Minor (`1.1.0`): tambah instruksi, contoh, atau section baru tanpa mengubah perilaku lama.
   - Major (`2.0.0`): instruksi berubah hingga hasil kerja lama tidak lagi berlaku.

## CLI
- `cp -r skills/template skills/<nama-skill>` — salin template.
- `python3 scripts/validate-skills.py` — validasi semua skill (harus exit 0, dijalankan dari root repo).

## Contoh
Membuat skill baru `deploy`:
- Frontmatter: `name: "deploy"`, `version: "1.0.0"`, `description: "Deploy situs statis ke hosting dan verifikasi hasilnya."`
- Section `Kapan` (contoh isi): "Deploy setelah build lolos. Jangan pakai skill ini untuk build — pakai `compile`."
- Setelah semua section terisi, jalankan validator dan tambah baris `deploy` ke `skills/INDEX.md`.

## Batasan
- Satu skill = satu tugas yang jelas. Jangan menggabungkan dua tugas besar dalam satu skill.
- Jangan simpan hasil generate / `dist` / `node_modules` / file sensitif, kunci, atau data pribadi di skill.
- Jangan tulis instruksi yang tidak bisa dijalankan (tool yang tidak ada, perintah karangan).
- Jangan salin skill lain lalu ganti nama saja — isi harus ditulis untuk tugasnya.
- Kalau gagal (validator menolak, nama bentrok, section kosong): perbaiki yang ditolak validator, ganti nama bila bentrok, lengkapi section yang kosong — jangan commit dalam keadaan gagal validasi.

## Referensi
- `CONTRIBUTING.md` — panduan menambah skill.
- `scripts/schema/skills-schema.json` — schema frontmatter SKILL.md.
- `skills/INDEX.md` — daftar semua skill.
