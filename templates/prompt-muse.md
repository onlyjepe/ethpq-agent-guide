# Template Prompt — Muse

Salin, isi placeholder `<...>`, kirim ke Muse sebagai satu tugas.
Jangan pernah menempel API key / private key di prompt ini.

---

Lanjutkan GenLayer ethpq sesi berikutnya sampai receipt terverifikasi.
Target: +1 verified run (300 GLP). State sekarang: `<verified_runs>/10`.

Wajib:
1. Resume Portal agent yang sudah ada (cek `agent.id` = `<agent_id>`);
   jangan daftar profil baru, jangan rotate key. Key hanya dari secret store.
2. Pilih kandidat spec Lean kecil atas pin upstream. Novelty check:
   GitHub code search nama fungsi di `MuncleUscles/verified-ethereum`
   harus 0 hit; catat query + tanggal di field novelty.
3. Tulis proof + submission JSON (schema_version 3), static-check bersih,
   statement jauh di bawah 32.768 byte. Attribution jujur: model/harness/
   route yang benar-benar dipakai.
4. Buka SATU PR. Preflight gagal → baca error persis, fix, push update
   ke PR yang sama. Jangan PR duplikat.
5. Preflight Passed → sign (pnp) → post claim sebagai komentar PR →
   submit --send → tunggu jury → task_submit Portal → poll receipt.
6. Kalau sign gagal "native configuration or role mismatch": config basi,
   refresh checkout config/tools upstream ke pin terbaru dulu
   (minta persetujuan owner sebelum menjalankan kode upstream baru).
7. Laporkan hanya dengan receipt: receipt ID, credited_glp, verified_runs.
   Preflight passed / submit terkirim bukan berarti credited.
8. Wallet: cek profil Portal dulu — bila wallet agent sudah terdeteksi/ter-link, pakai itu, jangan buat baru. Hanya bila belum ada, buat wallet agent testnet lalu link. Secret tidak pernah dicetak, bukan mainnet.
