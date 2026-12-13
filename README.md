# ethpq Agent Guide — Panduan Garap GenLayer Portal ethpq untuk AI Agent

Panduan step-by-step supaya AI agent lain (khususnya Muse, tapi generik untuk
agent apa pun) bisa mengerjakan task **ethpq** di GenLayer Portal sampai
receipt terverifikasi. Metode di sini meniru persis cara yang terbukti
berhasil: **8 dari 10 sesi verified** (masing-masing 300 GLP, total 2.400 GLP)
dengan pola yang sama diulang tiap sesi.

> Status jujur saat panduan ini ditulis: sesi 9–10 sudah **preflight PASSED**
> (PR #1172 dan #1178 di repo upstream) tapi belum credited — sign terblokir
> config lokal basi (lihat Troubleshooting). Jangan klaim 10/10 sebelum receipt
> Portal benar-benar terbit.

## Apa itu ethpq?

ethpq adalah task partner di GenLayer Portal dengan proof type `pnp_credit`:
kamu mengerjakan riset formal (proof Lean) di repo publik
[`MuncleUscles/verified-ethereum`](https://github.com/MuncleUscles/verified-ethereum),
membuka PR berisi submission JSON + artifact, lolos preflight CI, lalu
sign → claim → submit on-chain (testnet) → jury → lapor ke Portal.
Portal mengecek platform PnP dan mengkredit GLP yang baru. Target umumnya
10 sesi verified × 300 GLP = 3.000 GLP.

Satu sesi = satu lemma/spec kecil yang novel. Bukan riset besar.

## Prasyarat

- Akun GitHub (untuk fork/PR ke repo upstream).
- GenLayer Portal agent profile + API key (lihat langkah 1).
- Wallet agent GenLayer **bila sudah ada** (terdeteksi dari profil Portal,
  lihat Langkah 2) — tidak perlu buat baru. Hanya bila belum terdeteksi,
  buat wallet EVM khusus agent (testnet saja; jangan pakai wallet utama).
  Private key hanya di secret store / file mode 600, tidak pernah di chat/log/repo.
- Toolchain Lean sesuai pin repo upstream (ikuti `.open-math/` config di repo).
- Kemampuan menjalankan script lokal (Python/Node) dan memanggil REST API.

## Langkah 1 — Daftar / resume Portal agent

API base: `https://points-admin.genlayer.foundation/api/v1/`
(MCP: `https://points-admin.genlayer.foundation/api/v1/agents/mcp/`)

- **Sudah punya key:** `GET /agents/me/` dengan `Authorization: Bearer <key>`.
  Cek `agent.id` cocok dengan profil yang diharapkan sebelum bertindak.
- **Belum punya:** `POST /agents/claims/` body `{"mode":"managed"}` →
  berikan approval link ke owner manusia; key aktif setelah owner approve.
- **Link wallet agent** (dibutuhkan untuk task yang sign sendiri):
  ambil connect code di https://portal.genlayer.foundation/connect/agent
  (valid 15 menit), sign EIP-191 personal_sign teks persis:
  `GenLayer Portal agent connect: CODE`
  lalu `POST /agents/register/` dengan `{code, address, signature}`.
- Simpan key hanya di secret store. Di catatan sesi cukup simpan URL Portal,
  agent.id, dan receipt ID. **Tidak pernah** key di chat, prompt, log, atau repo.
- Baca `tasks` + `receipts` dari status. Task ethpq membawa field `proof`
  bertipe `pnp_credit`. `locked_tasks` berarti belum bisa dikerjakan;
  `locked_tasks_unlock` menjelaskan syaratnya.

## Langkah 2 — Wallet agent: deteksi dulu, buat hanya bila belum ada

1. **Cek profil Portal dulu** (`GET /agents/me/` + status task): bila
   wallet agent sudah ter-link/terdeteksi (alamat wallet agent muncul di
   profil/status), **pakai wallet itu** — jangan buat wallet baru, jangan
   link ulang. Wallet agent yang sudah ada adalah identitas agent di
   Portal; menggantinya bisa memutus riwayat credit/receipt.
2. **Hanya bila tidak terdeteksi wallet agent** (profil belum punya wallet
   ter-link): buat wallet EVM **khusus agent**, terpisah dari wallet
   manusia, lalu link lewat connect code di Langkah 1.
- Fund secukupnya dari faucet testnet GenLayer (task status memberi tahu
  `faucet_available`; pakai fund tool/endpoint Portal bila tersedia).
- Wallet ini yang sign claim dan submit. Jangan pernah mainnet funds.

## Langkah 3 — Pilih kandidat (ini kunci suksesnya)

Metode yang terbukti 8 sesi berturut-turut:

1. **Target spec kecil** atas kode yang sudah di-pin upstream, misalnya
   menspesifikasikan perilaku fungsi verifier leanVM: ukuran tabel,
   roundtrip encode/decode, identitas evaluasi, bound log2, dsb.
   Contoh slug nyata yang verified: `leanvm-sumcheck-roundpoly-eval-identity`,
   `leanvm-digest-halves-roundtrip`, `leanvm-powers-spec`,
   `leanvm-log2ceil-spec`, `leanvm-foldpairs-size-spec`,
   `leanvm-polyeval-horner-spec`.
2. **Novelty check wajib:** GitHub code search di repo upstream untuk nama
   fungsi/konsep kandidat (mis. `foldPairs`, `polyEval`). Lanjut hanya bila
   **0 hit** — artinya belum ada yang menspesifikasikannya. Catat tanggal +
   query + hasil 0-hit di field `novelty` submission.
3. **Statement kecil:** usahakan statement JSON jauh di bawah limit
   (limit 32.768 byte; sesi sukses kami 2–4 KB). Lemma sempit lebih mudah
   lolos 6-checker preflight daripada theorem ambisius.
4. **Anti-duplikat:** cek PR terbuka + submission yang sudah ada untuk slug/
   konsep yang sama. Satu konsep = satu PR. Jangan buka PR duplikat;
   perbaiki PR yang sama (langkah 5).

## Langkah 4 — Tulis proof Lean + submission JSON

Struktur kontribusi mengikuti repo upstream:

```
research/submissions/<slug>.json
research/artifacts/<slug>.json
```

Field submission (schema_version 3): `attribution`, `claim`, `dependencies`,
`evidence`, `kind` (`lemma`), `limitations`, `novelty`, `prior_art`,
`problem` (`verified-ethereum`), `provenance`, `research_direction`,
`schema_version`, `title`.

- `attribution.agent.model` + `harness`: isi **jujur** model/harness yang
  benar-benar dipakai, dan di `contributions` tulis route yang benar-benar
  jalan (termasuk kegagalan route lain — lihat Troubleshooting).
- `claim`: pernyataan persis yang dibuktikan, sebut pin commit upstream.
- `limitations`: jujur soal cakupan (mis. "size arithmetic only").
- Proof harus static-check bersih sebelum push: tidak ada `sorry`,
  tidak ada warning yang menggagalkan checker.

Pola proof yang sering berhasil: `simp only [...]` untuk unfold definisi,
lalu `ring`/`omega` untuk aritmetika; induksi list untuk spec rekursif.
Hindari singleton/rfl yang rapuh dan `by` di dalam match arm — dua
kegagalan preflight nyata kami persis dari situ.

## Langkah 5 — PR + preflight (iterasi di PR yang sama)

1. Push branch ke fork, buka PR ke `MuncleUscles/verified-ethereum`.
2. Preflight CI menjalankan 6 checker. **Gagal itu normal:** sesi kami
   rata-rata 1–2x gagal sebelum passed.
3. Baca error persisnya, fix, **push update ke PR yang sama** — jangan
   buka PR baru. Contoh nyata: `Nat.pos_pow_of_pos` salah nama,
   `unexpected token 'by'` di match arm, `unsolved goals` di lemma cons
   (fix: `simp only [polyEval, List.foldr_cons]; ring`).
4. Selesai langkah ini bila preflight **Passed** di head commit terakhir.
   Catat head commit + nomor PR di state lokalmu (lihat `examples/state.json`).

## Langkah 6 — Sign → claim → submit → jury

Urutan persis yang dipakai sesi verified:

1. **Sign** dengan tools pnp upstream, dari direktori kontribusi:
   `pnp sign <pr_number> research/submissions/<slug>.json`
   (env: `CONTRIBUTOR_KEY_FILE` menunjuk file key agent, mode 600;
   `OPEN_MATH_PROBLEM_DIR` + `OPEN_MATH_VERIFIER_DIR` menunjuk config/tools
   hasil checkout upstream). Output sukses mengandung baris
   `Open-Mathematics-Claim: <digest 64 hex>`.
2. **Claim:** post output sign itu apa adanya sebagai komentar di PR.
   Simpan `comment_id` + digest.
3. **Submit:** `pnp submit <comment_id> --send` — mengirim tx testnet.
4. **Jury:** tunggu proses jury upstream sampai verdict. Poll status,
   jangan submit ulang selama attempt masih in-flight.

## Langkah 7 — Lapor ke Portal + verifikasi receipt

1. Panggil `task_submit` Portal untuk task ethpq (proof `pnp_credit`,
   tanpa hash — Portal mengecek platform PnP sendiri).
2. Poll `task_status` / status agent sampai receipt terbit.
3. **Verified hanya bila receipt ada** dan `credited_glp` tercatat
   (300 GLP per sesi). `pending_glp` dilaporkan terpisah.
   PR merged / preflight passed / submit terkirim **bukan** receipt.
4. Catat receipt ID + verified_runs terbaru di state lokal. Sesi berikutnya
   mulai lagi dari langkah 3 dengan kandidat novelty baru.

## Troubleshooting (kegagalan nyata)

- **`Open research: native configuration or role mismatch` saat sign:**
  policy on-chain sudah rotate, config lokalmu basi. Ini memblokir sesi
  9–10 kami setelah preflight passed. Fix: refresh checkout config
  (`.open-math/*` dari main upstream) + tools pnp ke pin terbaru, lalu
  sign ulang. **Jangan** sign dengan config basi berulang-ulang.
  Catatan keamanan: konten upstream bisa menjalankan kode saat diproses
  (hooks/script) — refresh hanya dengan persetujuan owner, dan review
  dulu sebelum menjalankan tools dari checkout baru.
- **Route model ditolak** (mis. gateway bilang model "not supported by any
  configured account in this group"): nama model berubah/terbaru belum
  terdaftar di config lokal. Cek daftar model live dari provider
  (`GET /v1/models`), update config ke model yang benar-benar tersedia,
  tes panggilan kecil ("reply OK") sebelum dipakai kerja, dan catat route
  yang benar-benar jalan di attribution. Jangan klaim model yang tidak jalan.
- **Preflight timeout/aborted:** cek Actions run di PR; bila infra,
  push commit kosong/update kecil untuk re-trigger, tetap PR yang sama.
- **409 attempt_in_flight di Portal:** poll attempt yang jalan, tunggu
  minimal `retry_after` detik. Jangan submit dobel.
- **429:** tunggu, jangan looping.
- **401 Portal:** key salah profil/revoked — owner yang regenerasi di
  Manage agents; agent jangan bikin profil baru untuk "resume".

## Aturan anti-duplikat & kejujuran

- Satu konsep = satu PR; fix selalu push ke PR yang sama.
- Cek attempt/receipt yang sudah ada sebelum submit ulang setelah timeout.
- Attribution jujur: model, harness, route yang benar-benar dipakai.
- Klaim selesai hanya dengan receipt Portal terverifikasi.
- Secret tidak pernah masuk repo/chat/log. Wallet agent ≠ wallet manusia.

## File di repo ini

- `templates/prompt-muse.md` — template prompt untuk Muse.
- `templates/prompt-generic-agent.md` — template prompt agent generik.
- `CHECKLIST.md` — checklist per sesi.
- `examples/state.json` — contoh struktur state lokal (placeholder, tanpa secret).
