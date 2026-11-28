---
name: "hold"
version: "1.1.0"
description: "Jaga proses tetap berjalan di luar sesi terminal (nohup / tmux / bg + disown)."
---

## Kapan
- Proses panjang (build, ekstraksi, download, simulasi, scrape) yang harus jalan sementara kamu mengerjakan hal lain.
- Ingin keluar terminal tanpa mematikan proses.
- Jangan pakai skill ini untuk perintah singkat (selesai dalam hitungan detik) — jalankan langsung.
- Jangan pakai skill ini untuk proses yang harus selamat dari restart VM — lihat peringatan di Batasan.

## Langkah
1. Pilih metode:
   - **nohup** — sekali jalan, tanpa interaksi, cukup dengan log file.
   - **tmux** — butuh interaksi sesekali, attach/detach, atau beberapa sesi paralel.
   - **bg + disown** — cepat, sekali jalan, tanpa sesi baru.
2. Jalankan dengan log ke file dan simpan PID-nya:
   `nohup <perintah> > <nama>.log 2>&1 & echo $! > <nama>.pid`
3. Catat: perintah lengkap, PID, dan file log. Tanpa ketiganya, proses tidak bisa dipantau.
4. Pantau proses:
   - Masih hidup? `ps -p <pid>` atau `ps -p $(cat <nama>.pid)`.
   - Kemajuan? `tail -n 20 <nama>.log` atau `tail -f <nama>.log` untuk mengikuti live.
   - Daftar sesi tmux? `tmux ls`.
5. Hentikan bila selesai atau membandel:
   - `kill <pid>`; bila tidak mati, `kill -9 <pid>`.
   - tmux: `tmux kill-session -t <nama-sesi>`.
6. Setelah proses selesai, periksa akhir log (sukses / error) sebelum menyatakan selesai.

## CLI
- `nohup python3 long-task.py > task.log 2>&1 & echo $! > task.pid` — jalan di latar + simpan PID.
- `ps -p <pid>` — cek proses masih hidup.
- `tail -n 50 task.log` / `tail -f task.log` — baca / ikuti log.
- `kill <pid>` / `kill -9 <pid>` — hentikan proses.
- `tmux new -s <nama>` — sesi baru; `tmux attach -t <nama>` — masuk lagi; `tmux detach` (Ctrl-b lalu d) — keluar tanpa mematikan; `tmux ls` — daftar sesi; `tmux kill-session -t <nama>` — hapus sesi.
- `<perintah> & disown` — latar cepat tanpa nohup.

## Contoh
Scrape data 1 jam tanpa mengunci terminal:
- Jalankan: `nohup python3 scrape.py > scrape.log 2>&1 & echo $! > scrape.pid`
- Cek 10 menit kemudian: `ps -p $(cat scrape.pid)` (masih hidup) dan `tail -n 20 scrape.log` (baris terakhir menunjukkan 340/1200 halaman).
- Selesai: akhir `scrape.log` menulis `SELESAI: 1200 halaman`, lalu `rm scrape.pid`.
- Bila scrape macet (log tidak bergerak 15 menit): `kill $(cat scrape.pid)`, baca error di log, perbaiki, jalankan ulang.

## Batasan
- **PERINGATAN: proses mati saat VM restart/reboot.** Hold hanya menjaga proses dari sesi terminal yang tertutup, bukan dari VM yang mati. Untuk pekerjaan yang harus selamat dari restart, jadwalkan ulang setelah VM hidup (cron) atau jalankan di mesin yang tidak restart.
- Jangan menjalankan proses yang sama dua kali tanpa mengecek yang pertama masih hidup — cek `ps` dulu.
- Proses tidak boleh bergantung pada shell yang mati; semua output harus ke file log.
- Cek log secara berkala; proses yang diam tanpa error di log sama berbahayanya dengan yang crash.
- Kalau gagal (PID tidak ditemukan, log kosong, proses langsung mati): baca 20 baris terakhir log, periksa perintahnya (typo? file tidak ada?), jalankan sekali di foreground untuk melihat error langsung.

## Referensi
- `compile` — build/proses yang dijalankan lewat hold.
- Terminal (bash / zsh); `ps`, `tail`, `kill`, `tmux`, `nohup`.
