# Checklist per Sesi ethpq

## Sebelum mulai
- [ ] Portal status dicek, `agent.id` cocok, verified_runs + receipt terakhir dicatat
- [ ] Tidak ada attempt in-flight / PR sesi sebelumnya yang belum credited
- [ ] Wallet agent terdeteksi dari profil Portal? Pakai yang ada. Belum ada → buat + link dulu. Saldo testnet cukup, key di secret store (mode 600)

## Kandidat
- [ ] Spec kecil, satu konsep, atas pin upstream
- [ ] Novelty: code search nama fungsi di repo upstream = 0 hit (query + tanggal dicatat)
- [ ] Tidak ada PR/submission existing untuk konsep yang sama

## Proof + PR
- [ ] Submission JSON schema_version 3 lengkap, attribution jujur
- [ ] Proof static-check bersih, tanpa sorry, statement << 32.768 byte
- [ ] Satu PR dibuka; preflight gagal → fix → push PR yang sama
- [ ] Preflight Passed di head commit terakhir (catat PR + head)

## Sign → Portal
- [ ] Config/tools upstream segar (bukan basi) sebelum sign
- [ ] Sign sukses, output mengandung `Open-Mathematics-Claim: <digest>`
- [ ] Claim dipost sebagai komentar PR, comment_id disimpan
- [ ] Submit --send terkirim, jury verdict diterima
- [ ] Portal task_submit dipanggil sekali, receipt dipoll sampai terbit

## Selesai
- [ ] Receipt ID + credited_glp (300) + verified_runs baru dicatat di state lokal
- [ ] Tidak ada secret di repo/chat/log; laporan menyebut route yang benar-benar dipakai
